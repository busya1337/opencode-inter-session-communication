# OpenCode inter-session communication skills

Two [OpenCode](https://opencode.ai) V2 agent skills for coordinating work across sessions:

- **`inter-session-communication`** — fork a conversation, send instructions to another
  session, collect replies, and switch a session's model/provider (including the current
  session mid-turn).
- **`team-lead`** — act as a team lead: formalize an explicit user request into bounded task
  briefs, start independent worker sessions (which may use their own subagents), receive one
  `DONE`/`BLOCKED` callback per task, and verify and integrate the results. It depends on
  `inter-session-communication`. Use it only when the user explicitly invokes `@team-lead`
  (or explicitly requests the team-lead skill/ID for team-lead orchestration or
  independent/separate worker sessions that report back). It is hidden from automatic skill
  discovery (`opencode/autoinvoke: false`); never self-assign it for ordinary delegation—
  including phrases like "supervise/coordinate/lead Luna/Astra", "delegate to Luna/Astra",
  "use model X", or "use subagents"—when built-in subagents in the current session suffice.

The full commands, contracts, edge cases, and safeguards are in the skill files:
[`skills/inter-session-communication/SKILL.md`](skills/inter-session-communication/SKILL.md)
and [`skills/team-lead/SKILL.md`](skills/team-lead/SKILL.md).

## Install

Clone the repository into a grouping directory under an OpenCode skills source:

```sh
git clone https://github.com/busya1337/opencode-inter-session-communication.git \
  ~/.config/opencode/skills/opencode-inter-session-communication
```

OpenCode discovers both `skills/inter-session-communication/SKILL.md` and
`skills/team-lead/SKILL.md` automatically. A directory containing `SKILL.md` is one skill
and OpenCode does not search inside it further, so the repository root must stay a container
directory without a root `SKILL.md`.

`team-lead` sets `metadata.opencode/autoinvoke: false`, so it is hidden from the model's
automatic skill list. Invoke it explicitly by mentioning it in your prompt, for example:

```text
@team-lead Implement the feature using independent reporting worker sessions.
```

Natural-language delegation such as "supervise/coordinate Luna", "delegate to Luna/Astra",
or "use subagents" does not load `team-lead`; agents should use built-in subagents in the
current session for those. The skill remains registered and can be loaded by ID `team-lead`
on an explicit user request.

Once the user activates `team-lead` in a session (via `@team-lead` or an explicit team-lead
request), the role persists for that session: subsequent messages and follow-ups continue
under the team-lead workflow without repeating the mention, until the user explicitly exits
the role ("stop being team lead", "exit team-lead mode", "normal mode", etc.). The role does
not carry over to forked or worker sessions.

The same layout works in a project-level `.opencode/skills/` directory (OpenCode searches
up to six levels down) and in the compatible `~/.claude/skills` and `~/.agents/skills`
locations.

