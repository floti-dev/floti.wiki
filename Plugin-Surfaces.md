# Plugin surfaces

A surface is a place in Helm's window where a plugin shows up. Helm draws the
frame (the rail button, the panel header, the tab, the status bar item, the
palette row) and the plugin's page fills the body. That keeps a plugin looking
like part of Helm rather than a website inside it.

| Surface | Declared with | Driven from a page with |
|---|---|---|
| [Rail button and panel](#rail-button-and-panel) | `rail`, `panels` | `helm.on('action')` |
| [Tabs](#tabs) | `tabs`, and `pageStrip` for [pages in one tab](#pages-in-one-tab) | `helm.tabs.open`, `helm.surface.setTitle` |
| [Background page](#background-page) | `background` | everything |
| [Status bar item](#status-bar-item) | nothing | `helm.status.set` |
| [Rail badge](#rail-badge) | `rail` | `helm.badge.set` |
| [Commands](#commands) | `commands` | `helm.on('command')` |
| [Settings page](#settings-page) | `settings` | `helm.settings.get`, `helm.on('settings')` |

The examples on this page are one complete plugin, **Notes board**: notes in a
panel, a tab per note, a background page that keeps a count on the rail and
the status bar, two commands and a setting. It is plain HTML and JavaScript
with nothing to build. Put the files in a folder, add the folder in
**Settings > Plugins**, and it runs.

```
notes-board/
├── helm-plugin.json
├── icon.svg
└── pages/
    ├── notes.js          shared by every page
    ├── style.css
    ├── panel.html, panel.js
    ├── note.html, note.js
    └── background.html, background.js
```

## The manifest

```json
{
  "apiVersion": 1,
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
  "background": "pages/background.html",
  "commands": [
    { "id": "new-note", "title": "New note" },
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

Every page of a plugin is on the same origin, `helm-plugin://notes-board`, so
they share one `localStorage`, one IndexedDB and every `BroadcastChannel`.
That is how surfaces talk to each other. `pages/notes.js` is loaded by each
page:

```js
// Shared by every page. They are all on the plugin's own origin, so they share
// one localStorage, and a BroadcastChannel tells the others when it changes.
const NOTES_KEY = 'notes'
const notesChannel = new BroadcastChannel('notes')

function loadNotes() {
  try {
    const parsed = JSON.parse(localStorage.getItem(NOTES_KEY) ?? '[]')
    return Array.isArray(parsed) ? parsed : []
  } catch {
    return []
  }
}

function saveNotes(notes) {
  localStorage.setItem(NOTES_KEY, JSON.stringify(notes))
  notesChannel.postMessage('changed')
}

function addNote() {
  const note = { id: crypto.randomUUID(), title: `Note ${loadNotes().length + 1}`, body: '' }
  saveNotes([...loadNotes(), note])
  return note
}

/** Called when another page changed the notes. A page does not hear its own changes. */
function onNotesChanged(listener) {
  notesChannel.addEventListener('message', listener)
}
```

`pages/style.css` is layout only. Colours, type and controls come from the
stylesheet Helm injects (see [Styling and React](Plugin-Styling-and-React)):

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

The scripts are classic scripts that use the global `helm` directly. Do not
write `const helm = window.helm` at the top level of a classic script: Helm
defines `window.helm` so it cannot be redeclared, and that line stops the file
with a `SyntaxError`.

## Rail button and panel

`rail` puts a button on Helm's rail, in a group below Helm's own destinations.
Pressing it opens the panel it names in the sidebar; pressing it again puts
the sidebar away. The user can hide the button from the rail's right-click
menu like any of Helm's own.

The panel is Helm's sidebar with the plugin's page as its body. Helm draws its
header: the panel's `title`, then an icon button for each of its `actions` (up
to five, from Helm's own icon set). Pressing one sends the `action` event to
the panel's page.

`pages/panel.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Notes</title>
    <link rel="stylesheet" href="style.css" />
    <script src="notes.js" defer></script>
    <script src="panel.js" defer></script>
  </head>
  <body>
    <ul class="helm-list" id="list"></ul>
    <p class="helm-meta pad" id="empty">No notes yet. Press + to write one.</p>
  </body>
</html>
```

`pages/panel.js`:

```js
// The rail panel. `helm` is Helm's bridge, defined before this file runs.
const list = document.getElementById('list')
const empty = document.getElementById('empty')
let byTitle = false

function openNote(note) {
  void helm.tabs.open('note', { id: note.id }, { title: note.title })
}

function render() {
  const notes = loadNotes()
  if (byTitle) notes.sort((a, b) => a.title.localeCompare(b.title))
  list.replaceChildren(
    ...notes.map((note) => {
      const button = document.createElement('button')
      button.type = 'button'
      button.className = 'helm-row'
      button.textContent = note.title
      button.addEventListener('click', () => openNote(note))
      const row = document.createElement('li')
      row.append(button)
      return row
    })
  )
  empty.style.display = notes.length === 0 ? '' : 'none'
}

// The buttons Helm draws in the panel's header.
helm.on('action', ({ id }) => {
  if (id === 'add') {
    openNote(addNote())
    render()
  }
  if (id === 'sort') {
    byTitle = !byTitle
    render()
  }
})

onNotesChanged(render)
render()
```

How a panel behaves:

- **One panel on screen.** Helm shows the panel `rail.panel` names. Other
  panels in `panels` are validated and served but have nowhere to appear, so
  declare one.
- **It loads the first time it is shown** and then keeps running. When the
  sidebar switches to something else or is put away, the page is kept hidden
  with its state, `helm.visible` turns false and a `visibility` event fires.
  It ends when the plugin is turned off or removed, and restarts when the
  plugin reloads.
- **Actions reach the panel only.** If the page has not connected yet, Helm
  holds the event until it has.
- **The page fills the sidebar's body**, already on the panel's background
  colour. Give lists `class="helm-list"` and rows `class="helm-row"` and they
  look like Helm's own sidebars.

## Tabs

A tab is a page in one of Helm's panes. It splits, drags, maximises and moves
between panes like Helm's own tabs, keeping its page while it does, and it is
reopened when Helm starts again.

A plugin opens its tabs itself, from any of its pages:

```js
await helm.tabs.open('note', { id: note.id }, { title: note.title })
```

| Argument | What it is |
|---|---|
| `tab` | A key of `tabs`. Anything else fails with `not-declared`. |
| `params` | Optional. What this tab is about. Read on the page as `helm.context.params`. |
| `options.title` | Optional. 1-120 characters. The tab's title until its page sets one. |

**Parameters are the tab's identity.** The same tab with the same parameters
is one tab: opening it again brings it forward (and takes the new `title` if
you pass one). Other parameters open another tab. Key order does not matter.
Parameters name a thing; they are not the thing's data:

- At most 16 keys, each 1-64 letters, digits, dots, dashes or underscores.
- Values are strings of up to 512 characters, finite numbers, or `true`/`false`.

Anything else fails with `invalid`. Keep data in storage or fetch it, and pass
an id.

**The title** is the last one the tab was given, by the `title` option of
`tabs.open` or by its page calling `helm.surface.setTitle`, and the
manifest's `title` until either has. `setTitle(null)` puts back the
manifest's title. Helm saves the title with the layout, so a restored tab
shows it before its page has loaded. The strip shortens long titles; the full
title is in the tab's tooltip.

`pages/note.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Note</title>
    <link rel="stylesheet" href="style.css" />
    <script src="notes.js" defer></script>
    <script src="note.js" defer></script>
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
const noteId = typeof helm.context.params.id === 'string' ? helm.context.params.id : 'scratch'
const titleInput = document.getElementById('title')
const bodyInput = document.getElementById('body')

function current() {
  const found = loadNotes().find((note) => note.id === noteId)
  if (found !== undefined || noteId !== 'scratch') return found
  const scratch = { id: 'scratch', title: 'Scratch', body: '' }
  saveNotes([...loadNotes(), scratch])
  return scratch
}

function update(changes) {
  saveNotes(loadNotes().map((note) => (note.id === noteId ? { ...note, ...changes } : note)))
}

const note = current()
if (note === undefined) {
  titleInput.value = 'This note was deleted'
  titleInput.disabled = true
  bodyInput.disabled = true
} else {
  titleInput.value = note.title
  bodyInput.value = note.body
  // The title in the tab strip. null would put back the manifest's "Note".
  helm.surface.setTitle(note.title)
}

titleInput.addEventListener('input', () => {
  update({ title: titleInput.value })
  helm.surface.setTitle(titleInput.value.trim() === '' ? null : titleInput.value)
})
bodyInput.addEventListener('input', () => update({ body: bodyInput.value }))
```

How a tab behaves:

- **Restored on start.** Helm saves the plugin, tab name, parameters and title
  with its layout and reopens the tab when it starts. The page loads fresh, so
  build it from its parameters and storage, not from memory.
- **Closed when its plugin goes.** Turning the plugin off, removing it, or a
  reload that finds it broken closes its tabs. So does a reload after which the
  manifest no longer declares that tab. They do not come back by themselves.
- **Reloaded with the plugin.** When the plugin reloads, open tabs stay where
  they are and their pages load again.
- **Visible only in front.** A tab behind another in its pane is kept, hidden,
  with `helm.visible` false. Pause polling while it is hidden.

### Pages in one tab

A plugin that opens many tabs, such as a list, then an item, then another, can
keep them out of the pane's strip:

```json
"pageStrip": true
```

Its tabs then open as pages inside one tab of its own, named for the plugin,
with a strip of pages along its top, the way Helm's Browser tab holds its
pages. Nothing in the pages changes: `tabs` still declares them,
`helm.context.surface` is still `'tab'`, and the same calls drive them.

| Call or action | Without `pageStrip` | With `pageStrip` |
|---|---|---|
| `helm.tabs.open(tab, params)` | Opens a tab in the pane, or brings forward the one with the same parameters | Opens a page at the end of the plugin's strip, or brings forward the one with the same parameters. The plugin's tab comes to the front of its pane, and opens in the focused pane if it is not open. |
| `helm.surface.setTitle(title)` | Names the tab in the pane's strip | Names the page in the plugin's strip |
| Closing | Closes the tab | Ctrl+W or the page's close button closes the page. Closing the last page closes the plugin's tab. |
| Reordering | Drag the tab | Drag the page, or Ctrl+Shift+Left and Right |
| Splitting, dragging between panes | Each tab on its own | The plugin's tab moves with all its pages |

- **Restored on start.** The pages are saved with the layout, inside the
  plugin's tab, and reopened as tabs are.
- **50 pages at most.** Opening one more closes the page opened longest ago
  that is not in front.
- **One page in front.** A page behind another in the strip is kept with its
  state, hidden, as a tab behind another is.

Without `pageStrip`, or with `false`, each tab is a tab of its own in the pane.
Needs Helm 2.3.0 or later; an older Helm warns that `pageStrip` is not a
manifest field and opens each tab as its own.

## Background page

`background` is a page with no surface. It starts when the plugin is turned on
(including when Helm starts) and runs until the plugin is turned off, whether
or not any of its panels or tabs are open. It is the place to poll, to keep a
badge or status item current, to answer commands, and to answer the
[tools a session calls](Plugin-Tools-for-Sessions).

`pages/background.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Notes board background</title>
    <script src="notes.js" defer></script>
    <script src="background.js" defer></script>
  </head>
  <body></body>
</html>
```

`pages/background.js`:

```js
// The background page: running whenever the plugin is on, whether or not its
// panel or tabs are open. It keeps the badge and status item current and
// answers the command that has no tab.
async function refresh() {
  const count = loadNotes().length
  await helm.badge.set(count)
  const settings = await helm.settings.get()
  await helm.status.set(
    settings.showCount === true
      ? { text: `${count} notes`, tone: count > 0 ? 'accent' : 'neutral', tooltip: 'Notes board' }
      : null
  )
}

helm.on('command', async ({ id }) => {
  if (id !== 'new-note') return
  const note = addNote()
  await refresh()
  await helm.tabs.open('note', { id: note.id }, { title: note.title })
})

helm.on('settings', () => void refresh())
onNotesChanged(() => void refresh())
void refresh()
```

### Where it runs, and why

Every plugin's background page runs in one hidden window, as an iframe on the
plugin's origin inside a small page of Helm's own. Helm opens that window only
while some enabled plugin has a background page.

It is an iframe rather than a window of its own because Chromium partitions a
frame's storage by the top-level site it is in. The panels and tabs are frames
inside Helm's main window. A background page loaded as a window of its own
would be a different top-level site, with a separate `localStorage`, IndexedDB
and `BroadcastChannel` namespace. As a frame inside a Helm page, it shares all
three with the plugin's panels and tabs, which is what makes the shared code
above work.

### What that means for you

- **Timers keep running at full rate**, even while Helm is minimised. Poll
  sparingly: once a minute is plenty for most APIs.
- **`helm.visible` is always false** and no `visibility` event fires.
- **Keys never reach it**, because nothing on it can have focus.
- **Commands without a tab arrive here** when there is a background page, and
  never at the panel.
- **Tools are answered here, and only here.** `helm.tools.handle` works in the
  background page and throws in a panel or tab. See
  [Tools for sessions](Plugin-Tools-for-Sessions).
- **It can do everything a page can**: fetch, run programs, open tabs, and ask
  for a secret (the dialog opens in Helm's window).
- **A crash is final until Reload.** If the page fails to load or its process
  ends, Helm does not restart it, because a page that dies on start would
  otherwise restart forever. The plugin's Settings page says *Its background
  page stopped* with the reason, and **Reload** starts it again. Helm also
  removes the plugin's status item and badge, rather than keep showing what a
  stopped page last said.

An exception thrown in your script is not a crash: the page keeps running,
and Helm does not see the error.

## Status bar item

Any page can put one line of text on Helm's status bar:

```js
await helm.status.set({ text: '3 failing', tone: 'danger', tooltip: 'Runs in the last hour' })
await helm.status.set(null) // takes it away
```

| Field | Rules |
|---|---|
| `text` | Required. 1-80 characters. Drawn at most 220px wide and cut off past that. |
| `tone` | Optional. `neutral` (the default), `accent`, `success`, `warn` or `danger`. |
| `tooltip` | Optional. Up to 300 characters. Without one, the tooltip is the plugin's name. |

- Pressing the item opens the plugin's rail panel, or its Settings page when
  it has no rail.
- **The item belongs to the plugin, not the page.** Any of its pages can set
  it, and the last call wins. Closing the page that set it does not remove it.
- Helm clears it when the plugin reloads, is turned off, or its background
  page crashes. Set it again when your page starts.
- Plugin items sit together on the status bar, in the order the plugins were
  added, before Helm's own items.

## Rail badge

A count on the plugin's rail button:

```js
await helm.badge.set(3)
await helm.badge.set(0) // 0 or null takes it away
```

The count is a whole number, 0 or more; anything else fails with `invalid`.
Past 99 it is drawn as `99+`. It is part of the button's accessible name
("Notes board, 3"). It is a count, never an alert, and it is drawn only on
the rail button, so a plugin without `rail` has nowhere to show one. Like the
status item, it belongs to the plugin and is cleared on reload, turning off,
and a background crash.

## Commands

Commands appear in the command palette, which Ctrl+Shift+P opens from
anywhere in Helm, including from inside a plugin page. Each row shows the
command's title, with the plugin's name and icon. Typing matches both.

```json
"commands": [
  { "id": "new-note", "title": "New note" },
  { "id": "scratch", "title": "Open the scratch note", "tab": "note" }
]
```

- **A command with `tab`** opens that tab with no parameters, under the
  manifest's title. Nothing reaches your code until the tab's page loads, and
  it sees `helm.context.params` as `{}`.
- **A command without `tab`** is delivered as the `command` event with
  `{ id }`. It goes to the background page if the plugin has one. If not, Helm
  opens the rail panel and delivers it there, holding it until the panel's
  page has connected:

```js
helm.on('command', ({ id }) => {
  if (id === 'new-note') openNote(addNote())
})
```

The manifest is refused if a command has no `tab` and the plugin has neither
a background page nor a rail panel to receive it. Tabs never receive the
`command` event.

## Settings page

Helm draws a form for the plugin on its page in **Settings > Plugins**, from
the manifest's `settings`. You write no settings UI.

| `type` | Control | Saved when |
|---|---|---|
| `text` | A text field, with `placeholder` | Enter or leaving the field. Escape undoes the edit. Emptying it returns to the default. |
| `number` | A number field, kept between `min` and `max` | Enter or leaving the field. Emptying it returns to the default. |
| `toggle` | A checkbox | At once. |
| `select` | A menu of the `options` | At once. |
| `secret` | Whether the secret is stored, with **Add value** or **Change** | When the secret dialog is saved. |

Pages read the values and hear changes:

```js
const values = await helm.settings.get() // { showCount: true }
helm.on('settings', (values) => apply(values))
```

`helm.settings.get()` returns every non-secret setting, with the default (or
`null`) for anything the user has not set. The `settings` event carries the
same object after the user changes one, and goes to every page of the plugin
that is running: panel, tabs and background page. A `secret` field is never
in the values; see [secrets](Plugin-Network-Secrets-and-Programs#secrets).

## Keyboard

Keys pressed in a plugin page go to that page, because focus is in the
page's own process. So that Helm's shortcuts still work from inside a plugin
(Ctrl+Shift+P, Ctrl+P, Ctrl+Tab and the rest), the bridge passes a key on to
Helm when:

- Ctrl, Alt or the Windows key is held, and the key is not just a modifier;
- it is not one of the page's editing keys: Ctrl+A, C, V, X, Y and Z are never
  passed on, with or without Shift;
- it is not an AltGr combination, which many keyboards use to type characters
  such as `@`, `{` and `\`;
- and none of the page's own handlers called `preventDefault()`. The bridge
  waits until they have all run.

Plain typing, Escape and unmodified function keys stay with the page.

To keep a shortcut for your page, handle it and call `preventDefault()`:

```js
document.addEventListener('keydown', (event) => {
  if (event.ctrlKey && !event.shiftKey && event.key === 's') {
    event.preventDefault() // Helm never sees this one
    save()
  }
})
```

Background pages forward nothing.

## See also

- Every field used here: [Manifest reference](Plugin-Manifest-Reference)
- Every call and event: [Bridge API](Plugin-Bridge-API)
- Tools for Claude Code sessions, added to the same plugin:
  [Tools for sessions](Plugin-Tools-for-Sessions)
- Building the same thing with React and a bundler:
  [Styling and React](Plugin-Styling-and-React)
