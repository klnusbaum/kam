# KAM (Kurtis Agent Multiplexer) V1 Spec

Kurtis Agent Multiplexer is an opinionated way to use tmux, neovim, and claude.
It is implemented with the Go programming language.

At a high level, KAM asks you to give up two things regarding tmux:
1. The ability to create and destroy tmux sessions directly with the tmux tool.
2. The ability to rename tmux, neovim, or claude sessions within their respective tools.
3. The ability to use multiple windows or panes in a single Session.

By giving these two things up, you gain is the ability to have your sessions automatically restored in the event of a machine reboot.
1 and 2 are not a big loss.
It is merely a delegation of session management to KAM.
KAM provides the ability to do all of these things.
3 is also not a loss.
All pane and tab/window management is pushed to neovim, which offers much better restoration ergonomics (via Sessions) in the event of a machine reboot.

If you give up on those 3 things, all other standard tmux and neovim functionality should work.

KAM accomplishes this by storing its own list of active tmux sessions in `$XDG_STATE_HOME/kam/sessions.json`.
Whenever KAM starts up (e.g. because of a machine reboot, or version upgrade) it simply ensures that all sessions in `sessions.json` also exist in tmux.
If a session is missing from tmux, there is enough information in `sessions.json` to recreate that session.

KAM will never touch your dotfiles and is respectful of your home directory.

## Basic functionality

By default, KAM runs as a deamon that listens on a unix socket at `/var/run/kam.sock`.
On any given machine, there MUST be only one KAM daemon running.
A standard HTTP server is listening on the socket.
JSON payloads may be sent to this socket triggering various actions by the KAM dameon.

A config file stored in `$XDG_CONFIG_HOME/kam/config.json` MAY contain the following information:

```
{
    "default_workdir": "<directory>",
}
```

If `default_workdir` is specified, all tmux sessions will be started in that directory by default.

## Session Management

### Session Creation
Sessions are created by sending the following json payload to the `/create` endpoint on the `kam.sock` socket:

```
{
    "session name": "<session_name>",
    "prompt": "<agent prompt>",
    "workdir": "<directory where tmux session should be started>"
}
```
All arguments are optional.

If `session_name` is not specifed, and "Ad Hoc" session will be created.
Ad Hoc sessions are all name "Ad Hoc X" where X is the next available number (starting from 0) that is not already in use with another adhoc session.

If `prompt` is not specified the CLI is started with no prompt.

If `workdir` is not specified, KAM will use the directory specified by `default_workdir` in `config.json`.
If `default_workdir` is not specified and no `workdir` is specified and error is returned.

Upon receiving this information:
1. KAM takes a read/write lock called the "Apply Lock".
2. If no session name is provided, KAM generates and ad-hoc session name.
   Else, KAM checks to make sure there is no existing session with the specified name in `$XDG_STATE_HOME/kam/sessions.json`.
   If one does exist, it ensures the corresponding tmux session also exists (see step 4).
3. It writes the json to the `sessions.json` file.
4. A tmux session is created named with "session name".
   The tmux session's environment has `KAM_NVIM_SESSION` set to the session's neovim session file (see [Neovim Session Saving](#neovim-session-saving)).
   The session runs a single command in the terminal: 
   ```shell
   nvim --cmd 'luafile <kam-session.lua>' -c 'vsplit | terminal claude --resume "<session_name>" || claude --name "<session_name>" "<prompt>"' -c 'startinsert'
   ```
No matter what, it then release the Apply Lock. On a success sends a 200 back to the client.

The neovim command in step 4 is carefully crafted.
It ensures that the neovim creates the terminal buffer with a command such that, if neovim is restarted, when the session is restored, the terminal buffer automatically resumes the correct claude session.
It does not save the neovim session itself; `kam-session.lua` does that as soon as neovim starts, and keeps doing it from then on.

### Session Destruction
Sessions are destroyed by sending the following json payload to the `/destroy` endpoint on the `kam.sock` socket:
```
{
    "session name": "<session_name">
}
```

Upon receiving this information:
1. KAM takes a read/write lock called the "Apply Lock".
2. Ensures that all the following conditions are met: a) no session exists in `sessions.json` with that name, b) no tmux session with the name exists, c) no neovim session exists with that name.
3. Releases the "Apply Lock"

## Restoring on Startup
Upon start up, KAM examines the `sessions.json` file.
For each session, it ensures there's a running tmux session with the same name.
If there is not a running tmux session, it creates a tmux session with the same name, with `KAM_NVIM_SESSION` set just as in step 4 of session creation.
But the command it executes is different:
```shell
nvim --cmd 'luafile <kam-session.lua>' -S <path_to_session>
```
This allows it to pickup exactly where neovim left off, including restoring the claude session.
If the neovim session file does not exist (e.g. neovim was killed before it ever saved), KAM instead runs the command from step 4 of session creation.
Only once all sessions have been restored does KAM start listening on the unix socket.