The [skill IDs](https://opencode.ai/docs/skills/) come from the directories directly
containing `SKILL.md`. From the target project, specify the location explicitly:

```sh
opencode api skill.list --param "location[directory]=$PWD"
```

Check `data[].id` and `path` for both skills. A newly opened location may initially
return an empty list; check again after OpenCode loads the project. Check each worker
worktree too: project-local
skills may be missing or overridden there. Discovery alone does not grant the selected
agent permission to load the skill.

### Updating from the old single-skill layout

Earlier versions had `SKILL.md` at the repository root and instructed cloning into
`~/.config/opencode/skills/inter-session-communication`.

- For an existing clone, preserve local edits and run `git pull --ff-only` inside it.
  Keep the original directory name. Once the old root `SKILL.md` is gone, OpenCode
  discovers both skills under `skills/*`. No second clone is needed.
- If you copied the old file manually, back up any customizations outside the skills
  sources, then replace the standalone installation with the clone above. Avoid duplicate
  IDs unless you intend to override a skill.
- To install only one skill, copy its directory from `skills/<skill-id>` into
  `~/.config/opencode/skills/<skill-id>`. `team-lead` requires
  `inter-session-communication` to be available to the lead and workers.

## What the skills cover

- **Fork a conversation** through the latest recorded boundary or before a specific message,
  with explicit boundary semantics and ownership caveats.
- **Send instructions** immediately (`steer`) or after current work (`queue`), or leave
  input without waking an idle session (`resume:false`), with accurate delivery semantics.
- **Request replies** using explicit sender IDs, or read results from a session transcript;
  avoid acknowledgement loops.
- **Switch models/providers** on an existing session (including the current session during
  an active turn) with persistent selection and preflight checks.
- **Diagnose** pending inbox items, permissions, forms, staged reverts, failed executions,
  and timeouts.
- **Team-lead workflow** (explicit user opt-in only): task IDs and templates, independent
  worker sessions, worker-owned subagents, one final callback per task, deduplication,
  verification, integration, and blocker/escalation handling. Agents must not adopt the lead
  role or spawn independent sessions on their own; ordinary delegation uses subagents in the
  current session.

## Requirements

- OpenCode V2 with the session API and CLI commands `opencode api`, `opencode run`,
  `opencode models`; tested against v2.6.7.
- Access to the same OpenCode server and authentication context as the target sessions.
- `$OPENCODE_SESSION_ID` for shell operations that identify the current conversation
  (standard in OpenCode agent shells); Code Mode exposes the `sessionID` global.
- Optional: `jq` for dynamic JSON examples and `timeout` for bounded shell waits.
- For `team-lead`: the `inter-session-communication` skill must be installed and available
  to the lead and every worker session.

The session API and experimental wait endpoint may change between OpenCode versions. Inspect
the running server's specification with `opencode api get /openapi.json`.

## Verified behavior

On OpenCode v2.6.7:

- `session.fork` returns a new independent session and supports an exclusive `before`
  boundary. Pending inbox messages alone do not make a session forkable.
- `resume:false` does not wake an idle session, but an already-running agent can still
  consume the message. Steering can overtake queued messages; queued inputs are delivered
  one at a time.
- The built-in cross-session prompt tool supplies sender-session context. Raw API callers
  must include the return address in the message text themselves.
- Switching a model updates the persistent session selection. Requests already in flight
  continue on their original model; a successful selection does not guarantee the provider
  will accept the next request.
- `opencode run -s <id> -m provider/model "..."` can switch the model and run a prompt. `-s`
  can create a missing session, and a noninteractive run may reject permission requests or
  cancel forms.
- Waiting for the agent to stop does not establish task success; check the transcript,
  expected model, and `idle.outcome`.

The `team-lead` workflow is a prompt-level coordination contract built on these verified
primitives. A basic end-to-end smoke test (lead → independent worker session → worker's own
subagent → single `DONE` callback → lead verification) passed on 2026-12-27; `BLOCKED`,
timeout, and parallel-worker paths were not tested.

## Safety and limitations

- Forks and independent worker sessions share working files and external resources unless
  separately isolated; coordinate parallel writes with disjoint ownership or worktrees.
- A fork does not inherit ownership of existing background jobs, schedules, or subagents and
  does not automatically return its final answer to the original.
- An ordinary prompt can commit a staged revert, even with `resume:false`; inspect the target
  with `session.get` before prompting it.
- Noninteractive `opencode run` can reject permissions or cancel interactive forms. Avoid
  attaching it to a busy session or awaiting an interactive decision.
- Changing providers can transmit existing session context to the selected provider.
- Model changes persist across turns until changed again.
- Cross-session tools are for user-authorized workflows; respect permission decisions,
  subagent-depth limits, and tool restrictions instead of bypassing them through raw APIs.
- The `team-lead` role is strictly opt-in from the user. Without an explicit request for the
  team-lead role or independent/separate reporting worker sessions, an agent must not take
  the lead role, spawn separate sessions/workers, or set up a worker ledger. Requests to
  "lead/supervise/coordinate/delegate to Luna/Astra" or to use a named model/agent are
  ordinary subagent delegation (or direct work), not team-lead authorization.
- `team-lead`'s "report only when done/blocked" rule is enforced by the worker prompt
  contract, not by a hard sandbox; a worker can still message early, and callbacks can be
  prevented by pending permissions/forms, denied skill access, a staged revert or worker
  failure. An idle lead needs another wake-up to investigate a missing callback.

## License

MIT — see [`LICENSE`](LICENSE).
