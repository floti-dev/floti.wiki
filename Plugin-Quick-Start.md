# Plugin quick start

This page takes you from nothing to a plugin running in Floti: scaffold a
plugin with the SDK, register it, and change it while Floti reloads it for
you. It takes about ten minutes and needs no build tools.

You need:

- Floti, installed and running.
- [Node.js](https://nodejs.org/) 22 or later. The SDK comes from npm, and its
  command line tool is a Node script.

## 1. Scaffold a plugin

The SDK is [`@floti-dev/plugin-sdk`](https://www.npmjs.com/package/@floti-dev/plugin-sdk)
on npm. Its `create` command writes a new plugin:

```powershell
cd C:\Users\you\src
npx @floti-dev/plugin-sdk create hello
```

The first time, npx asks to download the SDK; answer `y`.

```
Created "Hello" (hello) in C:\Users\you\src\hello

Next:
  1. In Floti, open Settings > Plugins > Add folder and pick C:\Users\you\src\hello
  2. Edit pages/panel.html, pages/panel.js and background/main.js. Floti reloads the plugin when you save.
  3. Run npm install there, for the manifest schema in your editor. Then
     npm run validate checks the plugin as Floti will.
```

- The folder must be new or empty; `create` refuses one with files in it.
- The id comes from the folder's name: lower-cased, with anything that is not
  a letter or digit turned into a dash. `create "Notes Board"` makes the id
  `notes-board` and the name `Notes board`. Pass `--id` and `--name` to choose
  them. An id is 1-63 lower-case letters, digits and dashes, starting with a
  letter or digit, and it becomes the plugin's origin, `floti-plugin://hello`.
- `create` writes a version 2 plugin (`"apiVersion": 2`). See
  [API versions](Plugin-API-Versions).
- The new plugin is checked with the validator before `create` reports
  success.

`npx @floti-dev/plugin-sdk --help` lists every command:

```
helm-plugin - make a Floti plugin, and check one

Usage:
  helm-plugin create <folder> [--id <id>] [--name <name>]
      Writes a new apiVersion 2 plugin into <folder>, which must be new or
      empty: a rail icon, a sidebar panel, a tab and a background module, in
      plain HTML and JavaScript.
      --id    the plugin's id: lower-case letters, digits and dashes
              (default: made from the folder's name)
      --name  what Floti calls it (default: made from the id)

  helm-plugin validate [folder]
      Checks the plugin in [folder] (default: this folder) as Floti does when
      it loads it: the manifest, at apiVersion 1 or 2, and every file it
      names. Exits 1 on errors.

  helm-plugin --help
```

## 2. Install the SDK

```powershell
cd hello
npm install
```

The new plugin's `package.json` lists the SDK as a development dependency, and
`npm install` puts it in `node_modules`. That gives your editor the manifest's
schema, and the plugin its own `helm-plugin` command. Floti needs none of it:
it runs the plugin from the folder as it is, and never watches
`node_modules`.

The SDK holds the manifest validator Floti itself runs, the JSON schema for
editors, TypeScript types for `window.floti` and for the background's
`floti`, optional helpers for Svelte, Vue, React and other frameworks, the
template, and the authoring guide (its README). The runtime (`window.floti`,
the theme and the stylesheet) is not in the SDK. It comes from the Floti that
runs the plugin.

Keep the SDK current with `npm update @floti-dev/plugin-sdk`, so the
validator matches the Floti you run.

## 3. What is in the folder

```
hello/
├── helm-plugin.json    the manifest
├── icon.svg            the rail icon, drawn in the rail's own colours
├── package.json        the SDK, as a development dependency
├── .gitignore          keeps node_modules out of git
├── README.md
├── background/
│   └── main.js         the background module, run with no page open
└── pages/
    ├── panel.html      the sidebar panel
    ├── panel.js
    ├── tab.html        a tab the panel opens
    ├── tab.js
    └── style.css       layout only; colours and controls come from Floti
```

The manifest:

```json
{
  "$schema": "./node_modules/@floti-dev/plugin-sdk/helm-plugin.schema.json",
  "apiVersion": 2,
  "id": "hello",
  "name": "Hello",
  "version": "0.1.0",
  "description": "A rail icon, a sidebar panel, a tab and a background module.",
  "icon": "icon.svg",
  "rail": { "title": "Hello", "panel": "main" },
  "panels": {
    "main": {
      "title": "Hello",
      "entry": "pages/panel.html",
      "actions": [{ "id": "open", "title": "Open a tab", "icon": "plus" }]
    }
  },
  "tabs": {
    "page": { "title": "Page", "entry": "pages/tab.html" }
  },
  "background": "background/main.js",
  "commands": [{ "id": "open", "title": "Open a tab", "tab": "page" }]
}
```

- `rail` puts a button on Floti's rail that opens the panel named `main`.
- `panels.main` is that panel: Floti draws its header with the title and a +
  button (the `open` action) and fills the body with `pages/panel.html`.
- `tabs.page` is a tab the panel opens with `floti.tabs.open('page', ...)`.
- `background` is a module Floti runs while the plugin is on, whether or not
  any of its pages are open.
- `commands` adds **Open a tab** to the command palette (Ctrl+Shift+P, or
  Cmd+Shift+P on macOS).
- `$schema` points at the SDK's schema in `node_modules`, so after
  `npm install` your editor completes and checks the manifest. Floti ignores
  it.

Every field is in the [manifest reference](Plugin-Manifest-Reference).

The pages are plain HTML that load their script with
`<script src="panel.js" defer>`. Inline `<script>` blocks do not run in a
plugin page, so keep code in files.

The background module is plain JavaScript with no page around it. The panel
tells it each time it opens a tab, over a `BroadcastChannel`, and it counts
them on the rail icon's badge:

```js
let opened = 0

// The panel says here each time it opens a tab, wherever it is drawn.
const tabs = new BroadcastChannel('tabs')
tabs.addEventListener('message', (event) => {
  if (event.data?.opened !== true) return
  opened += 1
  void floti.badge.set(opened)
})

void floti.status.set({ text: 'My plugin', tooltip: 'Open its panel' })
```

The status text is the template's; change it to your plugin's name. The
background has `floti`, `BroadcastChannel` and timers, and no DOM, `window` or
`localStorage`. [API versions](Plugin-API-Versions#the-version-2-background)
lists what it can and cannot reach.

## 4. Check it

```powershell
npm run validate
```

```
Hello (hello): Floti would load it.
```

`validate` runs the checks Floti runs when it loads a plugin: the manifest,
then every file the manifest names. It prints every problem at once and exits
1 when Floti would refuse the plugin:

```
error: rail.panel must name one of the panels - "main" is not one
error: commands[0].tab must name one of the tabs
warning: "colour" is not a manifest field and is ignored
2 errors: Floti would not load this plugin.
```

Warnings do not stop a plugin from loading.

## 5. Register it in Floti

1. Open **Settings > Plugins**.
2. Press **Add folder** and choose `C:\Users\you\src\hello`, the folder that
   holds `helm-plugin.json`.
3. The plugin's icon appears on the rail, and the background puts its item on
   the status bar. Press the icon: the panel opens in the sidebar. Press
   **Open a tab**, or the + in the panel's header, and a tab opens. The badge
   on the rail icon counts the tabs you open.
4. Press Ctrl+Shift+P (Cmd+Shift+P on macOS) and type `open`: the command
   opens the `page` tab too, with no parameters, so it is a tab of its own
   titled **Page**.

The plugin now has a page in Settings, listed under **Plugins**: its status
and whether its background is running, the origins it may reach (none yet),
its log, and **Reload**, **Turn off** and **Remove**.

Floti remembers the folder. It loads the plugin every time it starts, and
reopens its tabs where you left them.

## The edit and reload loop

Edit a file the plugin loads and save it. Floti reloads the plugin a moment
later, and the panel and any open tabs show the change.

- **What Floti watches**: `helm-plugin.json`, plus the top-level folder of
  every file the manifest names. For this plugin that is `pages/`,
  `background/` and `icon.svg`. A file in a watched folder that a page loads,
  such as `pages/style.css`, counts too. `node_modules` is never watched.
- **Keep pages in a folder** (`pages/`, `dist/`), not at the plugin's root. A
  page at the root is watched as a single file, so editing the script beside
  it would not reload anything.
- **A burst of writes is one reload.** Floti waits until writes have stopped
  for a moment, so a build that rewrites `dist/` reloads the plugin once.
- **A reload starts everything again.** Panels, tabs and the background load
  again from scratch, so anything held only in memory is gone. Tabs stay open
  with their parameters.
- **Reload by hand** with **Settings > Plugins > (the plugin) > Reload**, for
  example after editing a file outside the watched folders.
- **A broken save unloads the plugin.** If you save a manifest Floti cannot
  load, the plugin shows as **Not loaded**, its rail button disappears and its
  open tabs close. While it is broken Floti watches the whole folder (except
  `node_modules` and `.git`), so the next save that fixes it loads it again.
  Reopen any tabs you need.

If you build your pages with a bundler, run it in watch mode
(`vite build --watch` or similar) and point the manifest at the output. Floti
loads the built files, never your sources, and reloads when the build writes
them. A bundled background must come out as an ES module whose imports are
relative. [Styling and React](Plugin-Styling-and-React#a-react-and-typescript-setup)
has a complete Vite setup.

## Seeing errors

| Where | What it tells you |
|---|---|
| `helm-plugin validate` | Manifest problems and missing files, before Floti is involved. |
| Settings > Plugins | **Not loaded** beside the plugin, and on its page the reason, such as a manifest error or `panels.main.entry: pages/panel.html does not exist - has the plugin been built?`. When the background stops, the plugin's status says so and why. |
| The surface itself | A panel or tab whose page is missing says *Hello did not load*; one whose process ended says *Hello stopped*. Each has **Reload** and **Plugin settings**. |
| The plugin's log | The last 500 lines from its programs, service and background, and Floti's notes: loads, reloads, crashes. |

Errors thrown by your pages' scripts do not appear in Floti. Floti has no
developer tools for plugin pages, so show failures on the page itself. What
the background writes with `console` goes to the plugin's log.
[Debugging](Plugin-Debugging) covers what to do and the common mistakes.

## A plugin you already have

To add the SDK to a plugin that has no `package.json` yet:

```powershell
npm init -y
npm install --save-dev @floti-dev/plugin-sdk
npx helm-plugin validate
```

and point its manifest's `$schema` at
`./node_modules/@floti-dev/plugin-sdk/helm-plugin.schema.json`.

A plugin written for version 1 (`"apiVersion": 1`, `window.helm`) loads as it
is. [API versions](Plugin-API-Versions#moving-a-version-1-plugin-to-version-2)
shows how to move it to version 2.

## Next steps

- Add a status item, badge, command or more to the background:
  [Plugin surfaces](Plugin-Surfaces).
- Call an API with a stored token: [Network, secrets and programs](Plugin-Network-Secrets-and-Programs).
- Every `window.floti` call: [Bridge API](Plugin-Bridge-API).
- A complete plugin built step by step:
  [A pull request plugin](Guide-A-Pull-Request-Plugin).
