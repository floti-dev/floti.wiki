# Debugging plugins

A plugin's failure shows in the plugin's own place: its row and page in
Settings, or the panel or tab it happened in. Helm never reports a plugin
problem with a toast, a dialog or anything else in its own chrome, and one
plugin failing never takes Helm or another plugin with it.

That also means Helm does not catch your mistakes for you. An exception in
your page's script is not shown anywhere, and there are no developer tools for
plugin pages in an installed Helm. This page covers where to look, what each
failure looks like, and the mistakes that cause most of them.

## Where failures show

| What went wrong | Where you see it |
|---|---|
| The manifest is invalid, a file it names is missing, the `apiVersion` is not supported, or the id is taken | **Settings > Plugins** lists the plugin as **Not loaded**. Its page says why. It has no rail button, panel, tabs or commands. |
| A panel's or tab's page is missing, or never connects | The surface shows *Notes board did not load*: "The page did not load. It may be missing from the plugin folder, or still being built." |
| A page's process ended (it crashed, ran out of memory, or was ended from Task Manager) | The surface shows *Notes board stopped*: "The page ended unexpectedly." Every surface of the plugin that shared that process shows it at once. |
| The background page failed to load or stopped | The plugin's Settings page: *Its background page stopped: (the reason). Reload starts it again.* The status item and badge disappear. |
| The service will not start or keeps crashing | The plugin's Settings page, under **Programs**: the service's state (`crashed`, `failed`) and last error, and the plugin's log. |
| A bridge call failed | Only your code knows: the call rejects with an error whose `code` says why. |
| A session's tool call failed | The session reads why, and the plugin's **Log** notes `<tool> failed: <message>`. [Every message](Plugin-Tools-for-Sessions#when-a-call-fails). |
| Your script threw | Nowhere. Helm does not see it. |

Each failed surface has **Reload**, which loads that page again, and
**Plugin settings**, which opens the plugin's Settings page.

## The plugin's page in Settings

**Settings > Plugins > (the plugin)** is the first place to look:

- **Status**: on, off, or `Not loaded:` with every reason; warnings about the
  manifest below it; the memory and CPU its pages and service are using; the
  state of its background page.
- **Network**, **Programs** and **Secrets**: exactly what the loaded manifest
  declares, and whether each secret is stored and allowed. If something you
  added is not listed, Helm has not read it: check the manifest and reload.
- **Tools for sessions**: the tools the loaded manifest declares, and whether
  sessions are offered them.
- **Log**: see below.
- **Reload**: reads the folder again and restarts every page, the background
  page and the service. Use it after fixing anything Helm did not pick up by
  itself.

### The log

The log keeps the last 500 lines, newest at the bottom, and refreshes every two
seconds while the page is on screen. It holds:

- what Helm noted about the plugin: `not loaded: ...`,
  `reloaded: pages/panel.js changed`, `reloaded from Settings`,
  `background page stopped: ...`;
- each tool call a session made, each that failed, and the tools switch:
  `add_note called by session "api-fix"`, `add_note failed: ...`,
  `tools turned off for every session`;
- what the service printed, stdout and stderr (stderr in red), and Helm's
  notes about it: `started ..., listening on 127.0.0.1:...`,
  `it exited with code 1; starting it again in 1s`,
  `it did not listen on 127.0.0.1:... within 20s; stopping it`.

It does **not** hold your pages' `console` output, uncaught exceptions, or the
output of programs run with `helm.exec` (that goes back to the page that ran
them). The log lives in memory and starts empty each time Helm starts.

## Seeing what your pages do

Without developer tools, make the page tell you:

- **Show errors on the page.** Catch failures from bridge calls and render the
  message, for example in a `helm-empty` block. Every bridge error has a `code`
  and a sentence in `message` that says exactly what Helm refused.

  ```js
  async function load() {
    try {
      render(await (await helm.fetch('https://api.example.com/items')).json())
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

  A `SyntaxError` that stops a whole script file is reported through
  `window.addEventListener('error', ...)` only if the handler was installed by
  an earlier script, so put it in a small file of its own, loaded first.

- **Use the status item from the background page**, which has no screen:
  `helm.status.set({ text: 'Sync failed', tone: 'danger', tooltip: error.message })`.
- **Log from the service.** Anything a service prints goes to the plugin's
  log, so a plugin with a service can send its pages' diagnostics there.

### Running Helm from source

If you build Helm from its repository (its README covers `pnpm install` and
`pnpm dev`), two things help:

- **`HELM_PLUGINS`** registers plugin folders every time the development build
  starts, which you need because `pnpm dev` starts from a fresh copy of your
  database on each launch. Give absolute paths, separated by `;`:

  ```powershell
  $env:HELM_PLUGINS = "C:\Users\you\src\notes-board;C:\Users\you\src\hello"
  pnpm dev
  ```

  `HELM_PLUGINS` works in `pnpm dev` only. An installed or portable Helm, and
  `pnpm dev:live`, ignore it; there you add folders in Settings.

- **`pnpm dev --drive`** starts the development build with Chromium's remote
  debugging port open on `127.0.0.1:9333`, which Chromium's own developer
  tools can attach to, plugin frames included.

## Crashes, hangs and reloads

- **A page that throws keeps running.** Only the code after the throw is lost.
- **A page whose process ends** shows *stopped* on every surface that shared
  its process. Press **Reload** on the surface. Helm and other plugins carry on.
- **A page that hangs** (an endless loop) freezes the plugin's own pages,
  never Helm's window. Turn the plugin off in Settings, fix it, and turn it on.
- **The background page is never restarted by itself.** A page that dies on
  start would otherwise restart forever. Fix it, then **Reload** in Settings.
- **The service is restarted after a crash** with a growing delay, and given
  up on after five crashes in a minute until you reload.
- **A reload that finds the plugin broken unloads it.** Its rail button
  disappears and its open tabs close. Fix the manifest and save; while it is
  broken Helm watches the whole folder (except `node_modules` and `.git`), so
  the save that fixes it loads it again. Reopen the tabs you need.

## Common mistakes

### A page shows but nothing on it works

The HTML is there, but buttons do nothing and no data loads. The page's script
never ran. In order of likelihood:

- **A top-level `const helm = window.helm` (or `let helm`) in a classic
  script.** Helm defines `window.helm` so it cannot be redeclared, and the
  browser rejects the whole file with `SyntaxError: Identifier 'helm' has
  already been declared`. Use the global `helm` directly, or name your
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
| `... does not exist - has the plugin been built?` | Run your build, or point the manifest at where the build writes. Entries name built files (`dist/...`), never sources. |
| `apiVersion 2 is not supported by this Helm, which supports 1` | Set `"apiVersion": 1`. |
| `a plugin with the id "notes-board" is already loaded from C:\Users\you\...` | Two registered folders use one id: a copy of the plugin, often. Remove one, or change the id. |
| `There is no helm-plugin.json in ...` (when adding) | Choose the folder that holds the manifest, not its parent or `dist/`. |
| Anything else | Run `helm-plugin validate`; it prints every problem at once. See [validation](Plugin-Manifest-Reference#how-validation-reports-problems). |

### Requests

| Symptom | Cause and fix |
|---|---|
| `fetch`, `XMLHttpRequest`, `WebSocket` or `EventSource` fails at once | The page has no network of its own. Use `helm.fetch`. WebSockets and streams are not available at all. |
| `helm.fetch` rejects with `not-declared` | The origin is not in `network`. Matching is exact on scheme and port. `https://*.example.com` does not cover `https://example.com`. A relative URL resolves against the plugin's own origin and is refused. A redirect to another origin fails the same way: add that origin too. |
| `fetch('./data.json')` of the plugin's own file fails | `connect-src 'none'` covers the plugin's own origin too. Import the data into your bundle, or put it in a script file. |
| `helm.fetch` rejects with `secret` | The message says which check failed: not declared, not stored, not allowed for this plugin, or not allowed for this host. `secrets.state` can say `ready` while the user did not tick the host you are calling; ask them to edit the secret in **Settings > Secrets**. |
| The server receives `{{ api-token }}` literally | A placeholder has no spaces: `{{api-token}}`. Anything else is plain text. |
| The server says the JSON body is invalid | Put the placeholder inside a JSON string: `"{{api-token}}"`. |
| The token is missing after a redirect | A redirect to another origin drops `Authorization`, `Cookie` and `Proxy-Authorization`, as browsers do. Call the final URL directly. |
| `network` with "the response is over 32 MB" | Page through the API instead of fetching everything at once. |
| A remote image or web font is blank | The page's policy loads images and fonts from the plugin only. Fetch images with `helm.fetch` and use a `blob:` URL; ship fonts in the plugin. |

### Programs and the service

| Symptom | Cause and fix |
|---|---|
| `exec` rejects with `not-declared` | The name is not a key of `exec`. The page passes the key, never the program's path. |
| `exec` rejects with `not-found` | The program is not on `PATH`. Write the name without its extension (`git`, not `git.exe`). A program installed after Helm started needs Helm restarted. A script in the plugin folder needs a slash: `./lint.cmd` or `tools/lint.cmd`, because a bare `lint.cmd` is looked up on `PATH`. |
| `exec` of a Node script fails with `not-found` | `"command": "node"` runs the user's own Node, which may not be installed. Only a `service` with `"node"` uses the Node inside Helm. |
| `exec` rejects with `unavailable` | The plugin already has eight programs running. Wait for some to finish. |
| `exec` resolves with `timedOut: true` | It ran past `timeoutMs` (60 seconds by default). Pass a larger one, up to 10 minutes. |
| `service:` requests reject with `service` | Read the log. The service must listen on `127.0.0.1` at `HELM_SERVICE_PORT` within 20 seconds. Listening on `localhost` can bind only `::1`, which Helm does not check. |
| The service answers every request with 401 | Node lower-cases header names: read `req.headers['helm-service-token']`, and compare it with `HELM_SERVICE_TOKEN`, which changes every start. |
| The service stays `failed` after the user stored a secret | A `{{key}}` in its `env` could not be filled when it first started, and Helm does not retry. Press **Reload**. Check `helm.secrets.state` before the first `service:` request. |
| The plugin reloads over and over | Something writes into a folder Helm watches (one that holds a page, the icon or the service script), so each write reloads the plugin and restarts the service. Write data elsewhere. |

### Tools for sessions

| Symptom | Cause and fix |
|---|---|
| A session does not have the tools | A session's MCP servers are fixed when it starts, so start a new session after turning the plugin or its tools on. Only sessions Helm starts get them, never `claude` run in another terminal. Check the plugin is on and **Offer to sessions** is ticked, then run `/mcp` in the session to look for `helm-plugin-<id>`. |
| A tool you added or renamed is missing | The session read the list of tools when it started. Start a new one. |
| The session reads `... has no handler for ...` | No handler was registered within 5 seconds of the call. Register at the top level of the background page's script, not after an `await`, and use the manifest's key exactly. |
| `helm.tools.handle` throws `invalid` | It was called in a panel or a tab. Only the background page answers tools. |
| `helm.tools` is undefined | Helm is older than 2.2.0. |
| The session reads `The plugin's background page stopped ...` | The page crashed or failed to load. Fix it and press **Reload**. |
| A handler gets arguments the schema does not allow | Helm does not check arguments against `inputSchema`. Check them in the handler. |
| A handler keeps working after the user interrupted the session | Pass the handler's `signal` to `helm.fetch`, and stop when it aborts. |
| The answer is too long | Return fewer fields, or take a limit or a filter argument. 1,000,000 characters is the most, and every answer costs the session context. |
| The manifest is refused over a tool's name | The plugin's id and the tool's name together make the name a session sees, 64 characters at most. Shorten either. |

### Surfaces

| Symptom | Cause and fix |
|---|---|
| A second panel never appears | Helm shows only the panel `rail.panel` names. |
| A panel action does nothing in a tab | `action` goes to the rail panel only. |
| A command without `tab` never reaches the panel | With a background page, commands go there and only there. |
| The status item or badge disappeared | They are cleared when the plugin reloads, is turned off, or its background page crashes. Set them again when your page starts. |
| The badge never shows | It is drawn on the rail button; a plugin without `rail` has nowhere to show it. |
| The plugin's tabs closed | The plugin was turned off, removed, or failed to load on a reload. They do not reopen by themselves. |
| A tab opened twice, or not at all | Parameters are the tab's identity: the same parameters bring the same tab forward. Invalid parameters (over 16 keys, nested objects, strings over 512 characters) fail with `invalid`. |
| Edits do not show | The file is not in a watched folder: a page at the plugin's root is watched as a single file, and scripts in another top-level folder are not watched. Keep pages and their files together in a folder, or press **Reload**. |
| A shortcut in your page also triggers Helm | Call `event.preventDefault()` in your `keydown` handler, and Helm will not see it. |
| `alert`, `confirm`, `prompt`, `window.open` or a link does nothing | Plugin frames have no popups, modal dialogs or navigation off their origin. Draw your own confirmation in the page. For a link, handle the click and call [`helm.open`](Plugin-Bridge-API#open), which opens an `https` address in Helm's Browser tab. |
| `helm.open` or `helm.sessions.start` rejects with `not-allowed` | It was not called from a click or key press the user just made in a panel or a tab: from a timer, on page load, or from the background page. Call it from the handler itself. |
| `helm.open` rejects with `busy` | The plugin opened a link less than a second ago, usually a double click. |
| `helm.sessions.start` rejects with `busy` | A session the plugin asked for is still on screen waiting for the user. |
| `helm.sessions.start` rejects with `invalid` | `cwd` is not an absolute path to an existing folder, or `prompt` is more than one line, over 2000 characters, holds a `"` or starts with `-`. See [Plugin sessions](Plugin-Sessions#starting-a-session). |
| `helm.sessions` or `helm.open` is undefined | Helm is older than 2.3.0. |
| `helm.sessions.list` does not list a session | Only sessions Helm started since it opened are listed, never `claude` run in another terminal. Ended sessions past the last 100 are dropped. |
| Each `helm.tabs.open` opens a tab in the pane | The manifest has no `"pageStrip": true`, or Helm is older than 2.3.0. |
| A form reloads nothing and submits nothing | Form submission is blocked. Handle `submit` and call `event.preventDefault()`. |
| An element with `hidden` still shows | A primitive class that sets `display` outranks the browser's `hidden` rule. Add `[hidden] { display: none !important; }` to your CSS. |
| The React hooks are empty, or "Invalid hook call" | The SDK is linked from a folder outside your project (`file:` or `npm link`), so React is being resolved next to it. Install the SDK from npm, or add `resolve: { dedupe: ['react', 'react-dom'] }` to your Vite config. See [the setup](Plugin-Styling-and-React#viteconfigts). |
| WebAssembly fails with a `CompileError` | The page's policy has no `'wasm-unsafe-eval'`, so WebAssembly cannot compile in a plugin page. Run that code in the service instead. |

## Still stuck

Check the plugin against the sample in Helm's repository,
`examples/sample-plugin`. It uses every surface, a secret, a program and a
service, and it is the plugin Helm's own end-to-end tests drive, so it is
known to work.
