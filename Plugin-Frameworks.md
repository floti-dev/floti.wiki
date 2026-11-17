# Plugin frameworks

Any framework that builds a web page works for a plugin page, or none. The
SDK's helpers keep Floti's state current in a page: stores that work anywhere,
and Vue composables and React hooks built on them. Svelte uses the stores as
they are.

| You use | Import from |
|---|---|
| Svelte | `@floti-dev/plugin-sdk/stores` |
| Vue | `@floti-dev/plugin-sdk/vue` |
| React | `@floti-dev/plugin-sdk/react`, see [Styling and React](Plugin-Styling-and-React#react) |
| Anything else, or no framework | `@floti-dev/plugin-sdk/stores` |

## The stores

| Store | Value |
|---|---|
| `theme` | The current `FlotiTheme`, for code that needs the values. |
| `visible` | Whether the surface is on screen. Poll only while it is true. |
| `settings` | Every setting's value: `null` until read, then kept current by the `settings` event. |
| `secret(key)` | A declared secret's state, `'ready'` or `'missing'`: `null` until read, then kept current by the `secrets` event. Its `request()` opens Floti's secret dialog and resolves with the state once it closes. |

A store's `subscribe(run)` calls `run` with the value at once and again on
every change, and returns the function that unsubscribes. `current` is the
value now, for code that reads it once.

```js
import { settings } from '@floti-dev/plugin-sdk/stores'

const stop = settings.subscribe((values) => {
  if (values !== null) render(values)
})
```

A store reads and listens once, however many parts of a page subscribe. When
the last subscriber leaves, it forgets the value, and the next subscriber
starts again from `null`.

`command` and `action` are events, so they have no store: use
`floti.on(event, listener)`, which returns the function that unsubscribes.

Subscribing outside Floti, such as on a page opened from disk or from a dev
server, throws `window.floti is missing: this page is not being
served by Floti`. Build the pages and let Floti load them.

## The example

The two setups below build the same plugin: a panel listing notes, with a +
in its header that adds one, a **Compact list** setting, and a line saying
which theme is on and whether the panel is on screen. Each builds with Vite
into `dist/` and passes `floti-plugin validate`.

```
svelte-notes/
├── floti-plugin.json
├── icon.svg
├── package.json
├── vite.config.js
├── src/
│   ├── notes.js
│   ├── styles.css
│   └── panels/main.html, main.js, Panel.svelte
└── dist/               what Floti loads, written by the build
```

The Vue plugin is the same folder with `Panel.vue` in place of
`Panel.svelte`. These files are the same in both.

### package.json

```json
{
  "name": "svelte-notes",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "vite build",
    "watch": "vite build --watch"
  }
}
```

### floti-plugin.json

The manifest names the built page in `dist/`, never the source. The Vue
plugin's says `vue-notes` and `Vue notes` where this one says Svelte.

```json
{
  "$schema": "./node_modules/@floti-dev/plugin-sdk/floti-plugin.schema.json",
  "apiVersion": 2,
  "id": "svelte-notes",
  "name": "Svelte notes",
  "version": "0.1.0",
  "icon": "icon.svg",
  "rail": { "title": "Svelte notes", "panel": "main" },
  "panels": {
    "main": {
      "title": "Notes",
      "entry": "dist/panels/main.html",
      "actions": [{ "id": "add", "title": "New note", "icon": "plus" }]
    }
  },
  "settings": [
    { "key": "compact", "type": "toggle", "label": "Compact list", "default": false }
  ]
}
```

### src/notes.js

```js
const KEY = 'notes'

/** Every page of the plugin hears this channel, wherever it is drawn. */
export const notesChannel = new BroadcastChannel('notes')

export function loadNotes() {
  try {
    const parsed = JSON.parse(localStorage.getItem(KEY) ?? '[]')
    return Array.isArray(parsed) ? parsed : []
  } catch {
    return []
  }
}

export function saveNotes(notes) {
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

.pad {
  margin: 0;
  padding: 8px 12px;
}

.floti-list[data-compact='true'] .floti-row {
  padding-block: 2px;
}
```

### src/panels/main.html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Notes</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="./main.js"></script>
  </body>
</html>
```

## Svelte

Install the tools and the SDK, with Node 22 or later:

```powershell
npm install --save-dev vite @sveltejs/vite-plugin-svelte svelte @floti-dev/plugin-sdk
```

### vite.config.js

```js
import { fileURLToPath } from 'node:url'
import { svelte } from '@sveltejs/vite-plugin-svelte'
import { defineConfig } from 'vite'

const src = fileURLToPath(new URL('./src', import.meta.url))

export default defineConfig({
  root: src,
  base: './',
  plugins: [svelte()],
  build: {
    outDir: fileURLToPath(new URL('./dist', import.meta.url)),
    emptyOutDir: true,
    rollupOptions: {
      input: { panel: `${src}/panels/main.html` }
    }
  }
})
```

**`base: './'`** and **one `input` per page** are what Floti needs from any
Vite setup; [the React setup](Plugin-Styling-and-React#viteconfigts) says why.

### src/panels/main.js

```js
import { mount } from 'svelte'
import Panel from './Panel.svelte'
import '../styles.css'

mount(Panel, { target: document.getElementById('root') })
```

### src/panels/Panel.svelte

The stores are read with `$`, as any Svelte store is:

```svelte
<script>
  import { onMount } from 'svelte'
  import { settings, theme, visible } from '@floti-dev/plugin-sdk/stores'
  import { loadNotes, notesChannel, saveNotes } from '../notes.js'

  let notes = $state(loadNotes())

  onMount(() => {
    // Another page of this plugin saved the notes.
    const apply = (event) => (notes = event.data)
    notesChannel.addEventListener('message', apply)

    // The + in the panel header.
    const off = floti.on('action', ({ id }) => {
      if (id !== 'add') return
      notes = [...notes, { id: crypto.randomUUID(), title: `Note ${notes.length + 1}` }]
      saveNotes(notes)
    })

    return () => {
      notesChannel.removeEventListener('message', apply)
      off()
    }
  })
</script>

<main class="panel">
  <ul class="floti-list" data-compact={$settings?.compact === true}>
    {#each notes as note (note.id)}
      <li><button type="button" class="floti-row">{note.title}</button></li>
    {/each}
  </ul>
  <p class="floti-meta pad">
    {notes.length} notes, {$theme.kind} theme, {$visible ? 'on screen' : 'hidden'}
  </p>
</main>
```

A secret works the same way. `secret(key)` is a store, and `request()` is on
it:

```svelte
<script>
  import { secret } from '@floti-dev/plugin-sdk/stores'

  const token = secret('ci-token')
</script>

{#if $token === 'missing'}
  <button type="button" class="floti-button" onclick={() => token.request()}>Add token</button>
{/if}
```

`get` and `derived` from `svelte/store` take the stores too, and in a
`.svelte.js` module `fromStore(settings).current` reads one as state.

## Vue

Install the tools and the SDK, with Node 22 or later:

```powershell
npm install --save-dev vite @vitejs/plugin-vue vue @floti-dev/plugin-sdk
```

### vite.config.js

The Svelte one with Vue's plugin:

```js
import { fileURLToPath } from 'node:url'
import vue from '@vitejs/plugin-vue'
import { defineConfig } from 'vite'

const src = fileURLToPath(new URL('./src', import.meta.url))

export default defineConfig({
  root: src,
  base: './',
  plugins: [vue()],
  build: {
    outDir: fileURLToPath(new URL('./dist', import.meta.url)),
    emptyOutDir: true,
    rollupOptions: {
      input: { panel: `${src}/panels/main.html` }
    }
  }
})
```

### src/panels/main.js

```js
import { createApp } from 'vue'
import Panel from './Panel.vue'
import '../styles.css'

createApp(Panel).mount('#root')
```

### src/panels/Panel.vue

```vue
<script setup>
import { onBeforeUnmount, ref } from 'vue'
import { useFlotiEvent, useFlotiSettings, useFlotiTheme, useFlotiVisible } from '@floti-dev/plugin-sdk/vue'
import { loadNotes, notesChannel, saveNotes } from '../notes.js'

const settings = useFlotiSettings()
const theme = useFlotiTheme()
const visible = useFlotiVisible()
const notes = ref(loadNotes())

// Another page of this plugin saved the notes.
const apply = (event) => {
  notes.value = event.data
}
notesChannel.addEventListener('message', apply)
onBeforeUnmount(() => notesChannel.removeEventListener('message', apply))

// The + in the panel header.
useFlotiEvent('action', ({ id }) => {
  if (id !== 'add') return
  notes.value = [...notes.value, { id: crypto.randomUUID(), title: `Note ${notes.value.length + 1}` }]
  saveNotes(notes.value)
})
</script>

<template>
  <main class="panel">
    <ul class="floti-list" :data-compact="settings?.compact === true">
      <li v-for="note in notes" :key="note.id">
        <button type="button" class="floti-row">{{ note.title }}</button>
      </li>
    </ul>
    <p class="floti-meta pad">
      {{ notes.length }} notes, {{ theme.kind }} theme, {{ visible ? 'on screen' : 'hidden' }}
    </p>
  </main>
</template>
```

| Composable | Returns | Behaviour |
|---|---|---|
| `useFlotiEvent(event, listener)` | nothing | Calls `listener` on every `event` until the component unmounts. |
| `useFlotiSettings()` | a ref of `Record<string, SettingValue> \| null` | `null` until the settings are read, then kept current. |
| `useFlotiTheme()` | a ref of `FlotiTheme` | The theme, kept current. |
| `useFlotiVisible()` | a ref of `boolean` | Whether the surface is on screen. |
| `useSecret(key)` | `[state, request]` | `state` is a ref of `'ready'`, `'missing'`, or `null` until read. `request()` opens Floti's secret dialog. `key` may also be a ref or a getter, and the state follows it when it changes. |

Each subscription ends with the `setup()` or `effectScope()` it was made in.
Vue 3.3 or later is needed.

## Build and run

```powershell
npm run build
npx floti-plugin validate
```

```
Svelte notes (svelte-notes): Floti would load it.
```

Add the folder in **Settings > Plugins**, then leave `npm run watch` running
while you work. Floti reloads the plugin once after each build writes `dist/`.

## Other frameworks

Anything that builds static pages works the same way: relative asset URLs, one
built page for each page the manifest names, and no inline scripts. To keep a
component current, subscribe to a store when it appears and call what
`subscribe` returned when it goes.
