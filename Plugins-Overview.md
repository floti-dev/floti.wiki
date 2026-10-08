# Plugins

A Helm plugin is a folder on your computer with a `helm-plugin.json` manifest
at its root and some ordinary web pages beside it. You register the folder in
**Settings > Plugins**. Helm reads the manifest, serves the folder on an origin
of its own, `helm-plugin://<id>/`, and shows the pages inside places it already
has: a sidebar panel, a tab, the status bar.

A plugin is a web page with a narrow, declared way out. Its pages have no
network, no Node and no access to your files. Each thing a plugin may reach
(a host, a program, a secret) is listed in its manifest, and Helm checks every
request against that list.

## What a plugin can add

| Surface | What you see | Declared with |
|---|---|---|
| Rail button and panel | An icon on Helm's rail that opens the plugin's page in the sidebar, under a header Helm draws | `rail`, `panels` |
| Panel actions | Up to five icon buttons in that panel's header | `panels.<name>.actions` |
| Tabs | Pages that open in Helm's panes and split, drag and restore like Helm's own tabs | `tabs` |
| Pages in one tab | The plugin's tabs as pages in one tab of its own, with a strip of pages, like Helm's Browser tab | `pageStrip` |
| Background page | A page with nothing on screen that runs while the plugin is on | `background` |
| Status bar item | One line of text on Helm's status bar, in one of five tones | set from any page with `helm.status.set` |
| Rail badge | A count on the rail button | set from any page with `helm.badge.set` |
| Commands | Entries in the command palette (Ctrl+Shift+P) | `commands` |
| Settings page | A form Helm draws in Settings from the fields you declare | `settings` |
| Tools for sessions | Tools the Claude Code sessions Helm starts can call, answered by the background page | `agent` |
| Starting sessions | A click in the plugin asks Helm to start a Claude Code session with a first message; you see it and start it or not | `sessions: ["start"]` |
| Seeing sessions | The plugin sees the sessions Helm started: name, folder, and whether each is working | `sessions: ["list"]` |
| Links | A click in the plugin opens an `https` page in Helm's Browser tab | nothing; `helm.open` from a click |

Every surface is optional. [Plugin surfaces](Plugin-Surfaces) covers each one
with a complete example, [Tools for sessions](Plugin-Tools-for-Sessions)
covers the tools, and [Plugin sessions](Plugin-Sessions) covers starting and
seeing sessions. Pages in one tab, sessions and links need Helm 2.3.0 or later
(SDK 1.3.0 for their types and validation).

## How a plugin runs

1. Helm reads `helm-plugin.json` and checks it with the same validator the
   `helm-plugin validate` command uses. A plugin that fails is listed in
   Settings with the reason and gets no surfaces.
2. Each page is served at `helm-plugin://<id>/<path>`. Before the page's own
   code, Helm injects two things at the top of its `<head>`: the bridge script
   that defines `window.helm`, and a stylesheet of Helm's controls and theme
   colours.
3. Helm puts the page in an `<iframe>` in its window (or, for a background
   page, in a hidden window). The page runs in a renderer process separate
   from Helm's own.
4. The page asks Helm for things through `window.helm`: a request, a program,
   a tab, a status line. Helm answers only within what the manifest declares.

Because the bridge and the stylesheet come from the running Helm, a plugin
never ships a copy of either. The manifest's `apiVersion` (only `1` exists)
says which bridge the plugin was written for.

## The trust and sandbox model

A plugin's pages are treated as untrusted web content. The rules below are
enforced by Helm and by Chromium, not by the plugin.

| Boundary | What it means for a page |
|---|---|
| Its own origin | `helm-plugin://<id>` is the plugin's identity. Its `localStorage`, IndexedDB and `BroadcastChannel`s are its own, and no other plugin or Helm page shares them. |
| Its own process | A page that crashes or loops takes down its own pages. Helm and other plugins carry on. |
| No Node, no preload | The frame has no Electron preload and no Node integration. `window.helm` is the only thing Helm adds. |
| Content-Security-Policy | Scripts, styles, images, fonts, media and workers load from the plugin's own origin only (images and fonts may also be `data:`, images and media `blob:`). No inline scripts, no `eval`, no frames, no plugins, no form submission. `connect-src 'none'` closes `fetch`, `XMLHttpRequest`, `WebSocket` and `EventSource`. |
| Iframe sandbox | `allow-scripts allow-same-origin allow-forms` and nothing else: no popups, no `alert`/`confirm`/`prompt`, no downloads, no navigating Helm. |
| Navigation | A frame can move between its own pages and nowhere else: not to a website, not to another plugin. |
| Permissions | Writing text to the clipboard is the only browser permission a page has. Camera, notifications, location and the rest are denied. |
| Network | `helm.fetch` is the only way out. Helm sends the request itself, only to origins listed in `network`, and checks every redirect hop against the same list. No cookies are sent or kept. |
| Secrets | Tokens the user stores in Helm, encrypted with Windows' per-user encryption. Each is bound to the hosts it may go to and the plugins that may use it. A plugin writes `{{key}}`; Helm fills in the value on the way out. No page ever sees a value. |
| Programs and services | A plugin can run programs named in `exec` and one long-running `service`. These are ordinary processes running as you, and Helm does not limit what they reach. Settings marks such a plugin: **Runs programs on this computer, with your rights.** |
| Tools for sessions | A session's call reaches only the background page's handler, with the session's Helm id, name and working directory. The plugin never sees a session's conversation or token. Each plugin's tools can be switched off in Settings, which takes them from running sessions at once. |
| Sessions | With `sessions` in its manifest, a plugin can ask to start a session, only from a click and only once you agree in Helm's dialog, which shows the folder, name, first message and command. It can see the sessions Helm started (name, folder, state, activity), never anything said in them. Settings lists both under **Sessions**. |
| Links | `helm.open` opens an `https` address in Helm's Browser tab, only from a click, one a second, and only where an address you typed could go. The plugin cannot read, drive or close the page. |

