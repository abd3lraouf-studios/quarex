# Run agents in QuaRex

A managed agent runs in a normal terminal on the machine you choose. QuaRex
starts the installed Claude Code, Codex or OpenCode CLI and supplies its
integration for that launch. Sign in on the execution machine as usual.
Review any workspace or hook prompts in the pane. QuaRex never accepts them
for you. No companion service or separate MCP installation is required.

## Start and continue a conversation

```sh
quarex agent doctor --all
worker=$(quarex agent start claude --name backend --dir "$PWD")
quarex agent wait "$worker" --state ready --timeout 2m
turn=$(quarex agent send "$worker" 'Explain why the sync test fails')
quarex agent wait "$worker" --turn "$turn" --done --timeout 10m
quarex agent reply "$worker" --turn "$turn"
```

Use `agent doctor --provider codex` to probe one provider. The version
probe checks the executable. Active pane counts and confirmed replies
come from visible running sessions. Authentication stays unknown unless
the provider reports a block. For a missing executable, install the provider
on the execution host or correct the server PATH. Managed launches supply
their own integration. Existing panes need the optional status integration
from `quarex skill setup` before launch for structured observations.

The CLI JSON result includes `handle` when it identifies a single agent.
The handle identifies the route, server and pane. Keep it for automation.
A name also works. Specify the host when two agents share a name. Use
`--expect-server ID` to pin a known server even when launching by host name.
A remote directory must exist on that machine.

```powershell
$worker = quarex agent start codex --host office --dir D:\Work\demo
quarex agent send $worker --wait --timeout 5m 'Summarize the test failures'
quarex agent history $worker --json
```

Start opens a tab on the execution machine. Use `--background` to keep focus,
`--headless` to skip initial placement, or `--split right --anchor SID` for a
split. Use `agent focus` to reveal a headless or adopted session in a tab.
Inside a local pane the anchor defaults to that pane. Remote splits
and focus require session sharing. Use `agent ls --all` for discovery.
The desktop command palette also offers provider launches. Settings →
Integrations shows managed agents and their latest status.

## Hand work to another agent

```sh
reviewer=$(quarex agent start opencode --host office --name reviewer)
quarex agent reply "$worker" --turn "$turn" |
  quarex agent send "$reviewer" --stdin --wait --timeout 10m
```

Use `--file PATH` for a prompt on the calling machine. A queued send waits
for earlier work. Without `--queue`, a busy agent rejects another request.
Pass a unique `--request-id` when sending work that might be retried. Reusing
it with the same text returns the retained turn. Reusing it with different
text fails. After a lost connection inspect status before trying again.
An uncertain delivery needs inspection in the pane.

## Observe, interrupt and resume

- `agent status TARGET --json` shows the process and selected turn.
- `agent wait TARGET --turn ID --done` follows that turn to completion. A timeout leaves it running.
  CLI timeout exits 124. A blocked wait exits 5. Resolve trust, sign-in and
  permission prompts in the pane. A question that accepts a single typed line
  can use `agent answer TARGET --turn ID TEXT`. Inspect the prompt first.
  Use the pane for menus, multi-step forms and permission decisions. After
  answering, wait on the same turn again to collect its result.
- `agent watch --all --json` follows ordered changes. Use `--once` for a page
  and `--after CURSOR` to continue on the same server. Continuous watches
  reuse one connection per host and resume after transport loss. They pin
  the server and resolved agent IDs. On a gap, reread
  status and history. See [event delivery](automation-events.md).
- `agent reply` writes the provider's final text verbatim. Missing or truncated
  answers fail explicitly. Use ordinary `capture` to inspect terminal output.
- `agent interrupt` sends Escape to the active turn. Check the resulting
  state. A key delivery alone cannot confirm cancellation.
  `agent stop` ends the managed pane. `agent resume` opens a new handle for
  the confirmed conversation after exit. Keep the original ID for old turns.
- `agent attach SID --provider NAME` adopts an eligible running pane. It needs
  existing provider integration for structured observations. Earlier turns
  cannot be reconstructed. Adoption pins the foreground process. If the
  shell starts another provider, adopt it separately.
- `agent forget TARGET` deletes the stopped agent's QuaRex history. For
  an idle adopted pane it also ends adoption and leaves the program open. Provider
  storage has its own retention policy.

The server stores queued prompts and replies privately in its data directory.
The current limits are 256 agents, 64 retained turns each and 1 MiB per reply.
Retained request IDs expire with their turns. An agent may have access to other
panes under the same account. Only enable session sharing for trusted peers.

## Script interfaces

The same operations are available as `agent_*` tools in `quarex mcp` and
`agent.*` methods in the gateway. MCP accepts a per-call host. Watch returns
one bounded page. Pass its cursor on the next call. The CLI accepts `--json`
for structured output. Lua can address a saved host directly.

The gateway accepts agent calls on its private local socket and through
a paired device with session sharing enabled. It checks the connected
device on every request. Unsharing or revoking a device closes its pending
gateway calls. Plain HTTP listeners and other transports without a paired
session identity cannot run agent methods. See `/api/help`, `help.all` or
`session.help` for the request and result schemas. Gateway waits default
to 30 seconds. Set `timeout_ms` to zero to wait until disconnected.

```lua
local host = assert(rex.server("office"))
local worker = assert(host.agent.start{provider="codex", name="review"})
local result = assert(host.agent.send{
  target=worker.agent.id, text="Summarize the last change",
  wait=true, timeout_ms=120000
})
return result.turn.reply
```

See [Lua scripts](lua.md), [terminal commands](cli.md) and the
[shell and Lua examples](automation-compatibility.md).
