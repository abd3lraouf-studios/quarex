# Shell jobs and ordered events

Run these examples inside a QuaRex pane. Prefix a command with
`quarex -S HOST` in place of `quarex` to use a saved host. A remote
split needs permission to change that host's layout.

## Run a job

```sh
# Leave the output visible, keep typing here and return the command's status.
quarex split --wait --keep-open --focus=false -- go test ./...

# Or keep its ID and do other work before waiting.
pane=$(quarex split --keep-open --focus=false -- go test ./...)
if ! quarex wait --for 10m "$pane"; then
  quarex zoom -s "$pane" --on
fi
quarex capture -s "$pane" --trim
quarex close -s "$pane"
```

In PowerShell, use `$pane = quarex split --keep-open --focus=false -- go test ./...`
and check `$LASTEXITCODE` immediately after `quarex wait --for 10m $pane`.

- A split prints its session ID. With `--json` the same ID is in
  `block_ids[0]`. With `--wait`, the exit status is the job's and the JSON
  answer includes `exitCode`. Cancelling the split waiter leaves the job alone.
- `run` waits by default and prints the final screen. `run --wait=false`
  returns the session ID immediately. `--keep-open` keeps the final screen
  available in the current server until the pane is closed. An exited pane
  accepts no further input. Close it explicitly when finished.
- `wait ID` means wait for exit. `--for` and `--timeout` accept durations
  such as `250ms` and `5m`. A timeout exits 1. The exact session ID can
  recover a recently removed pane's exit code within the event history.
  Use `wait --tab NAME` or `wait --space NAME` to wait for a layout item
  to close. These resolve its ID once, so renaming it doesn't end the wait.
- `capture --format text|html|vt` returns plain text, styled HTML or terminal
  control sequences. `--unwrap=false` keeps physical line breaks in text
  and HTML. `--start` and `--end` select inclusive physical rows before
  joining wraps. Row 1 is the oldest retained row, -1 the bottom and 0
  the default edge. For example, `capture -s "$pane" --start -30 --trim`.
  `--history BYTES` caps replayed scrollback. Full-screen programs can have
  their own history outside the terminal. A whole VT capture preserves
  terminal state. A VT range carries the selected styled text.

## Follow changes

```sh
quarex events                            # existing coalesced JSON notifications
quarex events --detailed                 # ordered JSON lines from now
quarex events --snapshot --once          # current observations and cursor
quarex events -s "$pane" --kind terminal.status
quarex events --after start --once        # retained history
quarex events --after "$cursor" --reconnect
quarex events --all --reconnect          # local and saved hosts
```

The detailed stream is available when the server advertises
`events.read.v1`. Selecting a filter, cursor or snapshot also selects
this stream. The CLI identifies the source in `host`, includes its stable `server` ID,
and returns an opaque
`cursor` on every line. Save a separate cursor for each host after handling
the line. A cursor applies only to its server. Resume locally with `quarex events --after "$cursor"` or use
`quarex -S office events --after "$cursor"` for a remote host.
Use a full session ID with `-s` when replaying. Additional filters are
`--agent ID`, `--turn ID` and `--kind KIND`. Filters match exactly.

Each server retains 4,096 observations in memory. Sequence numbers order
observations on that server. Gaps in visible numbers are normal when
filtering or when a peer cannot see another session. Remote readers see
only sessions available to them under current sharing rules. Pane placement
also requires layout sharing. Pairing notifications are local.

A `feed.snapshot` line contains the latest observations by session and kind,
including recent turn states for live agents,
and a cursor taken at the same instant. If the requested cursor expired or
the server restarted, the line includes `gap: true`. Replace cached state,
refresh any additional details from `ls`, `layout` or `agent status`, and
continue from the new cursor. A snapshot cannot reconstruct missed history.
A rare `feed.gap` on a newly created session means its initial output exceeded
the buffer before publication. Refresh that session too.

| Kind | Meaning |
| --- | --- |
| `session.created`, `session.exited`, `session.removed` | Session published, output drained with `exit_code`, or forgotten |
| `pane.placed`, `pane.removed` | Local terminal placed in or removed from a space and tab |
| `layout.changed` | The saved layout revision changed |
| `terminal.bell`, `terminal.title`, `terminal.pwd` | Bell count, title, or program-reported directory |
| `terminal.directory`, `terminal.process` | Observed foreground directory, program, PID or idle state. Short processes can finish between samples |
| `terminal.status` | A status record changed. The state is the most urgent active state |
| `terminal.notification`, `terminal.progress` | Desktop notification requested or progress changed |
| `agent.turn` | Agent ID, turn ID when applicable and state |
| `transfer.changed` | Transfer progress or outcome |
| `host.changed`, `pairing.changed` | Machine label or local pairing state changed |

The feed carries metadata. Fetch terminal content with capture and complete
assistant replies with the agent commands. Titles, paths and transfer names
can still contain private information. Treat terminal-supplied strings as data.
