# Plugin styling and React

A plugin can look like part of Floti without copying any of it. Floti injects
its own stylesheet of controls into every plugin page and keeps the page's
colours in step with the theme, live. This page covers that stylesheet, the
theme variables, Tailwind, the React hooks in the SDK, and a complete React
and TypeScript build that works with Floti.

## The injected stylesheet

Every HTML page Floti serves gets `<link rel="stylesheet" href="/__helm/helm.css">`
as the first thing in its `<head>`, before your own styles. It gives the page:

- **A base**: `body` with no margin, on the panel's own background
  (`--helm-surface`), in Floti's text colour and font at 13px, with
  `box-sizing: border-box` everywhere, the accent as the focus ring, themed
  scrollbars, and `<select>` menus drawn like Floti's.
- **Primitives**: classes for Floti's controls, listed [below](#the-primitives).
- **The theme** as CSS variables on `<html>`, rewritten in place when the user
  changes it.

Your page sits inside one of Floti's islands, so its `body` already is the
island. Do not draw a card, border or shadow around the whole page.

### Your CSS wins

All of Floti's rules are in a CSS layer named `helm`, so **any unlayered CSS in
your plugin beats them, whatever its specificity**. To restyle a primitive,
write ordinary CSS:

```css
.helm-button {
  height: 32px;
}
```

One side effect to know: author styles in any layer beat the browser's own,
so a primitive that sets `display` (`helm-button`, `helm-list`, `helm-row`,
`helm-bar`, `helm-empty` and others) ignores the `hidden` attribute. Add this
unlayered rule if you use `hidden`:

```css
[hidden] {
  display: none !important;
}
```

## The theme

The bridge writes the theme onto the page's `<html>` before your code runs and
again on every change, with no reload:

