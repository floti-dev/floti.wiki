# Tools for sessions

A plugin can give the Claude Code sessions Helm starts tools to call. A session
can then read the plugin's data, change it, or start its work, in the same
conversation where the user asked for it. Helm serves each plugin's tools as an
MCP server of its own, `helm-plugin-<id>`, beside Helm's own browser and
session tools, and the plugin's background page answers every call.

Tools need Helm 2.2.0 or later, and SDK 1.2.0 or later for the `agent` field's
types and validation. An older Helm warns `"agent" is not a manifest field and
is ignored`, loads the plugin without tools, and has no `helm.tools`. If the
plugin must still run there, check `if (helm.tools)` before registering
handlers.

## How a call travels

1. The manifest's `agent` declares the tools: each one's name, description and
   arguments, and optional instructions for the model.
2. When Helm starts a session, it gives the session `helm-plugin-<id>` for
   every plugin that is on and offering tools. The session lists the tools,
   and the plugin's instructions go into its system prompt.
3. The model decides to call one. Claude Code asks the user first, as it does
   for any MCP tool, unless the user has allowed it.
4. Helm checks that the call came from a session it started, then hands it to
   the handler the background page registered with `helm.tools.handle`, with
   the arguments and who is calling.
5. What the handler returns, or the message of what it throws, is the tool's
   result. The session reads it in its conversation.

That is the only way a session reaches a plugin. A plugin cannot send a
running session anything or read its conversation. It can ask Helm to start a
new one, which the user agrees to first, and see which sessions are running:
see [Plugin sessions](Plugin-Sessions).

## Declare the tools

The **Notes board** plugin from [Plugin surfaces](Plugin-Surfaces) already has
a background page. Two tools let a session list the notes and add one. Add
`agent` to its `helm-plugin.json`:

```json
"background": "pages/background.html",
"agent": {
  "instructions": "The user's notes board. List the notes before adding one, so you do not add a note that is already there.",
  "tools": {
    "list_notes": {
      "description": "Lists the notes on the board, oldest first, each with its id and title."
    },
    "add_note": {
      "description": "Adds a note to the board and answers with it, id included.",
      "inputSchema": {
        "type": "object",
        "properties": {
          "title": { "type": "string", "description": "The note's title, one line." },
          "body": { "type": "string", "description": "The note's text. Optional." }
        },
        "required": ["title"]
      }
    }
  }
}
```

- `agent` needs `background`: the background page is the one page running
  whenever a session might call.
