# OpenCode inter-session communication skill

An [OpenCode](https://opencode.ai) agent skill for working with several sessions on the same
server: fork a session, send messages into another session, switch a session to a different
provider/model and resume it there, and switch the current session's model mid-turn.

## Install

Clone this repository into your global OpenCode skills directory, using the skill ID as the
directory name:

```sh
git clone https://github.com/busya1337/opencode-inter-session-communication.git \
  ~/.config/opencode/skills/inter-session-communication
```

OpenCode discovers `~/.config/opencode/skills/inter-session-communication/SKILL.md`
automatically (project-level `.opencode/skills/` works the same way). The skill is also
compatible with the `~/.claude/skills` and `~/.agents/skills` locations.

## What it covers

- **Fork a session** with `opencode api session.fork` — copies history up to the fork point and
  inherits the agent and model.
- **Send messages into a fork** with `tools.opencode.session.prompt` or
  `POST /api/session/{id}/prompt` (`resume:false` queues without starting execution,
  `delivery:"steer"` delivers before the next model call). Messages expecting a reply include
  the sender's session ID (`$OPENCODE_SESSION_ID`) in the text, since OpenCode message metadata
  is not shown to the model.
- **Switch a session to another model/provider** with `POST /api/session/{id}/model`, then prompt
  it with `resume:true` (which starts execution with the session's current model), or run
  `opencode run -s <id> -m provider/model "message"`.
- **Message the current session and switch its model mid-turn**, including receiving the steer
  message on the next model call instead of forking.

The full command reference, notes and pitfalls are in [`SKILL.md`](SKILL.md).

## Requirements

- OpenCode CLI v2.6.7 (tested version; session API v2; `POST /api/experimental/session/{id}/wait`
  is experimental) exposing `opencode api`, `opencode run`, `opencode models`.
- A shell environment where `$OPENCODE_SESSION_ID` is set to the current session ID (standard in
  OpenCode agent shells).

## Verified behavior

Checked on 2026-12-26 against the local OpenCode server:

- `session.fork` returns a new session ID with the copied context.
- `resume:false` queues a message without starting the agent; `resume:true` starts a turn.
- `opencode run -s <id> -m openai/gpt-5.6-luna "..."` switches the session model and replies from
  the new model.
- Steering a message into the current session while switching its model to
  `opencode-go/beam-contributor` made the next step of the same turn respond from the new model.

## Notes

- These are live-session operations: a fork or a switched model can run a second agent in the
  same working directory. Use explicit "no tools / do not modify files" probe prompts when
  testing.
- Model switching is persistent across turns until switched again.

## License

MIT — see [`LICENSE`](LICENSE).
