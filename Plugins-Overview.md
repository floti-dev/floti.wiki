# Plugins

A Floti plugin is a folder on your computer with a `helm-plugin.json` manifest
at its root, some ordinary web pages beside it and, if it needs one, a
background module. You register the folder in **Settings > Plugins**. Floti
reads the manifest, serves the folder on an origin of its own,
`floti-plugin://<id>/`, and shows the pages inside places it already has: a
sidebar panel, a tab, the status bar.

A plugin is a web page with a narrow, declared way out. Its pages have no
network, no Node and no access to your files. Each thing a plugin may reach
(an origin, a program, a secret) is listed in its manifest, and Floti checks
every request against that list.

## What a plugin can add

| Surface | What you see | Declared with |
|---|---|---|
| Rail button and panel | An icon on Floti's rail that opens the plugin's page in the sidebar, under a header Floti draws | `rail`, `panels` |
| Panel actions | Up to five icon buttons in that panel's header | `panels.<name>.actions` |
| Tabs | Pages that open in Floti's panes and split, drag and restore like Floti's own tabs | `tabs` |
| Pages in one tab | The plugin's tabs as pages in one tab of its own, with a strip of pages, like Floti's Browser tab | `pageStrip` |
| Background | Code with nothing on screen that runs while the plugin is on | `background` |
| Status bar item | One line of text on Floti's status bar, in one of five tones | set from any page or the background with `floti.status.set` |
| Rail badge | A count on the rail button | set from any page or the background with `floti.badge.set` |
| Commands | Entries in the command palette (Ctrl+Shift+P, or Cmd+Shift+P on macOS) | `commands` |
| Settings page | A form Floti draws in Settings from the fields you declare | `settings` |
| Tools for sessions | Tools the Claude Code sessions Floti starts can call, answered by the background | `agent` |
| Starting sessions | A click in the plugin asks Floti to start a Claude Code session with a first message; you see it and start it or not | `sessions: ["start"]` |
| Seeing sessions | The plugin sees the sessions Floti started: name, folder, and whether each is working | `sessions: ["list"]` |
| Links | A click in the plugin opens an `https` page in Floti's Browser tab | nothing; `floti.open` from a click |

Every surface is optional. [Plugin surfaces](Plugin-Surfaces) covers each one
with a complete example, [Tools for sessions](Plugin-Tools-for-Sessions)
covers the tools, and [Plugin sessions](Plugin-Sessions) covers starting and
seeing sessions.

## How a plugin runs

1. Floti reads `helm-plugin.json` and checks it with the same validator the
   `helm-plugin validate` command uses. A plugin that fails is listed in
   Settings with the reason and gets no surfaces.
2. Each page is served at `floti-plugin://<id>/<path>`. Before the page's own
   code, Floti injects two things at the top of its `<head>`: the bridge
   script that defines `window.floti`, and a stylesheet of Floti's controls
   and theme colours.
3. Floti puts the page in an `<iframe>` in its window. The page runs in a
   renderer process separate from Floti's own.
4. The background, if the plugin has one, is an ES module that Floti's host
   runs in an isolate of its own, with no window. It starts when the plugin is
   turned on, whether or not any of its pages are on screen.
5. The pages and the background ask Floti for things through `floti`: a
   request, a program, a tab, a status line. Floti answers only within what
   the manifest declares.

A plugin runs on the computer its folder is on: the host there reads the
folder and runs its background, programs and service. Its panels and tabs can
be drawn in a Floti window on another computer.

Because the bridge and the stylesheet come from the running Floti, a plugin
never ships a copy of either. The manifest's `apiVersion` says which bridge
the plugin was written for. Every page on this wiki is written for version 2.
Version 1 plugins load beside version 2 ones, with `window.helm` on
`helm-plugin://<id>/` and a background page; [API versions](Plugin-API-Versions)
covers the differences and how to move a plugin to version 2.

## The trust and sandbox model

A plugin's pages are treated as untrusted web content. The rules below are
enforced by Floti and by Chromium, not by the plugin.

