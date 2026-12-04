# Running the Rex automation examples in QuaRex

The [Rex shell guide](https://www.superlogical.com/rex/docs/automate/shell-scripting)
and [Rex Lua guide](https://www.superlogical.com/rex/docs/automate/lua-scripts)
use *session*, *window* and *block* for a QuaRex space, tab and pane.
Use the `quarex` executable. Lua keeps the `rex` API. No separate Rex
installation is needed.

## Shell examples

| Example | QuaRex equivalent |
| --- | --- |
| Create a named project with an editor, shell and log tab | Use `quarex do` with `rex.session.create`, `new_split` and `new_window` for explicit space and tab placement. For a shell below an existing pane use `quarex split --down --ratio .30 --dir "$PWD"`. |
| Keep IDs or label a pane | `pane=$(quarex split --label logs -- tail -f app.log)`. JSON split output also has `block_ids[0]`. Use `quarex zoom -s "$pane" --on` or `quarex capture -b logs`. |
| Start a command, including shell operators | `quarex run -- sh -c 'make build && make test'` waits by default. Use `--wait=false` for the ID. Native `new` and background `run` return a terminal ID, also available as `id` in JSON. |
| Type, press Return or pipe input | `quarex send -b build --enter 'make test'` or `printf 'make test\\r' \| quarex send -b build -`. Omit Return to leave text editable. |
| Read the screen and scrollback | `quarex capture -b logs --start -30 --trim --format html`. Text, HTML and VT are available. |
| Wait for completion or closure | `quarex wait --for 10m "$pane"` returns the exit status. Use `--tab NAME` or `--space NAME` for closure. |
| Run a named action | `quarex do dev_layout file=app.log` for a configured action. Use `quarex split --right` for a right split. App actions require a running window and the relevant control permission. |
| Watch bells | `quarex events --kind terminal.bell` emits JSON lines with the pane in `sid`. See [event fields and replay](automation-events.md). |
| Run tests in a split and zoom on failure | Save the ID from `quarex split --keep-open --focus=false -- go test ./...`. Then use `quarex wait --for 10m "$pane" \|\| { quarex zoom -s "$pane" --on; exit 1; }`. |

## Lua examples

| Example | QuaRex equivalent |
| --- | --- |
| Run a script and greet by name | `quarex do ./greet.lua name=Sam`. Inline `-e`, stdin `-`, action names, typed arguments and `--args @file.json` are supported. |
| Return results or fail | Return a Lua value for JSON, raise an error for failure or use `rex.stop(code)`. |
| Open a monitor, label a pane or build a nested layout | Use `rex.session.new_window`, `set_block_label`, `rex.layout.block`, `horizontal` and `vertical`. The guide's terminal flavor is accepted. |
| Wait for an event, sleep or schedule callbacks | Use `rex.wait`, `rex.sleep`, `rex.after` and `rex.every`. Timers have `:cancel()`. |
| Label with a Git branch or run tests with options | `rex.exec(argv, opts)` returns output and exit details. Pass the branch to `rex.session.set_block_label`. |
| Stream build output | `rex.exec.start` takes output callbacks and returns a process handle. See [process options](lua.md#run-local-processes). |
| Zoom a failed test pane and periodically export the layout | Use `terminal.child_exited`, `zoom_block`, `session.view`, a repeating timer and indented JSON. |