## Neovim Session Saving
Neovim only writes a session file when something runs `:mksession`.
Since a reboot kills neovim without warning, KAM can't rely on neovim saving the session when it exits.
Instead, every neovim that KAM starts loads a small Lua script, `kam-session.lua`, which keeps the session file up to date while neovim runs.
The script is included in full in [Appendix A](#appendix-a-kam-sessionlua).

### Where the files live
Each KAM session's neovim session file is `$XDG_STATE_HOME/kam/nvim_sessions/<session_name>`.
KAM works out this path itself (using `~/.local/state` if `XDG_STATE_HOME` is unset), creates the `nvim_sessions` directory if needed, and passes the full path to neovim in the `KAM_NVIM_SESSION` environment variable.
The script does nothing if `KAM_NVIM_SESSION` is not set, so it never affects a neovim that KAM didn't start.

`kam-session.lua` is installed with KAM as a data file in `share/kam/` (e.g. `/usr/share/kam/kam-session.lua`).
KAM looks for `kam/kam-session.lua` in `$XDG_DATA_HOME`, then in each directory of `$XDG_DATA_DIRS` (default `/usr/local/share:/usr/share`), and uses the first one it finds.
If it can't find the script, KAM reports an error rather than starting a session that won't be saved.

### When the session is saved
The script saves the session:
- shortly after neovim starts, and after any change to windows, tabs or the buffers shown in them, waiting until changes have stopped for half a second so a burst of changes causes only one save;
- when neovim exits;
- every 30 seconds, as a backstop.

Each save writes to a temporary file and renames it over the session file, so a reboot in the middle of a save never leaves a half-written session.
Saving is skipped while a session is being restored.

### Assumptions
KAM assumes neovim's default `sessionoptions`, which include `terminal`, `curdir` and `tabpages`.
If `terminal` is removed, the claude terminal buffer won't be saved and won't come back on restore.

## KAM CLI
In addition to running in daemon mode, KAM can also be used to send commands to a KAM dameon.

To create a new tmux session:
```shell
$ kam create -s "session_name" "prompt"
```
Both the session name and prompt arguments are optional.

To destroy a session, run:
```shell
$ kam destroy -s "session_name"
```

### Interacting with a remote KAM
If the environment variable `KAM_REMOTE` is set, KAM will send all commands over and SSH tunnel to the KAM daemon on the remote machine.

## Why aren't other CLIs supported?
Gemini and Codex aren't supported because there's no way to create a session with a given name from the command line.
Codex support can be added when https://github.com/openai/codex/issues/14482 is resolved.

## Appendix A: kam-session.lua
```lua
-- kam-session.lua: keeps a KAM session's neovim session file up to date.
-- KAM loads this with `nvim --cmd 'luafile <path>'`.
-- It does nothing unless KAM_NVIM_SESSION names the session file to write.
local file = vim.env.KAM_NVIM_SESSION
if file == nil or file == '' then
  return
end

-- Write the session to a temp file, then rename it over the real one,
-- so a crash or reboot mid-write never leaves a half-written session.
local function save()
  if vim.g.SessionLoad then
    return -- a session is still being restored; don't save a partial layout
  end
  local tmp = file .. '.tmp'
  local ok, err = pcall(vim.cmd, 'mksession! ' .. vim.fn.fnameescape(tmp))
  if not ok then
    vim.notify('kam: could not save session: ' .. err, vim.log.levels.WARN)
    return
  end
  local renamed, rename_err = vim.uv.fs_rename(tmp, file)
  if not renamed then
    vim.notify('kam: could not save session: ' .. rename_err, vim.log.levels.WARN)
  end
end

-- Layout changes often come in bursts, so wait until things settle
-- for half a second and then save once.
local debounce = vim.uv.new_timer()
local function save_soon()
  debounce:stop()
  debounce:start(500, 0, vim.schedule_wrap(save))
end

local group = vim.api.nvim_create_augroup('kam_session', { clear = true })
vim.api.nvim_create_autocmd({
  'VimEnter', 'WinNew', 'WinClosed', 'TabNew', 'TabClosed',
  'BufWinEnter', 'VimResized', 'FocusLost',
}, { group = group, callback = save_soon })
vim.api.nvim_create_autocmd('VimLeavePre', { group = group, callback = save })

-- Backstop: save every 30 seconds in case an event was missed.
vim.fn.timer_start(30000, save, { ['repeat'] = -1 })
```
