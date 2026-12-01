# Cross-agent review

A second model reviews Claude Code's plan in the pane beside it, before the
plan reaches you, and audits the change after it's built. QuaRex holds the
gates: Claude can't leave plan mode until the reviewer says `SHIP` to the
plan's exact text, and can't end its turn after coding until the diff has
had its audit. It's the loop of Mark Holton's "Exploring Rex (Part 1)", built
in (the plan: plans/cross-agent-review.md).

## Start

```sh
quarex skill setup          # once: the skill, the gates' hooks (inert until paired), and the review's permissions
quarex pair ~/code/app      # a space: Claude left, the review pane right
```

`quarex pair [DIR] [--reviewer codex|claude|CMD] [--name NAME] [-- PLANNER...]`
makes a space named after the repo, with a tab `review`: the planner pane
(`planner`, Claude Code unless a command follows `--`) and the review pane
(`review`, a shell). The planner pane is your shell with `QUAREX_REVIEW=1`,
`QUAREX_REVIEW_PANE`, `QUAREX_REVIEW_REPO` and `QUAREX_REVIEWER` set, and the
planner's command typed at its prompt; Claude's session-start text tells it
the loop. Quit Claude and the shell keeps them, so a `claude` started there
again is paired too. The server gives a new pane only these variables
(`pane.split`'s and `tab.create`'s `env`), so an older server is told to
restart.

Then ask for a plan as usual. In plan mode, Claude:

1. writes the plan, then runs `quarex review round --plan <file>` (`--plan -`
   with the text on stdin for a plan kept in no file, as a Claude Doc). QuaRex
   freezes the text and types `quarex review exec RUN N` into the review
   pane, which runs the reviewer and shows its progress;
2. runs `quarex review wait --run RUN`, which prints the verdict and the
   review;
3. on `HOLD`, checks each finding against the code, folds in the valid
   ones, records the rejected ones in a `## Review round N` table, and goes
   round again;
4. calls ExitPlanMode after `SHIP`, or after four rounds of `HOLD` on the
   text it presents, when the gate opens so the disagreement comes to you.

After building it, Claude runs `quarex review diff` and fixes what the
audit holds, up to three rounds.

The review pane's badge shows the round: working while it runs, then
"SHIP, round 3" or "HOLD: 5 findings".

## Commands

| Command | Does |
|---|---|
| `quarex review round --plan FILE [--new] [--reviewer R] [--repo DIR] [--pane PANE]` | Freezes the plan and starts its next round. `--new` starts a run from round 1. |
| `quarex review wait [--plan FILE\|--run RUN] [--round N] [--timeout 9m30s] [--json]` | Waits for the round to end and prints it. Exit 0 when it ended with a verdict, 1 when it failed, 124 when it's still running. |
| `quarex review check --plan FILE [--json]` | What the gate says, and why. Exit 0 open, 1 shut. |
| `quarex review skip --plan FILE` | Lets this exact text through. Any edit shuts the gate again. Yours: run it in the review pane or any terminal. The planner's Bash is refused, and so is its pane without a person at the prompt. A skip lets the plan through without the diff audit too. |
| `quarex review diff [--plan FILE] [--pane PANE] [--json]` | Audits the change since the HEAD the gate opened at, new files included (200 of them at most in full, the rest by name). It needs a git repository with a commit. |
| `quarex review status [--json]` | Every run, with its last round. |
| `quarex review show [--plan FILE\|--run RUN] [--round N] [--json]` | One round's state and review. |
| `quarex review exec RUN N` | What the review pane runs. |

The MCP server has the same as `review_round`, `review_wait`,
`review_check` and `review_status`.

## Reviewers

In a pair, the reviewer and the repo are the ones `quarex pair` set:
`round --reviewer` and `--repo` can't change them, and the gate approves no
run reviewed by another.

- **codex** (the default): `codex exec --json -s read-only`, in the repo.
  From round 2 on, `codex exec resume`, so it remembers its earlier rounds.
