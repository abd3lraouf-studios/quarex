# quarex command line

`quarex` is the same binary as the app. From a terminal it drives sessions
without opening a window; with no arguments it starts the app.

`-S HOST` before a command uses a saved remote host from `hosts.json`, by
its name or its alias, or an address, instead of this machine's server. A
saved host is reached by its routes, as the window reaches it: Tailscale
(its address) first, then SSH (its SSH host, through `quarex ssh-bridge`
there); one kept to a route uses that one alone. Local-only commands (`hosts`,
`remote`, `server`, `update`) do not apply remotely. Remote layout changes such as
`split` and `close` require the host to share sessions with that peer. `action` applies remotely when the host turns Remote
Control on; `layout` reads a host's layout when it turns Share Layout on.

Every local terminal QuaRex opens gets:

- `QUAREX_SESSION`, the session the terminal belongs to, which commands
  use when `-s` is not given.
- `QUAREX_BIN_DIR`, and that directory at the front of `PATH`, where a
  `quarex` shim (and a `gorex` one, as GoRex named it) points at the app binary.
- `QUAREX_SERVER`, the server's socket.
- A pane made by the app also gets `QUAREX_PANE`, and `QUAREX_HOST` for a
  remote host's pane or `QUAREX_CLIENT` for a local one. A pane the server
  made for a client with no window open gets `QUAREX_CLIENT` only.

A session a remote client created does not get the shim: its shell is
already reachable from another machine, and the shim would make this
machine's local socket look local. It still gets `QUAREX_SESSION`.

## Opening a folder

```sh
quarex --open DIR...        # a tab in DIR, in the window focused last (a new window when none is open)
quarex --open-quake DIR...  # a tab in DIR, in the quake terminal, which drops down
```

These are the app's own arguments: a QuaRex that runs already takes them
from the new launch and opens the tabs, and one that starts opens them once
it has started (with `--open-quake` alone, only the quake terminal shows,
its windows waiting as at login). A relative `DIR` is under the current
directory, and a file opens its folder.

The installed app puts them in the file manager's menu of a folder, as
Open in QuaRex and Open in Quake Terminal (the second while the quake
terminal is on); Settings › General turns them off.

