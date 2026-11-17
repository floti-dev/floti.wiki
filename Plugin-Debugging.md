# Debugging plugins

A plugin's failure shows in the plugin's own place: its row and page in
Settings, or the panel or tab it happened in. Floti never reports a plugin
problem with a toast, a dialog or anything else in its own chrome, and one
plugin failing never takes Floti or another plugin with it.

That also means Floti does not catch your mistakes for you. An exception in
your page's script is not shown anywhere, and there are no developer tools for
plugin pages in an installed Floti. Your background module has no debugger,
but what it writes with `console` and every error it does not catch go to the
plugin's log. This page covers where to look, what each failure looks like,
and the mistakes that cause most of them.

## Where failures show

| What went wrong | Where you see it |
|---|---|
| The manifest is invalid, a file it names is missing, the `apiVersion` is not supported, or the id is taken | **Settings > Plugins** lists the plugin as **Not loaded**. Its page says why. It has no rail button, panel, tabs or commands. |
| A panel's or tab's page is missing, or never connects | The surface shows *Notes board did not load*: "The page did not load. It may be missing from the plugin folder, or still being built." |
| A page's process ended (it crashed, ran out of memory, or was ended from Task Manager) | The surface shows *Notes board stopped*: "The page ended unexpectedly." Every surface of the plugin that shared that process shows it at once. |
| The background module threw as it started, failed an import, or ran past its 128 MB of memory | The plugin's Settings page: *Its background page stopped: (the reason). Reload starts it again.* The log notes `background script stopped: (the reason)`. The status item and badge disappear. |
| The background module threw later, in a timer, a listener or a handler | The plugin's **Log**, as a red `Uncaught ...` or `Uncaught (in promise) ...` line. The module keeps running. |
| The service will not start or keeps crashing | The plugin's Settings page, under **Programs**: the service's state (`crashed`, `failed`) and last error, and the plugin's log. |
| A bridge call failed | Only your code knows: the call rejects with an error whose `code` says why. |
| A session's tool call failed | The session reads why. [Every message](Plugin-Tools-for-Sessions#when-a-call-fails). The plugin's **Log** notes each call. |
| A page's script threw | Nowhere. Floti does not see it. |

Each failed surface has **Reload**, which loads that page again, and
**Plugin settings**, which opens the plugin's Settings page.

## The plugin's page in Settings

**Settings > Plugins > (the plugin)** is the first place to look:

- **Status**: on, off, or `Not loaded:` with every reason; warnings about the
  manifest below it; the memory and CPU its processes are using; the state of
  its background (*Its background page is running.*).
- **Network**, **Programs**, **Secrets** and **Sessions**: exactly what the
  loaded manifest declares, and whether each secret is stored and allowed. If
  something you added is not listed, Floti has not read it: check the
  manifest and reload.
- **Tools for sessions**: the tools the loaded manifest declares, which are
  read-only, and whether sessions are offered them.
- **Log**: see below.
- **Reload**: reads the folder again and restarts every page, the background
  and the service. Use it after fixing anything Floti did not pick up by
  itself.

### The log

The log keeps the last 1000 lines, newest at the bottom, and refreshes every
two seconds while the page is on screen. It holds:

- what Floti noted about the plugin: `not loaded: ...`,
  `reloaded: pages/panel.js changed`, `background script started`,
  `background script stopped: ...`;
- what the background module wrote with `console`: `log`, `info` and `debug`
  as they are, `warn` and `error` in red, and each error it did not catch, as
  `Uncaught ...` or `Uncaught (in promise) ...`;
- each tool call a session made: `add_note called by session "api-fix"`;
- what the service printed, stdout and stderr (stderr in red), and Floti's
  notes about it: `started service/main.mjs, listening on 127.0.0.1:...`,
  `it exited with code 1; starting it again in 1s`,
  `it did not listen on 127.0.0.1:... within 20s, so it was stopped; ...`.