| Boundary | What it means for a plugin |
|---|---|
| Its own origin | `floti-plugin://<id>` is the plugin's identity. Its `localStorage`, IndexedDB and `BroadcastChannel`s are its own, and no other plugin or Floti page shares them. The same plugin on another computer's host has an origin of its own, so nothing is shared between hosts. |
| Its own process | A page that crashes or loops takes down its own pages. Floti and other plugins carry on. The background runs on a thread of its own and may use 128 MB; past that, or if it throws as it starts, it is stopped. |
| No Node, no preload | The frame has no Electron preload and no Node integration. `window.floti` is the only thing Floti adds. |
| Content-Security-Policy | Scripts, styles, images, fonts, media and workers load from the plugin's own origin only (images and fonts may also be `data:`, images and media `blob:`). No inline scripts, no `eval`, no frames, no plugins, no form submission. `connect-src 'none'` closes `fetch`, `XMLHttpRequest`, `WebSocket` and `EventSource`. |
| Iframe sandbox | `allow-scripts allow-same-origin allow-forms` and nothing else: no popups, no `alert`/`confirm`/`prompt`, no downloads, no navigating Floti. |
| Navigation | A frame can move between its own pages and nowhere else: not to a website, not to another plugin. |
| Permissions | Writing text to the clipboard is the only browser permission a page has. Camera, notifications, location and the rest are denied. |
| The background | `floti`, `BroadcastChannel`, timers and the web's data types, and nothing else: no DOM, no storage, and no network, files or processes of its own. It imports only the plugin's own files. |
| Network | `floti.fetch` is the only way out, for pages and the background alike. Floti sends the request itself, only to origins listed in `network`, and checks every redirect hop against the same list. No cookies are sent or kept. |
| Secrets | Tokens the user stores in Floti, sealed so only you on that computer can read them: with Windows' per-user encryption, a macOS Keychain item or the Linux Secret Service. Each is bound to the hosts it may go to and the plugins that may use it. A plugin writes `{{key}}`; Floti fills in the value on the way out. No page ever sees a value. |
| Programs and services | A plugin can run programs named in `exec` and one long-running `service`. These are ordinary processes running as you, and Floti does not limit what they reach. Settings marks such a plugin: **Runs programs on this computer, with your rights.** |
| Tools for sessions | A session's call reaches only the background's handler, with the session's Floti id, name and working directory. The plugin never sees a session's conversation or token. A tool the plugin marks read-only runs without asking you; every other tool asks first, and a deny rule of yours still wins. Each plugin's tools can be switched off in Settings, which takes them from running sessions at once. |
| Sessions | With `sessions` in its manifest, a plugin can ask to start a session, only from a click and only once you agree in Floti's dialog, which shows the folder, name, first message and command. It can see the sessions Floti started (name, folder, state, activity), never anything said in them. Settings lists both under **Sessions**. |
| Links | `floti.open` opens an `https` address in Floti's Browser tab, only from a click, one a second, and only where an address you typed could go. The plugin cannot read, drive or close the page. |

The **Programs and services** row is the edge of the sandbox. A plugin that
declares no `exec` and no `service` can reach only the origins it lists. One
that declares programs can do anything those programs can. Read a plugin's
**Programs** section in Settings before you turn it on.

[Network, secrets and programs](Plugin-Network-Secrets-and-Programs) has the
detail and the reasoning.

## What a plugin cannot do

- Reach the network except through `floti.fetch`, and then only to the
  origins in `network` (and its own service).
- Fetch its own files at run time from a page: `connect-src 'none'` covers
  `fetch('./data.json')` too. Bundle data into your scripts instead.
- Load anything from another origin: no CDN scripts, web fonts or remote
  images. Show a remote image by fetching it with `floti.fetch` and using a
  `blob:` URL.
- Run code it did not ship: no inline `<script>`, `eval`, `new Function` or
  remote scripts. The same policy stops WebAssembly from compiling. The
  background cannot import packages or URLs, only the plugin's own files.
- Contain a frame, open a window or popup, show `alert`/`confirm`/`prompt`, or
  download a file.
