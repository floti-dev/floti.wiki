# Plugin bridge API

`window.helm` is everything a plugin page can ask of Helm. Helm injects it
into every page it serves, at the top of `<head>`, so it exists before the
first line of your own code runs. It is frozen and cannot be replaced or
redeclared.

The bridge holds no authority of its own. Each call is carried to Helm's main
process, which knows which plugin and surface the call came from by the frame
it arrived from, never by anything the page says, and answers only within what
the manifest declares.

## Members

| Member | Returns | What it does |
|---|---|---|
| [`apiVersion`](#apiversion) | `1` | The bridge version. |
| [`context`](#context) | `HelmContext` | Where this page is running. |
| [`theme`](#theme) | `HelmTheme` | The current theme. |
| [`visible`](#visible) | `boolean` | Whether the surface is on screen. |
| [`fetch(input, init?)`](#fetch) | `Promise<Response>` | A request, sent by Helm. |
| [`exec(name, args?, options?)`](#exec) | `Promise<ExecResult>` | Runs a program from `exec`. |
| [`tabs.open(tab, params?, options?)`](#tabsopen) | `Promise<void>` | Opens one of the plugin's tabs. |
| [`surface.setTitle(title)`](#surfacesettitle) | `void` | Names this tab in the strip. |
| [`status.set(item)`](#statusset) | `Promise<void>` | Sets or clears the status bar item. |
| [`badge.set(count)`](#badgeset) | `Promise<void>` | Sets or clears the rail badge. |
| [`settings.get()`](#settingsget) | `Promise<Record<string, SettingValue>>` | Every setting's value. |
| [`secrets.state(key)`](#secretsstate) | `Promise<'ready' \| 'missing'>` | Whether a secret can be used. |
| [`secrets.request(key)`](#secretsrequest) | `Promise<'ready' \| 'missing'>` | Asks the user to store a secret. |
| [`tools.handle(name, handler)`](#toolshandle) | `() => void` | Answers one of the plugin's tools for sessions. Background page only. |
| [`on(event, listener)`](#on) | `() => void` | Subscribes to an event. |

### apiVersion

Always `1`, the only bridge version. It matches the manifest's `apiVersion`.

### context

```ts
interface HelmContext {
  plugin: string                 // the plugin's id
  surface: 'panel' | 'tab' | 'background'
  name: string                   // the panel's or tab's key; 'background' for the background page
  params: Record<string, string | number | boolean>
}
```

Available synchronously from the page's first line, and it never changes for
the life of the page. `params` is what the tab was opened with, and `{}`
everywhere else. A page used for more than one surface can branch on it:

```js
if (helm.context.surface === 'tab') showItem(helm.context.params.id)
```

### theme

```ts
interface HelmTheme {
  kind: 'dark' | 'light'
  tokens: Record<ThemeTokenName, string>  // 19 colours: bg, surface, fg, accent, ...
  radius: number                          // the corner radius setting, in pixels
  density: 'comfortable' | 'compact'
}
```

The theme now. The same values are already on the page as CSS variables
(`--helm-fg`, `--helm-radius` and so on) and are kept current without a
reload. Read `helm.theme` from code that needs the values themselves, such as
a canvas chart. See [Styling and React](Plugin-Styling-and-React#the-theme).

### visible

Whether the surface is on screen: a panel while the sidebar shows it, a tab
while it is in front of its pane. It is `false` until the page has connected
to Helm, and always `false` for the background page. The `visibility` event
says when it changes. Use it to pause polling and animation.

### fetch

```ts
fetch(input: string | URL | Request, init?: RequestInit): Promise<Response>
```

`fetch`, sent by Helm. It reaches only the origins in the manifest's
`network`, plus the plugin's own service as `service:/path`. Helm follows
redirects itself and checks every hop against the same list, fills in
`{{key}}` secrets the user allowed, and sends no cookies. It resolves with an
ordinary `Response`, `url` and `redirected` included. An `AbortSignal` in
`init` (or on the `Request`) cancels it.

```js
const response = await helm.fetch('https://api.example.com/user', {
  headers: { authorization: 'Bearer {{api-token}}' }
})
if (!response.ok) throw new Error(`The API answered ${response.status}.`)
const user = await response.json()
```

A relative URL resolves against the page's own origin (`helm-plugin://...`)
and is refused, so always pass a full URL.

Rules, limits and errors are in
[Network, secrets and programs](Plugin-Network-Secrets-and-Programs#helmfetch).

### exec

```ts
exec(name: string, args?: readonly string[], options?: { stdin?: string; timeoutMs?: number }): Promise<ExecResult>

interface ExecResult {
  exitCode: number | null   // null when it was stopped or never started
  stdout: string
  stderr: string
  timedOut: boolean
}
```

Runs the program the manifest's `exec` declares under `name`, with no shell.
`args` are passed to it as they are, after any fixed `args` from the manifest.
A non-zero exit code is an answer, not an error.

```js
const { exitCode, stdout, stderr } = await helm.exec('git', ['log', '-1', '--format=%s'])
```

There is no way to cancel a running program from the page. It ends when it
exits, when `timeoutMs` passes (default 60 seconds, at most 10 minutes), or
when the plugin is reloaded or turned off. Details in
[programs](Plugin-Network-Secrets-and-Programs#programs).

### tabs.open

```ts
tabs.open(tab: string, params?: Record<string, string | number | boolean>, options?: { title?: string }): Promise<void>
```

Opens one of the plugin's tabs, or brings it forward if it is already open
with the same parameters. Any page can call it, the background page included.
It resolves once Helm has been asked to open the tab, not when the tab's page
has loaded.

- `tab` must be a key of the manifest's `tabs`, or it fails with `not-declared`.
- `params` (at most 16 keys; strings up to 512 characters, finite numbers,
  booleans) are part of the tab's identity, and invalid ones fail with `invalid`.
- `options.title`, 1-120 characters, names the tab until its page calls
  `surface.setTitle`. Passing a title for a tab that is already open renames it.

See [tabs](Plugin-Surfaces#tabs).

### surface.setTitle

```ts
surface.setTitle(title: string | null): void
```

Names this tab in the tab strip. `null`, or a blank string, puts back the
manifest's title for the tab. The title is trimmed and cut at 120 characters.
It returns nothing and cannot fail. It has no effect outside a tab.

The page's title and the `title` passed to `tabs.open` are the same setting:
the tab shows whichever was given last, and Helm saves it with the layout.

### status.set

```ts
status.set(item: { text: string; tone?: StatusTone; tooltip?: string } | null): Promise<void>
type StatusTone = 'neutral' | 'accent' | 'success' | 'warn' | 'danger'
```

Sets the plugin's status bar item, or removes it with `null`. `text` is 1-80
characters, `tooltip` at most 300. Anything else fails with `invalid`. The
item belongs to the plugin, so any of its pages can change it. See
[status bar item](Plugin-Surfaces#status-bar-item).

### badge.set

```ts
badge.set(count: number | null): Promise<void>
```

Sets the count on the plugin's rail button. `0` or `null` removes it; a
negative or fractional number fails with `invalid`. Past 99 it is drawn as
`99+`.

### settings.get

```ts
settings.get(): Promise<Record<string, string | number | boolean | null>>
```

Every setting the manifest declares, by key, except `secret` fields. A setting
the user has not set reads as its `default`, or `null` without one.

### secrets.state

```ts
secrets.state(key: string): Promise<'ready' | 'missing'>
```

`ready` when the secret is stored and the user allowed this plugin to use it.
`missing` when it is not stored, and also when it is stored but this plugin
is not allowed: another plugin's secrets are not this one's business. A key
the manifest's `secrets` does not declare fails with `not-declared`.

`ready` does not mean every request will get the value. The user also chooses
the hosts a secret may go to, and a request to another host fails with
`secret`.

### secrets.request

```ts
secrets.request(key: string): Promise<'ready' | 'missing'>
```

Asks the user for a secret the plugin needs. If it is already `ready`, it
resolves at once. Otherwise Helm opens its secret dialog in the main window,
titled *Notes board needs api-token*. This plugin is ticked and cannot be
unticked, and the manifest's `network` origins are ticked as the hosts the
value may go to; the user can untick hosts, add others, and allow other
plugins. It resolves with the state when the dialog closes, saved or
cancelled.

```js
if ((await helm.secrets.state('api-token')) === 'missing') {
  const state = await helm.secrets.request('api-token')
  if (state === 'missing') return showTokenHint()
}
```

Requests from several pages are shown one dialog at a time. If Helm quits
while one is open, it resolves `missing`. Call it in answer to something the
user did, such as pressing an **Add token** button, rather than on page load:
a dialog that appears on its own is easy to dismiss without reading.

### tools.handle

```ts
tools.handle(name: string, handler: ToolHandler): () => void

type ToolHandler = (args: Record<string, unknown>, call: ToolCall) => unknown

interface ToolCall {
  session: ToolSession   // who is calling
  signal: AbortSignal    // aborts when nobody is waiting for the answer any more
}

interface ToolSession {
  id: string    // Helm's id for the session, the same for every call it makes
  name: string  // the session's name, as its tab shows it
  cwd: string   // the folder it is working in
}
```

Registers the handler for one of the tools in the manifest's
[`agent.tools`](Plugin-Manifest-Reference#agent), and returns the function that
removes it. Registering a name again replaces its handler. A name the manifest
does not declare is accepted and never called.

Only the background page answers tools. In a panel or a tab, `tools.handle`
throws `invalid`, as it does for an empty name or a handler that is not a
function. The throw is immediate, not a rejected promise.

What the handler returns, once awaited, is the tool's result: a string as it
is, `undefined` as `Done.`, anything else as JSON, 1,000,000 characters at
most. What it throws fails the call, and the session reads the error's message.
`args` is whatever the model sent, `{}` when it sent none, and is never checked
against the tool's `inputSchema`.

```js
helm.tools.handle('list_runs', async ({ failedOnly }, { signal }) => {
  const response = await helm.fetch('https://ci.example.com/api/runs', { signal })
  const runs = await response.json()
  return failedOnly === true ? runs.filter((run) => run.result === 'failed') : runs
})
```

Register every handler as the page starts: a call that arrives before its
handler waits 5 seconds for it, then fails. Calls, cancellation and every
failure are in [Tools for sessions](Plugin-Tools-for-Sessions). Needs Helm
2.2.0 or later; before that, `helm.tools` is undefined.

### on

```ts
on<K extends keyof HelmEvents>(event: K, listener: (data: HelmEvents[K]) => void): () => void
```

Subscribes to an event and returns the function that unsubscribes. A listener
that throws does not stop the others; the error is rethrown afterwards, on its
own. An event name that does not exist is accepted and never fires.

## Events

| Event | Data | Sent to | When |
|---|---|---|---|
| `theme` | `HelmTheme` | every page | The user changed the theme, corner radius or density. The CSS variables have already changed when it fires. |
| `visibility` | `boolean` | panels and tabs | The surface came on screen or went off it. Fires only on a change. |
| `settings` | `Record<string, SettingValue>` | every page of the plugin | The user changed one of the plugin's settings. Carries every value, as `settings.get()` would. |
| `secrets` | `Record<string, 'ready' \| 'missing'>` | every page of a plugin that declares secrets | A secret was stored, changed or removed in Helm. Carries the state of every key the manifest declares; it can fire when none of yours changed. |
| `command` | `{ id: string }` | the background page, or the rail panel when there is none | A command without `tab` was chosen in the palette. |
| `action` | `{ id: string }` | the rail panel | One of the panel's header actions was pressed. |

```js
helm.on('visibility', (shown) => (shown ? startPolling() : stopPolling()))
helm.on('secrets', (states) => {
  if (states['api-token'] === 'ready') reload()
})
```

Events sent before a page has connected are held for it, up to the 64 most
recent.

## Errors

A call that fails rejects with an `Error` whose `name` is `HelmError`, whose
`message` is a sentence saying what went wrong, and whose `code` says why:

| `code` | Raised by | Causes |
|---|---|---|
| `not-declared` | `fetch` | The URL's origin is not in `network`; the scheme is not `http` or `https` (a relative URL is one); a redirect leads to an origin not in `network`; a `service:` URL when the manifest has no `service`; the service redirected off its own origin. |
| | `exec` | The name is not a key of `exec`. |
| | `tabs.open` | The tab is not a key of `tabs`. |
| | `secrets.state`, `secrets.request` | The key is not in `secrets`. |
| `secret` | `fetch`, `exec` | A `{{key}}` is not declared, not stored, not allowed for this plugin, not allowed for the request's host, or cannot be decrypted on this computer; a secret with a line break was put in a header; a request to the plugin's own service contains a `{{key}}`. |
| `network` | `fetch` | The request could not be made or was cut off; `redirect: 'error'` met a redirect; more than 20 redirects; the response was over 32 MB. |
| `timeout` | `fetch` | No complete answer within two minutes. |
| `invalid` | `fetch` | Not a URL, or longer than 8192 characters; `CONNECT`, `TRACE` or `TRACK`; more than 200 headers; a body over 16 MB; a user name or password in the URL; a `{{key}}` in the host. |
| | `exec` | Arguments that are not strings, or more than 256 of them; `stdin` that is not a string or is over 16 MB; a `timeoutMs` that is not a positive number; a program that wrote more than 16 MB to stdout or stderr. |
| | `tabs.open`, `status.set`, `badge.set` | Parameters, a title, a status item or a count that breaks the rules above. |
| | `tools.handle` | Called outside the background page; an empty name; a handler that is not a function. Thrown at once rather than rejected. |
| `unavailable` | any call | The plugin is turned off, or Helm is shutting down, or Helm failed internally. Also: `exec` when the plugin already has 8 programs running; `tabs.open` with no window to open in; a `service:` request whose service was stopped while it waited. |
| `service` | `fetch` to `service:` | The service is not running and could not be started: it failed to start, did not listen within 20 seconds, or crashed five times in a minute. |
| `not-found` | `exec` | The program is not on this computer, or could not be started. |

```js
try {
  await helm.exec('git', ['status', '--porcelain'])
} catch (error) {
  if (error.code === 'not-found') showInstallHint('Git')
  else if (error.code === 'unavailable') retryLater()
  else throw error
}
```

A cancelled call rejects with a `DOMException` named `AbortError`, as `fetch`
does. That happens when you abort a `fetch` through its signal, and when Helm
ends a call because its page or plugin went away. The SDK's `HelmErrorCode`
type also lists `aborted`, but a page always receives that case as an
`AbortError`.

```js
const controller = new AbortController()
setTimeout(() => controller.abort(), 5000)
try {
  await helm.fetch('https://api.example.com/slow', { signal: controller.signal })
} catch (error) {
  if (error.name === 'AbortError') return // cancelled
  throw error
}
```

## Lifecycle

1. **Served.** Helm serves the page's HTML with two tags inserted at the top
   of `<head>`: the primitives stylesheet and the bridge script, which carries
   the current theme.
2. **Before your code.** The bridge defines `window.helm`, writes the theme
   onto `<html>`, reads `context`, and announces itself to the Helm page that
   framed it.
3. **Connected.** Helm checks that the announcement came from a frame it
   created, on that plugin's origin, and hands the page a private message
   channel along with its context, the current theme and whether it is
   visible. A page that Helm did not frame never gets a channel.
4. **Calls made before that wait.** Anything your code calls during page load
   is queued and sent once the page is connected, so you never have to wait
   for a ready event. Events held for the page are delivered then too.
5. **Failure detection.** A page that loads without announcing itself within
   a moment and a half (the file is missing, or it is not a page Helm served)
   is shown as *did not load*. A page whose channel closes without a new
   announcement within two seconds (its process ended) is shown as
   *stopped*. A page that navigates to another of the plugin's own pages
   announces itself again and carries on.

### What ends calls in flight

| What happens | What it does to calls |
|---|---|
| The page closes or navigates (its tab is closed, it reloads, it moves to another page) | Its calls are cancelled in Helm. A program one of them started is stopped. |
| The page's process ends | The same, once Helm notices the channel closed. |
| The plugin is reloaded, turned off or removed | Every call of the plugin is cancelled and every program it started is stopped. Its service is stopped, and requests waiting for it fail with `unavailable`. Its status item and badge are cleared. |
| Helm quits | Every call is cancelled, open secret dialogs resolve `missing`, every service is stopped. |
| Your `AbortSignal` fires (`fetch` only) | That call rejects with `AbortError` and its request is aborted. |
| Two minutes pass (`fetch`) | Rejects with `timeout`. |
| `timeoutMs` passes (`exec`) | The program and everything it started are stopped, and the call resolves with `timedOut: true`. |

Only `fetch` can be cancelled by the page.

## TypeScript

The SDK types the whole bridge. Once the SDK is installed in your project
(see [Plugin quick start](Plugin-Quick-Start#2-install-the-sdk)), add the
global types once, in a `.d.ts` file or `tsconfig.json`'s `types`:

```ts
/// <reference types="@coledtaylor/helm-plugin-sdk/global" />
```

That types `window.helm` and the global `helm`. The individual types are
exported for your own code:

```ts
import type {
  ExecResult,
  HelmBridge,
  HelmContext,
  HelmError,
  HelmErrorCode,
  HelmEvents,
  HelmTheme,
  PluginManifest,
  SecretState,
  SettingValue,
  StatusItem,
  ToolCall,
  ToolHandler,
  ToolSession
} from '@coledtaylor/helm-plugin-sdk'
```

Helpers that keep the bridge's state current in a page are in the SDK: stores
for any framework, which Svelte reads as they are, Vue composables and React
hooks. See [Frameworks](Plugin-Frameworks).
