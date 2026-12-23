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
   The session runs a single command in the terminal: 
   ```shell
   nvim -c 'vsplit | terminal claude --resume "<session_name>" || claude --name "<session_name>" "<prompt>"' -c 'mksession! $XDG_STATE_HOME/kam/nvim_sessions/<session_name>' -c 'startinsert'
   ```
No matter what, it then release the Apply Lock. On a success sends a 200 back to the client.

The neovim command in step 4 is carefully crafted.
It ensures that the neovim creates the terminal buffer with a command such that, if neovim is restarted, when the session is restored, the terminal buffer automatically resumes the correct claude session.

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
If there is not a running tmux session, it creates a tmux session with the same name.
But the command it executes is different: `nvim -S <path_to_session>`.
This allows it to pickup exactly where neovim left off, including restoring the claude session.
Only once all sessions have been restored does KAM start listening on the unix socket.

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