| On `<html>` | What it is |
|---|---|
| `--helm-bg` | The canvas between islands. |
| `--helm-surface` | An island: the page's own background. |
| `--helm-surface-raised` | Menus, popovers and anything lifted off the island. |
| `--helm-surface-sunken` | Wells: fields, code blocks. |
| `--helm-hover`, `--helm-active` | A row under the pointer, and pressed. |
| `--helm-border`, `--helm-border-strong` | Hairlines, and the stronger edge of controls. |
| `--helm-fg`, `--helm-fg-muted`, `--helm-fg-subtle` | Body text, secondary text, the quietest text. |
| `--helm-accent` | The accent, for 2px marks, outlines and focus. |
| `--helm-accent-fg` | A glyph punched out of a solid accent fill (checkboxes only). |
| `--helm-accent-soft`, `--helm-accent-soft-hover` | A soft accent fill for a selected row, and its hover. |
| `--helm-accent-text` | Text in the accent colour, readable on the surface. |
| `--helm-success`, `--helm-warn`, `--helm-danger` | Status colours. |
| `--helm-hue-<name>` | The eight hues of the [categorical palette](#the-categorical-palette): `blue`, `teal`, `green`, `amber`, `orange`, `red`, `pink` and `violet`. |
| `--helm-radius` | The user's corner radius setting, in pixels. |
| `--helm-radius-well` | One pixel rounder, for controls. |
| `--helm-row-y`, `--helm-line` | Row padding and line height, which follow the density setting. |
| `--helm-font-sans`, `--helm-font-mono` | Floti's two font stacks. |
| `data-theme="dark"` or `"light"` | The kind of theme on screen. |
| `class="dark"` | Present for a dark theme, for `dark:` styles. |
| `data-density="comfortable"` or `"compact"` | The density setting. |
| `color-scheme` | Set to the theme's kind, so native controls and scrollbars match. |

```css
.card {
  padding: 8px 12px;
  border: 1px solid var(--helm-border);
  border-radius: var(--helm-radius);
  background: var(--helm-surface-raised);
  color: var(--helm-fg-muted);
}

.card:hover {
  background: var(--helm-hover);
}
```

Use the variables, not colours of your own. Users run Floti's built-in themes
and [custom themes](Custom-Themes), and in one of the built-in dark themes the
canvas is lighter than the islands, so a plugin that hard-codes a palette or
assumes "lighter means raised" looks wrong somewhere.

### The categorical palette

The eight `--helm-hue-<name>` colours are for telling apart things of one kind
that have no order or status: projects, tags, the series of a chart. Never use
one for a status (that is `data-tone`), a selection or emphasis.

Store the hue's name (`"blue"`, typed as `PaletteHue`), never a colour value,
and draw it with `data-hue` on a primitive or with `var(--helm-hue-<name>)`.
That way it is the right shade in every theme, including the ones users write.
A hue is never a filled area, and never the only thing telling two items
apart: give them different names too.

```html
<span class="helm-tag" data-hue="blue">Website</span>
<span class="helm-dot" data-hue="orange"></span>
```

### Reading it from code

`floti.theme` holds the same values for code that needs them, such as drawing
on a canvas:

```js
function drawChart(canvas, values) {
  const { tokens } = floti.theme
  const context = canvas.getContext('2d')
  context.clearRect(0, 0, canvas.width, canvas.height)
  context.fillStyle = tokens.accent
  values.forEach((value, index) => context.fillRect(index * 12, canvas.height - value, 8, value))
}

floti.on('theme', () => drawChart(canvas, values))
```

`tokens` has every colour above by the same name, without the `--helm-`
prefix (`accent`, `fg-muted`, `hue-blue`). The `theme` event fires after the
variables have changed.

## The primitives

| Class | What it is |
|---|---|
| `helm-button` | A 28px button. `data-variant="primary"` is outlined in the accent (never filled), `"ghost"` has no border, `"danger"` is in the danger colour. |
| `helm-icon-button` | A 24px square icon button. `aria-pressed="true"` for a toggle that is on. An `<svg>` inside is sized for you. |
| `helm-input`, `helm-select`, `helm-textarea` | Fields in Floti's sunken well. `aria-invalid="true"` marks one wrong. |
| `helm-list`, `helm-row` | A list and its rows at the density's height. `aria-selected="true"` or `aria-current` marks the chosen row with the soft accent and a 2px bar. A `<button>` or `<a>` row fills the width. |
| `helm-chip` | A borderless count or status, carried by its colour. `data-tone="accent"`, `"success"`, `"warn"` or `"danger"`, or `data-hue="<name>"` for a palette hue. |
| `helm-state` | The one outlined pill: a single word that is a thing's whole status. Takes `data-tone`. |
| `helm-dot` | A 6px dot. Takes `data-tone`, or `data-hue`. |
| `helm-tag` | A hairline pill. `data-tone="accent"` for a kind. `data-hue="<name>"` makes a palette tag: the hue's tint behind its text, with no border. |
| `helm-bar` | A row of controls along the top of a page, with a hairline under it. |
| `helm-rule` | A divider that fades at its ends. Use it on an `<hr>`. |
| `helm-caps` | The small capitals label over a section. |
| `helm-meta` | Secondary text: a row's second line, a hint, a time. |
| `helm-mono` | Machine data: a path, a hash, a size. |
| `helm-empty` | An empty state, holding `helm-empty-icon`, `helm-empty-title`, `helm-empty-text` and `helm-empty-actions`. |

All of them together:

```html
<div class="helm-bar">
  <input class="helm-input" placeholder="Filter" aria-label="Filter" />
  <button type="button" class="helm-button" data-variant="primary">Run</button>
  <button type="button" class="helm-icon-button" aria-label="Refresh">
    <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M13 8a5 5 0 1 1-1.5-3.5M13 3v3h-3" /></svg>
  </button>
</div>

<p class="helm-caps">Recent runs</p>
<ul class="helm-list">
  <li>
    <button type="button" class="helm-row" aria-current="true">
      <span class="helm-dot" data-tone="danger"></span>
      <span>Build and test</span>
      <span class="helm-state" data-tone="danger">Failed</span>
    </button>
  </li>
  <li>
    <button type="button" class="helm-row">
      <span class="helm-dot" data-tone="success"></span>
      <span>Lint</span>
      <span class="helm-chip" data-tone="success">3 passed</span>
      <span class="helm-tag">main</span>
    </button>
  </li>
</ul>
<p class="helm-meta">Updated <span class="helm-mono">12:04:31</span></p>
<hr class="helm-rule" />

<div class="helm-empty">
  <div class="helm-empty-icon">
    <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="8" cy="8" r="5.5" /></svg>
  </div>
  <p class="helm-empty-title">No runs</p>
  <p class="helm-empty-text">Nothing has run on this branch yet.</p>
  <div class="helm-empty-actions">
    <button type="button" class="helm-button">Refresh</button>
  </div>
</div>
```

The primitives already follow Floti's design rules: the accent never fills an
area, there are no shadows, no text is heavier than medium (500) except the
small capitals of `helm-caps` (600), and machine data is in the mono font. If
you style your own controls, keep to the same.

### What the page's policy allows

- Inline `style="..."` attributes and `<style>` blocks work. Inline
  `<script>` does not.
- Fonts load from the plugin's own folder or `data:` only. To use a web font,
  ship the `.woff2` file in the plugin and declare it with `@font-face`.
- Images load from the plugin's own folder, `data:` or `blob:`. See
  [showing a remote image](Plugin-Network-Secrets-and-Programs#showing-a-remote-image).

## Tailwind

The primitives' layer is declared as `theme, base, helm, components,
utilities`, Tailwind's own layer names with `helm` slotted in. Because Floti's
stylesheet comes first, that order holds when your Tailwind CSS loads:

- Tailwind's reset (`base`) sits under the primitives, so it does not undo
  them.
- Tailwind's utilities sit over them, so `class="helm-button px-4"` gets the
  padding.

To give Tailwind Floti's colours, map them in your CSS. With Tailwind's Vite
plugin:

```css
@import 'tailwindcss';

/* Floti's theme as Tailwind colours, so `text-fg-muted` follows the theme. */
@theme inline {
  --color-bg: var(--helm-bg);
  --color-surface: var(--helm-surface);
  --color-surface-raised: var(--helm-surface-raised);
  --color-surface-sunken: var(--helm-surface-sunken);
  --color-hover: var(--helm-hover);
  --color-border: var(--helm-border);
  --color-border-strong: var(--helm-border-strong);
  --color-fg: var(--helm-fg);
  --color-fg-muted: var(--helm-fg-muted);
  --color-fg-subtle: var(--helm-fg-subtle);
  --color-accent: var(--helm-accent);
  --color-accent-soft: var(--helm-accent-soft);
  --color-accent-text: var(--helm-accent-text);
  --color-success: var(--helm-success);
  --color-warn: var(--helm-warn);
  --color-danger: var(--helm-danger);
  --color-hue-blue: var(--helm-hue-blue);
  --color-hue-teal: var(--helm-hue-teal);
  --color-hue-green: var(--helm-hue-green);
  --color-hue-amber: var(--helm-hue-amber);
  --color-hue-orange: var(--helm-hue-orange);
  --color-hue-red: var(--helm-hue-red);
  --color-hue-pink: var(--helm-hue-pink);
  --color-hue-violet: var(--helm-hue-violet);
  --radius-helm: var(--helm-radius);
  --font-mono: var(--helm-font-mono);
}

/* `dark:` follows Floti's theme rather than the system's. */
@custom-variant dark (&:where(.dark, .dark *));
```

```html
<p class="rounded-helm border border-border bg-surface-sunken px-2 py-1 font-mono text-fg-subtle">abc123</p>
<button type="button" class="helm-button px-4" data-variant="primary">Retry</button>
```

## React

`@floti-dev/plugin-sdk/react` has five hooks over the bridge, built on the SDK's
[stores](Plugin-Frameworks#the-stores): however many components use one, the
value is read once and listened for once. The hooks find whichever bridge the
page has, `window.floti` or a version 1 page's `window.helm`, so a component
that uses them works at either [API version](Plugin-API-Versions). React 18 or
later is an optional peer dependency of the SDK; nothing else in it needs
React. For Svelte, Vue and other frameworks, see [Frameworks](Plugin-Frameworks).

```tsx
import { useHelmEvent, useHelmSettings, useHelmTheme, useHelmVisible, useSecret } from '@floti-dev/plugin-sdk/react'
```

| Hook | Returns | Behaviour |
|---|---|---|
| `useHelmEvent(event, listener)` | nothing | Subscribes for the component's lifetime and always calls the latest `listener`, so you can pass an inline function. |
| `useHelmSettings()` | `Record<string, SettingValue> \| null` | `null` until the settings are read, then kept current by the `settings` event. |
| `useHelmTheme()` | `HelmTheme` | The theme, re-rendering when it changes. The CSS variables are already on the page; this is for code that needs the values. |
| `useHelmVisible()` | `boolean` | Whether the surface is on screen, re-rendering when it changes. Poll only while it is true. |
| `useSecret(key)` | `[state, request]` | `state` is `'ready'`, `'missing'`, or `null` until read, and follows the `secrets` event. `request()` opens Floti's secret dialog and updates `state` when it closes. |

```tsx
import { useEffect, useState, type JSX } from 'react'
import { useHelmEvent, useHelmSettings, useHelmVisible, useSecret } from '@floti-dev/plugin-sdk/react'

interface Run {
  id: string
  name: string
  status: string
}

export function Runs(): JSX.Element {
  const settings = useHelmSettings()
  const visible = useHelmVisible()
  const [token, requestToken] = useSecret('ci-token')
  const [runs, setRuns] = useState<Run[]>([])
  const [reads, setReads] = useState(0)

  useHelmEvent('action', ({ id }) => {
    if (id === 'refresh') setReads((count) => count + 1)
  })

  useEffect(() => {
    if (settings === null || token !== 'ready' || !visible) return undefined
    let live = true
    void floti
      .fetch(`${String(settings['server'])}/api/runs`, { headers: { authorization: 'Bearer {{ci-token}}' } })
      .then((response) => response.json() as Promise<Run[]>)
      .then((next) => {
        if (live) setRuns(next)
      })
    return () => {
      live = false
    }
  }, [settings, token, visible, reads])

  if (token === 'missing') {
    return (
      <div className="helm-empty">
        <p className="helm-empty-title">Add a token</p>
        <p className="helm-empty-text">Floti keeps it; this page never sees it.</p>
        <div className="helm-empty-actions">
          <button type="button" className="helm-button" data-variant="primary" onClick={() => void requestToken()}>
            Add token
          </button>
        </div>
      </div>
    )
  }
  return (
    <ul className="helm-list">
      {runs.map((run) => (
        <li key={run.id}>
          <button type="button" className="helm-row" onClick={() => void floti.tabs.open('run', { id: run.id }, { title: run.name })}>
            {run.name} <span className="helm-meta">{run.status}</span>
          </button>
        </li>
      ))}
    </ul>
  )
}
```

The hooks throw `window.floti and window.helm are both missing: this page is
not being served by Floti` when used anywhere else, such as a page opened
straight from disk or from a dev server in a browser. Plugin pages only run
inside Floti; build them and let Floti load the output.

## A React and TypeScript setup

A complete plugin with a React panel and tab, built by Vite into `dist/`.
These files build and pass `helm-plugin validate` as shown.

```
notes-board/
├── helm-plugin.json
├── icon.svg
├── package.json
├── tsconfig.json
├── vite.config.ts
├── src/
│   ├── notes.ts
│   ├── styles.css
│   ├── panels/main.html, main.tsx
│   └── tabs/note.html, note.tsx
└── dist/               what Floti loads, written by the build
```

### Install

Create `package.json`:

```json
{
  "name": "notes-board",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "vite build",
    "watch": "vite build --watch",
    "typecheck": "tsc --noEmit"
  }
}
```

Then install the tools and the SDK, with Node 22 or later:

```powershell
npm install --save-dev vite @vitejs/plugin-react react react-dom typescript @types/react @types/react-dom @floti-dev/plugin-sdk
```

### helm-plugin.json

The manifest names the built pages in `dist/`, never the sources.

```json
{
  "$schema": "./node_modules/@floti-dev/plugin-sdk/helm-plugin.schema.json",
  "apiVersion": 2,
  "id": "notes-board",
  "name": "Notes board",
  "version": "0.1.0",
  "icon": "icon.svg",
  "rail": { "title": "Notes board", "panel": "main" },
  "panels": {
    "main": {
      "title": "Notes",
      "entry": "dist/panels/main.html",
      "actions": [{ "id": "add", "title": "New note", "icon": "plus" }]
    }
  },
  "tabs": {
    "note": { "title": "Note", "entry": "dist/tabs/note.html" }
  },
  "settings": [
    { "key": "compact", "type": "toggle", "label": "Compact list", "default": false }
  ]
}
```

### vite.config.ts

```ts
import { fileURLToPath } from 'node:url'
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

const src = fileURLToPath(new URL('./src', import.meta.url))

export default defineConfig({
  root: src,
  // Relative asset URLs: Floti serves the folder at floti-plugin://<id>/.
  base: './',
  plugins: [react()],
  build: {
    outDir: fileURLToPath(new URL('./dist', import.meta.url)),
    emptyOutDir: true,
    rollupOptions: {
      input: {
        panel: `${src}/panels/main.html`,
        note: `${src}/tabs/note.html`
      }
    }
  }
})
```

Two lines matter for Floti:

- **`base: './'`** keeps every asset URL relative. Floti serves the plugin at
  `floti-plugin://<id>/`, and a root-relative `/assets/...` would point at the
  wrong place.
- **One `input` per page** the manifest names. `src/panels/main.html` is built
  to `dist/panels/main.html`, which is what the manifest points at.

Vite's production build puts no inline scripts in the HTML, which the plugin
policy requires. Do not use plugins that inject one.

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": ["ES2023", "DOM", "DOM.Iterable"],
    "jsx": "react-jsx",
    "strict": true,
    "noEmit": true,
    "skipLibCheck": true,
    "types": ["vite/client", "@floti-dev/plugin-sdk/global"]
  },
  "include": ["src"]
}
```

`@floti-dev/plugin-sdk/global` in `types` declares `window.floti` and the
global `floti` with their full types. It declares `window.helm` and `helm`
too, for version 1 pages, but a version 2 page only has `floti`.

This plugin has no background. A version 2 background module is not a page,
and its `floti` has types of its own, so keep it out of this `tsconfig.json`
and check it with a second one, as [API versions](Plugin-API-Versions#5-typescript)
shows.

### src/notes.ts

```ts
export interface Note {
  id: string
  title: string
  body: string
}

