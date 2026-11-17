# Plugin API versions

`apiVersion` in `helm-plugin.json` says which version of the plugin API the
plugin was written against. Floti speaks versions 1 and 2, and plugins of
both versions load side by side. `helm-plugin create` writes version 2, and
every other page on this wiki is written for it.

```json
"apiVersion": 2
```

## What the version decides

| | Version 2 | Version 1 |
|---|---|---|
| A page's bridge | `window.floti` | `window.helm` |
| A page's origin | `floti-plugin://<id>/` | `helm-plugin://<id>/` |
| `background` | A `.js` or `.mjs` ES module | An `.html` page |
| Where the background runs | In an isolate of its own, run by Floti's host on the plugin's computer, with no window | In a hidden window of the Floti app, as a page on the plugin's origin |
| Tools for sessions | Answered by the background module, with no Floti window open, on any host | Answered by the background page, while the Floti app is open |
| TypeScript, pages | `FlotiBridge`, from `@floti-dev/plugin-sdk/global` | `HelmBridge`, from the same reference |
| TypeScript, background | `FlotiBackground`, from `@floti-dev/plugin-sdk/background` | A page, typed as the other pages are |

The bridge has the same calls at both versions: `floti.fetch` at version 2 is
`helm.fetch` at version 1, `floti.tabs.open` is `helm.tabs.open`, and so on.
A page gets one bridge or the other, never both. `floti.apiVersion` is `2` and
`helm.apiVersion` is `1`.

Every manifest field other than `background` reads the same at both versions.
These names stay as they are at version 2 too:

- the manifest's file name, `helm-plugin.json`, and the SDK's command,
  `helm-plugin`;
- the tool server, `floti-plugin-<id>`, and tool names,
  `mcp__floti-plugin-<id>__<tool>`, 64 characters at most;
- the service's `HELM_SERVICE_PORT`, `HELM_SERVICE_TOKEN` and
  `HELM_PLUGIN_ID`, and the `Helm-Service-Token` header on its requests;
- the stylesheet's `helm-` classes and `--helm-` variables, and the `__helm/`
  path where Floti serves its runtime;
- the SDK's stores and its React and Vue helpers (`useHelmSettings` and the
  rest), which find whichever bridge the page has.

## The version 2 background

At version 2 the background is a module, not a page. Floti's host runs it on
the plugin's computer from the moment the plugin is turned on until it is
turned off, whether or not any of its pages are on screen, and whether or not
a Floti window is attached.

```json
"background": "background/main.js"
```

```js
// background/main.js: floti is a global here, as in a page.
void floti.status.set({ text: 'Watching' })
floti.on('command', ({ id }) => {
  if (id === 'sync') void sync()
})
```

### What it has

