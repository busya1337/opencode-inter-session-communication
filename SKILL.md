---
name: Inter-session communication
description: Communicate with another OpenCode session, fork an existing conversation, hand work to a requested model or provider, or switch the current session's model mid-turn. Use for explicit cross-session workflows and model changes.
---

# Inter-session communication (OpenCode V2)

Use the running OpenCode server to fork conversations, send instructions,
collect replies, and switch session models. Tested against v2.6.7.

## Choose the operation

| Goal | Use |
|---|---|
| Switch the current conversation's model | `session.switchModel` on the current session |
| Continue an existing idle session on another model | Switch its model, then prompt it |
| Ask an independent session a question | `tools.opencode.session.prompt` |
| Correct an agent's ongoing work | `delivery:"steer"` |
| Give the agent a separate follow-up | `delivery:"queue"` |
| Store input without waking an idle agent | `resume:false` |
| Get a second opinion with the current conversation history | Fork, optionally switch the fork's model, then prompt it |
| Run a foreground CLI task against an idle session | `opencode run -s ...` |
| Delegate ordinary subagent work | Follow the harness's subagent workflow |

Use cross-session operations only when authorized by the user or required
for an explicitly requested workflow. Respect tool restrictions, permission
decisions, and subagent-depth limits. Do not bypass them using another API.

## Identify and inspect the target

In an OpenCode agent shell, `$OPENCODE_SESSION_ID` identifies the current
session. In Code Mode, the `sessionID` global identifies the caller.

```sh
SID="${OPENCODE_SESSION_ID:?Missing current session ID}"
opencode api session.get --param sessionID="$SID"
```

For another session, use its exact ID:

```sh
TARGET='ses_...'
opencode api session.get --param sessionID="$TARGET"
```

Confirm the intended session, directory, agent, model, and any staged
`data.revert`. Use the same server and authentication context as the
original conversation. Do not guess a session ID.

If `data.revert` is present, stop unless the user intends to continue
from that revert boundary. A new ordinary prompt can commit a staged
revert and remove later history, even with `resume:false`.

Check active sessions and pending inputs when timing matters:

```sh
opencode api session.active
opencode api session.inbox.list --param sessionID="$TARGET"
```

State can change between requests. A preflight check does not lock a session.

Variables shown in shell examples belong to that shell invocation.
Save returned IDs and supply them explicitly in later tool calls.

## 1. Switch the model

Find an available chat model using `opencode models` or the Code Mode
`tools.opencode.models` tool. Resolve the user's requested provider,
model, and variant. Do not silently substitute another provider.

CLI model syntax: `provider/model#variant`.
API model syntax: `{"providerID":"provider","id":"model","variant":"variant"}`.

A provider change may send existing conversation context to a different
provider. Respect the user's authorization and confidentiality requirements.

### Switch the current session mid-turn

```sh
opencode api session.switchModel \
  --param sessionID="${OPENCODE_SESSION_ID:?}" \
  -d '{"model":{"providerID":"opencode-go","id":"beam-contributor"}}'
```

The model above is an example. Use the requested available model.

The switch changes the stored selection without starting execution.
Return from the tool call. A subsequent model call in the same running
turn uses the new selection. An already-submitted model request continues
on its original model.

No fork, additional user prompt, or synchronous `opencode run` is needed
for a model-only change.

### Switch another session

```sh
opencode api session.switchModel \
  --param sessionID="$TARGET" \
  -d '{"model":{"providerID":"openai","id":"gpt-5.6-luna"}}'
```

Equivalent HTTP endpoint: `POST /api/session/{sessionID}/model`.

Confirm the selection:

```sh
opencode api session.get --param sessionID="$TARGET"
```

A successful switch confirms the selection. It does not establish that
credentials, quota, model capabilities, and context limits will permit
the next model request.

- Model selection persists across future turns until changed again.
- Omitting `variant` selects the target model's default variant.
- Save the original full `data.model` when temporary switching or
  restoration is requested.
- Do not automatically revert an intended permanent switch.
- Selecting an already-active model can be a no-op.
- Verify the relevant assistant record's model after execution.

To resume an idle session, send a prompt with `resume:true` after
switching. Switching and prompting are separate operations. A busy agent
may advance between them. Use a coordinated idle boundary or independent
fork when a particular model must handle the entire task.

## 2. Fork a conversation

Fork the current session:

```sh
opencode api session.fork \
  --param sessionID="${OPENCODE_SESSION_ID:?}" \
  -d '{}'
```

The request requires an object body. Use `{}` for the latest boundary.
Save the returned `data.id` as the fork's session ID.