const KEY = 'notes'

/** Every page of the plugin hears this channel, wherever it is drawn. */
export const notesChannel = new BroadcastChannel('notes-board')

export function loadNotes(): Note[] {
  try {
    const parsed: unknown = JSON.parse(localStorage.getItem(KEY) ?? '[]')
    return Array.isArray(parsed) ? (parsed as Note[]) : []
  } catch {
    return []
  }
}

export function saveNotes(notes: Note[]): void {
  localStorage.setItem(KEY, JSON.stringify(notes))
  // The notes themselves, not a signal to read storage again: each computer
  // that draws the plugin keeps browser storage of its own.
  notesChannel.postMessage(notes)
}
```

See [Data and storage](Plugin-Data-and-Storage#messages-between-surfaces) for
what a message may carry and where it goes.

### src/styles.css

```css
/* Layout only: colours, type and controls come from Floti's primitives. */
.panel {
  display: flex;
  flex-direction: column;
  min-height: 100%;
}

.page {
  display: flex;
  flex-direction: column;
  gap: 12px;
  max-width: 720px;
  padding: 20px 24px;
}

.pad {
  margin: 0;
  padding: 8px 12px;
}

h1 {
  margin: 0;
  font-size: 17px;
  font-weight: 500;
}

.helm-list[data-compact='true'] .helm-row {
  padding-block: 2px;
}
```

### src/panels/main.html and main.tsx

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Notes</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="./main.tsx"></script>
  </body>
</html>
```