- `floti`, with `fetch` (to `network` and the plugin's service), `exec`,
  `status.set`, `badge.set`, `settings.get`, `secrets.state` and
  `tools.handle`, and `on` for the `settings`, `secrets`, `command` and
  `sessions` events. `floti.context.surface` is `background` and
  `floti.visible` is always false.
- `BroadcastChannel`, which reaches the plugin's pages wherever they are
  drawn, and which they reach it by. Floti relays the messages between them.
- `setTimeout`, `setInterval` and their clears.
- `console`, whose lines go to the plugin's log in Settings.
- The language's own globals and the web's data types: `URL`, `Headers`,
  `TextEncoder`, `AbortController` and the like.
- The plugin's own files, by `import` with a path that starts `./` or `../`.

### What it does not have

- A DOM: there is no `window` or `document`, and it draws nothing.
- Browser storage: there is no `localStorage` or IndexedDB. Keep state in the
  plugin's service, or ask a page for it over a `BroadcastChannel`.
- A way out of its own: no global `fetch` (only `floti.fetch`), no file
  system, no sockets and no processes but `floti.exec`'s.
- Packages: a bare name (`lodash`), `node:`, `npm:`, a URL or a path outside
  the plugin folder is refused with
  `Refused to import lodash: a background script imports only its plugin's own files, by a path starting ./ or ../`.
  A background that uses packages is bundled into an ES module whose imports
  are relative.
- A window, so these calls reject with the code `unavailable`:
  `floti.open`, `floti.tabs.open`, `floti.secrets.request`,
  `floti.sessions.start` and `floti.sessions.list`. Make them from a page. A
  background with `"list"` in `sessions` hears the whole list through
  `floti.on('sessions')` each time it changes. `floti.surface.setTitle` and
  `floti.surface.keep` do nothing there, and there is no `floti.theme` or
  `floti.onHostComputer`.

### When it fails

A module that throws as it starts, or uses more than 128 MB, is stopped. The
plugin's page in Settings says so, with the reason, and **Reload** starts it
again. Floti does not restart it by itself. Its pages keep working, and a loop
in the module holds up nothing else: each background runs on a thread of its
own.

## Moving a version 1 plugin to version 2

A version 1 plugin loads as it is, so move it when you want what version 2
gives: a background that runs on the plugin's own host, with its tools
answering sessions while no Floti window is open.

### 1. Use the Floti SDK

The SDK is `@floti-dev/plugin-sdk`. `@coledtaylor/helm-plugin-sdk` is
deprecated.

```powershell
npm uninstall @coledtaylor/helm-plugin-sdk
npm install --save-dev @floti-dev/plugin-sdk
```

Point `$schema` at `./node_modules/@floti-dev/plugin-sdk/helm-plugin.schema.json`,
and change any import from `@coledtaylor/helm-plugin-sdk/...` to
`@floti-dev/plugin-sdk/...`. Run `npm run validate` once before you go on:
this SDK checks version 1 plugins too, and it names any tool whose full name,
`mcp__floti-plugin-<id>__<tool>`, is longer than 64 characters.

### 2. Set the version

```json
"apiVersion": 2
```

### 3. Call the bridge as `floti` in every page

`helm.fetch(...)` becomes `floti.fetch(...)`, `helm.on(...)` becomes
`floti.on(...)`, `window.helm` becomes `window.floti`, and so on. Change only
the bridge: the `helm-` classes and `--helm-` variables stay. Code that uses
the SDK's stores or its React and Vue helpers does not change.

`floti` cannot be redefined, so in a classic (non-module) script a top-level
`const floti` or `let floti` of your own is a SyntaxError that stops the whole
file. Use the global as it is.

The pages move to a new origin, `floti-plugin://<id>/`. What they kept in
`localStorage` or IndexedDB at version 1 stays with `helm-plugin://<id>/`, so
a plugin whose data lives there needs to rebuild or re-fetch it. Settings and
secrets are kept by plugin id, so they carry over.

### 4. Turn the background page into a module

Take the script the background page loaded, leave the HTML behind, and point
`background` at the script:

```json
"background": "background/main.js"
```

Then go through the script against [what it does not have](#what-it-does-not-have):

- Anything it kept in `localStorage` or IndexedDB moves to the plugin's
  service, or to `BroadcastChannel` messages with its pages.
- Calls that need a window (`tabs.open`, `open`, `secrets.request`,
  `sessions.start`, `sessions.list`) move to a page. For the list of
  sessions, listen to `floti.on('sessions')`.
- Its imports must be the plugin's own files by a relative path. A bundler
  builds it as one ES module, or as modules whose imports are relative.
- Tool handlers stay as they were: register each with `floti.tools.handle` as
  the module starts, before anything it awaits.

With Vite, build the background as one more input beside the pages, at a
fixed file name, with `base: './'` so the chunks it shares with the pages are
imported by relative paths:

```ts
import { fileURLToPath } from 'node:url'
import { defineConfig } from 'vite'

const src = fileURLToPath(new URL('./src', import.meta.url))

export default defineConfig({
  root: src,
  base: './',
  build: {
    outDir: fileURLToPath(new URL('./dist', import.meta.url)),
    emptyOutDir: true,
    rollupOptions: {
      input: {
        panel: `${src}/panels/main.html`,
        background: `${src}/background/main.ts`
      },
      output: {
        entryFileNames: (chunk) => (chunk.name === 'background' ? 'background/main.js' : 'assets/[name]-[hash].js')
      }
    }
  }
})
```

and point the manifest at `"background": "dist/background/main.js"`.

### 5. TypeScript

The pages keep their reference, which types `window.floti` and the global
`floti` as `FlotiBridge`:

```ts
/// <reference types="@floti-dev/plugin-sdk/global" />
```

The background module has a `floti` of its own, `FlotiBackground`, whose calls
that need a window are typed as promises that reject. Check it apart from the
pages, with a `tsconfig` of its own whose `lib` has no DOM:

```json
{
  "compilerOptions": {
    "lib": ["ES2023", "WebWorker"],
    "types": []
  },
  "include": ["src/background", "src/lib"]
}
```

and, in the background's code or a `.d.ts` beside it:

```ts
/// <reference types="@floti-dev/plugin-sdk/background" />
```

`["ES2023", "WebWorker"]` is the closest `lib` to what the module has. Keep the
background out of the pages' `tsconfig`: the two references each declare a
global `floti`, with different types. Run both checks, for example
`tsc --noEmit -p tsconfig.json && tsc --noEmit -p tsconfig.background.json`.

The types to import are `FlotiBridge` for a page, `FlotiBackground` for the
background and `ApiVersion` (`1 | 2`), all from `@floti-dev/plugin-sdk`.

### 6. Check it

```powershell
npm run validate
```

`validate` checks the manifest at the version it names, so a background still
pointing at a page fails with:

```
background must be a .js or .mjs module at apiVersion 2, and a .html page at apiVersion 1
```

Save, and Floti reloads the plugin at its new version.

## When Floti does not speak the version

Floti checks `apiVersion` before any other field and reports it on its own: a
plugin written for a version Floti does not speak would fail every other check
for reasons that are not its fault. The plugin shows as **Not loaded** in
Settings with one of these sentences, and nothing else of it runs:

```
apiVersion is missing: this host runs apiVersion 1, 2 plugins
apiVersion 3 is not supported: this host runs apiVersion 1, 2 plugins
```

`helm-plugin validate` says the same in its own words:

```
apiVersion is missing; this Floti supports 1 and 2
apiVersion 3 is not supported by this Floti, which supports 1 and 2
```

The version must be the number `1` or `2`; `"2"` in quotes is refused the same
way. Floti never crashes on a version it does not speak, and the plugin's
other surfaces, tools and service do not start. Other plugins load as usual.
Fix the manifest and save, and Floti reads it again.
