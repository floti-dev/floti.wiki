# Network, secrets and programs

A plugin page cannot reach anything by itself. Its Content-Security-Policy
says `connect-src 'none'`, so `fetch`, `XMLHttpRequest`, `WebSocket` and
`EventSource` all fail, and it has no Node. A background module has no global
`fetch`, file system or processes of its own either. Both get out through
three doors, each declared in the manifest and enforced by Floti's host on the
computer the plugin runs on:

| Door | Manifest | Calls | Reaches |
|---|---|---|---|
| [floti.fetch](#flotifetch) | `network` | `floti.fetch(url, init)` | The origins listed, over HTTP(S). |
| [Programs](#programs) | `exec` | `floti.exec(name, args)` | Programs on the computer, run as the user. |
| [Service](#services) | `service` | `floti.fetch('service:/path')` | One long-running process of the plugin's own. |

[Secrets](#secrets) are filled into requests and program environments on the
way through, without the page or the module ever seeing them.

A version 1 page calls the same doors as `helm.fetch` and `helm.exec`. See
[API versions](Plugin-API-Versions).

## floti.fetch

```json
"network": ["https://api.example.com", "https://*.example.com"]
```

```js
const response = await floti.fetch('https://api.example.com/items?limit=20', {
  headers: { accept: 'application/json', authorization: 'Bearer {{api-token}}' }
})
const items = await response.json()
```

`floti.fetch` takes what `fetch` takes and resolves with a `Response`. Floti's
host, not the page, sends the request:

1. The bridge takes your arguments apart into a URL, method, headers, body and
   redirect mode, and hands them to the host. A page builds a standard
   `Request` to do it; a background module does the same with its own
   `Headers` and `URL`.
2. The host checks the URL: `http` or `https`, no user name or password in it,
   and an origin that matches an entry in `network`. Otherwise the call fails
   with `not-declared` (or `invalid`) and nothing is sent.
3. The host fills in any `{{key}}` secrets, checking each against what the user
   allowed for this plugin and this host.
4. The host sends it, through the system's proxy settings, with certificates
   checked by the operating system.
5. A redirect is not followed blindly. The host checks the next URL against
   `network` and sends a new request built from your original one, one hop at
   a time.

A version 2 background module's `floti.fetch` is held to the same rules as a
page's.

### What differs from browser fetch

| | `floti.fetch` |
|---|---|
| **Reach** | Only origins in `network`, and the plugin's own service. Matching is exact on scheme and port; `*.example.com` covers subdomains but not `example.com` itself. |
| **Relative URLs** | Always pass a full URL. In a page a relative URL resolves against the page's own `floti-plugin://` origin and is refused; in a background module it throws a `TypeError`. |
| **CORS** | Does not apply. The host sends the request, so there is no preflight, and an API in your list answers whether or not it allows browser callers. |
| **Cookies** | Floti adds none and keeps none. Put credentials in a header. |
| **Cache** | Nothing is cached. |
| **Redirects** | Followed by the host one hop at a time, each hop checked against `network`; a hop to an unlisted origin fails with `not-declared`. A hop to another origin drops `Authorization`, `Cookie` and `Proxy-Authorization`. A 303, or a 301 or 302 answering a `POST`, becomes a `GET` without a body, as in browsers. At most 20 requests in all, the first one included. `redirect: 'manual'` returns the redirect itself with its status and headers (and an empty body); `redirect: 'error'` fails with `network`. |
| **Headers** | In a page, headers a browser never lets a page set (`Cookie`, `Origin`, `Referer` and the like) are dropped by the page's own `Request` before the host sees them. The host drops `Host`, `Content-Length`, `Connection`, `Keep-Alive`, `Transfer-Encoding`, `Upgrade`, `TE`, `Trailer`, `Expect` and `Proxy-Connection`, which the transport sets. |
| **Options** | Only `method`, `headers`, `body`, `redirect` and `signal` matter. `mode`, `credentials`, `cache`, `referrer`, `integrity` and `keepalive` are ignored. |
| **Methods** | Anything but `CONNECT`, `TRACE` and `TRACK`. |
| **Bodies** | The whole request body is read before sending, and the whole response is received before the promise resolves. There is no streaming, so server-sent events and long-lived streams do not work. In a background module a body is a string, bytes or `URLSearchParams`, and the `Response` reads as `text()`, `json()`, `arrayBuffer()` or `bytes()`. |
| **Limits** | A URL of 8192 characters, 200 headers, a request body of 16 MB, a response of 32 MB, two minutes for the whole request (then it fails with `timeout`). |
| **Certificates** | Verified by the operating system. A self-signed certificate is accepted only on loopback (`127.0.0.1`, `localhost`, `::1`), and loopback requests skip the proxy. |
| **Cancelling** | An `AbortSignal` cancels the request; the call rejects with `AbortError`. |

The error codes and their causes are in the
[bridge reference](Plugin-Bridge-API#errors).

### Showing a remote image

The page's policy allows images from its own origin, `data:` and `blob:`
only, so `<img src="https://...">` stays blank. Fetch the image through Floti
instead (its origin must be in `network`):

```js
async function showAvatar(img, url) {
  const response = await floti.fetch(url)
  if (!response.ok) return
  img.src = URL.createObjectURL(await response.blob())
}
```

## Secrets

A secret is a value, such as a token or an API key, that the user stores in
Floti so a plugin can use it without ever holding it. The plugin writes
`{{key}}` where the value goes. Floti's host puts the value there at the last
moment, after checking that the user allowed it. **No page or background
module ever sees a secret's value**, so a page that renders untrusted content
cannot leak one.

### Declare, then ask

1. List the keys in the manifest:

   ```json
   "secrets": ["api-token"]
   ```

2. Optionally, add a `secret` field to `settings`, so the plugin's Settings
   page shows whether it is stored, with a button to add it:

   ```json
   "settings": [{ "key": "token", "type": "secret", "label": "API token", "secret": "api-token" }]
   ```

3. When the plugin needs it, check and ask, from a panel or a tab:

   ```js
   async function ensureToken() {
     if ((await floti.secrets.state('api-token')) === 'ready') return true
     return (await floti.secrets.request('api-token')) === 'ready'
   }
   ```

`secrets.request` opens Floti's dialog, *Notes board needs api-token*. The
user pastes the value and confirms where it may go: this plugin is ticked and
locked, and the origins in the plugin's `network` are ticked as hosts. They can
untick hosts, add hosts, and allow other plugins. The `secrets` event tells
every page of the plugin, and its background, when any secret's state changes.

Only a page can ask. In a version 2 background module `secrets.request`
rejects with `unavailable`; `secrets.state` works there, so the module can
check and leave the asking to a page. See
[what a background module has](Plugin-Bridge-API#in-a-background-module).

The user can also add and change secrets in **Settings > Secrets**, which
lists every secret by key with its hosts and plugins, and never shows a value.
Editing who may use a secret does not require typing the value again.

### Two lists the user controls

Each stored secret carries:

- **Plugins**: the plugin ids that may use it. A plugin not on the list sees
  the secret as `missing`. It is not told the secret exists.
- **Hosts**: the origins the value may be sent to, written like `network`
  entries (`https://api.example.com`, `https://*.example.com`). A secret with
  no hosts can be used only in program and service environments.

`floti.secrets.state` reports only the first list. A `ready` secret still fails
with `secret` in a request to a host the user did not allow.

### Where `{{key}}` is replaced

| Place | How the value is written |
|---|---|
| The URL's path and query | Percent-encoded. Never in the scheme, host or port: a `{{key}}` in the host fails with `invalid`. |
| A header's value | As it is. Never in a header's name. A value containing a line break fails with `secret`. |
| A body sent as `application/json` (or any `+json` type) | Escaped as the contents of a JSON string. Write the placeholder inside quotes: `{"token": "{{api-token}}"}`. |
| A body sent as `application/x-www-form-urlencoded` | Percent-encoded. The encoded form `%7B%7Bapi-token%7D%7D` that `URLSearchParams` produces is recognised too. |
| Any other text body | As it is. |
| A body that is not UTF-8 text | Left untouched. |
| `env` values of an `exec` program or the `service` | As it is. |

```js
// A query parameter
await floti.fetch('https://api.example.com/search?q=floti&key={{api-token}}')

// A JSON body
await floti.fetch('https://api.example.com/items', {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify({ title: 'New item', token: '{{api-token}}' })
})

// A form body
await floti.fetch('https://auth.example.com/token', {
  method: 'POST',
  body: new URLSearchParams({ grant_type: 'client_credentials', client_secret: '{{api-token}}' })
})
```

### The checks, in order

For every `{{key}}`, before anything is sent:

1. The manifest's `secrets` declares the key.
2. A value is stored under it.
3. The user allowed this plugin.
4. For a request, the user allowed this request's host.
5. The value can be decrypted on this computer.

Any failure stops the request with a `secret` error that names the reason,
such as `the secret "api-token" may not be sent to https://evil.example`.

On a redirect, the host builds the next hop from your original headers and
body and fills secrets again for the new host, so a value never follows a
redirect somewhere it is not allowed to go. The URL a server sends in
`Location` is never searched for `{{key}}`, so a server cannot ask for a
secret by name.

Requests to the plugin's own service may not contain `{{key}}`. The service
gets secrets through its `env`.

### Storage

Values are encrypted with the operating system's store for the user (DPAPI on
Windows, a key kept in the Keychain on macOS and in the Secret Service on
Linux) and kept in the host's database. If the computer cannot encrypt, for
example Linux with no Secret Service, Floti refuses to store any secret rather
than store it in plain text, and Settings says so. A value can be up to 16 KB.

When a plugin is removed, its remove dialog offers to delete the secrets that
only that plugin was allowed to use. A secret another plugin may also use is
kept.

A program or service that receives a secret in its environment can see the
value. If it prints it, the output (and so the page) has it. Never echo a
secret.

## Programs

```json
"exec": {
  "git": "git",
  "lint": { "command": "tools/lint.cmd", "args": ["--format", "json"], "env": { "API_TOKEN": "{{api-token}}" } }
}
```

```js
const { exitCode, stdout, stderr, timedOut } = await floti.exec('git', ['status', '--porcelain'])
if (exitCode !== 0) showError(stderr)
```

The key (`git`, `lint`) is the only name a page or the background can use. It
never passes a path or a command line, so a plugin cannot run anything the
manifest does not name.

### How Floti finds the program

| `command` | Found as |
|---|---|
| A bare name: `git` | Looked up on `PATH` the way a terminal does. A name with no extension tries each one in `PATHEXT` (`.COM`, `.EXE`, `.BAT`, `.CMD`, ...). The host uses the `PATH` it was started with, so a tool installed after the host started is found once the host restarts. |
| A path with a slash: `tools/lint.cmd` | Relative to the plugin folder, and must stay inside it after links are followed. |
| An absolute path: `C:\Tools\lint.exe` | Used as it is. Avoid it in a plugin you share: it will not exist on another computer. |

A program that is not found fails the call with `not-found`. Programs are not
checked when the plugin loads.

To run a Node script with `exec`, run `node` with the script as an argument:
`{ "command": "node", "args": ["programs/report.mjs"] }`. That uses the
user's own Node, which must be on `PATH`. Only a [service](#services) can use
the Node that comes with Floti.

### How it runs

- **No shell.** The manifest's `args`, then the call's `args`, go to the
  program as an array. Text a user typed into your page is an argument, never
  a command. A `.cmd` or `.bat` file, which Windows can only run through
  `cmd.exe`, is run that way with every argument quoted for it.
- **In the plugin folder.** The working directory is the plugin's folder.
- **With the user's environment**, less Floti's own internals (variables named
  `FLOTI_*`, `ELECTRON_*`, `VITE_*` and `CLAUDE*`, `NODE_OPTIONS`, `NODE_ENV`),
  plus the manifest's `env` with secrets filled in.
- **Without a window.** No console window appears.
- **Input**: `options.stdin`, a string of up to 16 MB, is written to the
  program's standard input, which is then closed.
- **Output**: stdout and stderr are returned as UTF-8 text, up to 16 MB each.
  A program that writes more is stopped and the call fails with `invalid`.
  Output is returned to the caller only; it does not go into the plugin's log.
- **Time**: `options.timeoutMs`, 60 seconds by default and at most 10 minutes
  (a larger value is treated as 10 minutes). A program that runs out of time
  is stopped together with everything it started, and the call resolves with
  `timedOut: true` and `exitCode: null`.
- **Exit codes**: a non-zero exit resolves normally. Check `exitCode`.
- **At most 8 at once** per plugin. A ninth call fails with `unavailable`.
- **No cancelling from the call.** A program ends when it exits, times out, or
  the plugin is reloaded, turned off or removed. A page that closes while a
  program it started is running also stops it.
- Up to 256 arguments from the call, none containing a NUL character.

### Run-time errors

| `code` | When |
|---|---|
| `not-declared` | The name is not a key of `exec`. |
| `invalid` | Bad arguments or options, or more than 16 MB of output. |
| `unavailable` | Eight programs are already running, or the plugin is off. |
| `secret` | A `{{key}}` in `env` cannot be filled. |
| `not-found` | The program does not exist or could not be started. |

A plugin that declares any program or a service is marked in its Settings page
as one that **runs programs on this computer, with your rights**, with each
program and its fixed arguments listed. That is accurate: Floti does not limit
what a program reads, writes or connects to.

## Services

One long-running process that Floti's host starts, watches and stops for the
plugin. Use it to keep a connection open, keep the plugin's data, cache work
between requests, or wrap a library that needs Node.

```json
"service": { "node": "service/main.mjs", "start": "demand", "env": { "API_TOKEN": "{{api-token}}" } }
```

| Field | What it does |
|---|---|
| `node` | A `.js`, `.mjs` or `.cjs` script in the plugin folder, run by the Node.js that comes with Floti. The user needs no Node install. |
| `command` | Any program instead, found as for `exec`. Exactly one of `node` and `command`. |
| `args`, `env` | As for `exec`. `env` values may use `{{key}}`. |
| `start` | `"demand"` (the default): started by the first `service:` request, which waits for it. `"enable"`: started when the plugin is turned on. |

### The contract

Floti gives the process, in its environment:

| Variable | Value |
|---|---|
| `HELM_SERVICE_PORT` | A free port. Listen on it, on `127.0.0.1`. |
| `HELM_SERVICE_TOKEN` | A random token, new each time the service starts. |
| `HELM_PLUGIN_ID` | The plugin's id. |

plus the user's environment (filtered as for programs) and the manifest's
`env`. Its working directory is the plugin folder.

- It has **20 seconds** to start listening. The host checks by connecting to
  the port; a service that is not listening by then is stopped and counted as
  a crash.
- **Every request from Floti carries the token** in the `Helm-Service-Token`
  header. Answer anything without it with 401. A plugin cannot set that header
  itself; the host removes it and adds the real one.

```js
// service/main.mjs
import { createServer } from 'node:http'

const port = Number(process.env.HELM_SERVICE_PORT)
const token = process.env.HELM_SERVICE_TOKEN
const started = Date.now()

createServer((req, res) => {
  if (req.headers['helm-service-token'] !== token) {
    res.writeHead(401).end()
    return
  }
  if (req.url === '/health') {
    res.writeHead(200, { 'content-type': 'application/json' })
    res.end(JSON.stringify({ ok: true, upMs: Date.now() - started }))
    return
  }
  res.writeHead(404).end()
}).listen(port, '127.0.0.1', () => console.log(`listening on ${port}`))
```

### Reaching it from a page or the background

```js
const health = await (await floti.fetch('service:/health')).json()
```

`service:/path?query` goes to `http://127.0.0.1:<port>/path?query` with the
token. It needs no `network` entry. Everything else about `floti.fetch` holds:
two minutes, 32 MB, the whole response at once. A request may not contain
`{{key}}`, and a redirect must stay on the service. Errors:

- `service`: it is not running and could not be started.
- `unavailable`: it was stopped (the plugin reloaded or was turned off) while
  the request waited.
- `not-declared`: the manifest has no `service`.

A background module has no storage of its own, so a plugin whose background
keeps data keeps it in its service and reaches it this way.

### Lifetime

- **Started** on the first `service:` request, or when the plugin is turned on
  for `start: "enable"`.
- **Restarted after a crash**, after 1 second, then twice as long each time up
  to 30 seconds. A service that ran for 30 seconds before crashing starts again
  from 1 second.
- **Given up on** after five crashes inside a minute. It stays failed, and
  every `service:` request fails with `service`, until the plugin is reloaded.
- **Stopped**, with every process it started, when the plugin is turned off,
  reloaded or removed, and when the host stops.
- **Logged.** Each line it prints goes to the plugin's log in Settings
  (stderr in red), with Floti's notes about starting, crashing and restarting.
  The log keeps the last 1000 lines and starts empty each time the host
  starts.
- **Shown** on the plugin's Settings page: its state (`stopped`, `starting`,
  `running`, `crashed`, `failed`), process id, port, crash count and last
  error.

### Two traps

- **A secret its `env` needs must be stored before it first starts.** If a
  `{{key}}` in `env` cannot be filled, the service fails without starting and
  stays failed until the plugin is reloaded, even after the user stores the
  secret. Check `floti.secrets.state` before the first `service:` request, and
  tell the user to press **Reload** if it failed anyway.
- **Do not write into a watched folder.** Floti reloads the plugin when files
  change in the top-level folders its manifest names, and that includes the
  service script's own folder. A service that writes its data there reloads
  the plugin, which restarts the service. Keep data elsewhere, for example in
  a folder of its own under `%LOCALAPPDATA%`. The same goes for programs.
  [Data and storage](Plugin-Data-and-Storage) has the conventions.

## Why it is built this way

- **The page is untrusted.** A plugin page often renders what a server sent
  it. If that content ever ran as script, it would run with the page's power.
  So the page has no network and no secrets: it can only ask Floti, and the
  host answers by the manifest.
- **The allowlist is the user's record.** Settings shows exactly which origins
  a plugin can reach. Checking every redirect hop against the list closes the
  common bypass, an allowed server redirecting somewhere else.
- **Secrets are bound twice.** Binding a value to hosts means even a plugin
  that turns hostile cannot carry a token to its own server. Binding it to
  plugins means a token stored for one plugin is not another's. Filling values
  in the host means no plugin script, however compromised, can read one.
- **Programs get arguments, not command lines.** With no shell, input from a
  page cannot become a second command.
- **Programs are honest about their power.** A program runs as you, outside
  every rule above, and Floti cannot change that. So Settings says so in plain
  words, lists each program, and turning the plugin off stops them all.
- **A service is locked to Floti.** Loopback only, a port chosen per run and a
  token that changes every start mean another process on the computer cannot
  drive it by guessing.