```tsx
import { StrictMode, useEffect, useState, type JSX } from 'react'
import { createRoot } from 'react-dom/client'
import { useHelmEvent, useHelmSettings, useHelmTheme, useHelmVisible } from '@floti-dev/plugin-sdk/react'
import { loadNotes, notesChannel, saveNotes, type Note } from '../notes'
import '../styles.css'

function Panel(): JSX.Element {
  const settings = useHelmSettings()
  const theme = useHelmTheme()
  const visible = useHelmVisible()
  const [notes, setNotes] = useState<Note[]>(loadNotes)

  // Another page of this plugin saved the notes.
  useEffect(() => {
    const apply = (event: MessageEvent<Note[]>): void => setNotes(event.data)
    notesChannel.addEventListener('message', apply)
    return () => notesChannel.removeEventListener('message', apply)
  }, [])

  // The + in the panel header.
  useHelmEvent('action', ({ id }) => {
    if (id !== 'add') return
    const note: Note = { id: crypto.randomUUID(), title: `Note ${notes.length + 1}`, body: '' }
    const next = [...notes, note]
    saveNotes(next)
    setNotes(next)
    void floti.tabs.open('note', { id: note.id }, { title: note.title })
  })

  const compact = settings?.['compact'] === true
  return (
    <main className="panel">
      <ul className="helm-list" data-compact={compact}>
        {notes.map((note) => (
          <li key={note.id}>
            <button
              type="button"
              className="helm-row"
              onClick={() => void floti.tabs.open('note', { id: note.id }, { title: note.title })}
            >
              {note.title}
            </button>
          </li>
        ))}
      </ul>
      <p className="helm-meta pad">
        {notes.length} notes, {theme.kind} theme, {visible ? 'on screen' : 'hidden'}
      </p>
    </main>
  )
}

const root = document.getElementById('root')
if (root !== null) {
  createRoot(root).render(
    <StrictMode>
      <Panel />
    </StrictMode>
  )
}
```