The last row is the edge of the sandbox. A plugin that declares no `exec` and
no `service` can reach only the origins it lists. One that declares programs
can do anything those programs can. Read a plugin's **Programs** section in
Settings before you turn it on.

[Network, secrets and programs](Plugin-Network-Secrets-and-Programs) has the
detail and the reasoning.

## What a plugin cannot do

- Reach the network except through `helm.fetch`, and then only to the origins
  in `network` (and its own service).
- Fetch its own files at run time: `connect-src 'none'` covers `fetch('./data.json')`
  too. Bundle data into your scripts instead.
- Load anything from another origin: no CDN scripts, web fonts or remote
  images. Show a remote image by fetching it with `helm.fetch` and using a
  `blob:` URL.
- Run code it did not ship: no inline `<script>`, `eval`, `new Function` or
  remote scripts. The same policy stops WebAssembly from compiling.
- Contain a frame, open a window or popup, show `alert`/`confirm`/`prompt`, or
  download a file.
- Open a link anywhere but Helm's Browser tab, or without a click. A link goes
  there through [`helm.open`](Plugin-Bridge-API#open), from a click in the
  page, and the plugin cannot read or drive the page it opened.
- Post desktop notifications.
- Send a running Claude Code session anything, or read its conversation. A
  session can call a plugin's [tools](Plugin-Tools-for-Sessions); the plugin
  only answers. A plugin can ask to start a session, which you see and agree
  to first, and see which sessions are running, but not what is said in them.
  See [Plugin sessions](Plugin-Sessions).
- See a secret's value, or anything that belongs to another plugin.

## Managing plugins

Everything lives in **Settings > Plugins**.

**Add a plugin.** Press **Add folder** and choose the folder that holds
`helm-plugin.json`. Helm reads it straight away. If the manifest is valid, its
rail icon appears; if not, the plugin is listed as **Not loaded** with the
reason. Helm refuses a folder with no `helm-plugin.json` in it. A second
folder whose plugin has the same `id` as one already loaded is listed as
**Not loaded**, with the folder that holds the id.

**The plugin's page.** Each plugin gets a page in Settings, listed under
Plugins in the Settings sidebar. It shows:

- **Status**: on, off, or the reason it did not load, followed by any warnings
  about the manifest. Below that are the folder, id and version, the memory and
  CPU its processes are using, and whether its background page is running.
- **Settings**: the form drawn from the manifest's `settings`.
- **Secrets**: the secrets it declares, whether each is stored, and a button to
  add or change it.
- **Network**: the only origins it can reach.
- **Programs**: the programs and service it runs, with the service's state,
  process id and port.
- **Sessions**: whether it can ask to start sessions and whether it sees
  them, when its manifest declares `sessions`.
- **Tools for sessions**: the tools it offers Claude Code sessions, and the
  **Offer to sessions** switch that takes them away.
- **Log**: the last 500 lines its service printed and what Helm noted about the
  plugin (loads, reloads, crashes, tool calls).
- **Remove**.

**Turn off and turn on.** **Turn off** closes the plugin's tabs, removes its
rail icon, status item and badge, stops its background page, ends any program
or request in flight, stops its service, and takes its tools from every
session. **Turn on** reads the folder again
and brings it all back, except the tabs that were closed.

**Reload.** **Reload** reads the folder again and restarts every page of the
plugin in place, its background page and its service included. Helm also
reloads a plugin by itself when the files it loads change; see
[Plugin quick start](Plugin-Quick-Start#the-edit-and-reload-loop).

**Remove.** **Remove** asks first. Helm forgets the folder and closes the
plugin's tabs; nothing in the folder is deleted, and adding the folder again
brings the plugin back. The dialog offers to delete the secrets that only this
plugin was allowed to use, unticked by default. Helm does not clear the
plugin's browser storage, so a plugin added again under the same id finds its
`localStorage` and IndexedDB as it left them.

**Hide the rail button.** Right-click the rail to hide a plugin's button, as
with any of Helm's own.

**Secrets.** **Settings > Secrets** lists every stored secret by key, with the
hosts it may be sent to and the plugins that may use it. It never shows a
value.

## Where to go next

| You want to | Read |
|---|---|
| Build a first plugin | [Plugin quick start](Plugin-Quick-Start) |
| Look up a manifest field | [Manifest reference](Plugin-Manifest-Reference) |
| Add a panel, tab, background page, status item or command | [Plugin surfaces](Plugin-Surfaces) |
| Look up `window.helm` | [Bridge API](Plugin-Bridge-API) |
| Call an API with a token, run a program, keep a process running | [Network, secrets and programs](Plugin-Network-Secrets-and-Programs) |
| Keep data: browser storage, or a database file of your own | [Data and storage](Plugin-Data-and-Storage) |
| Give Claude Code sessions tools that use the plugin | [Tools for sessions](Plugin-Tools-for-Sessions) |
| Start a session from the plugin, or show which sessions are running | [Plugin sessions](Plugin-Sessions) |
| Match Helm's look, use React or TypeScript | [Styling and React](Plugin-Styling-and-React) |
| Use Svelte, Vue or another framework | [Frameworks](Plugin-Frameworks) |
| Find out why something does not work | [Debugging](Plugin-Debugging) |
| Follow a complete worked example | [A pull request plugin](Guide-A-Pull-Request-Plugin) |