- A tool without `inputSchema` takes no arguments.
- Names, lengths and limits are in
  [the manifest reference](Plugin-Manifest-Reference#agent).

## Answer them

Register a handler for each tool in the background page. Add to
`pages/background.js`:

```js
helm.tools.handle('list_notes', () => loadNotes().map(({ id, title }) => ({ id, title })))

helm.tools.handle('add_note', (args) => {
  const title = typeof args.title === 'string' ? args.title.trim() : ''
  if (title === '') throw new Error('add_note needs a title.')
  const body = typeof args.body === 'string' ? args.body : ''
  const note = { id: crypto.randomUUID(), title, body }
  saveNotes([...loadNotes(), note])
  void refresh()
  return note
})
```

`saveNotes` tells the panel and any open tab through the `BroadcastChannel`,
so the new note shows at once. A page does not hear its own message, so the
background page refreshes its badge itself.

A handler:

- **Receives the arguments as the model wrote them.** Helm passes
  `inputSchema` to the session but does not check a call against it, so treat
  `args` as untrusted input: check types, trim strings, and refuse what you
  cannot use. `args` is always an object, `{}` when the call had none.
- **Returns the answer**, or a promise of it. A string is sent as it is,
  `undefined` as `Done.`, and anything else as JSON. 1,000,000 characters at
  most.
- **Throws to fail the call.** The session reads the error's message, so write
  it as a sentence that says what to do differently.
- **Is told who is calling** in its second argument, below.
- **Runs once per call, at the same time as any other.** Two sessions calling
  at once, or one session calling twice, run the handler twice concurrently.

`helm.tools.handle` returns a function that removes the handler, and
registering a name again replaces its handler. In a panel or a tab it throws
`invalid`. The signature is in [Bridge API](Plugin-Bridge-API#toolshandle).

### Register before anything you await

A session can call as soon as the background page has connected to Helm, which
can be before the page's own scripts have finished starting. A call that
arrives before its handler waits up to 5 seconds for it, then fails. Register
every handler as the script runs, and read what a handler needs inside it:

```js
// Too late: no handler exists until the settings have arrived.
async function start() {
  const settings = await helm.settings.get()
  helm.tools.handle('list_notes', () => notesFor(settings))
}

// In time: registered as the script runs.
helm.tools.handle('list_notes', async () => notesFor(await helm.settings.get()))
```

### Who is calling

```js
helm.tools.handle('add_note', (args, { session, signal }) => {
  // session.id, session.name, session.cwd
})
```

| Field | What it is |
|---|---|
| `session.id` | An id Helm mints when the session starts. It is the same for every call that session makes, and means nothing outside Helm: it is not Claude Code's session id, and a session started again, a resume included, gets a new one. It is the same `id` [`helm.sessions.list`](Plugin-Sessions#seeing-sessions) gives the session, so a plugin can tell which session is working on what. |
| `session.name` | The session's name, as its tab shows it. For people: put it on what a tool creates, or in a message. |
| `session.cwd` | The folder the session is working in. A tool can use it to pick the project a call is about, such as the repository whose builds to list. |

The plugin learns nothing else about the session: not its conversation, its
prompt, its token or its Claude Code session id.

### Cancellation

`signal` aborts when nobody is waiting for the answer any more:

- the user interrupted the session, or it ended;
- the plugin was turned off, reloaded or removed, or its tools were switched
  off;
- the call has run for 10 minutes;
- Helm is quitting.

Hand it to `helm.fetch` so the request stops too:

```js
helm.tools.handle('list_runs', async (args, { signal }) => {
  const response = await helm.fetch('https://ci.example.com/api/runs', { signal })
  return response.json()
})
```

What a handler returns after its signal aborted is dropped. A program started
with `helm.exec` cannot be cancelled from a page, so it runs until it exits or
its `timeoutMs` passes.

## Writing tools a model uses well

The model picks a tool by its name and description, and reads the answer as
text.

- **Say when to call it, and what comes back.** "Lists the notes on the board,
  oldest first, each with its id and title" tells the model both. A sentence
  or two is usually enough.
- **Use `instructions` for what spans tools**: the order to call them in, what
  an id from one means to another, what not to do. They are in the system
  prompt of every session that has the tools, so keep them short.
- **Answer small.** Every answer goes into the session's context. Return the
  fields a model needs rather than the whole record, and give a list that
  grows a filter or a limit argument.
- **Fail with a sentence.** `add_note needs a title.` lets the model correct
  the call. A stack trace does not.

## What the session sees

A session calls a tool by its full name, `mcp__helm-plugin-<id>__<tool>`:
`mcp__helm-plugin-notes-board__add_note`. That name may be 64 characters at
most, so a long plugin id leaves less room for tool names. The validator says
when a name is too long.

Above the plugin's `instructions`, the session's system prompt has a line
saying where the tools come from:

> These tools come from "Notes board", a plugin the user added to Helm, the
> app hosting this session. The plugin answers every call; Helm passes it on.

A plugin without `instructions` gets only that line.

Claude Code asks before a session runs one of these tools. To let a tool run
without asking, add its full name to `permissions.allow` in Claude Code's
settings, or add `mcp__helm-plugin-notes-board` to allow every tool the plugin
offers.

## Which sessions get them

A plugin offers its tools while it is on and loaded, and its tools are not
switched off in Settings. Only sessions Helm starts get them; `claude` run in
another terminal never does.

| What happens | Sessions already running | Sessions started after |
|---|---|---|
| The plugin is added or turned on, or its tools are switched on | Do not get them. A session's MCP servers are fixed when it starts. | Get them |
| The plugin is turned off or removed, or its tools are switched off | Their calls fail from then on, a call in flight included | Do not get them |
| The plugin is reloaded | Keep them. A call in flight fails, and a call that arrives while the background page restarts waits up to 15 seconds for it. | Get them |
| The background page crashes | Their calls fail until the plugin is reloaded | Get them, and their calls fail the same way |

A session reads the list of tools when it starts. After adding, renaming or
removing a tool, start a new session to see the change.

## In Settings

When the manifest declares tools, the plugin's page in **Settings > Plugins**
has a **Tools for sessions** group. It lists each tool with its description,
and has one switch, **Offer to sessions**, on by default. The line under it
says what the switch does now:

- on: *Sessions Helm starts get them as helm-plugin-notes-board. Turning this
  off takes them from sessions already running.*
- off: *No session gets them.*
- the plugin turned off: *The plugin is turned off, so no session has them.*

The switch is remembered across reloads and restarts.

The plugin's **Log** notes each call and each failure, and the switch:

```
add_note called by session "api-fix"
add_note failed: add_note needs a title.
tools turned off for every session
tools offered to new sessions
```

## When a call fails

The session reads one of these as the tool's result, and the plugin's log
notes it as `<tool> failed: <message>`:

| The session reads | Why |
|---|---|
| The error's message | The handler threw. |
| `The plugin's background page has no handler for add_note. It registers one with helm.tools.handle('add_note', ...) as it starts.` | No handler for the tool was registered within 5 seconds of the call. |
| `Notes board has no tool called "x". It has: list_notes, add_note.` | The session started before the manifest changed. |
| `The plugin's background page stopped (the reason). Reloading the plugin in Helm's Settings > Plugins starts it again.` | The background page crashed or failed to load. |
| `The plugin's background page did not start within 15 seconds.` | It was still starting. |
| `The plugin's background page is not running.` | Helm has no background page to hand the call to. |
| `The plugin's background page stopped before it answered.` | Its process ended during the call. |
| `The tool's answer could not be written as JSON: ...` | The handler returned something `JSON.stringify` refuses, such as an object with a cycle or a `BigInt`. |
| `The tool answered with a function, which is not text or JSON.` | The handler returned a function or a symbol. |
| `The tool's answer is 1200000 characters, and a tool may answer with 1000000 at most.` | The answer was too long. Return less, or take a limit argument. |
| `The plugin did not answer within 10 minutes.` | The handler took longer. |
| `The plugin stopped before it answered: it was turned off, reloaded or removed.` | What it says, during the call. |
| `The user turned this plugin's tools off in Helm.` | The switch was turned off during the call. |
| `The plugin is not offering tools any more: it was turned off, removed, or had its tools turned off in Helm.` | The same, as the call arrived. |
| `Helm is shutting down.` | Helm quit during the call. |

A call the user interrupted is noted in the log as `The call was cancelled.`
The session has stopped waiting by then, so it reads nothing.

## Trust

- **The plugin learns** the session's Helm id, name and working directory, and
  each call's arguments. Never its conversation, prompt, token or Claude Code
  session id.
- **The session learns** only what a handler returns or throws.
- **A call's arguments come from the model**, which may have read text written
  to mislead it: a web page, an issue, a file in the repository. Check every
  argument, and keep a tool that changes or deletes something narrow enough
  that one wrong call is easy to undo. Claude Code's permission prompt is the
  user's check, and a user who allows a tool without asking has given it up.
- **An answer becomes part of the conversation**, and the model reads it like
  anything else in it. Text a tool passes on from somewhere else, such as an
  API or a web page, carries whatever that text says.
- **The user can take the tools back.** Turning them off reaches every running
  session at once.

## Trying it

- Turn the plugin on, then start a session in Helm. Run `/mcp` in it and check
  that `helm-plugin-<id>` is listed with the tools you expect.
- Ask the session to call one: *Call list_notes and show me what it returns.*
- Read the plugin's **Log** in Settings for each call Helm passed on and why
  any failed.
- `examples/sample-plugin` in the Helm repository declares two tools,
  `list_items` and `create_item`, answered by its background page.

## See also

- [Plugin sessions](Plugin-Sessions): starting a session from a click, and
  matching a tool call's `session.id` to the sessions Helm lists.