- **Windows:** File Explorer's menu of a folder, of the inside of one and
  of a drive, under `HKEY_CURRENT_USER\Software\Classes` (`Directory`,
  `Directory\Background` and `Drive`, verbs `QuaRex.open` and
  `QuaRex.quake`). Windows 11 lists them under Show more options, as it
  does every app's that is not an MSIX package. Uninstalling removes them
  (`mygo.json`'s `windows.removeKeys`).
- **macOS:** Finder's Quick Actions, `~/Library/Services/Open in
  QuaRex.workflow` and `Open in Quake Terminal.workflow`, for a folder or a
  file in one. Finder shows no Quick Actions for a click on the empty
  inside of a folder: right-click a file in it, which opens its folder.
- **Linux:** GNOME Files' Scripts menu (`~/.local/share/nautilus/scripts`),
  or with nautilus-python an extension that adds the items to the menu of a
  folder and of the inside of one; Nemo's actions; Dolphin's service menu
  (`~/.local/share/kio/servicemenus`).

## Commands

See [managed agents](managed-agents.md) for Claude Code, Codex and OpenCode launches,
turn IDs, replies and cross-host delegation.

See [shell jobs and ordered events](automation-events.md) for retained panes,
command exit status, styled capture, replay cursors and remote event filters.

```sh
quarex ls [-q] [--short=false] [--json]
quarex clients [--json]
quarex [-S HOST] layout [--json]
quarex new [--dir DIR] [--shell SHELL] [--admin] [--json] [-- COMMAND...]
quarex split [TARGET] [--down] [--wait] [--keep-open] [--focus=false] [--dir DIR] [--shell SHELL] [--admin] [-- COMMAND...]
quarex [-S HOST] shells [--json]
quarex close [TARGET] [--tab]
quarex rename [TARGET] NAME
quarex send [TARGET] [--enter] [--json] TEXT...
quarex capture [TARGET] [--history BYTES] [--format text|html|vt] [--start ROW] [--end ROW] [--unwrap=false] [--raw] [--json]
quarex wait [TARGET | --tab TAB | --space SPACE] [--json] [--exit | --idle | --status STATE | --contains TEXT] [--timeout D | --for D]
quarex focus [TARGET] PANE|TAB|left|right|up|down|next|prev [--wrap] [--json]
quarex zoom [TARGET] [PANE] [--on|--off] [--json]
quarex swap [TARGET] PANE OTHER [--json]
quarex move [TARGET] [PANE] right|left|above|below ANCHOR [--ratio PCT] [--json]
quarex block ls | inspect [PANE] | focus [PANE] | rename [PANE] LABEL | close PANE...
quarex pair [DIR] [--reviewer codex|claude|CMD] [--name NAME] [-- PLANNER...]
quarex review round|wait|check|skip|diff|status|show|exec ...
quarex run [--json] [--dir DIR] [--wait=false] [--keep-open] -- COMMAND...
quarex events [--detailed] [--all] [-s SESSION] [--kind KIND] [--after CURSOR] [--snapshot] [--reconnect] [--once]
quarex hosts [ls] [--json] | hosts rename MACHINE NAME
quarex skill show|setup|status|remove [--agent NAME] [--project] [--dry-run] [--json]
quarex remote status [--json] | remote control on|off
quarex server restart | upgrade
quarex update [--auto on|off]
quarex config path | config check [FILE] | config reload
quarex [-S HOST] settings list | get | set | unset | reset | import | export | keys | describe | schema | reload
quarex action run [-s SESSION] [--json] ACTION [KEY=VALUE...]
quarex float [new|toggle|hide-all|raise|lower|cycle|move|resize|dock] [-s SESSION] [--json] [KEY=VALUE...]
quarex teleport [--json] PANE HOST
quarex [-S HOST] mcp | mcp tools [--json] | mcp config
quarex rex-import [--rex SOCKET] [--session LABEL|ID] [--shell] [--resize] [--json]
quarex rex-mirror --session ID --block ID [--label LABEL] [--socket PATH] [--resize]
quarex version [--json]
```

### Targets

`TARGET` is `-s SPACE`, `-w TAB` and `-b PANE`, as Rex's `-s`, `-w` and
`-b` (a Rex session is a QuaRex space, a window a tab, a block a pane).
Each narrows the one before: `-s` picks a space, `-w` a tab in it, `-b` a
pane in that.

```sh
quarex capture -s young-ridge -b logs   # the pane "logs" of the space young-ridge
quarex send -w 2 --enter 'make test'    # the focused pane of your space's second tab
quarex focus -s 1 editor                # the pane "editor" of the first space
```

Each is matched in this order, the first kind that matches winning:

1. A full ID: a space's or a tab's, or a pane's session ID.
2. A name, in any case.
3. A place, from 1: of the spaces for `-s`, of the space's tabs for `-w`,
   of the tab's panes for `-b` (with `-w` only).
4. The end of an ID, at least four characters, as `ls` prints them
   (`…65951c`).

- `-s` takes anything `ls` shows too, a pane's session or a tab's name:
  it means the space that holds it, and alone, as before, that pane.
- `-w` alone means its tab's focused pane.
- With no `-s` given, `-w 2` counts the tabs of your own space (the one of
  `QUAREX_SESSION`), and a name is looked for there first, then in every
  space.
- A name that matches more than one pane, tab or space changes nothing,
  lists each match (name, short ID, `space › tab`) and exits 3.
- With none, a command acts on `QUAREX_SESSION`, its own pane.
- A server with no layout (a remote one) knows only sessions: their IDs,
  places in `ls` and ID endings.

`rename` gives a pane a name.

- `focus` moves the focus to a pane or a tab (a number is a tab's place),
  or from the pane (its own with none) left, right, up or down, or to the
  next or previous one in the tab's order. It stops at the edge unless
  `--wrap`. A pane named as a direction word is named by its ID.
- `zoom` makes the pane fill its tab (`--on`), stops (`--off`), or turns
  over.
- `swap` trades the places of two panes of one tab.
- `move` puts the pane right, left, above or below ANCHOR, in ANCHOR's tab
  (another tab's too), with `--ratio` percent of the split (50). Both are
  in the same window. `-s` and `-w` scope both panes: name one of another
  tab by its ID.
- `block` is Rex's name of these for a pane: `block ls` is `ls`, `block
  inspect` prints a pane's session, name, tab and space.
- `pair` and `review` run a second model's review of Claude Code's plan in
  the pane beside it, and gate plan mode on its `SHIP`:
  [review.md](review.md).
- `ls` prints the ends of IDs, as `…65951c`, with each pane's name, space
  and tab; `--short=false` prints whole IDs and `-q` only them.

- `new` creates a session and prints its ID.
- `shells` lists the shells of the server's machine, the default one
  first, and its Windows Terminal profiles: their IDs, names and commands.
  `--shell` on `new` and `split` takes one by its ID or name (`pwsh`,
  `git-bash`, `wsl:Ubuntu`, `zsh`), or a program's path, and starts it as
  the default shell starts (PowerShell keeps its directory in step, a shell
  of Unix is a login shell); a command after `--` wins over it. The pane
  keeps it: a restart, or the server starting the layout's sessions again,
  starts the same shell.
- `--admin` on `new` and `split` runs the pane as its machine's
  administrator: on Windows its session host starts elevated once the
  user allows it in Windows' prompt; on macOS and Linux the shell runs as
  root through `sudo -H` (else `doas`), which asks for the password in the
  pane, with the shell's marks: zsh's `ZDOTDIR` goes past sudo, which
  clears the environment, through `env`, and root's zsh and bash read
  root's own startup files. Its folder is the one its shell reports at
  each prompt (OSC 7, which the marks and QuaRex's PowerShell prompt
  send), as the user's server may not read an elevated or root process's:
  `ls`, a split and Run Pane as Standard User start there; `cmd.exe`
  reports none. A restart of the pane starts it as the administrator again; a pane the
  server starts again after a crash comes back as the user. A remote
  client may not open one on Windows, whose prompt shows on that machine's
  own screen. Only what is typed in its window reaches it: `send`, the
  MCP tools, the Rex API and the `ui` input commands are refused there, so
  that no script or agent runs a command as root. Its tab and header show
  a shield.
- A pane already open becomes the administrator's without a new tab: Run
  Pane as Administrator (the pane's menu, the Shell menu, the palette, or
  `quarex action run pane.admin`) starts its shell again as the
  administrator in the same pane, folder and tab, asking as `--admin`
  does, with what the pane showed kept above the new prompt, dimmed (on
  a pane of this machine's server). Run Pane as Standard User
  (`pane.unadmin`, or the pane's menu item chosen again) brings it back to
  the user. A program running in the pane ends: no running program
  changes whom it runs as. On Windows, where the administrator is still
  you, a coding agent that resumes by its conversation (Claude Code,
  Codex, omp) comes back in the new shell, on its conversation and with
  the options it ran with, both ways; any other program is offered in the
  pane's Last run strip. Settings' Resume agents after a restart turns the
  first off. On macOS and Linux the administrator is root, who has neither
  your conversations nor your sign-in: the agent does not come along.
- The app's actions `tab.new`, `pane.split.right` and `pane.split.down`
  (`quarex action run`, Lua's `quarex.invoke`, a keymap binding's `args`)
  take `host` (a saved host's name or id, or `local`), `profile` (what a
  machine can open: its id as `shell:pwsh`, `profile:ID`, `ssh:m4`,
  `browser` or `note`, the id's last part, or its title), `shell` (the
  same, or a program's command line), `dir`, and `admin` (true runs it as
  the administrator, as `--admin` does; `tab.new_admin`, New Admin Tab,
  is `tab.new` with it). With none, they open the
  default shell of the focused pane's machine in its folder, as the
  user's own keys do.
  `quarex action run pane.split.right host=office-mac shell=zsh` splits the
  focused pane with zsh on the host office-mac. `quake.toggle` shows or
  hides the quake terminal.
- `send` types without attaching; `--enter` presses Return.
- `capture` prints the screen as text, or the escape sequences with
  `--raw`.
- `wait --exit` exits with the program's status; the other conditions
  exit 0, and a timeout exits 1. `--timeout 0` (the default) waits forever.
- `run` creates a session, runs the command, prints what the screen shows
  when it ends, and exits with the program's status.
- `split` changes the layout; the command after `--` runs in the new
  pane, or a shell does. The session server makes the change, and an
  open window shows it at once, a closed one as it opens. `close` and
  `rename` work the same way.
- `events` prints each layout or session change as one JSON line; with a
  host that shares its layout, it subscribes to that host's layout too.
- `clients` prints the principal, peer key, whether it is remote, through a
  kept connection, and how many seconds it has been attached.
- `hosts` lists saved remote hosts, each by its name and the alias it was
  given in QuaRex, if any, its routes (`tailscale`, `ssh`) and its SSH
  host; addresses stay hidden. A host of SSH alone is listed too. With
  `--json`, `given` is the name the host's own user gave that machine.
- `hosts rename MACHINE NAME` names a machine. `local` is this one: its
  server keeps the name, and every computer and phone connected to it
  shows it, no window needed. Any other is a saved host, by its name,
  alias or ID: the open QuaRex window keeps NAME as its alias, shown on
  this computer only. `""` gives the machine its own name back. `-S` and
  the launch picker match these names too.
- `remote status` shows the local server's remote access without its
  address; `remote control on|off` lets paired clients run app actions
  through the window. It applies to every paired client and every member
  of a joined network, and persists even while remote access is off.
  Destructive actions stay refused.
- `server restart` stops the local server, and the next one starts the
  sessions of the layout again, as one after a crash does: new shells at
  the directories their panes were in, with the same ids, so the windows
  attach to them; what the old ones printed is gone. Quit and End All
  still ends sessions. It starts no server itself: the open app
  reconnects and starts the next one, else the next `quarex` command or
  the next launch does, which brings the sessions back; until then none
  runs. Run inside a pane, it tells of the new shell first, then ends
  with the pane. It exits 0 when it is done, 1 when the server is too old
  to bring its sessions back (quit it once with Quit and End All, or kill
  it), and 4 when no server runs or the server did not stop.
- `server upgrade` hands the local server over to the executable you
  invoked on macOS or Linux. Shell processes and their output survive
  while clients reconnect. The executable's modification time must be
  newer than the server's, as for an app-initiated upgrade. The exact
  build already running is a no-op; an older build, or a different path
  with the same modification time, is refused.
- `update` checks the signed release feed for the Linux per-user install.
  It installs the update without opening a window and hands over the
  running server when there is one. Use the same `QUAREX_DIR` as the
  server if you set one. On macOS use Check for Updates in the app.
  `--auto on` has that server update itself every few hours, keeping its
  sessions, as a headless machine wants (`autoupdate` in its directory;
  `--auto off` stops it). The app's machine panel offers the same update
  for a server of another machine that runs an older QuaRex (Update),
  which the server does itself: only a release signed with QuaRex's key
  installs.
- `rex-import` reads a Rex server and makes its sessions in QuaRex: a space
  per session, a tab per window, a pane per block. Each pane runs this
  program's `rex-mirror`, which draws the Rex block and types into it, or
  runs a shell in its directory with `--shell`; `--resize` lets a mirror
  give the block the pane's size. Sessions already imported are recorded
  in `rex-import.json` in the data directory and left alone.
- `rex-mirror` is what those panes run; it needs the QuaRex window open for
  the import, not to mirror.
- The window's **Space ▸ Import from Rex**, and the palette's *Import from
  Rex*, do what `rex-import` does with mirrors, for every session not
  recorded yet.
- `action run` runs a built-in action by its ID, through the window.
  Values after the action are strings; the CLI does not guess types.
- `mcp` serves the Model Context Protocol on stdin and stdout: tools that
  give an agent every terminal, the layout and the app's actions
  ([mcp.md](mcp.md)). `mcp tools` lists them, and `mcp config` prints the
  entry an agent's MCP configuration takes.
- `float` floats or docks panes through the window: `new` opens a floating
  terminal, `dock` puts the focused float back among the tiled panes, and
  the other subcommands name the `float.*` actions.
- `teleport` moves a pane of this machine to a host
  (teleport.md), named as `-S` names one: by its name as
  Remote Hosts shows it, or its address. It prints the new session's ID
  there, and has the server show the pane as that session, with or
  without a window; with no tab showing the pane, its session ends and
  the new one waits on the host; when the server cannot show the new
  session, as of a host the window does not know, both stay and it exits
  1.

## Settings

`quarex settings` reads and changes the app's settings, the choices of
its Settings window kept in `settings.json`, one key at a time or many at
once. Every key the app has is there, read from the app itself, so a new
setting needs nothing more.

```sh
quarex settings list [--all] [--state] [--json]   # those set; --all every key
quarex settings get PATH [--json]
quarex settings set PATH VALUE [PATH VALUE...] [--force] [--dry-run] [--json]
quarex settings set --json FILE|- [--force] [--dry-run]
quarex settings unset PATH...                     # also: reset PATH...
quarex settings reset --all --yes [--dry-run]
quarex settings import FILE|- [--dry-run]
quarex settings export [FILE]
quarex settings keys [--json] | describe PATH [--json] | schema
quarex settings reload | path
```

- **Paths.** A key (`defaultShell`), a part of an object or map after a
  dot or in brackets and quotes (`folderGroups["local:D:\\work"].color`,
  `quakeHeights.Main`), a list's item by its index (`profiles[0].command`;
  one past the end adds an item). Case does not matter, and a misspelled
  key gets a guess: `no setting "defaultShel"; did you mean defaultShell?`
- **Values.** A string as it is; anything else as JSON: `true`, `14`,
  `["bell","done"]`, `{"color":"teal"}` (`on`/`off` are booleans too).
  Each is checked before anything changes: its type, the values the key
  allows (themes, shells, cursor styles, positions, colors), numbers'
  ranges. A refusal names what the key takes. `describe` says what a key
  does, what it takes and its value now; `schema` gives every key as JSON.
- **All or nothing.** One `set` with several pairs, `set --json` (an object
  of keys, as `export` writes), `import` (a whole file, as Settings › About
  › Import) and `reset --all` change everything they name or nothing.
  `--dry-run` prints each change as `path: before → after` and changes
  nothing.
- **The app's own state** (`quakeSpace`, `quakeSpaces`, `sidebarWidth`,
  `fileRailWidth`, `sidebarHidden`, `foldedHosts`, `loginAsked`, `trayNoticed`,
  `updateNoticed`, `installId`) is not a choice: `list` leaves it out
  unless `--state`, `set` changes it only with `--force`, and `import` and
  `reset --all` keep this machine's.
- **Where it goes.** With a QuaRex window open, a change goes through the
  app and takes effect at once, as the same change in the Settings window
  does. With none, `settings.json` is written in one piece, and the app
  reads it as it starts. The app also keeps edits made to the file by
  hand: when it next saves, the keys it did not change keep the file's
  values (`settings reload` applies such an edit at once).
- **Another machine.** `-S HOST` reads and changes that host's settings
  through its open window, so that a key of the machine's own, as
  `defaultShell`, is checked against that host's shells.

The MCP server has the same as `get_settings`, `describe_setting`,
`change_settings` and `reset_settings` ([mcp.md](mcp.md)).

## Driving and testing the app

`quarex ui` drives and reads the QuaRex app itself, as a user does and
sees, so tests and tools need nothing outside QuaRex. `quarex test` runs an
app of its own for that, QuaRex Test, apart from the one you use: its own
name, a teal TEST icon and a teal window (`--plain` keeps the spaces'
colors), its files in its directory, and no updates:

```sh
quarex test start --dir /tmp/qxt               # prints QUAREX_DIR=/tmp/qxt
quarex ui wait --stable --dir /tmp/qxt         # until the focused terminal draws the same twice
quarex ui paste 'مرحبا بالعالم' --dir /tmp/qxt  # the clipboard, then Paste, through the window
quarex ui type ' ok' --dir /tmp/qxt            # typed text
quarex ui key Enter --dir /tmp/qxt             # keys as accelerators: Left, Shift+Tab, CmdOrCtrl+V
quarex ui render --dir /tmp/qxt                # JSON: each row, where each column shows, the cursor and the selection
quarex ui links --dir /tmp/qxt                 # JSON: each link Ctrl/Command-click opens, and its cells row by row
quarex test stop --dir /tmp/qxt --clean
```

- `--dir`, or `QUAREX_DIR`, names the test app. Without either, input
  (`focus`, `key`, `type`, `paste`, `click`, `drag`, `size`, `input`) is
  refused, as it would reach the app in use; `--installed` sends it there
  on purpose. Reading (`state`, `render`, `text`, `shot`, `wait`) is not.

- `state` lists the windows, spaces and tabs; `render` what a terminal
  drew: its rows' text, how right-to-left text is laid out, where each
  column shows (Arabic draws narrower than its columns), and the cursor's
  and the selection's rectangles; `text` its rows as text; `shot -o FILE`
  a PNG of the window, or of a pane with `-s`.
- `key KEY [--count N]`, `type TEXT`, `paste TEXT`, `click COL ROW`
  (`--right`, `--double`), `drag COL ROW TO_COL TO_ROW`, `size W H`,
  `focus` and `input EVENTS` (a JSON array of `click`, `key`, `text`,
  `wheel`… events at window points) give the window input as the keyboard
  and the pointer do. A cell is clicked where it shows.
- `wait --contains TEXT` or `wait --stable` waits on the terminal, up to
  `--timeout` (10s).
- `-s`, `-w` or `-b` names a pane; without one, the window's focused pane.
  The input commands focus the pane they name first.
- They go to the app of `QUAREX_DIR`'s server, the one you use without it.
  A remote client may not run them: they read the screen and type into it.

`quarex rexapi` is not a command of this line: it serves Rex's API to Rex
clients from the server the app already runs. The server runs that
gateway itself while the local network listener or built-in Tailscale is
on; `quarex rexapi` alone runs one of its own, for development.
`quarex rexapi lan on --allow-unauthenticated`, `quarex rexapi lan off|status`, `quarex rexapi lan listen HOST:PORT` and
`quarex rexapi lan allow|deny NETWORK` set the listener on the local
network; `quarex rexapi tailscale on|off|login|logout|rename|status`,
`quarex rexapi pair` and `quarex rexapi call METHOD [JSON]` talk to the
gateway. See rex-api.md.

Exit codes: 0 ok, 1 failed, 2 usage, 3 no such session or target, 4
server unreachable. A signal exits 130. `run` and `wait --exit` return the
program's own status, which can collide with 1–4; the rest return the
codes above. `wait --json`, `run --json` and `action run --json` print a
JSON object while keeping the same exit status.

## Agents

A local session's shell already has `quarex` on `PATH`, so an agent can run:

```sh
quarex new --dir /tmp/demo
quarex send -s <id> --enter 'make test'
quarex wait -s <id> --contains FAIL --timeout 120s
quarex capture -s <id>
```

### The skill and its hooks

`quarex skill setup` installs a `quarex` skill that points at the guide the
installed binary prints, so upgrading QuaRex updates what agents are told.
It finds Claude Code (`~/.claude`), Codex (`~/.codex`), Gemini CLI
(`~/.gemini`, or `$GEMINI_CLI_HOME/.gemini`), OpenCode
(`~/.config/opencode`, or `$XDG_CONFIG_HOME/opencode`), and Pi
(`~/.pi/agent`, or `$PI_CODING_AGENT_DIR`). A named `--agent` is set up
even when its directory is absent; an unknown one is an error.

The skill goes into Claude Code's own `skills/quarex` directory and into
the shared `~/.agents/skills/quarex` directory that Codex, Gemini CLI,
OpenCode and Pi read. With no agent found, only the shared skill is written.

Claude Code, Codex and Gemini CLI also get a session-start hook, added to
`~/.claude/settings.json`, `~/.codex/hooks.json` and
`~/.gemini/settings.json`. The hook runs
`quarex __internal session-start --agent NAME`, which prints the session,
pane and connection for the agent's context, and labels the pane when
`--pane-naming` is on. Only QuaRex's own hook is added or removed:
every other setting and hook is left as it was, and a settings file that
is not valid JSON is reported as a conflict instead of rewritten.

Setup also makes each agent report its state to the pane it runs in, so
QuaRex knows the agent is working, waiting for the user or done even when
it prints no OSC 7501 report itself (kind `status` in setup and status).
Claude Code, Codex and Gemini CLI get one hook per event in the same
settings file; OpenCode gets a plugin, `~/.config/opencode/plugins/quarex.js`,
and Pi an extension, `~/.pi/agent/extensions/quarex.js` (kind `plugin`).
Each runs `quarex __internal agent-event --agent NAME --event EVENT` with
the event's JSON on stdin; it sends the server a `status.report` request
with an OSC 7501 body (`app=NAME`) for the session in `$QUAREX_SESSION`,
prints nothing and always exits 0, and does nothing outside QuaRex.

| Agent | working | blocked | done / idle / error | cleared |
| --- | --- | --- | --- | --- |
| Claude Code | UserPromptSubmit, PreToolUse, PostToolUse(Failure), ElicitationResult | PermissionRequest and Notification `permission_prompt` (permission); AskUserQuestion, Elicitation and other notifications (question); `auth_storage_failure`, StopFailure `authentication_failed`/`billing_error` (auth) | Stop (done, its last message); Notification `idle_prompt` (idle); StopFailure (error) | SessionEnd |
| Codex | UserPromptSubmit, PreToolUse, PostToolUse | PermissionRequest (permission) | Stop (done); Interrupt (idle); `notify` `agent-turn-complete` (done) | SessionEnd |
| Gemini CLI | BeforeAgent, BeforeTool, AfterTool | Notification `ToolPermission` (permission); the ask_user tool (question) | AfterAgent (done) | SessionEnd |
| OpenCode | `session.status` busy/retry, `session.execution.started`, a reply | `permission.asked` (permission); `question.asked`, `form.created` (question) | `session.idle`, `session.execution.succeeded` (done); `session.error`, `session.execution.failed` (error); an abort (idle) | `session.deleted` |
| Pi | `agent_start`, tool calls, `ui_prompt_end` | `ui_prompt_start` (confirm: permission, else question) | `agent_settled` (done, or idle when aborted) | `session_shutdown` |

Subagents' events (Claude Code's SubagentStop, OpenCode's child sessions)
are left out, so the pane shows the main agent.

- `quarex skill status` reports each agent and whether its skill and hook
  are missing, current, outdated or in conflict. `--json` has the same
  information for scripts.
- `quarex skill remove` removes QuaRex's skill and hook from every known
  agent, including agents no longer installed, and cleans up the skill
  and Pi/omp extension older builds wrote. It never removes a file QuaRex
  did not write.
- `quarex skill setup --dry-run` reports without changing anything;
  `--force` replaces a `quarex` skill the user wrote.
- `--project` writes into the current repository instead: the shared
  `.agents/skills/quarex`, or with `--agent claude`, `.claude/skills/quarex`
  and its hooks in `.claude/settings.local.json`. Codex and Gemini CLI
  project hooks, and the OpenCode and Pi plugins, are skipped: Codex asks
  the user to trust the project and each hook, and Gemini CLI's and the
  plugins' project files are shared with the repository; set those up for
  the account instead.
- `quarex skill show` prints the same guide the skill tells agents to read.
  `quarex __internal skill`, `quarex __internal session-start` and
  `quarex __internal agent-event` are the commands the installed files run and are not part of the documented
  command line.

Host add/remove and remote `split`/`close` are not part of this slice.
