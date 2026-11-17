# Plugin surfaces

A surface is a place in Floti's window where a plugin shows up. Floti draws the
frame (the rail button, the panel header, the tab, the status bar item, the
palette row) and the plugin's page fills the body. That keeps a plugin looking
like part of Floti rather than a website inside it.

| Surface | Declared with | Driven with |
|---|---|---|
| [Rail button and panel](#rail-button-and-panel) | `rail`, `panels` | `floti.on('action')` |
| [Tabs](#tabs) | `tabs`, and `pageStrip` for [pages in one tab](#pages-in-one-tab) | `floti.tabs.open`, `floti.surface.setTitle`, `floti.surface.keep` |
| [Background](#background-page) | `background` | everything that needs no window |
| [Status bar item](#status-bar-item) | nothing | `floti.status.set` |
| [Rail badge](#rail-badge) | `rail` | `floti.badge.set` |
| [Commands](#commands) | `commands` | `floti.on('command')` |
| [Settings page](#settings-page) | `settings` | `floti.settings.get`, `floti.on('settings')` |

The examples on this page are one complete plugin, **Notes board**: notes in a
panel, a tab per note, a service that keeps the notes in a file, a background
module that keeps a count on the rail and the status bar, two commands and a
setting. It is plain HTML and JavaScript with nothing to build, and the
service runs on the Node that Floti ships, so nothing needs installing. Put
the files in a folder, add the folder in **Settings > Plugins**, and it runs.

```
notes-board/
├── helm-plugin.json
├── icon.svg
├── service/
│   └── main.mjs          keeps the notes in a file
├── background/
│   └── main.js           the background module
└── pages/
    ├── notes.js          shared by every page and the background
    ├── style.css
    ├── panel.html, panel.js
    └── note.html, note.js
```

## The manifest

```json
{
  "apiVersion": 2,
  "id": "notes-board",
  "name": "Notes board",
  "icon": "icon.svg",
  "rail": { "title": "Notes board", "panel": "main" },
  "panels": {
    "main": {
      "title": "Notes",
      "entry": "pages/panel.html",
      "actions": [
        { "id": "add", "title": "New note", "icon": "plus" },
        { "id": "sort", "title": "Sort by title", "icon": "list" }
      ]
    }
  },
  "tabs": {
    "note": { "title": "Note", "entry": "pages/note.html" }
  },
  "background": "background/main.js",
  "service": { "node": "service/main.mjs" },
  "commands": [
    { "id": "tidy", "title": "Delete empty notes" },
    { "id": "scratch", "title": "Open the scratch note", "tab": "note" }
  ],
  "settings": [
    { "key": "showCount", "type": "toggle", "label": "Show the count on the status bar", "default": true }
  ]
}
```

`icon.svg` can be any small single-colour SVG; the one `helm-plugin create`
writes will do.

## Shared code

Every page of a plugin is on the same origin, `floti-plugin://notes-board`, so
the panel and the tabs share one `localStorage` and one IndexedDB. The
background module is not a page and has neither. So Notes board keeps its
notes in its [service](Plugin-Network-Secrets-and-Programs#services), which
every surface reaches as `floti.fetch('service:/notes')`, and a
`BroadcastChannel` tells the other surfaces when the notes change. Floti
relays the plugin's channels through its host, between its pages and its
background, on every computer that draws them.

`service/main.mjs` keeps the notes in one JSON file outside the plugin folder
(see [Data and storage](Plugin-Data-and-Storage) for why):

```js
// The plugin's service. Floti starts it on the first service: request and
// gives it a port, a token and the plugin's id.
import { randomUUID } from 'node:crypto'
import { mkdirSync, readFileSync, renameSync, writeFileSync } from 'node:fs'
import { createServer } from 'node:http'
import { homedir } from 'node:os'
import { join } from 'node:path'

const folder = join(process.env.LOCALAPPDATA ?? join(homedir(), '.local', 'share'), process.env.HELM_PLUGIN_ID)
const file = join(folder, 'notes.json')
mkdirSync(folder, { recursive: true })

function load() {
  try {
    const notes = JSON.parse(readFileSync(file, 'utf8'))
    return Array.isArray(notes) ? notes : []
  } catch {
    return []
  }
}

function store(notes) {
  writeFileSync(`${file}.tmp`, JSON.stringify(notes))
  renameSync(`${file}.tmp`, file)
}

/** One request, answered from the file: [status, answer]. Synchronous, so two requests never interleave. */
function route(method, url, input) {
  const notes = load()
  if (url === '/notes' && method === 'GET') return [200, notes]
  if (url === '/notes' && method === 'POST') {
    const note = { id: randomUUID(), title: input.title ?? `Note ${notes.length + 1}`, body: '' }
    store([...notes, note])
    return [200, note]
  }
  const id = url.startsWith('/notes/') ? decodeURIComponent(url.slice('/notes/'.length)) : null
  if (id !== null && method === 'PUT') {
    const old = notes.find((note) => note.id === id)
    const note = {
      id,
      title: typeof input.title === 'string' ? input.title : (old?.title ?? 'Note'),
      body: typeof input.body === 'string' ? input.body : (old?.body ?? '')
    }
    store(old === undefined ? [...notes, note] : notes.map((each) => (each === old ? note : each)))
    return [200, note]
  }
  if (id !== null && method === 'DELETE') {
    store(notes.filter((note) => note.id !== id))
    return [204, null]
  }
  return [404, null]
}

createServer(async (request, response) => {
  if (request.headers['helm-service-token'] !== process.env.HELM_SERVICE_TOKEN) {
    response.writeHead(401).end()
    return
  }
  try {
    let text = ''
    request.setEncoding('utf8')
    for await (const chunk of request) text += chunk
    const [status, answer] = route(request.method, request.url, text === '' ? {} : JSON.parse(text))
    if (answer === null) response.writeHead(status).end()
    else response.writeHead(status, { 'content-type': 'application/json' }).end(JSON.stringify(answer))
  } catch (error) {
    response.writeHead(400, { 'content-type': 'text/plain' }).end(String(error))
  }
}).listen(Number(process.env.HELM_SERVICE_PORT), '127.0.0.1')
```

`pages/notes.js` is a module that every page imports, and so does the
background:

```js
// Shared by every page and the background module. The notes live in the
// plugin's service, so every surface sees the same ones. Whichever surface
// changes them posts the new list on a BroadcastChannel for the others.
const channel = new BroadcastChannel('notes')

async function call(path, method = 'GET', body) {
  const response = await floti.fetch(`service:${path}`, {
    method,
    headers: { 'content-type': 'application/json' },
    body: body === undefined ? undefined : JSON.stringify(body)
  })
  if (!response.ok) throw new Error(`The notes service answered ${response.status}.`)
  return response.status === 204 ? null : response.json()
}

/** Sends the others the whole list, so none of them has to ask for it. */
async function changed() {
  channel.postMessage(await loadNotes())
}

export function loadNotes() {
  return call('/notes')
}

export async function addNote(title) {
  const note = await call('/notes', 'POST', { title })
  await changed()
  return note
}

/** Saves a note's title or body, and makes the note if there is none with that id. */
export async function updateNote(id, changes) {
  const note = await call(`/notes/${encodeURIComponent(id)}`, 'PUT', changes)
  await changed()
  return note
}

export async function deleteNote(id) {
  await call(`/notes/${encodeURIComponent(id)}`, 'DELETE')
  await changed()
}

/** Called with the whole list when another surface changed it. A surface does not hear its own changes. */
export function onNotesChanged(listener) {
  channel.addEventListener('message', (event) => listener(event.data))
}
```

A channel message is plain data: `null`, booleans, numbers, strings, bytes,
arrays and plain objects. Anything else, such as a `Date` or a `Map`, throws a
`DataCloneError` and nothing is sent.

`pages/style.css` is layout only. Colours, type and controls come from the
stylesheet Floti injects (see [Styling and React](Plugin-Styling-and-React)):

```css
.pad {
  margin: 0;
  padding: 8px 12px;
}

.page {
  display: flex;
  flex-direction: column;
  gap: 12px;
  max-width: 720px;
  padding: 20px 24px;
}
```

The pages load their scripts as modules (`type="module"`), so they can import
`notes.js`, and they use the global `floti` directly. In a classic script, do
not write `const floti = window.floti` at the top level: Floti defines
`window.floti` so it cannot be redeclared, and that line stops the file with a
`SyntaxError`.

## Rail button and panel

`rail` puts a button on Floti's rail, in a group below Floti's own
destinations. Pressing it opens the panel it names in the sidebar; pressing it
again puts the sidebar away. The user can hide the button from the rail's
right-click menu like any of Floti's own.

The panel is Floti's sidebar with the plugin's page as its body. Floti draws
its header: the panel's `title`, then an icon button for each of its `actions`
(up to five, from Floti's own icon set). Pressing one sends the `action` event
to the panel's page.

`pages/panel.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Notes</title>
    <link rel="stylesheet" href="style.css" />
    <script type="module" src="panel.js"></script>
  </head>
  <body>
    <ul class="helm-list" id="list"></ul>
    <p class="helm-meta pad" id="empty">No notes yet. Press + to write one.</p>
  </body>
</html>
```

`pages/panel.js`:

```js
// The rail panel. `floti` is Floti's bridge, defined before this module runs.
import { addNote, loadNotes, onNotesChanged } from './notes.js'

const list = document.getElementById('list')
const empty = document.getElementById('empty')
let notes = []
let byTitle = false

function openNote(note, preview = false) {
  void floti.tabs.open('note', { id: note.id }, { title: note.title, preview })
}

function render() {
  const shown = byTitle ? [...notes].sort((a, b) => a.title.localeCompare(b.title)) : notes
  list.replaceChildren(
    ...shown.map((note) => {
      const button = document.createElement('button')
      button.type = 'button'
      button.className = 'helm-row'
      button.textContent = note.title
      // A click opens the note as the preview; a double click opens it to stay.
      button.addEventListener('click', () => openNote(note, true))
      button.addEventListener('dblclick', () => openNote(note))
      const row = document.createElement('li')
      row.append(button)
      return row
    })
  )
  empty.style.display = notes.length === 0 ? '' : 'none'
}

// The buttons Floti draws in the panel's header.
floti.on('action', async ({ id }) => {
  if (id === 'add') {
    const note = await addNote()
    notes = [...notes, note]
    render()
    openNote(note)
  }
  if (id === 'sort') {
    byTitle = !byTitle
    render()
  }
})

onNotesChanged((changed) => {
  notes = changed
  render()
})

try {
  notes = await loadNotes()
} catch (error) {
  empty.textContent = error.message
}
render()
```

How a panel behaves:

- **One panel on screen.** Floti shows the panel `rail.panel` names. Other
  panels in `panels` are validated and served but have nowhere to appear, so
  declare one.
- **It loads the first time it is shown** and then keeps running. When the
  sidebar switches to something else or is put away, the page is kept hidden
  with its state, `floti.visible` turns false and a `visibility` event fires.
  It ends when the plugin is turned off or removed, and restarts when the
  plugin reloads.
- **Actions reach the panel only.** If the page has not connected yet, Floti
  holds the event until it has.
- **The page fills the sidebar's body**, already on the panel's background
  colour. Give lists `class="helm-list"` and rows `class="helm-row"` and they
  look like Floti's own sidebars.

## Tabs

A tab is a page in one of Floti's panes. It splits, drags, maximises and moves
between panes like Floti's own tabs, keeping its page while it does, and it is
reopened when Floti starts again.

A plugin opens its tabs itself, from any of its pages:

```js
await floti.tabs.open('note', { id: note.id }, { title: note.title })
```

| Argument | What it is |
|---|---|
| `tab` | A key of `tabs`. Anything else fails with `not-declared`. |
| `params` | Optional. What this tab is about. Read on the page as `floti.context.params`. |
| `options.title` | Optional. 1-120 characters. The tab's title until its page sets one. |
| `options.preview` | Optional. `true` opens it as the preview, which the next preview replaces. |

**Parameters are the tab's identity.** The same tab with the same parameters
is one tab: opening it again brings it forward (and takes the new `title` if
you pass one). Other parameters open another tab. Key order does not matter.
Parameters name a thing; they are not the thing's data:

- At most 16 keys, each 1-64 letters, digits, dots, dashes or underscores.
- Values are strings of up to 512 characters, finite numbers, or `true`/`false`.

Anything else fails with `invalid`. Keep data in storage or the service, and
pass an id.

**The title** is the last one the tab was given, by the `title` option of
`tabs.open` or by its page calling `floti.surface.setTitle`, and the
manifest's `title` until either has. `setTitle(null)` puts back the
manifest's title. Floti saves the title with the layout, so a restored tab
shows it before its page has loaded. The strip shortens long titles; the full
title is in the tab's tooltip.

**A preview** is how a list opens what the user clicks without leaving a tab
per item, the way a single click opens a file in Floti. A tab opened with
`preview: true` is drawn in italic, and the next tab opened as a preview takes
its place. It stays once the user double-clicks its tab, once it is opened
again without `preview`, or once its page calls `floti.surface.keep()`. Call
that when the user starts changing something, as Notes board does on the
first keystroke.

`pages/note.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Note</title>
    <link rel="stylesheet" href="style.css" />
    <script type="module" src="note.js"></script>
  </head>
  <body>
    <main class="page">
      <input class="helm-input" id="title" aria-label="Title" />
      <textarea class="helm-textarea" id="body" aria-label="Note" rows="16"></textarea>
    </main>
  </body>
</html>
```

`pages/note.js`:

```js
// A tab. Its parameters arrive with it: `{ id }` from the panel, or nothing
// from the "Open the scratch note" command, which opens the tab bare.
import { loadNotes, updateNote } from './notes.js'

const noteId = typeof floti.context.params.id === 'string' ? floti.context.params.id : 'scratch'
const titleInput = document.getElementById('title')
const bodyInput = document.getElementById('body')

let note = (await loadNotes()).find((each) => each.id === noteId)
if (note === undefined && noteId === 'scratch') note = await updateNote('scratch', { title: 'Scratch' })

if (note === undefined) {
  titleInput.value = 'This note was deleted'
  titleInput.disabled = true
  bodyInput.disabled = true
} else {
  titleInput.value = note.title
  bodyInput.value = note.body
  // The title in the tab strip. null would put back the manifest's "Note".
  floti.surface.setTitle(note.title)
}

// Saved a moment after typing stops rather than on every key: each save is a
// request to the service, which may be on another computer.
let unsaved = {}
let timer = null
function save(changes) {
  floti.surface.keep() // an edited note stays, even if it was opened as the preview
  unsaved = { ...unsaved, ...changes }
  clearTimeout(timer)
  timer = setTimeout(() => {
    const sending = unsaved
    unsaved = {}
    void updateNote(noteId, sending)
  }, 400)
}

titleInput.addEventListener('input', () => {
  save({ title: titleInput.value })
  floti.surface.setTitle(titleInput.value.trim() === '' ? null : titleInput.value)
})
bodyInput.addEventListener('input', () => save({ body: bodyInput.value }))
```

How a tab behaves:

- **Restored on start.** Floti saves the plugin, tab name, parameters and title
  with its layout and reopens the tab when it starts. The page loads fresh, so
  build it from its parameters and the plugin's data, not from memory.
- **Closed when its plugin goes.** Turning the plugin off, removing it, or a
  reload that finds it broken closes its tabs. So does a reload after which the
  manifest no longer declares that tab. They do not come back by themselves.
- **Reloaded with the plugin.** When the plugin reloads, open tabs stay where
  they are and their pages load again.
- **Visible only in front.** A tab behind another in its pane is kept, hidden,
  with `floti.visible` false. Pause polling while it is hidden.

### Pages in one tab

A plugin that opens many tabs, such as a list, then an item, then another, can
keep them out of the pane's strip:

```json
"pageStrip": true
```

Its tabs then open as pages inside one tab of its own, named for the plugin,
with a strip of pages along its top, the way Floti's Browser tab holds its
pages. Nothing in the pages changes: `tabs` still declares them,
`floti.context.surface` is still `'tab'`, and the same calls drive them.

| Call or action | Without `pageStrip` | With `pageStrip` |
|---|---|---|
| `floti.tabs.open(tab, params)` | Opens a tab in the pane, or brings forward the one with the same parameters | Opens a page at the end of the plugin's strip, or brings forward the one with the same parameters. The plugin's tab comes to the front of its pane, and opens in the focused pane if it is not open. |
| `floti.tabs.open(tab, params, { preview: true })` | The tab shares the pane's one preview with Floti's files | The page is the plugin's own preview, and replaces only another of its pages |
| `floti.surface.setTitle(title)` | Names the tab in the pane's strip | Names the page in the plugin's strip |
| Closing | Closes the tab | Ctrl+W (Cmd+W on macOS) or the page's close button closes the page. Closing the last page closes the plugin's tab. |
| Reordering | Drag the tab | Drag the page, or Ctrl+Shift+Left and Right (Cmd+Shift on macOS) |
| Splitting, dragging between panes | Each tab on its own | The plugin's tab moves with all its pages |

- **Restored on start.** The pages are saved with the layout, inside the
  plugin's tab, and reopened as tabs are.
- **50 pages at most.** Opening one more closes the page opened longest ago
  that is not in front.
- **One page in front.** A page behind another in the strip is kept with its
  state, hidden, as a tab behind another is.

Without `pageStrip`, or with `false`, each tab is a tab of its own in the pane.

## Background page

`background` is the plugin's code with no surface. It starts when the plugin is
turned on (including when Floti starts) and runs until the plugin is turned
off, whether or not any of its panels or tabs are open. It is the place to
poll, to keep a badge or status item current, to answer commands, and to
answer the [tools a session calls](Plugin-Tools-for-Sessions).

It is an ES module, a `.js` or `.mjs` file, and `floti` is a global there as
it is in a page. Settings calls it the plugin's background page.

`background/main.js`:

```js
// The background module: running whenever the plugin is on, whether or not
// its panel or tabs are open, and whether or not a Floti window is. It keeps
// the badge and the status item current and answers the command with no tab.
import { deleteNote, loadNotes, onNotesChanged } from '../pages/notes.js'

async function refresh() {
  const count = (await loadNotes()).length
  await floti.badge.set(count)
  const settings = await floti.settings.get()
  await floti.status.set(
    settings.showCount === true
      ? { text: count === 1 ? '1 note' : `${count} notes`, tone: count > 0 ? 'accent' : 'neutral', tooltip: 'Notes board' }
      : null
  )
}

floti.on('command', async ({ id }) => {
  if (id !== 'tidy') return
  for (const note of await loadNotes()) {
    if (note.body.trim() === '') await deleteNote(note.id)
  }
  // The pages heard each deletion; this module does not hear its own.
  await refresh()
})

floti.on('settings', () => void refresh())
onNotesChanged(() => void refresh())
void refresh()
```

### Where it runs, and why

Floti's host, the part of Floti that runs your sessions, runs the module on
the plugin's computer, in an isolate of its own on a thread of its own. It
needs no window: it runs while no Floti window is open, and on a host on
another computer, including one with no desktop. That is what lets its tools
answer a session whatever the user has open.

The isolate has `floti`, `BroadcastChannel`, the timers, `console` and the
web's data types (`URL`, `Headers`, `TextEncoder`, `AbortController` and the
like), and nothing else:

- **No DOM.** There is no `window` or `document`, and it draws nothing.
- **No browser storage.** There is no `localStorage` or IndexedDB. Keep data
  in the plugin's service, as Notes board does, or have a page send it over a
  `BroadcastChannel`. See [Data and storage](Plugin-Data-and-Storage).
- **No way out of its own.** There is no global `fetch`, file system, socket
  or process: `floti.fetch` and `floti.exec` are its way out, held to the same
  manifest as a page's.
- **Its own files only.** `import` takes a path that starts `./` or `../` and
  stays inside the plugin folder. A bare name (`lodash`), `node:`, `npm:` or a
  URL is refused, so a background that uses packages is bundled into an ES
  module whose imports are relative.

Its `BroadcastChannel` reaches the plugin's pages wherever they are drawn, and
theirs reach it, which is how Notes board's background hears that the notes
changed. A version 1 background is an HTML page in a hidden window instead;
see [API versions](Plugin-API-Versions).

### What that means for you

- **Timers keep running at full rate**, whatever is on screen. Poll sparingly:
  once a minute is plenty for most APIs.
- **`floti.visible` is always false**, and the `theme`, `visibility` and
  `action` events never reach it. It hears `settings`, `secrets`, `command` and
  `sessions`.
- **Commands without a tab arrive here** when there is a background, and
  never at the panel.
- **Tools are answered here, and only here.** `floti.tools.handle` works in
  the background and throws in a panel or tab. See
  [Tools for sessions](Plugin-Tools-for-Sessions).
- **It cannot ask for a window.** `floti.open`, `floti.tabs.open`,
  `floti.secrets.request`, `floti.sessions.start` and `floti.sessions.list`
  reject with `unavailable`; it hears the sessions through the `sessions`
  event instead. A command that should open a tab declares `tab`, which is why
  Notes board's command without one deletes empty notes rather than opening a
  new note. The full list is in the
  [bridge reference](Plugin-Bridge-API#in-a-background-module).
- **Let its top level finish quickly.** The module counts as starting until
  its top level has run, a top-level `await` included, and a tool call waits
  at most 15 seconds for it. Register tool handlers first, and start slow work
  without awaiting it there.
- **A crash is final until Reload.** A module that throws as it starts, or
  uses more than 128 MB, is stopped, and Floti does not restart it, because a
  module that dies on start would otherwise restart forever. The plugin's
  Settings page says *Its background page stopped* with the reason, and
  **Reload** starts it again. Floti also removes the plugin's status item and
  badge, rather than keep showing what stopped code last said.

An exception thrown later, in a listener, a timer or a promise nobody awaits,
is not a crash: it is written to the plugin's log in Settings, and the module
keeps running.

## Status bar item

Any page, or the background, can put one line of text on Floti's status bar:

```js
await floti.status.set({ text: '3 failing', tone: 'danger', tooltip: 'Runs in the last hour' })
await floti.status.set(null) // takes it away
```

| Field | Rules |
|---|---|
| `text` | Required. 1-80 characters. Drawn at most 220px wide and cut off past that. |
| `tone` | Optional. `neutral` (the default), `accent`, `success`, `warn` or `danger`. |
| `tooltip` | Optional. Up to 300 characters. Without one, the tooltip is the plugin's name. |

- Pressing the item opens the plugin's rail panel, or its Settings page when
  it has no rail.
- **The item belongs to the plugin, not the page.** Any of its pages, and its
  background, can set it, and the last call wins. Closing the page that set it
  does not remove it.
- Floti clears it when the plugin reloads, is turned off, or its background
  crashes. Set it again when your code starts.
- Plugin items sit together on the status bar, in the order the plugins were
  added, before Floti's own items.

## Rail badge

A count on the plugin's rail button:

```js
await floti.badge.set(3)
await floti.badge.set(0) // 0 or null takes it away
```

The count is a whole number, 0 or more; anything else fails with `invalid`.
Past 99 it is drawn as `99+`. It is part of the button's accessible name
("Notes board, 3"). It is a count, never an alert, and it is drawn only on
the rail button, so a plugin without `rail` has nowhere to show one. Like the
status item, it belongs to the plugin and is cleared on reload, turning off,
and a background crash.

## Commands

Commands appear in the command palette, which Ctrl+Shift+P (Cmd+Shift+P on
macOS) opens from anywhere in Floti, including from inside a plugin page. Each
row shows the command's title, with the plugin's name and icon. Typing matches
both.

```json
"commands": [
  { "id": "tidy", "title": "Delete empty notes" },
  { "id": "scratch", "title": "Open the scratch note", "tab": "note" }
]
```

- **A command with `tab`** opens that tab with no parameters, under the
  manifest's title. Nothing reaches your code until the tab's page loads, and
  it sees `floti.context.params` as `{}`.
- **A command without `tab`** is delivered as the `command` event with
  `{ id }`. It goes to the background if the plugin has one. If not, Floti
  opens the rail panel and delivers it there, holding it until the panel's
  page has connected:

```js
floti.on('command', ({ id }) => {
  if (id === 'tidy') void tidy()
})
```

The manifest is refused if a command has no `tab` and the plugin has neither
a background nor a rail panel to receive it. Tabs never receive the `command`
event.

## Settings page

Floti draws a form for the plugin on its page in **Settings > Plugins**, from
the manifest's `settings`. You write no settings UI.

| `type` | Control | Saved when |
|---|---|---|
| `text` | A text field, with `placeholder` | Enter or leaving the field. Escape undoes the edit. Emptying it returns to the default. |
| `number` | A number field, kept between `min` and `max` | Enter or leaving the field. Emptying it returns to the default. |
| `toggle` | A checkbox | At once. |
| `select` | A menu of the `options` | At once. |
| `secret` | Whether the secret is stored, with **Add value** or **Change** | When the secret dialog is saved. |

Pages and the background read the values and hear changes:

```js
const values = await floti.settings.get() // { showCount: true }
floti.on('settings', (values) => apply(values))
```

`floti.settings.get()` returns every non-secret setting, with the default (or
`null`) for anything the user has not set. The `settings` event carries the
same object after the user changes one, and goes to every page of the plugin
that is running and to its background. A `secret` field is never in the
values; see [secrets](Plugin-Network-Secrets-and-Programs#secrets).

## Keyboard

Keys pressed in a plugin page go to that page, because focus is in the
page's own process. So that Floti's shortcuts still work from inside a plugin
(Ctrl+Shift+P, Ctrl+P, Ctrl+Tab and the rest), the bridge passes a key on to
Floti when:

- Ctrl, Alt or the Windows key (Cmd on macOS) is held, and the key is not just
  a modifier;
- it is not one of the page's editing keys: Ctrl+A, C, V, X, Y and Z (Cmd on
  macOS) are never passed on, with or without Shift;
- it is not an AltGr combination, which many keyboards use to type characters
  such as `@`, `{` and `\`, or on macOS a character typed with Option, such as
  Option+E for an accent;
- and none of the page's own handlers called `preventDefault()`. The bridge
  waits until they have all run.

Plain typing, Escape and unmodified function keys stay with the page.

To keep a shortcut for your page, handle it and call `preventDefault()`:

```js
document.addEventListener('keydown', (event) => {
  if ((event.ctrlKey || event.metaKey) && !event.shiftKey && event.key === 's') {
    event.preventDefault() // Floti never sees this one
    save()
  }
})
```

## See also

- Every field used here: [Manifest reference](Plugin-Manifest-Reference)
- Every call and event: [Bridge API](Plugin-Bridge-API)
- Where a plugin keeps its data: [Data and storage](Plugin-Data-and-Storage)
- Tools for Claude Code sessions, added to the same plugin:
  [Tools for sessions](Plugin-Tools-for-Sessions)
- Building the same thing with React and a bundler:
  [Styling and React](Plugin-Styling-and-React)