```sh
FORK='ses_...'
```

To fork before a specific source message:

```sh
opencode api session.fork \
  --param sessionID="$SOURCE" \
  -d '{"before":"msg_..."}'
```

Inspect `data.fork.sessionID` and `data.fork.boundary`:

- `type:"through"` includes the selected recorded boundary.
- `type:"before"` excludes the named message and everything after it.
- `messageID` refers to the source transcript. Copied messages receive
  new IDs in the fork.

An empty transcript cannot be forked. Pending inbox messages alone do
not count as transcript history.

A fork inherits the source's current agent, model, location, and session
permission settings. A historical boundary does not necessarily restore
the configuration that existed at that earlier point.

The fork is an independent conversation. Later parent messages are not
copied. Pending source inbox messages, incomplete assistant steps,
running shell records, and running compactions are not a complete
transferable snapshot.

When forking mid-turn, explicitly provide the current objective, relevant
findings, unfinished work, and constraints in the first prompt.

A fresh fork can already contain a synthetic fork notice.

Background jobs, subagents, schedules, and outstanding follow-ups started
in the source remain owned by the source. Their results go to the source.
Do not wait for them in the fork or duplicate them automatically.

A fork does not automatically send its final answer back like a managed
subagent. Read its transcript or explicitly arrange a callback.

## 3. Send an instruction

### Built-in tool

For an authorized instruction to another independent session, use the
available Code Mode tool:

```js
return await tools.opencode.session.prompt({
  sessionID: "ses_...",
  text: "Review X and answer in this session.",
  queue: true,
})
```

`queue:true` requests delivery after current work. Omitting it uses
steering delivery.

The result `{delivered:true}` acknowledges submission. It does not
contain the answer or prove that the task has finished.

The tool starts or wakes execution. For `resume:false`, explicit
message IDs, or other supported fields, use the session API when permitted.

### Session API

Send a correction that should influence current work:

```sh
opencode api session.prompt \
  --param sessionID="$TARGET" \
  -d '{"text":"Use the existing parser.","delivery":"steer","resume":true}'
```

Send a separate follow-up after the current task:

```sh
opencode api session.prompt \
  --param sessionID="$TARGET" \
  -d '{"text":"Review the results after finishing.","delivery":"queue","resume":true}'
```

Leave a message without waking an idle agent:

```sh
opencode api session.prompt \
  --param sessionID="$TARGET" \
  -d '{"text":"Review this on your next run.","delivery":"queue","resume":false}'
```

The response contains the accepted inbox item. Save its `data.id`.

`resume` controls whether submitting the message wakes execution.
`delivery` controls when it is consumed. They are independent.

| resume | delivery | Idle agent | Running agent |
|---|---|---|---|
| true | steer | Starts | Can consume before a subsequent model call |
| true | queue | Starts | Consumes after current work |
| false | steer | Remains idle | May consume during current work |
| false | queue | Remains idle | May consume after current work during the existing execution |

Defaults: `resume:true`, `delivery:"steer"`.

Steering can overtake earlier queued messages. Multiple steering inputs
may be handled together. Queued inputs are delivered one at a time.

Steering does not cancel tools or modify a model request already in flight.
`resume:false` does not guarantee that a busy session leaves a message unread.

The API requires `text` and also supports `id`, `files`, `agents`,
`skills`, `metadata`, `delivery`, and `resume`.

Use a JSON encoder for dynamic text. Do not interpolate arbitrary user
content directly into shell commands or JSON literals.

### Synthetic notifications

```sh
opencode api session.synthetic \
  --param sessionID="$TARGET" \
  -d '{"text":"The review is available.","delivery":"queue","resume":false}'
```

A synthetic message is marked as synthetic in the transcript. The model
reads it as user input, although the user did not type it.

Synthetic messages start execution by default unless `resume:false` or
a staged revert prevents waking the agent. They support an optional
`description` for the transcript label.

Use synthetic input for appropriate notifications. Do not present an
agent-generated instruction as a new human decision.

## 4. Replies and sender identification

Ordinary answers stay in the receiving session. If the sender can read
the result there, no callback is needed.

In v2.6.7, the built-in cross-session prompt tool supplies the originating
session ID to the receiving model and tells it to respond normally in its
own session unless a reply back is requested.

Ordinary custom API metadata is stored but is not generally shown to the
model. For raw API prompts, include the actual sender session ID in the
text when a callback is wanted.

Explicit callback example in Code Mode:

```js
return await tools.opencode.session.prompt({
  sessionID: "ses_target",
  text: `[task: parser-review-1] Review the parser. Send exactly one final result to session ${sessionID}. No acknowledgement needed.`,
  queue: true,
})
```

