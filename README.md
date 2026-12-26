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

- Fork an existing conversation through its latest recorded boundary
  or before a specific message.
- Send instructions to an independent session immediately or after
  its current work.
- Leave a message without waking an idle session.
- Request an explicit reply to the originating session, or collect
  the answer from the target transcript.
- Switch an existing session to another provider, model, or variant,
  including the current conversation during an active turn.
- Diagnose pending messages, permissions, failed executions, and
  timeouts.

The full commands and operational safeguards are in
[`SKILL.md`](SKILL.md).

## Requirements

- OpenCode V2 with the session API and CLI commands `opencode api`,
  `opencode run`, and `opencode models`.
- Tested against OpenCode v2.6.7.
- Access to the same OpenCode server as the target session.
- `$OPENCODE_SESSION_ID` for shell operations that identify the
  current conversation.
- Optional: `jq` for dynamic JSON examples and `timeout` for bounded
  shell waits.

The session API and experimental wait endpoint can change between
OpenCode versions. Inspect the running server's specification with:

```sh
opencode api get /openapi.json
```

## Verified behavior

On OpenCode v2.6.7:

- `session.fork` returns a new independent session and supports an
  exclusive `before` boundary.
- Pending inbox messages alone do not make a session forkable.
- `resume:false` does not wake an idle session. An already-running
  agent can still consume the message.
- Steering messages can overtake queued messages. Queued messages
  are delivered one at a time.
- The built-in cross-session prompt tool supplies sender-session
  context. Raw API callers can include the return address explicitly.
- Switching a model updates the persistent session selection.
  Requests already in flight continue on their original model.
- `opencode run -s ... -m ...` can switch the model and run a prompt.
- Waiting for the agent to stop does not establish task success.

## Safety and limitations

- Forks share working files and external resources unless separately
  isolated. Coordinate parallel writes.
- A fork does not inherit ownership of existing background jobs or
  automatically return its final answer to the original.
- An ordinary prompt can commit a staged revert, even with
  `resume:false`. Inspect the target before prompting it.
- Noninteractive `opencode run` may reject permissions or cancel
  interactive forms. Avoid attaching it to a busy session.
- Changing providers can transmit existing session context to the
  selected provider.
- Model changes persist across turns until changed again.

## License

MIT — see [`LICENSE`](LICENSE).
