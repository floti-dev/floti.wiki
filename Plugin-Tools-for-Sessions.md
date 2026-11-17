# Tools for sessions

A plugin can give the Claude Code sessions Floti starts tools to call. A
session can then read the plugin's data, change it, or start its work, in the
same conversation where the user asked for it. Floti's host serves each
plugin's tools as an MCP server of its own, `floti-plugin-<id>`, beside
Floti's own browser and session tools, and the plugin's background module
answers every call.

The host runs the background module, so a session can call the tools with no
Floti window open, on another computer's host too. A version 1 plugin's tools
are answered by its background page in Floti's window instead; see
[API versions](Plugin-API-Versions).

## How a call travels

1. The manifest's `agent` declares the tools: each one's name, description and
   arguments, and optional instructions for the model.
2. When Floti starts a session, it gives the session `floti-plugin-<id>` for
   every plugin that is on and offering tools. The session lists the tools,
   and the plugin's instructions go into its system prompt.
3. The model decides to call one. Claude Code asks the user first, as it does
   for any MCP tool, unless the user has allowed it or the tool is
   [read-only](#what-the-session-sees).
4. The host checks that the call came from a session it started, then hands
   it to the handler the background module registered with
   `floti.tools.handle`, with the arguments and who is calling.
5. What the handler returns, or the message of what it throws, is the tool's
   result. The session reads it in its conversation.

That is the only way a session reaches a plugin. A plugin cannot send a
running session anything or read its conversation. It can ask Floti to start
a new one, which the user agrees to first, and see which sessions are running:
see [Plugin sessions](Plugin-Sessions).

## Declare the tools

The **Notes board** plugin from [Plugin surfaces](Plugin-Surfaces) already has
a background module, and keeps its notes in its service. Two tools let a
session list the notes and add one. Add `agent` to its `helm-plugin.json`:

```json
"background": "background/main.js",
"agent": {
  "instructions": "The user's notes board. List the notes before adding one, so you do not add a note that is already there.",
  "tools": {
    "list_notes": {
      "description": "Lists the notes on the board, oldest first, each with its id and title.",
      "readOnly": true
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

- `agent` needs `background`: the background module is the one code running
  whenever a session might call.
- A tool without `inputSchema` takes no arguments.
- `"readOnly": true` marks a tool that only reads and changes nothing. Mark
  nothing that writes: the user trusts the mark without seeing each call.
- Names, lengths and limits are in
  [the manifest reference](Plugin-Manifest-Reference#agent).

## Answer them

Register a handler for each tool in the background module. Add to
`background/main.js`, beside its import from `../pages/notes.js`:

```js
import { addNote, loadNotes, updateNote } from '../pages/notes.js'

floti.tools.handle('list_notes', async () => (await loadNotes()).map(({ id, title }) => ({ id, title })))

floti.tools.handle('add_note', async (args) => {
  const title = typeof args.title === 'string' ? args.title.trim() : ''
  if (title === '') throw new Error('add_note needs a title.')
  const body = typeof args.body === 'string' ? args.body : ''
  const added = await addNote(title)
  const note = body === '' ? added : await updateNote(added.id, { body })
  void refresh()
  return note
})
```

The service mints the note's id: a background module has no `crypto`. Each
write in `notes.js` tells the panel and any open tab through the
`BroadcastChannel`, so the new note shows at once. A surface does not hear its
own message, so the background module refreshes its badge itself.

A handler:

- **Receives the arguments as the model wrote them.** Floti passes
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

`floti.tools.handle` returns a function that removes the handler, and
registering a name again replaces its handler. In a panel or a tab it throws
`invalid`. The signature is in [Bridge API](Plugin-Bridge-API#toolshandle).

### Register before anything you await

A session can call as soon as the background module has started, which can be
before the module's own work has finished starting. A call that arrives before
its handler waits up to 15 seconds from its arrival for the module to start
and register it, then fails. Register every handler as the module runs, and
read what a handler needs inside it:

```js
// Too late: no handler exists until the settings have arrived.
async function start() {
  const settings = await floti.settings.get()
  floti.tools.handle('list_notes', () => notesFor(settings))
}

// In time: registered as the module runs.
floti.tools.handle('list_notes', async () => notesFor(await floti.settings.get()))
```

### Who is calling

```js
floti.tools.handle('add_note', (args, { session, signal }) => {
  // session.id, session.name, session.cwd
})
```

| Field | What it is |
|---|---|
| `session.id` | An id the host mints the first time it meets the session. It is the same for every call that session makes, and means nothing outside Floti: it is not Claude Code's session id, and a session started again, a resume included, gets a new one. It is the same `id` [`floti.sessions.list`](Plugin-Sessions#seeing-sessions) gives the session, so a plugin can tell which session is working on what. |
| `session.name` | The session's name, as its tab shows it. For people: put it on what a tool creates, or in a message. |
| `session.cwd` | The folder the session is working in. A tool can use it to pick the project a call is about, such as the repository whose builds to list. |

The plugin learns nothing else about the session: not its conversation, its
prompt, its token or its Claude Code session id.

### Cancellation

`signal` aborts when nobody is waiting for the answer any more:

- the user interrupted the session, or it ended;
- the call has run for 10 minutes;
- Floti's host is stopping.

Turning the plugin off, reloading or removing it ends the background module
and every handler in it.

Hand `signal` to `floti.fetch` so the request stops too:

```js
floti.tools.handle('list_runs', async (args, { signal }) => {
  const response = await floti.fetch('https://ci.example.com/api/runs', { signal })
  return response.json()
})
```

What a handler returns after its signal aborted is dropped. A program started
with `floti.exec` cannot be cancelled from the call, so it runs until it exits
or its `timeoutMs` passes.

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

A session calls a tool by its full name, `mcp__floti-plugin-<id>__<tool>`:
`mcp__floti-plugin-notes-board__add_note`. That name may be 64 characters at
most, so a long plugin id leaves less room for tool names. The validator says
when a name is too long.

Above the plugin's `instructions`, the session's system prompt has a line
saying where the tools come from:

> These tools come from "Notes board", a plugin the user added to Floti, the
> app hosting this session. The plugin answers every call; Floti passes it on.

A plugin without `instructions` gets only that line.

A tool marked `readOnly` is listed with MCP's read-only hint and allowed at
launch for every session Floti starts, so it runs without asking. Claude Code
asks before a session runs any other of these tools. A deny rule the user
wrote still wins. To let another tool run without asking, add its full name to
`permissions.allow` in Claude Code's settings, or add
`mcp__floti-plugin-notes-board` to allow every tool the plugin offers.

## Which sessions get them

A plugin offers its tools while it is on and loaded, and its tools are not
switched off in Settings. Only sessions Floti starts get them; `claude` run in
another terminal never does.

| What happens | Sessions already running | Sessions started after |
|---|---|---|
| The plugin is added or turned on, or its tools are switched on | Do not get them. A session's MCP servers are fixed when it starts. | Get them |
| The plugin is turned off or removed, or its tools are switched off | Their calls fail from then on. A call in flight fails too when the plugin itself stops. | Do not get them |
| The plugin is reloaded | Keep them. A call in flight fails, and a call that arrives while the background module restarts waits up to 15 seconds for it. | Get them |
| The background module crashes | Their calls fail until the plugin is reloaded | Get them, and their calls fail the same way |

A session reads the list of tools when it starts. After adding, renaming or
removing a tool, start a new session to see the change.

## In Settings

When the manifest declares tools, the plugin's page in **Settings > Plugins**
has a **Tools for sessions** group. It lists each tool with its description,
marks the read-only ones, and has one switch, **Offer to sessions**, on by
default. The line under it says what the switch does now:

- on: *Sessions Floti starts get them as floti-plugin-notes-board. Turning
  this off takes them from sessions already running.*
- off: *No session gets them.*
- the plugin turned off: *The plugin is turned off, so no session has them.*

The switch is remembered across reloads and restarts.

The plugin's **Log** notes each call with the session that made it:

```
add_note called by session "api-fix"
```

## When a call fails

The session reads one of these as the tool's result:

| The session reads | Why |
|---|---|
| The error's message | The handler threw. |
| `The plugin's background script has no handler for add_note. It registers one with floti.tools.handle('add_note', ...) as it starts.` | No handler for the tool was registered within 15 seconds of the call. |
| `Notes board has no tool called "x". It has: list_notes, add_note.` | The session started before the manifest changed. |
| `The plugin's background script stopped (the reason). Reloading the plugin in Settings > Plugins starts it again.` | The background module crashed or failed to load. |
| `The plugin's background script did not start within 15 seconds.` | It was still starting. |
| `The plugin's background script is not running.` | The host has no background module to hand the call to. |
| `The plugin stopped before it answered.` | The module ended during the call: the plugin was turned off, reloaded or removed, or the module crashed. |
| `The tool's answer could not be written as JSON: ...` | The handler returned something `JSON.stringify` refuses, such as an object with a cycle or a `BigInt`. |
| `The tool answered with a function, which is not text or JSON.` | The handler returned a function or a symbol. |
| `The tool's answer is 1200000 characters, and a tool may answer with 1000000 at most.` | The answer was too long. Return less, or take a limit argument. |
| `The plugin did not answer within 10 minutes.` | The handler took longer. |
| `The plugin is not offering tools any more: it was turned off or removed.` | The plugin stopped as the call arrived. |
| `Floti cannot tell which session this call is from yet - it is still starting. Try again in a moment.` | The session called before the host had finished starting it. |
| `The host is shutting down.` | The host stopped during the call. |

A version 1 plugin's background page answers with its own wording ("background
page" for "background script", and 5 seconds to register a handler).

## Trust

- **The plugin learns** the session's Floti id, name and working directory,
  and each call's arguments. Never its conversation, prompt, token or Claude
  Code session id.
- **The session learns** only what a handler returns or throws.
- **A call's arguments come from the model**, which may have read text written
  to mislead it: a web page, an issue, a file in the repository. Check every
  argument, and keep a tool that changes or deletes something narrow enough
  that one wrong call is easy to undo. Claude Code's permission prompt is the
  user's check, and a tool marked `readOnly`, or one the user allows without
  asking, skips it.
- **An answer becomes part of the conversation**, and the model reads it like
  anything else in it. Text a tool passes on from somewhere else, such as an
  API or a web page, carries whatever that text says.
- **The user can take the tools back.** Turning them off reaches every running
  session at once.

## Trying it

- Turn the plugin on, then start a session in Floti. Run `/mcp` in it and
  check that `floti-plugin-<id>` is listed with the tools you expect.
- Ask the session to call one: *Call list_notes and show me what it returns.*
- Read the plugin's **Log** in Settings for each call Floti passed on. A
  handler's `console.log` and `console.error` lines land there too.
- `examples/sample-plugin` in the Floti repository declares two tools,
  `list_items` (read-only) and `create_item`, answered by its background
  module.

## See also

- [Plugin sessions](Plugin-Sessions): starting a session from a click, and
  matching a tool call's `session.id` to the sessions Floti lists.
