# Plugin frameworks

A plugin page is a web page Floti serves, so any framework that builds one
works, or none. The SDK has helpers that keep Floti's state current in a page:
stores that work anywhere, and Vue composables and React hooks built on them.
Svelte needs nothing extra, because the stores already are Svelte stores.

| You use | Import from |
|---|---|
| Svelte | `@floti-dev/plugin-sdk/stores` |
| Vue | `@floti-dev/plugin-sdk/vue` |
| React | `@floti-dev/plugin-sdk/react`, see [Styling and React](Plugin-Styling-and-React#react) |
| Anything else, or no framework | `@floti-dev/plugin-sdk/stores` |

The helpers find whichever bridge the page has: `window.floti` in a version 2
page, `window.helm` in a version 1 page. Code that uses them is the same at
both [API versions](Plugin-API-Versions); only direct calls to the bridge are
written `floti.` or `helm.`.

## The stores

| Store | Value |
|---|---|
| `theme` | The current `HelmTheme`. The CSS variables are already on the page; this is for code that needs the values. |
| `visible` | Whether the surface is on screen. Poll only while it is true. |
| `settings` | Every setting's value: `null` until read, then kept current by the `settings` event. |
| `secret(key)` | A declared secret's state, `'ready'` or `'missing'`: `null` until read, then kept current by the `secrets` event. Its `request()` opens Floti's secret dialog and resolves with the state once it closes. The same key always gives the same store. |

A store's `subscribe(run)` calls `run` with the value at once and again on
every change, and returns the function that unsubscribes. `current` is the
value now, for code that reads it once.

```js
import { settings } from '@floti-dev/plugin-sdk/stores'

const stop = settings.subscribe((values) => {
  if (values !== null) render(values)
})
```

However many parts of a page subscribe, a store reads once and listens once.
When the last subscriber leaves, the store forgets the value, and the next one
starts again from `null`: nothing kept the old value current in between.

`command` and `action` are events, not state, so they have no store.
`floti.on(event, listener)` already returns the function that unsubscribes,
which is what every framework's cleanup takes.

The stores read nothing until something subscribes. Subscribing outside Floti,
such as on a page opened straight from disk or from a dev server in a
browser, throws `window.floti and window.helm are both missing: this page is
not being served by Floti`. Build the pages and let Floti load the output.

## The example

The two setups below build the same plugin: a panel listing notes, with a +
in its header that adds one, a **Compact list** setting, and a line saying
which theme is on and whether the panel is on screen. Each builds with Vite
into `dist/`, passes `helm-plugin validate`, and runs in Floti as shown.

```
svelte-notes/
├── helm-plugin.json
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

### helm-plugin.json

The manifest names the built page in `dist/`, never the source. The Vue
plugin's says `vue-notes` and `Vue notes` where this one says Svelte.

```json
{
  "$schema": "./node_modules/@floti-dev/plugin-sdk/helm-plugin.schema.json",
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

.pad {
  margin: 0;
  padding: 8px 12px;
}

.helm-list[data-compact='true'] .helm-row {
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
  // Relative asset URLs: Floti serves the folder at floti-plugin://<id>/.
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
  <ul class="helm-list" data-compact={$settings?.compact === true}>
    {#each notes as note (note.id)}
      <li><button type="button" class="helm-row">{note.title}</button></li>
    {/each}
  </ul>
  <p class="helm-meta pad">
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
  <button type="button" class="helm-button" onclick={() => token.request()}>Add token</button>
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
  // Relative asset URLs: Floti serves the folder at floti-plugin://<id>/.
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
import { useHelmEvent, useHelmSettings, useHelmTheme, useHelmVisible } from '@floti-dev/plugin-sdk/vue'
import { loadNotes, notesChannel, saveNotes } from '../notes.js'

const settings = useHelmSettings()
const theme = useHelmTheme()
const visible = useHelmVisible()
const notes = ref(loadNotes())

// Another page of this plugin saved the notes.
const apply = (event) => {
  notes.value = event.data
}
notesChannel.addEventListener('message', apply)
onBeforeUnmount(() => notesChannel.removeEventListener('message', apply))

// The + in the panel header.
useHelmEvent('action', ({ id }) => {
  if (id !== 'add') return
  notes.value = [...notes.value, { id: crypto.randomUUID(), title: `Note ${notes.value.length + 1}` }]
  saveNotes(notes.value)
})
</script>

<template>
  <main class="panel">
    <ul class="helm-list" :data-compact="settings?.compact === true">
      <li v-for="note in notes" :key="note.id">
        <button type="button" class="helm-row">{{ note.title }}</button>
      </li>
    </ul>
    <p class="helm-meta pad">
      {{ notes.length }} notes, {{ theme.kind }} theme, {{ visible ? 'on screen' : 'hidden' }}
    </p>
  </main>
</template>
```

| Composable | Returns | Behaviour |
|---|---|---|
| `useHelmEvent(event, listener)` | nothing | Calls `listener` on every `event` until the component unmounts. |
| `useHelmSettings()` | a ref of `Record<string, SettingValue> \| null` | `null` until the settings are read, then kept current. |
| `useHelmTheme()` | a ref of `HelmTheme` | The theme, kept current. |
| `useHelmVisible()` | a ref of `boolean` | Whether the surface is on screen. |
| `useSecret(key)` | `[state, request]` | `state` is a ref of `'ready'`, `'missing'`, or `null` until read. `request()` opens Floti's secret dialog. `key` may also be a ref or a getter, and the state follows it when it changes. |

Each subscription ends with the `setup()` or `effectScope()` it was made in.
Vue 3.3 or later is needed.

## Build and run

```powershell
npm run build
npx helm-plugin validate
```

```
Svelte notes (svelte-notes): Floti would load it.
```

Add the folder in **Settings > Plugins**, then leave `npm run watch` running
while you work. Floti reloads the plugin once after each build writes `dist/`.

## Other frameworks

Anything that builds static pages works the same way: relative asset URLs, one
built page for each page the manifest names, and no inline scripts, which the
plugin page's policy blocks. To keep a component current, subscribe to a store
when it appears and call what `subscribe` returned when it goes. Solid, Lit,
Preact and the rest need no SDK support beyond that.
