# Plugin styling and React

Floti injects a stylesheet of its controls into every plugin page and keeps
the page's colours in step with the theme. This page covers that stylesheet,
the theme variables, Tailwind, the SDK's React hooks, and a complete React and
TypeScript build.

## The injected stylesheet

Every HTML page Floti serves gets `<link rel="stylesheet" href="/__floti/floti.css">`
as the first thing in its `<head>`, before your own styles. It gives the page:

- **A base**: `body` with no margin, on the panel's own background
  (`--floti-surface`), in Floti's text colour and font at 13px, with
  `box-sizing: border-box` everywhere, the accent as the focus ring, themed
  scrollbars, and `<select>` menus drawn like Floti's.
- **Primitives**: classes for Floti's controls, listed [below](#the-primitives).
- **The theme** as CSS variables on `<html>`, rewritten in place when the user
  changes it.

Your page's `body` is already the island it sits in. Do not draw a card,
border or shadow around the whole page.

### Your CSS wins

All of Floti's rules are in a CSS layer named `floti`, so **any unlayered CSS in
your plugin beats them, whatever its specificity**. To restyle a primitive,
write ordinary CSS:

```css
.floti-button {
  height: 32px;
}
```

A primitive that sets `display` (`floti-button`, `floti-list`, `floti-row`,
`floti-bar`, `floti-empty` and others) ignores the `hidden` attribute. If you use
`hidden`, add this unlayered rule:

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
| `--floti-bg` | The canvas between islands. |
| `--floti-surface` | An island: the page's own background. |
| `--floti-surface-raised` | Menus, popovers and anything lifted off the island. |
| `--floti-surface-sunken` | Wells: fields, code blocks. |
| `--floti-hover`, `--floti-active` | A row under the pointer, and pressed. |
| `--floti-border`, `--floti-border-strong` | Hairlines, and the stronger edge of controls. |
| `--floti-fg`, `--floti-fg-muted`, `--floti-fg-subtle` | Body text, secondary text, the quietest text. |
| `--floti-accent` | The accent, for 2px marks, outlines and focus. |
| `--floti-accent-fg` | A glyph punched out of a solid accent fill (checkboxes only). |
| `--floti-accent-soft`, `--floti-accent-soft-hover` | A soft accent fill for a selected row, and its hover. |
| `--floti-accent-text` | Text in the accent colour, readable on the surface. |
| `--floti-success`, `--floti-warn`, `--floti-danger` | Status colours. |
| `--floti-hue-<name>` | The eight hues of the [categorical palette](#the-categorical-palette): `blue`, `teal`, `green`, `amber`, `orange`, `red`, `pink` and `violet`. |
| `--floti-radius` | The user's corner radius setting, in pixels. |
| `--floti-radius-well` | One pixel rounder, for controls. |
| `--floti-row-y`, `--floti-line` | Row padding and line height, which follow the density setting. |
| `--floti-font-sans`, `--floti-font-mono` | Floti's two font stacks. |
| `data-theme="dark"` or `"light"` | The kind of theme on screen. |
| `class="dark"` | Present for a dark theme, for `dark:` styles. |
| `data-density="comfortable"` or `"compact"` | The density setting. |
| `color-scheme` | Set to the theme's kind, so native controls and scrollbars match. |

```css
.card {
  padding: 8px 12px;
  border: 1px solid var(--floti-border);
  border-radius: var(--floti-radius);
  background: var(--floti-surface-raised);
  color: var(--floti-fg-muted);
}

.card:hover {
  background: var(--floti-hover);
}
```

Use the variables, not colours of your own, and do not assume lighter means
raised: one built-in dark theme has a canvas lighter than its islands.

### The categorical palette

The eight `--floti-hue-<name>` colours tell apart things of one kind with no
order or status: projects, tags, the series of a chart. Never use one for a
status (use `data-tone`), a selection or emphasis. Store the hue's name
(`"blue"`, typed as `PaletteHue`), never a colour value, and draw it with
`data-hue` on a primitive or with `var(--floti-hue-<name>)`. Never fill an area
with a hue, and never let a hue be the only thing telling two items apart.

```html
<span class="floti-tag" data-hue="blue">Website</span>
<span class="floti-dot" data-hue="orange"></span>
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

`tokens` has every colour above by the same name, without the `--floti-`
prefix (`accent`, `fg-muted`, `hue-blue`). The `theme` event fires after the
variables have changed.

## The primitives

| Class | What it is |
|---|---|
| `floti-button` | A 28px button. `data-variant="primary"` is outlined in the accent (never filled), `"ghost"` has no border, `"danger"` is in the danger colour. |
| `floti-icon-button` | A 24px square icon button. `aria-pressed="true"` for a toggle that is on. An `<svg>` inside is sized for you. |
| `floti-input`, `floti-select`, `floti-textarea` | Fields in Floti's sunken well. `aria-invalid="true"` marks one wrong. |
| `floti-list`, `floti-row` | A list and its rows at the density's height. `aria-selected="true"` or `aria-current` marks the chosen row with the soft accent and a 2px bar. A `<button>` or `<a>` row fills the width. |
| `floti-chip` | A borderless count or status, carried by its colour. `data-tone="accent"`, `"success"`, `"warn"` or `"danger"`, or `data-hue="<name>"` for a palette hue. |
| `floti-state` | The one outlined pill: a single word that is a thing's whole status. Takes `data-tone`. |
| `floti-dot` | A 6px dot. Takes `data-tone`, or `data-hue`. |
| `floti-tag` | A hairline pill. `data-tone="accent"` for a kind. `data-hue="<name>"` makes a palette tag: the hue's tint behind its text, with no border. |
| `floti-bar` | A row of controls along the top of a page, with a hairline under it. |
| `floti-rule` | A divider that fades at its ends. Use it on an `<hr>`. |
| `floti-caps` | The small capitals label over a section. |
| `floti-meta` | Secondary text: a row's second line, a hint, a time. |
| `floti-mono` | Machine data: a path, a hash, a size. |
| `floti-empty` | An empty state, holding `floti-empty-icon`, `floti-empty-title`, `floti-empty-text` and `floti-empty-actions`. |

All of them together:

```html
<div class="floti-bar">
  <input class="floti-input" placeholder="Filter" aria-label="Filter" />
  <button type="button" class="floti-button" data-variant="primary">Run</button>
  <button type="button" class="floti-icon-button" aria-label="Refresh">
    <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5"><path d="M13 8a5 5 0 1 1-1.5-3.5M13 3v3h-3" /></svg>
  </button>
</div>

<p class="floti-caps">Recent runs</p>
<ul class="floti-list">
  <li>
    <button type="button" class="floti-row" aria-current="true">
      <span class="floti-dot" data-tone="danger"></span>
      <span>Build and test</span>
      <span class="floti-state" data-tone="danger">Failed</span>
    </button>
  </li>
  <li>
    <button type="button" class="floti-row">
      <span class="floti-dot" data-tone="success"></span>
      <span>Lint</span>
      <span class="floti-chip" data-tone="success">3 passed</span>
      <span class="floti-tag">main</span>
    </button>
  </li>
</ul>
<p class="floti-meta">Updated <span class="floti-mono">12:04:31</span></p>
<hr class="floti-rule" />

<div class="floti-empty">
  <div class="floti-empty-icon">
    <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="8" cy="8" r="5.5" /></svg>
  </div>
  <p class="floti-empty-title">No runs</p>
  <p class="floti-empty-text">Nothing has run on this branch yet.</p>
  <div class="floti-empty-actions">
    <button type="button" class="floti-button">Refresh</button>
  </div>
</div>
```

If you style your own controls, keep to the primitives' rules: the accent
never fills an area, no shadows, no text heavier than 500 except `floti-caps`
(600), and machine data in the mono font.

### What the page's policy allows

- Inline `style="..."` attributes and `<style>` blocks work. Inline
  `<script>` does not.
- Fonts load from the plugin's own folder or `data:` only. To use a web font,
  ship the `.woff2` file in the plugin and declare it with `@font-face`.
- Images load from the plugin's own folder, `data:` or `blob:`. See
  [showing a remote image](Plugin-Network-Secrets-and-Programs#showing-a-remote-image).

## Tailwind

Floti's stylesheet declares its layers as `theme, base, floti, components,
utilities`. Tailwind's reset does not undo the primitives, and its utilities
override them: `class="floti-button px-4"` gets the padding.

To give Tailwind Floti's colours, map them in your CSS. With Tailwind's Vite
plugin:

```css
@import 'tailwindcss';

/* Floti's theme as Tailwind colours, so `text-fg-muted` follows the theme. */
@theme inline {
  --color-bg: var(--floti-bg);
  --color-surface: var(--floti-surface);
  --color-surface-raised: var(--floti-surface-raised);
  --color-surface-sunken: var(--floti-surface-sunken);
  --color-hover: var(--floti-hover);
  --color-border: var(--floti-border);
  --color-border-strong: var(--floti-border-strong);
  --color-fg: var(--floti-fg);
  --color-fg-muted: var(--floti-fg-muted);
  --color-fg-subtle: var(--floti-fg-subtle);
  --color-accent: var(--floti-accent);
  --color-accent-soft: var(--floti-accent-soft);
  --color-accent-text: var(--floti-accent-text);
  --color-success: var(--floti-success);
  --color-warn: var(--floti-warn);
  --color-danger: var(--floti-danger);
  --color-hue-blue: var(--floti-hue-blue);
  --color-hue-teal: var(--floti-hue-teal);
  --color-hue-green: var(--floti-hue-green);
  --color-hue-amber: var(--floti-hue-amber);
  --color-hue-orange: var(--floti-hue-orange);
  --color-hue-red: var(--floti-hue-red);
  --color-hue-pink: var(--floti-hue-pink);
  --color-hue-violet: var(--floti-hue-violet);
  --radius-floti: var(--floti-radius);
  --font-mono: var(--floti-font-mono);
}

/* `dark:` follows Floti's theme rather than the system's. */
@custom-variant dark (&:where(.dark, .dark *));
```

```html
<p class="rounded-floti border border-border bg-surface-sunken px-2 py-1 font-mono text-fg-subtle">abc123</p>
<button type="button" class="floti-button px-4" data-variant="primary">Retry</button>
```

## React

`@floti-dev/plugin-sdk/react` has five hooks over the bridge, built on the SDK's
[stores](Plugin-Frameworks#the-stores): however many components use one, it
reads and listens once. They need React 18 or later. For Svelte, Vue and other
frameworks, see [Frameworks](Plugin-Frameworks).

```tsx
import { useFlotiEvent, useFlotiSettings, useFlotiTheme, useFlotiVisible, useSecret } from '@floti-dev/plugin-sdk/react'
```

| Hook | Returns | Behaviour |
|---|---|---|
| `useFlotiEvent(event, listener)` | nothing | Subscribes for the component's lifetime and always calls the latest `listener`, so you can pass an inline function. |
| `useFlotiSettings()` | `Record<string, SettingValue> \| null` | `null` until the settings are read, then kept current by the `settings` event. |
| `useFlotiTheme()` | `FlotiTheme` | The theme, re-rendering when it changes. |
| `useFlotiVisible()` | `boolean` | Whether the surface is on screen, re-rendering when it changes. Poll only while it is true. |
| `useSecret(key)` | `[state, request]` | `state` is `'ready'`, `'missing'`, or `null` until read, and follows the `secrets` event. `request()` opens Floti's secret dialog and updates `state` when it closes. |

```tsx
import { useEffect, useState, type JSX } from 'react'
import { useFlotiEvent, useFlotiSettings, useFlotiVisible, useSecret } from '@floti-dev/plugin-sdk/react'

interface Run {
  id: string
  name: string
  status: string
}

export function Runs(): JSX.Element {
  const settings = useFlotiSettings()
  const visible = useFlotiVisible()
  const [token, requestToken] = useSecret('ci-token')
  const [runs, setRuns] = useState<Run[]>([])
  const [reads, setReads] = useState(0)

  useFlotiEvent('action', ({ id }) => {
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
      <div className="floti-empty">
        <p className="floti-empty-title">Add a token</p>
        <p className="floti-empty-text">Floti keeps it; this page never sees it.</p>
        <div className="floti-empty-actions">
          <button type="button" className="floti-button" data-variant="primary" onClick={() => void requestToken()}>
            Add token
          </button>
        </div>
      </div>
    )
  }
  return (
    <ul className="floti-list">
      {runs.map((run) => (
        <li key={run.id}>
          <button type="button" className="floti-row" onClick={() => void floti.tabs.open('run', { id: run.id }, { title: run.name })}>
            {run.name} <span className="floti-meta">{run.status}</span>
          </button>
        </li>
      ))}
    </ul>
  )
}
```

Outside Floti, such as on a page opened from disk or from a dev server, the
hooks throw `window.floti is missing: this page is not being
served by Floti`. Build the pages and let Floti load them.

## A React and TypeScript setup

A complete plugin with a React panel and tab, built by Vite into `dist/`.
These files build and pass `floti-plugin validate` as shown.

```
notes-board/
├── floti-plugin.json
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

### floti-plugin.json

The manifest names the built pages in `dist/`, never the sources.

```json
{
  "$schema": "./node_modules/@floti-dev/plugin-sdk/floti-plugin.schema.json",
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

- **`base: './'`** keeps every asset URL relative, which a plugin served at
  `floti-plugin://<id>/` needs.
- **One `input` per page** the manifest names: `src/panels/main.html` builds
  to `dist/panels/main.html`, where the manifest points.

Do not add Vite plugins that inject an inline script; the page's policy blocks
it.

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

`@floti-dev/plugin-sdk/global` in `types` types the global `floti`.

This plugin has no background. Check a background module with a `tsconfig.json`
of its own, apart from this one; see [Plugin surfaces](Plugin-Surfaces#bundling-and-type-checking-it).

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
  notesChannel.postMessage(notes)
}
```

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

.floti-list[data-compact='true'] .floti-row {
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
import { useFlotiEvent, useFlotiSettings, useFlotiTheme, useFlotiVisible } from '@floti-dev/plugin-sdk/react'
import { loadNotes, notesChannel, saveNotes, type Note } from '../notes'
import '../styles.css'

function Panel(): JSX.Element {
  const settings = useFlotiSettings()
  const theme = useFlotiTheme()
  const visible = useFlotiVisible()
  const [notes, setNotes] = useState<Note[]>(loadNotes)

  // Another page of this plugin saved the notes.
  useEffect(() => {
    const apply = (event: MessageEvent<Note[]>): void => setNotes(event.data)
    notesChannel.addEventListener('message', apply)
    return () => notesChannel.removeEventListener('message', apply)
  }, [])

  // The + in the panel header.
  useFlotiEvent('action', ({ id }) => {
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
      <ul className="floti-list" data-compact={compact}>
        {notes.map((note) => (
          <li key={note.id}>
            <button
              type="button"
              className="floti-row"
              onClick={() => void floti.tabs.open('note', { id: note.id }, { title: note.title })}
            >
              {note.title}
            </button>
          </li>
        ))}
      </ul>
      <p className="floti-meta pad">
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

  if (note === undefined) return <p className="floti-meta page">This note was deleted.</p>

  const update = (body: string): void => {
    const next = notes.map((candidate) => (candidate.id === note.id ? { ...candidate, body } : candidate))
    saveNotes(next)
    setNotes(next)
  }

  return (
    <main className="page">
      <h1>{note.title}</h1>
      <textarea
        className="floti-textarea"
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
npx floti-plugin validate
```

```
Notes board (notes-board): Floti would load it.
```

Add the folder in **Settings > Plugins**, then leave `npm run watch` running
while you work. Floti reloads the plugin once after each build writes `dist/`.

## TypeScript without a bundler

For plain JavaScript pages, add a `jsconfig.json` with the SDK's global types:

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
the rest of your code too.

Check a background module in `background/` with a config of its own, with
`"lib": ["ES2023", "WebWorker"]` and `"types": ["@floti-dev/plugin-sdk/background"]`.

The manifest's own type is `PluginManifest`, exported from `@floti-dev/plugin-sdk`
alongside every bridge type; see [Bridge API](Plugin-Bridge-API#typescript).
