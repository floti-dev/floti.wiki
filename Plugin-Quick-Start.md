# Plugin quick start

This page takes you from nothing to a plugin running in Helm: get the SDK,
scaffold a plugin, register it, and change it while Helm reloads it for you.
It takes about ten minutes and needs no build tools.

You need:

- Helm, installed and running.
- [Node.js](https://nodejs.org/), a current LTS release. The SDK's command
  line tool is a Node script.
- Git, to get the SDK.

## 1. Get the SDK

The SDK is `@helm/plugin-sdk`. **It is not published to npm.** It lives in
Helm's source repository, the repository this wiki belongs to, at
`packages/plugin-sdk`, and the installed app does not include it. To get it,
clone the repository:

```powershell
cd C:\Users\you\src
git clone https://github.com/coledtaylor/helm.git helm
```

There is nothing to install or build after cloning. The SDK is plain
JavaScript and type declarations, and the `helm-plugin` command uses only
Node's built-in modules, so it runs straight from the clone:

```powershell
node C:\Users\you\src\helm\packages\plugin-sdk\bin\helm-plugin.mjs --help
```

```
helm-plugin - make a Helm plugin, and check one

Usage:
  helm-plugin create <folder> [--id <id>] [--name <name>]
      Writes a new plugin into <folder>, which must be new or empty: a rail
      icon, a sidebar panel and a tab, in plain HTML and JavaScript.
      --id    the plugin's id: lower-case letters, digits and dashes
              (default: made from the folder's name)
      --name  what Helm calls it (default: made from the id)

  helm-plugin validate [folder]
      Checks the plugin in [folder] (default: this folder) as Helm does when
      it loads it: the manifest, and every file it names. Exits 1 on errors.

  helm-plugin --help
```

The SDK holds the manifest validator Helm itself runs, the JSON schema for
editors, TypeScript types for `window.helm`, optional React hooks, the
template, and the authoring guide (`packages/plugin-sdk/README.md`). The
runtime (`window.helm`, the theme and the stylesheet) is not in the SDK. It
comes from the Helm that runs the plugin.

Keep the clone up to date with `git pull` so the validator matches the Helm
you run.

## 2. Scaffold a plugin

```powershell
node C:\Users\you\src\helm\packages\plugin-sdk\bin\helm-plugin.mjs create hello
```

```
Created "Hello" (hello) in C:\Users\you\src\hello

Next:
  1. In Helm, open Settings > Plugins > Add folder and pick C:\Users\you\src\hello
  2. Edit pages/panel.html and pages/panel.js. Helm reloads the plugin when you save.
  3. helm-plugin validate "C:\Users\you\src\hello" checks it as Helm will.
```

- The folder must be new or empty; `create` refuses one with files in it.
- The id comes from the folder's name: lower-cased, with anything that is not
  a letter or digit turned into a dash. `create "Notes Board"` makes the id
  `notes-board` and the name `Notes board`. Pass `--id` and `--name` to choose
  them. An id is 1-63 lower-case letters, digits and dashes, starting with a
  letter or digit, and it becomes the plugin's origin, `helm-plugin://hello`.
- The new plugin is checked with the validator before `create` reports
  success.

## 3. What is in the folder

```
hello/
├── helm-plugin.json    the manifest
├── icon.svg            the rail icon, drawn in the rail's own colours
├── README.md
└── pages/
    ├── panel.html      the sidebar panel
    ├── panel.js
    ├── tab.html        a tab the panel opens
    ├── tab.js
    └── style.css       layout only; colours and controls come from Helm
```

The manifest:

```json
{
  "$schema": "../helm/packages/plugin-sdk/helm-plugin.schema.json",
  "apiVersion": 1,
  "id": "hello",
  "name": "Hello",
  "version": "0.1.0",
  "description": "A rail icon, a sidebar panel and a tab.",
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
  "commands": [{ "id": "open", "title": "Open a tab", "tab": "page" }]
}
```

- `rail` puts a button on Helm's rail that opens the panel named `main`.
- `panels.main` is that panel: Helm draws its header with the title and a +
  button (the `open` action) and fills the body with `pages/panel.html`.
- `tabs.page` is a tab the panel opens with `helm.tabs.open('page', ...)`.
- `commands` adds **Open a tab** to the command palette (Ctrl+Shift+P).
- `$schema` points at the SDK's schema, relative to the plugin, so your editor
  completes and checks the manifest. Helm ignores it. If you move the plugin
  or the clone, fix the path, or see [Link the SDK](#link-the-sdk-optional).

Every field is in the [manifest reference](Plugin-Manifest-Reference).

The pages are plain HTML that load their script with
`<script src="panel.js" defer>`. Inline `<script>` blocks do not run in a
plugin page, so keep code in files.

## 4. Check it

```powershell
cd C:\Users\you\src\hello
node C:\Users\you\src\helm\packages\plugin-sdk\bin\helm-plugin.mjs validate
```

```
Hello (hello): Helm would load it.
```

`validate` runs the checks Helm runs when it loads a plugin: the manifest, then
every file the manifest names. It prints every problem at once and exits 1
when Helm would refuse the plugin:

```
error: rail.panel must name one of the panels - "main" is not one
error: commands[0].tab must name one of the tabs
warning: "colour" is not a manifest field and is ignored
2 errors: Helm would not load this plugin.
```

Warnings do not stop a plugin from loading.

## 5. Register it in Helm

1. Open **Settings > Plugins**.
2. Press **Add folder** and choose `C:\Users\you\src\hello`, the folder that
   holds `helm-plugin.json`.
3. The plugin's icon appears on the rail. Press it: the panel opens in the
   sidebar. Press **Open a tab**, or the + in the panel's header, and a tab
   opens.
4. Press Ctrl+Shift+P and type `open`: the command opens the `page` tab too,
   with no parameters, so it is a tab of its own titled **Page**.

The plugin now has a page in Settings, listed under **Plugins**: its status,
the hosts, programs and secrets it declares (none yet), its log, and
**Reload**, **Turn off** and **Remove**.

Helm remembers the folder. It loads the plugin every time it starts, and
reopens its tabs where you left them.

## The edit and reload loop

Edit a file the plugin loads and save it. Helm reloads the plugin a moment
later, and the panel and any open tabs show the change.

- **What Helm watches**: `helm-plugin.json`, plus the top-level folder of every
  file the manifest names. For this plugin that is `pages/` and `icon.svg`.
  A file in a watched folder that a page loads, such as `pages/style.css`,
  counts too. `node_modules` is never watched.
- **Keep pages in a folder** (`pages/`, `dist/`), not at the plugin's root. A
  page at the root is watched as a single file, so editing the script beside
  it would not reload anything.
- **A burst of writes is one reload.** Helm waits until writes have stopped
  for a moment, so a build that rewrites `dist/` reloads the plugin once.
- **A reload restarts every page.** Panels, tabs and the background page load
  again from scratch, so anything held only in memory is gone. Tabs stay open
  with their parameters.
- **Reload by hand** with **Settings > Plugins > (the plugin) > Reload**, for
  example after editing a file outside the watched folders.
- **A broken save unloads the plugin.** If you save a manifest Helm cannot
  load, the plugin shows as **Not loaded**, its rail button disappears and its
  open tabs close. While it is broken Helm watches the whole folder (except
  `node_modules` and `.git`), so the next save that fixes it loads it again.
  Reopen any tabs you need.

If you build your pages with a bundler, run it in watch mode
(`vite build --watch` or similar) and point the manifest at the output. Helm
loads the built files, never your sources, and reloads when the build writes
them. [Styling and React](Plugin-Styling-and-React#a-react-and-typescript-setup)
has a complete Vite setup.

## Seeing errors

| Where | What it tells you |
|---|---|
| `helm-plugin validate` | Manifest problems and missing files, before Helm is involved. |
| Settings > Plugins | **Not loaded** beside the plugin, and on its page the reason, such as a manifest error or `pages/panel.html does not exist - has the plugin been built?` |
| The surface itself | A panel or tab whose page is missing says *Hello did not load*; one whose process ended says *Hello stopped*. Each has **Reload** and **Plugin settings**. |
| The plugin's log | The last 500 lines from its service, and Helm's notes: loads, reloads, crashes. |

Errors thrown by your page's scripts do not appear in Helm. Helm has no
developer tools for plugin pages, so show failures on the page itself.
[Debugging](Plugin-Debugging) covers what to do and the common mistakes.

## Link the SDK (optional)

To get `window.helm` types, the React hooks, or `npx helm-plugin`, give the
plugin a `package.json` that links the SDK from your clone by path:

```json
{
  "name": "hello",
  "private": true,
  "devDependencies": {
    "@helm/plugin-sdk": "file:../helm/packages/plugin-sdk"
  }
}
```

```powershell
npm install
npx helm-plugin validate
```

`create` does not write this file for you. Once the SDK is in
`node_modules`, point `$schema` there so it survives moving folders:

```json
{ "$schema": "./node_modules/@helm/plugin-sdk/helm-plugin.schema.json" }
```

## Next steps

- Add a background page, status item, badge or command:
  [Plugin surfaces](Plugin-Surfaces).
- Call an API with a stored token: [Network, secrets and programs](Plugin-Network-Secrets-and-Programs).
- Every `window.helm` call: [Bridge API](Plugin-Bridge-API).
- A complete plugin built step by step:
  [A pull request plugin](Guide-A-Pull-Request-Plugin).