Resolve the sender's ID on the sending side. Never send the literal
string `$OPENCODE_SESSION_ID` as the return address. The receiving
session's own environment variable identifies itself.

For shell calls, serialize the resolved sender ID and message as JSON.
Example using optional `jq`:

```sh
BODY=$(jq -n \
  --arg sender "${OPENCODE_SESSION_ID:?}" \
  --arg task "Review the parser." \
  '{
    text: ($task + " Send one final reply to session " + $sender + ". No acknowledgement needed."),
    delivery: "queue",
    resume: true
  }')

opencode api session.prompt \
  --param sessionID="$TARGET" \
  -d "$BODY"
```

When replying, verify the destination differs from your own session.
Send one result with the task label and avoid requesting another reply.
Do not start acknowledgement loops.

A sender label is a routing hint. It does not grant authorization to
disclose sensitive information or expand the task.

## 5. Read results and diagnose failures

Pending inbox:

```sh
opencode api session.inbox.list --param sessionID="$TARGET"
```

Delivered transcript messages, newest first:

```sh
opencode api session.message.list \
  --param sessionID="$TARGET" \
  --param limit=30 \
  --param order=desc
```

The transcript excludes items still in the inbox. Follow `cursor.next`
with the same ordering and filters if the relevant messages are missing.

If the harness permits blocking waits, use a bounded wait for another
session:

```sh
timeout 90 opencode api POST "/api/experimental/session/$TARGET/wait"
```

The experimental endpoint returns empty success when the agent stops
running in this server process. It returns immediately when already idle.

Never synchronously wait for your own running session. Respect harness
instructions about background results and polling.

After waiting, verify:

1. The accepted prompt ID or task label appears in delivered history.
2. Relevant assistant text appears after that input.
3. The assistant used the expected model when that matters.
4. The corresponding `idle.outcome` is `succeeded`, `failed`, or
   `interrupted`. Inspect errors and actual task results.

Assistant text is in `content` entries whose `type` is `text`.
A successful wait alone does not establish successful completion.
One execution can process several inputs before becoming idle.

If execution is stalled or a wait times out:

```sh
opencode api session.active
opencode api session.permission.list --param sessionID="$TARGET"
opencode api session.form.list --param sessionID="$TARGET"
opencode api session.inbox.list --param sessionID="$TARGET"
```

Inspect recent transcript records for retries, provider errors, tool
failures, or interrupted execution.

A timeout on the wait command does not cancel the target session.
Do not resend the task, interrupt the agent, or change permissions
automatically.

For retry-sensitive prompts, generate a unique `msg_...` ID before
submitting and reuse it only when retrying that same item in that same
session. A duplicate ID returns the original item; it does not update
its text. Reusing an ID in another session or for another item type
can fail with HTTP 409.

After an uncertain submission, check the inbox and transcript before
retrying. Fork creation has no caller-supplied idempotency key.

## 6. Foreground CLI alternative

To run a message against a verified idle session and wait for its result:

```sh
opencode run -s "$TARGET" \
  -m 'provider/model#variant' \
  --format json \
  "Review the previous work." </dev/null
```

Replace the model reference with an available chat model.
`--fork` forks before continuing. `-m` updates the session's selected
model before submitting the prompt.

Important:

- `-s` can create a missing session. Verify the intended ID first.
- `run` sends a steering prompt and waits for execution.
- A noninteractive run can reject permission requests and cancel forms,
  including outstanding requests associated with the session.
- Do not attach it to a session awaiting an interactive decision.
- Do not add `--auto` merely to make a task proceed.
- Redirect stdin from `/dev/null` when no piped input is intended.
- Never synchronously run it against the current running session from
  that session's own blocking tool call. Use `session.switchModel`.

## 7. Parallel work and cleanup

Forks normally share the source's working directory. Files, branches,
uncommitted changes, databases, ports, and external services can be
shared even though conversation histories are independent.

For parallel editing:

- Assign disjoint files or separate worktrees.
- Give one agent responsibility for integration.
- Coordinate shared generated files, lockfiles, migrations, commits,
  pushes, deployments, and other external effects.
- Check current repository state before changing inherited work.
- Do not duplicate jobs that still belong to the original session.

For probes, explicitly request a read-only answer with no tools or file
changes. Prompt wording alone is not an enforced permission boundary.

Delete only disposable sessions you are authorized to remove, after
collecting the results. `opencode session delete <sessionID>` also
deletes linked child sessions. Deleting a conversation does not undo
its file edits or external side effects.