It does **not** hold your pages' `console` output, their uncaught exceptions,
or the output of programs run with `floti.exec` (that goes back to the code
that ran them). The log lives in memory and starts empty each time Floti's
host starts.

## Seeing what your code does

Without developer tools, make the page tell you:

- **Show errors on the page.** Catch failures from bridge calls and render the
  message, for example in a `helm-empty` block. Every bridge error has a `code`
  and a sentence in `message` that says exactly what Floti refused.

  ```js
  async function load() {
    try {
      render(await (await floti.fetch('https://api.example.com/items')).json())
    } catch (error) {
      showProblem(`${error.code ?? error.name}: ${error.message}`)
    }
  }
  ```

- **Catch everything else** with a global handler while you develop:

  ```js
  window.addEventListener('error', (event) => showProblem(event.message))
  window.addEventListener('unhandledrejection', (event) => showProblem(String(event.reason)))
  ```

  A `SyntaxError` that stops a whole classic script file is reported through
  `window.addEventListener('error', ...)` only if the handler was installed by
  an earlier script, so put it in a small file of its own, loaded first.

- **Log from the background module.** `console.log` there goes straight to the
  plugin's log, so it is the background's debugger. Name what you log, since
  the log does not say which line wrote it:
  `console.log('sync: fetched', items.length, 'items')`.
- **Use the status item from the background**, which has no screen:
  `floti.status.set({ text: 'Sync failed', tone: 'danger', tooltip: error.message })`.
- **Send a page's diagnostics to the log.** A page can post them on a
  `BroadcastChannel` the background module logs, or to the service, whose
  output goes to the log too.

### Running Floti from source

If you build Floti from its repository (its README covers `pnpm install` and
`pnpm dev`), two things help:

- **`FLOTI_PLUGINS`** registers plugin folders every time the development
  build starts, which you need because `pnpm dev` starts from a fresh copy of
  your database on each launch. Give absolute paths, separated by `;`:

  ```powershell
  $env:FLOTI_PLUGINS = "C:\Users\you\src\notes-board;C:\Users\you\src\hello"
  pnpm dev
  ```

  `FLOTI_PLUGINS` works in `pnpm dev` only. An installed or portable Floti,
  and `pnpm dev:live`, ignore it; there you add folders in Settings.

- **`pnpm dev --drive`** starts the development build with Chromium's remote
  debugging port open on `127.0.0.1:9333`, which Chromium's own developer
  tools can attach to, plugin frames included. A version 2 background module
  runs in the host, not in a frame, so it is not among them: read the log.

## Crashes, hangs and reloads

- **A page that throws keeps running.** Only the code after the throw is lost.
  The same goes for a background module that throws in a timer, a listener or
  a handler.
- **A page whose process ends** shows *stopped* on every surface that shared
  its process. Press **Reload** on the surface. Floti and other plugins carry
  on.
- **A page that hangs** (an endless loop) freezes the plugin's own pages,
  never Floti's window. Turn the plugin off in Settings, fix it, and turn it
  on.
- **A background module that hangs** holds only its own thread in the host.
  Its tool calls and timers stop answering. Turning the plugin off or
  reloading it ends the module wherever it is.
- **The background is never restarted by itself.** A module that dies on
  start would otherwise restart forever. Fix it, then **Reload** in Settings.
- **The service is restarted after a crash** with a growing delay, and given
  up on after five crashes in a minute until you reload.
- **A reload that finds the plugin broken unloads it.** Its rail button
  disappears and its open tabs close. Fix the manifest and save; while it is
  broken Floti watches the whole folder (except `node_modules` and `.git`), so
  the save that fixes it loads it again. Reopen the tabs you need.

## Common mistakes

### A page shows but nothing on it works

The HTML is there, but buttons do nothing and no data loads. The page's script
never ran, or stopped at its first call. In order of likelihood:

- **`floti is not defined`.** The manifest says `"apiVersion": 1`, whose pages
  get `window.helm`. Set `"apiVersion": 2`, or call `helm` in a version 1
  plugin. See [API versions](Plugin-API-Versions).
