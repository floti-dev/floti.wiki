# Plugin API versions

`apiVersion` in `helm-plugin.json` says which version of the plugin API the
plugin was written against. Floti runs versions 1 and 2 side by side.
`helm-plugin create` writes version 2, and every other page on this wiki is
written for it.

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
| TypeScript, background | `FlotiBackground`, from `@floti-dev/plugin-sdk/background` | Typed as the other pages are |

The bridge has the same calls at both versions: `floti.fetch` at version 2 is
`helm.fetch` at version 1, and so on. A page gets one bridge or the other.

## The version 2 background

The background is an ES module that Floti's host runs in an isolate, with
`floti`, `BroadcastChannel` and timers, and no DOM or browser storage. It
imports only the plugin's own files, and its calls that need a window reject
with `unavailable`. [Plugin surfaces](Plugin-Surfaces#background-page) covers
what it has and what stops it, and the
[bridge reference](Plugin-Bridge-API#in-a-background-module) lists its
`floti`.

## Moving a version 1 plugin to version 2

These are the only changes. Every other manifest field, the service,
settings, secrets, tools and the SDK's helpers stay as they are.

### 1. Install the SDK

```powershell
npm install --save-dev @floti-dev/plugin-sdk
```

Point `$schema` at `./node_modules/@floti-dev/plugin-sdk/helm-plugin.schema.json`,
and import the SDK's helpers from `@floti-dev/plugin-sdk/...`.

### 2. Set the version

```json
"apiVersion": 2
```

### 3. Call the bridge as `floti` in every page

`helm.fetch(...)` becomes `floti.fetch(...)`, `helm.on(...)` becomes
`floti.on(...)`, `window.helm` becomes `window.floti`, and so on.

The pages' origin becomes `floti-plugin://<id>/`, so their `localStorage` and
IndexedDB start empty. Settings and secrets carry over.

### 4. Turn the background page into a module

Take the script the background page loaded, leave the HTML behind, and point
`background` at the script:

```json
"background": "background/main.js"
```

Then change what the module cannot do:

- Anything it kept in `localStorage` or IndexedDB moves to the plugin's
  service, or to `BroadcastChannel` messages with its pages.
- Calls that need a window (`tabs.open`, `open`, `secrets.request`,
  `sessions.start`, `sessions.list`) move to a page. For the list of
  sessions, listen to `floti.on('sessions')`.
- Its imports must be the plugin's own files by a relative path. Bundle it as
  one ES module, or as modules whose imports are relative.

With Vite, build the background as one more input beside the pages, at a
fixed file name, with `base: './'`:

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

Check the background module apart from the pages, with a `tsconfig` of its
own whose `lib` has no DOM:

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

Keep the background out of the pages' `tsconfig`, and run both checks, for
example `tsc --noEmit -p tsconfig.json && tsc --noEmit -p tsconfig.background.json`.
The types are `FlotiBridge` for a page, `FlotiBackground` for the background
and `ApiVersion` (`1 | 2`), all from `@floti-dev/plugin-sdk`.

### 6. Check it

```powershell
npm run validate
```

A background still pointing at a page fails with:

```
background must be a .js or .mjs module at apiVersion 2, and a .html page at apiVersion 1
```

## When Floti does not speak the version

Floti checks `apiVersion` before any other field. A plugin with a version it
does not run shows as **Not loaded** in Settings with one of these sentences,
and nothing of it runs:

```
apiVersion is missing: this host runs apiVersion 1, 2 plugins
apiVersion 3 is not supported: this host runs apiVersion 1, 2 plugins
```

`helm-plugin validate` says:

```
apiVersion is missing; this Floti supports 1 and 2
apiVersion 3 is not supported by this Floti, which supports 1 and 2
```

The version must be the number `1` or `2`; `"2"` in quotes is refused too.