- Open a link anywhere but Floti's Browser tab, or without a click. A link
  goes there through [`floti.open`](Plugin-Bridge-API#open), from a click in
  the page, and the plugin cannot read or drive the page it opened.
- Post desktop notifications.
- Send a running Claude Code session anything, or read its conversation. A
  session can call a plugin's [tools](Plugin-Tools-for-Sessions); the plugin
  only answers. A plugin can ask to start a session, which you see and agree
  to first, and see which sessions are running, but not what is said in them.
  See [Plugin sessions](Plugin-Sessions).
- See a secret's value, or anything that belongs to another plugin.

## Managing plugins

Everything lives in **Settings > Plugins**. When Floti has hosts on other
computers, the page shows one host's plugins at a time, with a switch at the
top to pick the host. A remote host's plugins join the rail beside this PC's.

**Add a plugin.** Press **Add folder** and choose the folder that holds
`helm-plugin.json`; on another computer's host, type the folder's path there.
Floti reads it straight away. If the manifest is valid, its rail icon appears;
if not, the plugin is listed as **Not loaded** with the reason. Floti refuses a
folder with no `helm-plugin.json` in it. A second folder whose plugin has the
same `id` as one already loaded is listed as **Not loaded**, with the folder
that holds the id.

**The plugin's page.** Each plugin gets a page in Settings, listed under
Plugins in the Settings sidebar. It shows:

- **Status**: on, off, or the reason it did not load, followed by any warnings
  about the manifest. Below that are the folder, id and version, the memory and
  CPU its processes are using, and whether its background is running.
- **Settings**: the form drawn from the manifest's `settings`.
- **Secrets**: the secrets it declares, whether each is stored, and a button to
  add or change it.
- **Network**: the only origins it can reach.
- **Programs**: the programs and service it runs, with the service's state,
  process id and port.
- **Sessions**: whether it can ask to start sessions and whether it sees
  them, when its manifest declares `sessions`.
- **Tools for sessions**: the tools it offers Claude Code sessions, which ones
  run without asking, and the **Offer to sessions** switch that takes them
  away.
- **Log**: the last 500 lines its programs, service and background printed,
  and what Floti noted about the plugin (loads, reloads, crashes, tool calls).
- **Remove**.

**Turn off and turn on.** **Turn off** closes the plugin's tabs, removes its
rail icon, status item and badge, stops its background, ends any program or
request in flight, stops its service, and takes its tools from every session.
**Turn on** reads the folder again and brings it all back, except the tabs
that were closed.

**Reload.** **Reload** reads the folder again and restarts every page of the
plugin in place, its background and its service included. Floti also reloads
a plugin by itself when the files it loads change; see
[Plugin quick start](Plugin-Quick-Start#the-edit-and-reload-loop).

**Remove.** **Remove** asks first. Floti forgets the folder and closes the
plugin's tabs; nothing in the folder is deleted, and adding the folder again
brings the plugin back. The dialog offers to delete the secrets that only this
plugin was allowed to use, unticked by default. Floti does not clear the
plugin's browser storage, so a plugin added again under the same id finds its
`localStorage` and IndexedDB as it left them.

**Hide the rail button.** Right-click the rail to hide a plugin's button, as
with any of Floti's own.

**Secrets.** **Settings > Secrets** lists every stored secret by key, with the
hosts it may be sent to and the plugins that may use it. It never shows a
value.

## Where to go next

| You want to | Read |
|---|---|
| Build a first plugin | [Plugin quick start](Plugin-Quick-Start) |
| Move a version 1 plugin to version 2, or see what the versions differ in | [API versions](Plugin-API-Versions) |
| Look up a manifest field | [Manifest reference](Plugin-Manifest-Reference) |
| Add a panel, tab, background, status item or command | [Plugin surfaces](Plugin-Surfaces) |
| Look up `window.floti` | [Bridge API](Plugin-Bridge-API) |
| Call an API with a token, run a program, keep a process running | [Network, secrets and programs](Plugin-Network-Secrets-and-Programs) |
| Keep data: browser storage, or a database file of your own | [Data and storage](Plugin-Data-and-Storage) |
| Give Claude Code sessions tools that use the plugin | [Tools for sessions](Plugin-Tools-for-Sessions) |
| Start a session from the plugin, or show which sessions are running | [Plugin sessions](Plugin-Sessions) |
| Match Floti's look, use React or TypeScript | [Styling and React](Plugin-Styling-and-React) |
| Use Svelte, Vue or another framework | [Frameworks](Plugin-Frameworks) |
| Find out why something does not work | [Debugging](Plugin-Debugging) |
| Follow a complete worked example | [A pull request plugin](Guide-A-Pull-Request-Plugin) |