- **A top-level `const floti = window.floti` (or `let floti`) in a classic
  script.** Floti defines `window.floti` so it cannot be redeclared, and the
  browser rejects the whole file with `SyntaxError: Identifier 'floti' has
  already been declared`. Use the global `floti` directly, or name your
  variable something else. Module scripts (`type="module"`) and bundled code
  are not affected.
- **An inline `<script>`.** The page's policy allows scripts from the plugin's
  own files only. Move the code to a `.js` file and load it with
  `<script src="...">`. Inline event handlers (`onclick="..."`) are blocked
  for the same reason; use `addEventListener`.
- **A script from a CDN.** Remote scripts are blocked. Ship the file in the
  plugin.
- **A path that does not resolve.** A Vite build without `base: './'` writes
  `/assets/...` URLs that point at the wrong place. Keep asset URLs relative.

### The plugin will not load

| Message in Settings | Fix |
|---|---|
| `background: background/main.js does not exist - has the plugin been built?` | Run your build, or point the manifest at where the build writes. Entries name built files (`dist/...`), never sources. |
| `apiVersion 3 is not supported: this host runs apiVersion 1, 2 plugins` | Set `"apiVersion": 2`. A plugin that says a higher version was written for a newer Floti: update Floti. |
| `background must be a .js or .mjs module at apiVersion 2, and a .html page at apiVersion 1` | A version 2 background is a module, not a page. Point `background` at the script, without its HTML. [API versions](Plugin-API-Versions) has the steps. |
| `a plugin with the id "notes-board" is already loaded from C:\Users\you\...` | Two registered folders use one id: a copy of the plugin, often. Remove one, or change the id. |
| `There is no helm-plugin.json in ...` (when adding) | Choose the folder that holds the manifest, not its parent or `dist/`. |
| Anything else | Run `helm-plugin validate` (`npm run validate` in a plugin `create` made); it prints every problem at once. See [validation](Plugin-Manifest-Reference#how-validation-reports-problems). |

### The background module

| Symptom | Cause and fix |
|---|---|
| `ReferenceError: window is not defined` (or `document`, `localStorage`, `indexedDB`, `fetch`, `crypto`) | The module has `floti`, `BroadcastChannel`, timers, `console` and the web's data types (`URL`, `Headers`, `TextEncoder`, `AbortController` and the like), and nothing else. Use `floti.fetch` for requests and keep data in the service. |
| `Refused to import lodash: a background script imports only its plugin's own files, by a path starting ./ or ../` | Bundle the module into one ES module, or into modules whose imports are relative. `node:` and URLs are refused the same way. |
| `Refused to import ../../shared.js: it is outside the plugin's folder, ...` | Everything the module imports lives inside the plugin folder. |
| `floti.open`, `floti.tabs.open`, `floti.secrets.request`, `floti.sessions.start` or `floti.sessions.list` rejects with `unavailable` | Each needs a window: `floti.sessions.list needs a client: ...`. Do it from a page, and tell the page on a `BroadcastChannel`. The module hears the sessions through `floti.on('sessions')`. See [what a background module has](Plugin-Bridge-API#in-a-background-module). |
| `floti.fetch` rejects with `A fetch body in a background script is a string, bytes or URLSearchParams` | Send JSON as a string with a `content-type` header. There is no `FormData` or `Blob` in the module. |
| The status item and badge disappeared, and Settings says *Its background page stopped* | The module crashed. The reason is in the log's `background script stopped: ...` line. Fix it and press **Reload**. |

### Requests

| Symptom | Cause and fix |
|---|---|
| `fetch`, `XMLHttpRequest`, `WebSocket` or `EventSource` fails at once | The page has no network of its own. Use `floti.fetch`. WebSockets and streams are not available at all. |
| `floti.fetch` rejects with `not-declared` | The origin is not in `network`. Matching is exact on scheme and port. `https://*.example.com` does not cover `https://example.com`. A relative URL resolves against the plugin's own origin and is refused. A redirect to another origin fails the same way: add that origin too. |
| `fetch('./data.json')` of the plugin's own file fails | `connect-src 'none'` covers the plugin's own origin too. Import the data into your bundle, or put it in a script file. |
| `floti.fetch` rejects with `secret` | The message says which check failed: not declared, not stored, not allowed for this plugin, or not allowed for this host. `secrets.state` can say `ready` while the user did not tick the host you are calling; ask them to edit the secret in **Settings > Secrets**. |
| The server receives `{{ api-token }}` literally | A placeholder has no spaces: `{{api-token}}`. Anything else is plain text. |
| The server says the JSON body is invalid | Put the placeholder inside a JSON string: `"{{api-token}}"`. |
| The token is missing after a redirect | A redirect to another origin drops `Authorization`, `Cookie` and `Proxy-Authorization`, as browsers do. Call the final URL directly. |
| `network` with "the response is over 32 MB" | Page through the API instead of fetching everything at once. |
| `timeout` with "no answer from ... within 120s" | The whole request, redirects included, has two minutes. Ask for less at once. |
| A remote image or web font is blank | The page's policy loads images and fonts from the plugin only. Fetch images with `floti.fetch` and use a `blob:` URL; ship fonts in the plugin. |

### Programs and the service

| Symptom | Cause and fix |
|---|---|
| `exec` rejects with `not-declared` | The name is not a key of `exec`. The call passes the key, never the program's path. |
| `exec` rejects with `not-found` | The program is not on `PATH` (`git was not found on this computer`). A program installed after Floti's host started is found once the host restarts. A script in the plugin folder needs a slash: `./lint.cmd` or `tools/lint.cmd`, because a bare `lint.cmd` is looked up on `PATH`. |
| `exec` of a Node script fails with `not-found` | `"command": "node"` runs the user's own Node, which may not be installed. Only a `service` with `"node"` uses the Node that comes with Floti. |
| `exec` rejects with `unavailable` | The plugin already has eight programs running. Wait for some to finish. |
| `exec` resolves with `timedOut: true` | It ran past `timeoutMs` (60 seconds by default). Pass a larger one, up to 10 minutes. |
| `service:` requests reject with `service` | Read the log. The service must listen on `127.0.0.1` at `HELM_SERVICE_PORT` within 20 seconds. Listening on `localhost` can bind only `::1`, which Floti does not check. |
| The service answers every request with 401 | Node lower-cases header names: read `req.headers['helm-service-token']`, and compare it with `HELM_SERVICE_TOKEN`, which changes every start. |
| The service stays `failed` after the user stored a secret | A `{{key}}` in its `env` could not be filled when it first started, and Floti does not retry. Press **Reload**. Check `floti.secrets.state` before the first `service:` request. |
| The plugin reloads over and over | Something writes into a folder Floti watches (one that holds a page, the icon, the background or the service script), so each write reloads the plugin and restarts the service. Write data elsewhere. |

### Tools for sessions

| Symptom | Cause and fix |
|---|---|
| A session does not have the tools | A session's MCP servers are fixed when it starts, so start a new session after turning the plugin or its tools on. Only sessions Floti starts get them, never `claude` run in another terminal. Check the plugin is on and **Offer to sessions** is ticked, then run `/mcp` in the session to look for `floti-plugin-<id>`. |
| A tool you added or renamed is missing | The session read the list of tools when it started. Start a new one. |
| The session reads `... has no handler for ...` | No handler was registered within 15 seconds of the call. Register at the top level of the background module, not after an `await`, and use the manifest's key exactly. |
| `floti.tools.handle` throws `invalid` | It was called in a panel or a tab. Only the background answers tools. |
| The session reads `The plugin's background script stopped ...` | The module crashed or failed to load. Fix it and press **Reload**. |
| A handler gets arguments the schema does not allow | Floti does not check arguments against `inputSchema`. Check them in the handler. |
| A handler keeps working after the user interrupted the session | Pass the handler's `signal` to `floti.fetch`, and stop when it aborts. |
| The answer is too long | Return fewer fields, or take a limit or a filter argument. 1,000,000 characters is the most, and every answer costs the session context. |
| A read-only tool still asks | The session started before the tool was marked `readOnly`: start a new one. Otherwise a rule in the user's Claude Code settings asks for it. |
| The manifest is refused over a tool's name | The plugin's id and the tool's name together make the name a session sees, `mcp__floti-plugin-<id>__<tool>`, 64 characters at most. Shorten either. |

### Surfaces

| Symptom | Cause and fix |
|---|---|
| A second panel never appears | Floti shows only the panel `rail.panel` names. |
| A panel action does nothing in a tab | `action` goes to the rail panel only. |
| A command without `tab` never reaches the panel | With a background, commands go there and only there. |
| The status item or badge disappeared | They are cleared when the plugin reloads, is turned off, or its background crashes. Set them again when your code starts. |
| The badge never shows | It is drawn on the rail button; a plugin without `rail` has nowhere to show it. |
| The plugin's tabs closed | The plugin was turned off, removed, or failed to load on a reload. They do not reopen by themselves. |
| A tab opened twice, or not at all | Parameters are the tab's identity: the same parameters bring the same tab forward. Invalid parameters (over 16 keys, nested objects, strings over 512 characters) fail with `invalid`. |
| Edits do not show | The file is not in a watched folder: a page at the plugin's root is watched as a single file, and scripts in another top-level folder are not watched. Keep pages and their files together in a folder, or press **Reload**. |
| A shortcut in your page also triggers Floti | Call `event.preventDefault()` in your `keydown` handler, and Floti will not see it. |
| `alert`, `confirm`, `prompt`, `window.open` or a link does nothing | Plugin frames have no popups, modal dialogs or navigation off their origin. Draw your own confirmation in the page. For a link, handle the click and call [`floti.open`](Plugin-Bridge-API#open), which opens an `https` address in Floti's Browser tab. |
| `floti.open` or `floti.sessions.start` rejects with `not-allowed` | It was not called from a click or key press the user just made in a panel or a tab: from a timer, or on page load. Call it from the handler itself. |
| `floti.open` rejects with `busy` | The plugin opened a link less than a second ago, usually a double click. |
| `floti.sessions.start` rejects with `busy` | A session the plugin asked for is still on screen waiting for the user. |
| `floti.sessions.start` rejects with `invalid` | `cwd` is not an absolute path to an existing folder, or `prompt` is more than one line, over 2000 characters, holds a `"` or starts with `-`. The message names the rule. See [Plugin sessions](Plugin-Sessions#starting-a-session). |
| `floti.sessions.list` does not list a session | Only sessions Floti's host has run since it started are listed, never `claude` run in another terminal. |
| Each `floti.tabs.open` opens a tab in the pane | The manifest has no `"pageStrip": true`. |
| A form reloads nothing and submits nothing | Form submission is blocked. Handle `submit` and call `event.preventDefault()`. |
| An element with `hidden` still shows | A primitive class that sets `display` outranks the browser's `hidden` rule. Add `[hidden] { display: none !important; }` to your CSS. |
| The React hooks are empty, or "Invalid hook call" | The SDK is linked from a folder outside your project (`file:` or `npm link`), so React is being resolved next to it. Install the SDK from npm, or add `resolve: { dedupe: ['react', 'react-dom'] }` to your Vite config. See [the setup](Plugin-Styling-and-React#viteconfigts). |
| WebAssembly fails with a `CompileError` | The page's policy has no `'wasm-unsafe-eval'`, so WebAssembly cannot compile in a plugin page. Run that code in the service instead. |

## Still stuck

Check the plugin against the sample in Floti's repository,
`examples/sample-plugin`. It is a version 2 plugin that uses every surface, a
background module, a secret, a program, a service and tools, and it is the
plugin Floti's own end-to-end tests drive, so it is known to work.
