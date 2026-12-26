---
name: Inter-session communication
description: Fork an OpenCode session, send messages into it, and switch its provider/model (session model API or opencode run). Use when asked to switch provider/model mid-session, hand work to another model, or message a forked/other session.
---

# Inter-session communication (OpenCode)

The running OpenCode server exposes session fork/message/model APIs. You can fork a session
(same history, agent, model), message the fork, switch its model, and resume it there — or
message the current session directly and switch its model mid-turn (section 4).
`$OPENCODE_SESSION_ID` is the current session ID.

## 1. Fork the current session

```sh
opencode api session.fork --param sessionID="$OPENCODE_SESSION_ID" -d '{}'
```

Returns JSON with `data.id` — the fork's ID. Save it for the examples below:

```sh
FORK='<returned data.id>'
```

The fork contains history up to now (`fork.boundary.messageID`), inherits `agent` and `model`,
and is independent from then on: later messages in the parent do not appear in the fork.
`-d '{}'` is required.

Other ways: TUI "Fork session", `opencode run --fork -s <id> ...`. Delete with `opencode session delete`.

## 2. Send a message to the fork

Tool (starts an agent turn in that session; `queue: true` waits for its current work):

```js
tools.opencode.session.prompt({ sessionID: "<fork-id>", text: "..." })
```

API:

```sh
# queue only, agent does not start (delivered on next run)
opencode api session.prompt --param sessionID="$FORK" \
  -d '{"text":"...","resume":false}'

# send and start a turn immediately
opencode api session.prompt --param sessionID="$FORK" \
  -d '{"text":"...","resume":true}'
```

Body fields: `text` (required), `resume` (default `true`), `delivery` (`"steer"` default, or
`"queue"` after current work), optional `id`, `files`, `agents`, `skills`, `metadata`.
`POST /api/session/{id}/synthetic` (`opencode api session.synthetic --param sessionID="$FORK"
-d '{"text":"..."}'`) adds a synthetic message: the model reads it as user input, the user did
not type it, and the transcript marks it as synthetic.

### Identify the sender for replies

Messages carry no sender metadata that the model sees (`metadata` is stored on the message but
not shown to the model). If you expect a reply, include your own session ID in the message
text, e.g.:

```text
[from session $OPENCODE_SESSION_ID] Please check X and reply to this session.
```

Use `$OPENCODE_SESSION_ID` as the sender ID. The receiving agent can answer by sending a
message to that session ID (`tools.opencode.session.prompt({ sessionID: "<sender-id>", text: "..." })`
or `opencode api session.prompt --param sessionID="<sender-id>" -d '{"text":"...","resume":true}'`),
including its own session ID if it expects a reply back.

Read and wait:

```sh
# wait until the agent stops in this server (empty success; wrap in timeout)
timeout 90 opencode api POST "/api/experimental/session/$FORK/wait"

# newest messages: user / synthetic / assistant / model-switched / idle ...
opencode api session.message.list --param sessionID="$FORK" --param limit=8 --param order=desc
```

Ordinary `prompt` messages appear in the fork as ordinary user messages (and as user input to
the model); `synthetic` messages are marked synthetic in the transcript. With `resume: true`
the fork runs its own model and tools in the same working directory — parallel edits are possible.

## 3. Switch model and resume on another model/provider

Find models with `opencode models` (or `tools.opencode.models`).

### Switch the model without starting a turn

```sh
opencode api POST "/api/session/$FORK/model" \
  -d '{"model":{"providerID":"openai","id":"gpt-5.6-luna"}}'
```

Takes effect from the next model call and does not start execution. Verified.

### Via `resume: true`

```sh
opencode api session.prompt --param sessionID="$FORK" -d '{"text":"...","resume":true}'
```

Sends a prompt and starts execution with the session's current model (after any switch above).

### Via `opencode run` (switches model, then runs)

```sh
opencode run -s "$FORK" -m provider/model "message"
```

`-m provider/model` (optionally `#variant`) switches the fork's model before the turn;
`--format json` for machine-readable output; `--fork` forks first. Verified:
`openai/gpt-5.6-luna` produced a `model-switched` event and replied from the new model.

## 4. Message the current session and switch its model mid-turn

No fork needed: target `$OPENCODE_SESSION_ID`. While a turn is already running (from a shell
tool call), queue a steer message and switch the session model in the same command:

```sh
SID="$OPENCODE_SESSION_ID"

# steer message: delivered before the agent's next model call, even mid-work
opencode api session.prompt --param sessionID="$SID" \
  -d '{"text":"Test message for the CURRENT session. Confirm you received it. Do not call any tools.","resume":true,"delivery":"steer"}'

# switch model: applies from the next model call on
opencode api POST "/api/session/$SID/model" \
  -d '{"model":{"providerID":"opencode-go","id":"beam-contributor"}}'
```

Verified with `opencode-go/beam-contributor`: the tool call returned, the next step of the same
turn was generated by beam-contributor, it received the steer message and replied. The session
stays on the new model for future turns — that is usually the point (e.g. moving to a
subscription model after limits reset), so no auto-revert is needed.

Notes:
- Omitting `variant` on the switch leaves the new model's default variant; include the original
  variant (`"variant":"high"`) when restoring a specific one.
- This modifies the live session: the new model completes the current turn and sees the whole
  prior context. Probe with "no tools / do not modify files" when testing.
- Pass the model in `opencode-go`/`openai`/etc. style found by `opencode models`; switching is
  persistent across turns until switched again.

## Pitfalls

- The current conversation's model can be switched from an agent via `POST /api/session/{id}/model`
  (takes effect from the next model call, including the next step of the current turn) or via
  `opencode run -s ... -m ...`; a fork is optional.
- The fork is frozen at creation time; parent messages after that never reach it.
- A fork run is a second agent in the same directory — say explicitly "no tools, do not modify
  files" for probe/test messages, or expect concurrent edits.
- To queue a message without starting execution (for example, a delivery check), use
  `resume:false`; it is delivered the next time the session runs.
- `opencode api` may need `-d '{}'` for endpoints with an empty object body.