### src/tabs/note.html and note.tsx

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Note</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="./note.tsx"></script>
  </body>
</html>
```

```tsx
import { StrictMode, useEffect, useState, type JSX } from 'react'
import { createRoot } from 'react-dom/client'
import { loadNotes, saveNotes } from '../notes'
import '../styles.css'

function NoteTab(): JSX.Element {
  const id = floti.context.params['id']
  const [notes, setNotes] = useState(loadNotes)
  const note = notes.find((candidate) => candidate.id === id)

  // The tab strip shows the note's title rather than the manifest's "Note".
  useEffect(() => {
    if (note !== undefined) floti.surface.setTitle(note.title)
  }, [note])

  if (note === undefined) return <p className="helm-meta page">This note was deleted.</p>

  const update = (body: string): void => {
    const next = notes.map((candidate) => (candidate.id === note.id ? { ...candidate, body } : candidate))
    saveNotes(next)
    setNotes(next)
  }

  return (
    <main className="page">
      <h1>{note.title}</h1>
      <textarea
        className="helm-textarea"
        aria-label="Note"
        rows={12}
        value={note.body}
        onChange={(event) => update(event.target.value)}
      />
    </main>
  )
}

const root = document.getElementById('root')
if (root !== null) {
  createRoot(root).render(
    <StrictMode>
      <NoteTab />
    </StrictMode>
  )
}
```

### Build and run

```powershell
npm run typecheck
npm run build
npx helm-plugin validate
```

```
Notes board (notes-board): Floti would load it.
```

Add the folder in **Settings > Plugins**, then leave `npm run watch` running
while you work. Floti watches the folders the manifest's pages are in, under
`dist/`, and reloads the plugin once after each build. Editing `src/` does
nothing until the build writes `dist/`.

A module script's top-level variables are its own, so in TypeScript and
bundled code `const floti = ...` would not collide with the global the way it
does in a classic script. You do not need it anyway: with the global types,
`floti` is typed everywhere.

## TypeScript without a bundler

For plain JavaScript pages, the types still help in an editor. With the SDK
installed, add a `jsconfig.json` with the SDK's global types:

```json
{
  "compilerOptions": {
    "checkJs": true,
    "strict": false,
    "noEmit": true,
    "lib": ["ES2023", "DOM"],
    "types": ["@floti-dev/plugin-sdk/global"]
  },
  "include": ["pages"]
}
```

Your editor, or `npx tsc -p jsconfig.json`, then flags a wrong bridge call
such as `floti.badge.set('three')` or `floti.on('nope', ...)`. `checkJs` checks
the rest of your code too, so expect it to ask about things like
`document.getElementById` returning a plain `HTMLElement`.

`include` names only `pages`. A background module in `background/` is checked
apart from the pages, with `"lib": ["ES2023", "WebWorker"]` and
`"types": ["@floti-dev/plugin-sdk/background"]` in a config of its own.

The manifest's own type is `PluginManifest`, exported from `@floti-dev/plugin-sdk`
alongside every bridge type; see [Bridge API](Plugin-Bridge-API#typescript).