- **claude**: `claude -p --permission-mode plan`, with edits disallowed,
  resumed by its session ID.
- **a command**: anything run by `sh -c` (`cmd /c` on Windows) that reads the
  prompt on stdin and writes the review to stdout. It also gets
  `QUAREX_REVIEWING_KIND`, `_ROUND`, `_PLAN` (the frozen plan) and `_RUN`.

A review must end with `VERDICT: SHIP` or `VERDICT: HOLD` in its last lines.
Findings start `F1 [high] path:line — what`. The rubrics are yours to
change: `QUAREX_DIR/review-rubric.md` and `review-diff-rubric.md`, written
with the defaults the first time. A round may run 25 minutes
(`QUAREX_REVIEW_TIMEOUT` in the review pane changes it). At its end, on a
timeout, and on Ctrl-C or the pane closing, the reviewer and the processes
it started are ended: its process group on macOS and Linux, its Job Object
on Windows.

## The gates

`quarex skill setup` adds three hooks to Claude Code beside its status
hooks, and permission rules that let plan mode run `quarex review round`,
`wait`, `check`, `show`, `status` and `diff` without asking (not `skip`).
`quarex skill remove` takes them all out. The hooks do nothing unless the
session is a pair's planner (`QUAREX_REVIEW=1`), or when `quarex` isn't on
PATH. In a reviewer that is itself an agent, they do nothing too.

- **PreToolUse on ExitPlanMode** (`quarex __internal review-gate`) hashes the
  plan Claude presents (its file, else its text, without the blank space at
  the ends) with SHA-256. It lets it through when the latest round said
  `SHIP` to that hash, when four rounds said `HOLD` and the fourth saw this
  text, or when you skipped that hash. It blocks a round that is queued or
  running, one that failed, timed out, was abandoned or gave no verdict, a
  plan edited after its last round, and a run another reviewer reviewed.
  Claude reads the reason.
- **PreToolUse on Bash** blocks the planner's own `quarex review skip`.
- **Stop** (`quarex __internal review-stop`): once the plan gate has opened
  in the session, an end of turn with changes since that HEAD is blocked
  until a diff audit says `SHIP` to the current diff, or three audits ran.
  It blocks each diff 3 times at most, so a missing or broken reviewer
  can't keep Claude going: an agent that ignores it three times gets
  through. It also blocks when the diff can't be read. It does nothing in
  a folder with no git commit.

### What it guards against

These gates keep an agent to the loop: they stop it from skipping a round,
leaving plan mode on a HOLD, editing a plan after its SHIP, choosing a
reviewer of its own, or letting its plan through with `skip`. They are
not a security boundary. The planner runs as you, so an agent set on it
could still type into the review pane or write the review files itself.
Read what reaches you as a plan a second model reviewed, not as proof.

## Files

Everything is under `QUAREX_DIR/reviews`, so a test app's reviews stay
apart from yours:

```
reviews/<sha256 of the plan's real path>/runs/<RUN>/
  run.json             plan, repo, reviewer, kind, its thread, HEAD
  round-N.plan.md      the plan as round N froze it
  round-N.diff.patch   a diff round's diff
  round-N.prompt.md    what the reviewer read
  round-N.review.md    its answer
  round-N.events.jsonl its output
  round-N.stderr.log   its errors
  round-N.status.json  state, verdict, plan_sha256, findings, pid
reviews/skips.json     the hashes you let through
reviews/sessions/      the run each Claude session's gate opened for
```

Each file is written whole (a temporary file renamed). A runner holds its
round's lock while it runs: a round whose lock is free reads as
`abandoned`, and so does one queued for 90 seconds that no runner took
(text left at the review pane's prompt, which QuaRex clears with Ctrl-U
first on macOS and Linux, or the pane closed). Reading a round never
writes it. Two rounds can't take one number, and the verdict covers the
text the reviewer read.
