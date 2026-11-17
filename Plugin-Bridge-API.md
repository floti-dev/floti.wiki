# Plugin bridge API

`window.floti` is everything a plugin page can ask of Floti. Floti injects it
into every page it serves, at the top of `<head>`, so it exists before the
first line of your own code runs. It is frozen and cannot be replaced or
redeclared.

A version 1 page gets the same calls as `window.helm`, on
`helm-plugin://<id>/`; [API versions](Plugin-API-Versions) has what else
differs. A version 2 background module has a `floti` global too, without the
calls that need a window: see [In a background module](#in-a-background-module).

The bridge holds no authority of its own. Each call goes to the Floti window
that framed the page, which knows which plugin and surface the call came from
by the frame it arrived from, never by anything the page says. Floti answers
only within what the manifest declares.

## Members

| Member | Returns | What it does |
|---|---|---|
| [`apiVersion`](#apiversion) | `2` | The bridge version. |
| [`context`](#context) | `HelmContext` | Where this page is running. |
| [`theme`](#theme) | `HelmTheme` | The current theme. |
| [`visible`](#visible) | `boolean` | Whether the surface is on screen. |
| [`onHostComputer`](#onhostcomputer) | `boolean` | Whether the page is drawn on the computer the plugin runs on. |
| [`fetch(input, init?)`](#fetch) | `Promise<Response>` | A request, sent by Floti. |
| [`exec(name, args?, options?)`](#exec) | `Promise<ExecResult>` | Runs a program from `exec`. |
| [`open(url)`](#open) | `Promise<void>` | Opens an `https` address in Floti's Browser tab, from a click. Pages only. |
| [`tabs.open(tab, params?, options?)`](#tabsopen) | `Promise<void>` | Opens one of the plugin's tabs. Pages only. |
| [`surface.setTitle(title)`](#surfacesettitle) | `void` | Names this tab in the strip. |
| [`surface.keep()`](#surfacekeep) | `void` | Keeps a tab that was opened as a preview. |
| [`status.set(item)`](#statusset) | `Promise<void>` | Sets or clears the status bar item. |
| [`badge.set(count)`](#badgeset) | `Promise<void>` | Sets or clears the rail badge. |
| [`settings.get()`](#settingsget) | `Promise<Record<string, SettingValue>>` | Every setting's value. |
| [`secrets.state(key)`](#secretsstate) | `Promise<'ready' \| 'missing'>` | Whether a secret can be used. |
| [`secrets.request(key)`](#secretsrequest) | `Promise<'ready' \| 'missing'>` | Asks the user to store a secret. Pages only. |
| [`sessions.start(request)`](#sessionsstart) | `Promise<'started' \| 'cancelled'>` | Asks to start a Claude Code session, from a click. Pages only. |
| [`sessions.list()`](#sessionslist) | `Promise<PluginSession[]>` | The sessions Floti started this run. Pages only. |
| [`tools.handle(name, handler)`](#toolshandle) | `() => void` | Answers one of the plugin's tools for sessions. Background only. |
| [`on(event, listener)`](#on) | `() => void` | Subscribes to an event. |

*Pages only* means a panel or a tab: in a background module the call rejects
with `unavailable`.

### apiVersion

`2` in `window.floti`, and `1` in `window.helm`. It matches the manifest's
`apiVersion`.

### context

```ts
interface HelmContext {
  plugin: string                 // the plugin's id
  surface: 'panel' | 'tab' | 'background'
  name: string                   // the panel's or tab's key; 'background' for the background
  params: Record<string, string | number | boolean>
}
```

Available synchronously from the page's first line, and it never changes for
the life of the page. `params` is what the tab was opened with, and `{}`
everywhere else. A page used for more than one surface can branch on it:

```js
if (floti.context.surface === 'tab') showItem(floti.context.params.id)
```

### theme

```ts
interface HelmTheme {
  kind: 'dark' | 'light'
  tokens: Record<ThemeTokenName, string>  // bg, surface, fg, accent, ..., and the palette, hue-blue to hue-violet
  radius: number                          // the corner radius setting, in pixels
  density: 'comfortable' | 'compact'
}
```

The theme now. The same values are already on the page as CSS variables
(`--helm-fg`, `--helm-radius` and so on) and are kept current without a
reload. Read `floti.theme` from code that needs the values themselves, such as
a canvas chart. See [Styling and React](Plugin-Styling-and-React#the-theme).

### visible

Whether the surface is on screen: a panel while the sidebar shows it, a tab
while it is in front of its pane. It is `false` until the page has connected
to Floti, and always `false` in the background. The `visibility` event says
when it changes. Use it to pause polling and animation.

### onHostComputer

```ts
readonly onHostComputer: boolean
```

Whether this page is drawn on the computer the plugin runs on, where its
service, its programs and its background run and where its data lives. It is
`true` in Floti on that computer, and `false` when the plugin is on a host on
another computer and this window draws its pages. Like `context`, it is there
from the page's first line and never changes for the life of the page.

A page drawn elsewhere hides what only makes sense on the plugin's computer.
Revealing a file runs a program there, so from another computer it would open
a window nobody is looking at:

```js
revealButton.hidden = !floti.onHostComputer
```

From a page drawn elsewhere, every call that runs on the plugin's computer
(`fetch`, `exec`, settings, secrets and sessions) is a network round trip.
Load data once and filter it in the page, rather than calling the service on
every keystroke.

### fetch

```ts
fetch(input: string | URL | Request, init?: RequestInit): Promise<Response>
```

`fetch`, sent by Floti. It reaches only the origins in the manifest's
`network`, plus the plugin's own service as `service:/path`. Floti follows
redirects itself and checks every hop against the same list, fills in
`{{key}}` secrets the user allowed, and sends no cookies. It resolves with an
ordinary `Response`, `url` and `redirected` included. An `AbortSignal` in
`init` (or on the `Request`) cancels it.

```js
const response = await floti.fetch('https://api.example.com/user', {
  headers: { authorization: 'Bearer {{api-token}}' }
})
if (!response.ok) throw new Error(`The API answered ${response.status}.`)
const user = await response.json()
```

A relative URL resolves against the page's own origin (`floti-plugin://...`)
and is refused, so always pass a full URL.

Rules, limits and errors are in
[Network, secrets and programs](Plugin-Network-Secrets-and-Programs#flotifetch).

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
const { exitCode, stdout, stderr } = await floti.exec('git', ['log', '-1', '--format=%s'])
```

There is no way to cancel a running program from the page. It ends when it
exits, when `timeoutMs` passes (default 60 seconds, at most 10 minutes), or
when the plugin is reloaded or turned off. Details in
[programs](Plugin-Network-Secrets-and-Programs#programs).

### open

```ts
open(url: string): Promise<void>
```

Opens a page in Floti's Browser tab, beside the user's own pages. No manifest
field is needed.

```js
link.addEventListener('click', (event) => {
  event.preventDefault()
  floti.open(link.href).catch(showProblem)
})
```

- **Only from a click.** Call it from the handler of a click or key press the
  user just made in a panel or a tab. Anything else rejects with
  `not-allowed`, and in a background module it rejects with `unavailable`.
- **`https` only**, with no user name or password in the address, up to 2048
  characters. Anything else rejects with `invalid`.
- **One link a second.** A second call sooner, such as a double click's,
  rejects with `busy`.
- It resolves once Floti has the address, not once the page has loaded.
- The page goes where any address typed in the Browser tab may go. When the
  user has kept the Browser tab to this computer, the new tab says so instead
  of loading.
- The page is the user's, signed in wherever they are signed in. The plugin
  cannot read it, drive it or close it, and nothing that happens there reaches
  the plugin.

### tabs.open

```ts
tabs.open(tab: string, params?: Record<string, string | number | boolean>, options?: { title?: string; preview?: boolean }): Promise<void>
```

Opens one of the plugin's tabs, or brings it forward if it is already open
with the same parameters. Any panel or tab can call it. It resolves once Floti
has been asked to open the tab, not when the tab's page has loaded. In a
background module it rejects with `unavailable`, since there is no window to
open a tab in.

- `tab` must be a key of the manifest's `tabs`, or it fails with `not-declared`.
- `params` (at most 16 keys; strings up to 512 characters, finite numbers,
  booleans) are part of the tab's identity, and invalid ones fail with `invalid`.
- `options.title`, 1-120 characters, names the tab until its page calls
  `surface.setTitle`. Passing a title for a tab that is already open renames it.
- `options.preview: true` opens it as the preview, the way a single click
  opens a file in Floti: it is drawn in italic, and the next tab opened as a
  preview takes its place, so clicking down a list does not leave a tab per
  item. The user keeps it by double-clicking its tab, and the page by calling
  [`surface.keep`](#surfacekeep). Opening it again without `preview` keeps it
  too.

```js
row.addEventListener('click', () => floti.tabs.open('run', { id }, { preview: true }))
row.addEventListener('dblclick', () => floti.tabs.open('run', { id })) // opened to stay
```

With [`pageStrip`](Plugin-Manifest-Reference#pagestrip) in the manifest, it
opens a page in the plugin's one tab, or brings forward the page with the same
parameters, and brings that tab to the front of its pane. The preview is then
one of the plugin's pages and replaces only another of its pages. Without
`pageStrip`, a tab shares the pane's one preview with Floti's files.

See [tabs](Plugin-Surfaces#tabs).

### surface.setTitle

```ts
surface.setTitle(title: string | null): void
```

Names this tab in the tab strip. `null`, or a blank string, puts back the
manifest's title for the tab. The title is trimmed and cut at 120 characters.
It returns nothing and cannot fail. It has no effect outside a tab. In a
plugin with `pageStrip`, it names the page in the plugin's strip of pages.

The page's title and the `title` passed to `tabs.open` are the same setting:
the tab shows whichever was given last, and Floti saves it with the layout.

### surface.keep

```ts
surface.keep(): void
```

Keeps a tab that was opened as a preview, so the next preview does not replace
it. Call it once the user starts changing something in the page, as an editor
keeps a file once it is edited. It returns nothing and cannot fail. It has no
effect on a tab that already stays, or outside a tab.

```js
input.addEventListener('input', () => floti.surface.keep())
```

### status.set

```ts
status.set(item: { text: string; tone?: StatusTone; tooltip?: string } | null): Promise<void>
type StatusTone = 'neutral' | 'accent' | 'success' | 'warn' | 'danger'
```

Sets the plugin's status bar item, or removes it with `null`. `text` is 1-80
characters, `tooltip` at most 300. Anything else fails with `invalid`. The
item belongs to the plugin, so any of its pages, and its background, can
change it. See [status bar item](Plugin-Surfaces#status-bar-item).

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
resolves at once. Otherwise Floti opens its secret dialog, titled
*Notes board needs api-token*. This plugin is ticked and cannot be unticked,
and the manifest's `network` origins are ticked as the hosts the value may go
to; the user can untick hosts, add others, and allow other plugins. It
resolves with the state when the dialog closes, saved or cancelled.

```js
if ((await floti.secrets.state('api-token')) === 'missing') {
  const state = await floti.secrets.request('api-token')
  if (state === 'missing') return showTokenHint()
}
```

Requests from several pages are shown one dialog at a time. If Floti quits
while one is open, it resolves `missing`. Call it in answer to something the
user did, such as pressing an **Add token** button, rather than on page load:
a dialog that appears on its own is easy to dismiss without reading. In a
background module it rejects with `unavailable`: only a page can show the
dialog.

### sessions.start

```ts
sessions.start(request: SessionStartRequest): Promise<SessionStartResult>

interface SessionStartRequest {
  cwd: string     // an absolute path to a folder that exists
  prompt: string  // the first message: one line, up to 2000 characters, no ", not starting with -
  name?: string   // the tab's and session's name, up to 60 characters; the folder's name when absent
}

type SessionStartResult = 'started' | 'cancelled'
```

Asks Floti to start a Claude Code session in `cwd`, with `prompt` as its first
message. Needs `"start"` in the manifest's [`sessions`](Plugin-Manifest-Reference#sessions),
or it fails with `not-declared`.

```js
button.addEventListener('click', async () => {
  const result = await floti.sessions.start({ cwd: 'C:\\work\\api', prompt: 'work on API-12', name: 'API-12' })
  if (result === 'started') showStarted()
})
```

- Only from a click or key press the user just made in a panel or a tab. Any
  other call from a page rejects with `not-allowed`, and a call from a
  background module rejects with `unavailable`.
- Floti shows the folder, the name, the first message and the command it will
  run, and the user starts it or cancels. It resolves `started` once the
  session's tab is open, and `cancelled` when the user said no or the page went
  away first.
- While one request from the plugin is on screen, another rejects with `busy`.
- A request that breaks the rules above rejects with `invalid`.

After it starts, the session is the user's: a plugin cannot type into it, read
it or end it. See [Plugin sessions](Plugin-Sessions#starting-a-session).

### sessions.list

```ts
sessions.list(): Promise<PluginSession[]>

interface PluginSession {
  id: string                 // the same id a tool call from this session carries as session.id
  name: string               // what its tab is called now
  cwd: string                // the folder it is working in
  state: 'running' | 'ended'
  activity: 'busy' | 'idle' | 'waiting' | 'shell' | null
  activitySince: number | null  // epoch ms
  startedAt: number             // epoch ms
  endedAt: number | null        // epoch ms, null while it runs
}
```

The Claude Code sessions Floti started since it opened, running and ended,
oldest first. Floti keeps the last 100 that ended. Only sessions Floti started
are listed, and nothing of a session's conversation is in it. The `sessions`
event carries the same list whenever it changes. Needs `"list"` in the
manifest's [`sessions`](Plugin-Manifest-Reference#sessions), or it fails with
`not-declared`. Any panel or tab may call it. In a background module it
rejects with `unavailable`; the background hears the same list through the
`sessions` event.

Every field is described in
[Plugin sessions](Plugin-Sessions#seeing-sessions).

### tools.handle

```ts
tools.handle(name: string, handler: ToolHandler): () => void

type ToolHandler = (args: Record<string, unknown>, call: ToolCall) => unknown

interface ToolCall {
  session: ToolSession   // who is calling
  signal: AbortSignal    // aborts when nobody is waiting for the answer any more
}

interface ToolSession {
  id: string    // Floti's id for the session, the same for every call it makes
  name: string  // the session's name, as its tab shows it
  cwd: string   // the folder it is working in
}
```

Registers the handler for one of the tools in the manifest's
[`agent.tools`](Plugin-Manifest-Reference#agent), and returns the function that
removes it. Registering a name again replaces its handler. A name the manifest
does not declare is accepted and never called.

Only the background answers tools. In a panel or a tab, `tools.handle`
throws `invalid`, as it does for an empty name or a handler that is not a
function. The throw is immediate, not a rejected promise.

What the handler returns, once awaited, is the tool's result: a string as it
is, `undefined` as `Done.`, anything else as JSON, 1,000,000 characters at
most. What it throws fails the call, and the session reads the error's message.
`args` is whatever the model sent, `{}` when it sent none, and is never checked
against the tool's `inputSchema`.

```js
floti.tools.handle('list_runs', async ({ failedOnly }, { signal }) => {
  const response = await floti.fetch('https://ci.example.com/api/runs', { signal })
  const runs = await response.json()
  return failedOnly === true ? runs.filter((run) => run.result === 'failed') : runs
})
```

Register every handler as the module starts, before anything it awaits. A
call that arrives before the module has started and registered its handler
waits up to 15 seconds for it (5 seconds in a version 1 background page), then
fails. A call that gets no answer within 10 minutes fails too. Calls,
cancellation and every failure are in
[Tools for sessions](Plugin-Tools-for-Sessions).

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
| `theme` | `HelmTheme` | panels and tabs | The user changed the theme, corner radius or density. The CSS variables have already changed when it fires. |
| `visibility` | `boolean` | panels and tabs | The surface came on screen or went off it. Fires only on a change. |
| `settings` | `Record<string, SettingValue>` | every page and the background | The user changed one of the plugin's settings. Carries every value, as `settings.get()` would. |
| `secrets` | `Record<string, 'ready' \| 'missing'>` | every page and the background, in a plugin that declares secrets | A secret was stored, changed or removed in Floti. Carries the state of every key the manifest declares; it can fire when none of yours changed. |
| `command` | `{ id: string }` | the background, or the rail panel when there is none | A command without `tab` was chosen in the palette. |
| `action` | `{ id: string }` | the rail panel | One of the panel's header actions was pressed. |
| `sessions` | `PluginSession[]` | every page and the background, in a plugin whose `sessions` lists `"list"` | A session Floti hosts started, ended, was renamed or changed what it is doing. Carries every session, as `sessions.list()` would. |

```js
floti.on('visibility', (shown) => (shown ? startPolling() : stopPolling()))
floti.on('secrets', (states) => {
  if (states['api-token'] === 'ready') reload()
})
```

Events sent before a page has connected are held for it, up to the 64 most
recent.

## Errors

A call that fails rejects with an `Error` whose `name` is `HelmError` in a
page (`FlotiError` in a background module), whose `message` is a sentence
saying what went wrong, and whose `code` says why. Test the `code`:

| `code` | Raised by | Causes |
|---|---|---|
| `not-declared` | `fetch` | The URL's origin is not in `network`; the scheme is not `http` or `https` (a relative URL is one); a redirect leads to an origin not in `network`; a `service:` URL when the manifest has no `service`; the service redirected off its own origin. |
| | `exec` | The name is not a key of `exec`. |
| | `tabs.open` | The tab is not a key of `tabs`. |
| | `secrets.state`, `secrets.request` | The key is not in `secrets`. |
| | `sessions.start`, `sessions.list` | The manifest's `sessions` does not list `"start"` or `"list"`. |
| `secret` | `fetch`, `exec` | A `{{key}}` is not declared, not stored, not allowed for this plugin, not allowed for the request's host, or cannot be decrypted on this computer; a secret with a line break was put in a header; a request to the plugin's own service contains a `{{key}}`. |
| `network` | `fetch` | The request could not be made or was cut off; `redirect: 'error'` met a redirect; more than 20 redirects; the response was over 32 MB. |
| `timeout` | `fetch` | No complete answer within two minutes. |
| `invalid` | `fetch` | Not a URL, or longer than 8192 characters; `CONNECT`, `TRACE` or `TRACK`; more than 200 headers; a body over 16 MB; a user name or password in the URL; a `{{key}}` in the host. |
| | `exec` | Arguments that are not strings, or more than 256 of them; `stdin` that is not a string or is over 16 MB; a `timeoutMs` that is not a positive number; a program that wrote more than 16 MB to stdout or stderr. |
| | `tabs.open`, `status.set`, `badge.set` | Parameters, a title, a status item or a count that breaks the rules above. |
| | `tools.handle` | Called in a panel or a tab; an empty name; a handler that is not a function. Thrown at once rather than rejected. |
| | `open` | Not an address; not `https`; a user name or password in it; over 2048 characters. |
| | `sessions.start` | `cwd` not an absolute path to a folder that exists; `prompt` empty, over 2000 characters, more than one line, holding a `"` or starting with `-`; `name` blank, over 60 characters or more than one line. |
| `unavailable` | any call | The plugin is turned off, or Floti is shutting down, or Floti failed internally. Also: `exec` when the plugin already has 8 programs running; `tabs.open`, `open` or `sessions.start` with no window to open in; a `service:` request whose service was stopped while it waited; `sessions.start` when the session could not be launched after the user agreed. |
| | `open`, `tabs.open`, `secrets.request`, `sessions.start`, `sessions.list` | Called in a background module, which has no window. |
| `service` | `fetch` to `service:` | The service is not running and could not be started: it failed to start, did not listen within 20 seconds, or crashed five times in a minute. |
| `not-found` | `exec` | The program is not on this computer, or could not be started. |
| `not-allowed` | `open`, `sessions.start` | The call did not come from a click or key press the user just made in the page, or it came from a version 1 background page. |
| `busy` | `sessions.start` | A session this plugin asked for is already waiting on the user. |
| | `open` | The plugin opened a link less than a second ago. |

```js
try {
  await floti.exec('git', ['status', '--porcelain'])
} catch (error) {
  if (error.code === 'not-found') showInstallHint('Git')
  else if (error.code === 'unavailable') retryLater()
  else throw error
}
```

A cancelled call rejects with a `DOMException` named `AbortError`, as `fetch`
does. That happens when you abort a `fetch` through its signal, and when Floti
ends a call because its page or plugin went away. The SDK's `HelmErrorCode`
type also lists `aborted`, but a page always receives that case as an
`AbortError`.

```js
const controller = new AbortController()
setTimeout(() => controller.abort(), 5000)
try {
  await floti.fetch('https://api.example.com/slow', { signal: controller.signal })
} catch (error) {
  if (error.name === 'AbortError') return // cancelled
  throw error
}
```

## In a background module

A version 2 background is an ES module that Floti's host runs in an isolate
of its own, with no window. `floti` is a global there, frozen as a page's is,
with the page bridge's shape less what needs a window:

| Member | In a background module |
|---|---|
| `apiVersion`, `context` | As in a page. `context.surface` and `context.name` are `'background'`, and `params` is `{}`. |
| `visible` | Always `false`. |
| `theme`, `onHostComputer` | Not there. |
| `fetch`, `exec`, `status.set`, `badge.set`, `settings.get`, `secrets.state`, `tools.handle` | As in a page. |
| `on` | Hears `settings`, `secrets`, `command` and `sessions`. A listener that is not a function throws `invalid`. |
| `surface.setTitle`, `surface.keep` | Do nothing. |
| `open`, `tabs.open`, `secrets.request`, `sessions.start`, `sessions.list` | Reject with `unavailable`. |

`fetch` differs from a page's in two ways:

- A body is a string, bytes (an `ArrayBuffer` or a typed array) or
  `URLSearchParams`. Anything else rejects with a `TypeError`, and so does a
  relative URL.
- The `Response` has no `body` stream. Read it with `text()`, `json()`,
  `arrayBuffer()` or `bytes()`, once; `clone()` works until then.

A listener, a timer or a promise nobody awaited that throws is written to the
plugin's log in Settings, and the module carries on. What else the module has,
what it may import and what stops it are in
[Plugin surfaces](Plugin-Surfaces#background-page).

## Lifecycle

How a panel or tab connects:

1. **Served.** Floti serves the page's HTML with two tags inserted at the top
   of `<head>`: the primitives stylesheet and the bridge script, which carries
   the current theme.
2. **Before your code.** The bridge defines `window.floti`, writes the theme
   onto `<html>`, reads `context`, and announces itself to the Floti page that
   framed it.
3. **Connected.** Floti checks that the announcement came from a frame it
   created, on that plugin's origin, and hands the page a private message
   channel along with its context, the current theme and whether it is
   visible. A page that Floti did not frame never gets a channel.
4. **Calls made before that wait.** Anything your code calls during page load
   is queued and sent once the page is connected, so you never have to wait
   for a ready event. Events held for the page are delivered then too.
5. **Failure detection.** A page that loads without announcing itself within
   a moment and a half (the file is missing, or it is not a page Floti served)
   is shown as *did not load*. A page whose channel closes without a new
   announcement within two seconds (its process ended) is shown as
   *stopped*. A page that navigates to another of the plugin's own pages
   announces itself again and carries on.

A background module has no frame to connect: its `floti` is there before its
first line runs, and the host starts it when the plugin is turned on.

### What ends calls in flight

| What happens | What it does to calls |
|---|---|
| The page closes or navigates (its tab is closed, it reloads, it moves to another page) | Its calls are cancelled in Floti. A program one of them started is stopped. |
| The page's process ends | The same, once Floti notices the channel closed. |
| The plugin is reloaded, turned off or removed | Every call of the plugin is cancelled and every program it started is stopped. Its background module is ended with its timers. Its service is stopped, and requests waiting for it fail with `unavailable`. Its status item and badge are cleared. |
| Floti quits | Every call is cancelled, open secret dialogs resolve `missing`, every service is stopped. |
| Your `AbortSignal` fires (`fetch` only) | That call rejects with `AbortError` and its request is aborted. |
| Two minutes pass (`fetch`) | Rejects with `timeout`. |
| `timeoutMs` passes (`exec`) | The program and everything it started are stopped, and the call resolves with `timedOut: true`. |

Only `fetch` can be cancelled by the page.

## TypeScript

The SDK types the whole bridge. Once the SDK is installed in your project
(see [Plugin quick start](Plugin-Quick-Start#2-install-the-sdk)), add the
global types for your pages once, in a `.d.ts` file or `tsconfig.json`'s
`types`:

```ts
/// <reference types="@floti-dev/plugin-sdk/global" />
```

That types `window.floti` and the global `floti` as `FlotiBridge` (and
`window.helm` and `helm` for a version 1 page).

A background module has a `floti` of its own, `FlotiBackground`, whose calls
that need a window are typed as promises that reject. Check it apart from the
pages, with a `tsconfig.json` of its own whose `lib` has no DOM
(`["ES2023", "WebWorker"]` is the closest to what the module has), and:

```ts
/// <reference types="@floti-dev/plugin-sdk/background" />
```

The individual types are exported for your own code:

```ts
import type {
  ApiVersion,
  BackgroundEvents,
  ExecResult,
  FlotiBackground,
  FlotiBridge,
  HelmContext,
  HelmError,
  HelmErrorCode,
  HelmEvents,
  HelmTheme,
  PluginManifest,
  PluginSession,
  SecretState,
  SessionStartRequest,
  SessionStartResult,
  SettingValue,
  StatusItem,
  ToolCall,
  ToolHandler,
  ToolSession
} from '@floti-dev/plugin-sdk'
```

Helpers that keep the bridge's state current in a page are in the SDK: stores
for any framework, which Svelte reads as they are, Vue composables and React
hooks. They find whichever bridge the page has. See [Frameworks](Plugin-Frameworks).
