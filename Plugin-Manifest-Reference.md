# Plugin manifest reference

`helm-plugin.json` sits at the root of the plugin's folder and says everything
the plugin is and may do. Helm checks it with the validator in
`@coledtaylor/helm-plugin-sdk/manifest` every time it loads the plugin, and
`helm-plugin validate` runs the same validator, so the two always agree.

Only `apiVersion`, `id` and `name` are required. A plugin with nothing else
loads and does nothing.

## A complete example

Every field in use. This manifest passes `helm-plugin validate` once the files
it names exist.

```json
{
  "$schema": "./node_modules/@coledtaylor/helm-plugin-sdk/helm-plugin.schema.json",
  "apiVersion": 1,
  "id": "build-watch",
  "name": "Build watch",
  "version": "1.2.0",
  "description": "Recent CI runs in a panel, a tab per run, and the failing count on the status bar.",
  "icon": "icon.svg",
  "rail": { "title": "Build watch", "panel": "runs" },
  "panels": {
    "runs": {
      "title": "Runs",
      "entry": "dist/panels/runs.html",
      "actions": [
        { "id": "refresh", "title": "Refresh", "icon": "refresh" },
        { "id": "failed", "title": "Failed only", "icon": "eye" }
      ]
    }
  },
  "tabs": {
    "run": { "title": "Run", "entry": "dist/tabs/run.html" }
  },
  "pageStrip": true,
  "background": "dist/background/index.html",
  "sessions": ["start", "list"],
  "agent": {
    "instructions": "The user's CI runs. Check list_runs before you say a build passed.",
    "tools": {
      "list_runs": {
        "description": "Lists the latest CI runs, newest first, each with its id, branch and result.",
        "inputSchema": {
          "type": "object",
          "properties": { "failedOnly": { "type": "boolean", "description": "Only the failed runs." } }
        }
      }
    }
  },
  "commands": [
    { "id": "open-latest", "title": "Open the latest run", "tab": "run" },
    { "id": "sync", "title": "Sync now" }
  ],
  "settings": [
    {
      "key": "server",
      "type": "text",
      "label": "Server",
      "default": "https://ci.example.com",
      "placeholder": "https://..."
    },
    { "key": "limit", "type": "number", "label": "Runs shown", "default": 20, "min": 1, "max": 100 },
    { "key": "failedOnly", "type": "toggle", "label": "Failed runs only", "default": false },
    {
      "key": "order",
      "type": "select",
      "label": "Order",
      "options": [
        { "value": "new", "label": "Newest first" },
        { "value": "old", "label": "Oldest first" }
      ],
      "default": "new"
    },
    {
      "key": "token",
      "type": "secret",
      "label": "Token",
      "secret": "ci-token",
      "description": "A personal access token with read access."
    }
  ],
  "network": ["https://ci.example.com", "https://*.ci.example.com"],
  "secrets": ["ci-token"],
  "exec": {
    "git": "git",
    "lint": { "command": "tools/lint.cmd", "args": ["--json"], "env": { "CI_TOKEN": "{{ci-token}}" } }
  },
  "service": { "node": "service/main.mjs", "start": "demand", "env": { "CI_TOKEN": "{{ci-token}}" } }
}
```

## Top-level fields

| Field | Type | Required | Rules |
|---|---|---|---|
| `$schema` | string | no | For your editor. Helm ignores it. |
| `apiVersion` | number | **yes** | Must be `1`. See [apiVersion](#apiversion). |
| `id` | string | **yes** | 1-63 lower-case letters, digits and dashes, starting with a letter or digit. |
| `name` | string | **yes** | 1-60 characters. What Helm calls the plugin everywhere. |
| `version` | string | no | 1-40 characters. Shown in Settings. Free text; Helm does not compare versions. |
| `description` | string | no | 1-300 characters. Shown under the plugin's name on its Settings page. |
| `icon` | path | no | An `.svg` or `.png` in the folder, 64 KB at most. |
| `rail` | object | no | A rail button that opens a panel. See [rail](#rail). |
| `panels` | object | no | Sidebar panels by name, at most 20. See [panels](#panels). |
| `tabs` | object | no | Tabs by name, at most 50. See [tabs](#tabs). |
| `pageStrip` | boolean | no | `true` opens the tabs as pages in one tab of the plugin's own, with its own strip of pages. Default `false`. See [pageStrip](#pagestrip). |
| `background` | path | no | An `.html` page that runs while the plugin is on. |
| `agent` | object | no | Tools the Claude Code sessions Helm starts can call, answered by the background page. See [agent](#agent). |
| `sessions` | array | no | What the plugin's pages may do with the Claude Code sessions Helm hosts: `"start"`, `"list"`, or both. See [sessions](#sessions). |
| `commands` | array | no | Command palette entries, at most 100. See [commands](#commands). |
| `settings` | array | no | The settings form Helm draws, at most 100 fields. See [settings](#settings). |
| `network` | array | no | Origins `helm.fetch` may reach, at most 50. See [network](#network). |
| `secrets` | array | no | Secret keys the plugin uses as `{{key}}`, at most 50. See [secrets](#secrets). |
| `exec` | object | no | Programs `helm.exec` may run, by name, at most 50. See [exec](#exec). |
| `service` | object or `null` | no | One long-running process. See [service](#service). |

Text fields must contain something other than spaces. Their length is
measured as written, and leading and trailing spaces are trimmed from what
Helm shows.

## Shared rules

### Paths

`icon`, every `entry`, `background` and `service.node` are paths to files in
the plugin folder.

- Relative to the folder that holds `helm-plugin.json`. No leading `/` or `\`,
  no drive letter, no `..` segment.
- `/` and `\` both work; Helm stores them as `/`. A leading `./` is fine.
- Nothing may be under `__helm/`, where Helm serves its runtime on every
  plugin's origin.
- The extension is checked, ignoring case: `.html` for pages, `.svg` or `.png`
  for the icon, `.js`, `.mjs` or `.cjs` for `service.node`.
- When the plugin loads, each file must exist and must still be inside the
  folder after junctions and links are followed. A missing page is reported as
  `dist/panels/runs.html does not exist - has the plugin been built?`.

Programs in `exec` and `service.command` are not checked at load. A missing
program fails the call that runs it.

### Names and keys

| What | Pattern | In words |
|---|---|---|
| Plugin `id` | `^[a-z0-9][a-z0-9-]{0,62}$` | 1-63 lower-case letters, digits and dashes |
| Panel, tab and `exec` keys; action and command ids | `^[a-z0-9][a-z0-9-]{0,31}$` | 1-32 lower-case letters, digits and dashes |
| Secret keys | `^[A-Za-z0-9][A-Za-z0-9_.-]{0,63}$` | 1-64 letters, digits, dots, dashes and underscores |
| Setting keys | `^[A-Za-z][A-Za-z0-9_.-]{0,63}$` | 1-64 of the same, starting with a letter |
| Environment variable names | `^[A-Za-z_][A-Za-z0-9_]{0,127}$` | a valid variable name |
| Tool names (keys of `agent.tools`) | `^[a-z][a-z0-9_-]{0,47}$` | 1-48 lower-case letters, digits, dashes and underscores, starting with a letter |

All of them start with a letter or digit, except that a setting key and a tool
name must start with a letter and an environment name may start with `_`.

### Limits

| | Most |
|---|---|
| Panels | 20 |
| Actions per panel | 5 |
| Tabs | 50 |
| Commands | 100 |
| Settings | 100 |
| Options per `select` setting | 100 |
| Network origins | 50 |
| Secrets | 50 |
| Programs in `exec` | 50 |
| Fixed arguments per program or service | 64 |
| Environment variables per program or service | 64 |
| Tools in `agent` | 50 |
| `agent.instructions`, and each tool's `description` | 2000 characters |
| A tool's `inputSchema` | 16 KB as JSON |
| A tool's full name in a session | 64 characters |
| `helm-plugin.json` | 256 KB |
| Icon | 64 KB |

## apiVersion

The version of the `window.helm` bridge the plugin was written for. `1` is the
only version. Helm checks it before anything else and reports it on its own,
because a plugin written for a different bridge would fail every other check
for reasons that are not its fault:

```
apiVersion is missing; this Helm supports 1
apiVersion 2 is not supported by this Helm, which supports 1
```

The plugin shows as **Not loaded** in Settings with that sentence. Helm never
crashes on it.

## id

The plugin's identity: its origin is `helm-plugin://<id>`, and its storage,
settings, secret permissions and Settings page hang off it. Pick it once.
Changing it later gives the plugin a new, empty origin, and the user has to
allow its secrets again.

Two loaded plugins cannot share an id. The second folder fails with
`a plugin with the id "build-watch" is already loaded from C:\Users\you\...`.

## icon

An `.svg` or `.png` of 64 KB or less. Helm draws it as a CSS mask, so only its
shape counts: the rail paints it in its own colours, muted or active. Use a
single-colour glyph with transparent space around it, on a square canvas. A
24 by 24 `viewBox` with a 1.6 stroke matches Helm's own icons:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="#000" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><rect x="4" y="4" width="16" height="16" rx="3"/><path d="M9 9h6M9 12h6M9 15h3"/></svg>
```

The icon also appears beside the plugin's tabs, commands and Settings rows.
Without one, Helm draws an outlined square.

## rail

```json
"rail": { "title": "Build watch", "panel": "runs" }
```

| Field | Rules |
|---|---|
| `title` | Required. 1-60 characters. The button's tooltip and accessible name. |
| `panel` | Required. A key of `panels`. |

Without `rail`, the plugin has no rail button and no panel on screen.

## panels

```json
"panels": {
  "runs": {
    "title": "Runs",
    "entry": "dist/panels/runs.html",
    "actions": [{ "id": "refresh", "title": "Refresh", "icon": "refresh" }]
  }
}
```

| Field | Rules |
|---|---|
| key | A name. It is `helm.context.name` on the page. |
| `title` | Required. 1-60 characters. Drawn in the panel's header. |
| `entry` | Required. An `.html` page. |
| `actions` | Optional. At most 5 icon buttons in the header. |

Each action:

| Field | Rules |
|---|---|
| `id` | Required. A name, unique within the panel. Arrives as `{ id }` in the `action` event. |
| `title` | Required. 1-60 characters. The tooltip and accessible name. |
| `icon` | Required. One of `refresh`, `plus`, `search`, `list`, `settings`, `external`, `pin`, `edit`, `trash`, `link`, `eye`. |

Helm shows the panel that `rail.panel` names. You can declare up to 20 panels
and they are all checked and served, but only the rail's panel has a place on
screen. Declare one panel and point `rail` at it.

## tabs

```json
"tabs": {
  "run": { "title": "Run", "entry": "dist/tabs/run.html" }
}
```

| Field | Rules |
|---|---|
| key | A name. `helm.tabs.open('run', ...)` and a command's `tab` refer to it. |
| `title` | Required. 1-60 characters. The tab's title until the page or `tabs.open` sets one. |
| `entry` | Required. An `.html` page. |

## pageStrip

```json
"pageStrip": true
```

With `true`, the plugin's tabs open as pages inside one tab of its own, named
for the plugin, with a strip of pages, the way Helm's Browser tab holds its
pages. Without it, or with `false`, each tab is a tab of its own in the pane.
Nothing else in the manifest changes: `tabs` still declares the pages, and
`helm.tabs.open` still opens them. See
[pages in one tab](Plugin-Surfaces#pages-in-one-tab). Needs Helm 2.3.0 or
later.

| Message | Cause |
|---|---|
| `pageStrip must be true or false` | Any other value. |
| `pageStrip has no tabs to hold: ...` | A warning: the manifest declares no `tabs`. |

## background

```json
"background": "dist/background/index.html"
```

An `.html` page with no surface. It starts when the plugin is turned on and
runs until it is turned off. See
[background page](Plugin-Surfaces#background-page).

## agent

```json
"agent": {
  "instructions": "The user's CI runs. Check list_runs before you say a build passed.",
  "tools": {
    "list_runs": {
      "description": "Lists the latest CI runs, newest first, each with its id, branch and result.",
      "inputSchema": {
        "type": "object",
        "properties": { "failedOnly": { "type": "boolean", "description": "Only the failed runs." } }
      }
    }
  }
}
```

Tools the Claude Code sessions Helm starts can call. Helm serves them to each
session as an MCP server named `helm-plugin-<id>`, and the background page
answers every call through
[`helm.tools.handle`](Plugin-Bridge-API#toolshandle). Needs Helm 2.2.0 or
later. [Tools for sessions](Plugin-Tools-for-Sessions) covers the whole
feature.

| Field | Rules |
|---|---|
| `instructions` | Optional. 1-2000 characters. Put in the system prompt of every session that has the tools, after a line naming the plugin. Say when to reach for the tools and how they fit together. |
| `tools` | Required. 1-50 tools by name. |

Each tool:

| Field | Rules |
|---|---|
| key | The tool's name. 1-48 lower-case letters, digits, dashes and underscores, starting with a letter. |
| `description` | Required. 1-2000 characters. What the model reads to decide when to call the tool. |
| `inputSchema` | Optional. The tool's arguments, as a JSON Schema whose `type` is `"object"`, 16 KB at most as JSON. Without it, the tool takes no arguments. |

`agent` needs `background`, because the background page is the one page
running whenever a session might call:

```
agent.tools are answered by the background page, so the manifest needs a background
```

A session sees a tool as `mcp__helm-plugin-<id>__<name>`, and Claude takes tool
names of 64 characters at most, so the plugin's id and the tool's name share
that room:

```
agent.tools.list_failed_runs_for_a_branch_by_author: a session sees it as mcp__helm-plugin-build-watch__list_failed_runs_for_a_branch_by_author, which is 69 characters; Claude takes at most 64. Shorten the tool's name or the plugin's id
```

Helm passes `inputSchema` to the session as written and does not check a
call's arguments against it. The handler checks them.

## sessions

```json
"sessions": ["start", "list"]
```

What the plugin's pages may do with the Claude Code sessions Helm hosts. Each
value at most once, in any order. Needs Helm 2.3.0 or later.
[Plugin sessions](Plugin-Sessions) covers the whole feature.

| Value | Lets the pages |
|---|---|
| `"start"` | Ask Helm to start a session in a folder, with a first message, through [`helm.sessions.start`](Plugin-Bridge-API#sessionsstart). Only from a click in a panel or a tab, and only once the user agrees in Helm's dialog. |
| `"list"` | See the sessions Helm started this run, through [`helm.sessions.list`](Plugin-Bridge-API#sessionslist) and the `sessions` event. Nothing of a session's conversation is in it. |

Without a value, the matching call fails with `not-declared`.

| Message | Cause |
|---|---|
| `sessions must be a list of "start" and "list"` | Not an array, or another value in it. |
| `sessions lists the same thing twice` | A value repeated. |
| `sessions "start" needs a panel or a tab: ...` | A warning: only a click in a panel or a tab can ask for a session, and the manifest declares neither. |

## commands

```json
"commands": [
  { "id": "open-latest", "title": "Open the latest run", "tab": "run" },
  { "id": "sync", "title": "Sync now" }
]
```

| Field | Rules |
|---|---|
| `id` | Required. A name, unique among the commands. |
| `title` | Required. 1-80 characters. Shown in the palette beside the plugin's name. |
| `tab` | Optional. A key of `tabs`. Choosing the command opens that tab with no parameters. |

A command without `tab` is delivered to the plugin as a `command` event: to
the background page if there is one, otherwise to the rail panel. So a
command without `tab` needs `background` or `rail`, or the manifest is
refused:

```
commands[1] has no tab, so it is delivered as an event - which needs a background page or a rail panel to receive it
```

## settings

Fields for the plugin's page in **Settings > Plugins**. Helm draws the form;
pages read the values with `helm.settings.get()` and hear changes through the
`settings` event.

Every field has:

| Field | Rules |
|---|---|
| `key` | Required. A setting key (starts with a letter), unique among the settings. |
| `type` | Required. `text`, `number`, `toggle`, `select` or `secret`. |
| `label` | Required. 1-80 characters. |
| `description` | Optional. 1-300 characters, shown under the label. |

And by type:

| `type` | Extra fields | Value a page reads |
|---|---|---|
| `text` | `default` (string), `placeholder` (1-120 characters) | A string of up to 2000 characters |
| `number` | `default`, `min`, `max` (finite numbers; `min` not above `max`; `default` between them) | A number, kept between `min` and `max` |
| `toggle` | `default` (`true` or `false`) | A boolean |
| `select` | `options` (required, 1-100 `{ "value", "label" }` with unique values), `default` (one of the values) | One of the option values |
| `secret` | `secret` (required, a key from `secrets`) | Nothing. See below. |

```json
"settings": [
  { "key": "server", "type": "text", "label": "Server", "default": "https://ci.example.com", "placeholder": "https://..." },
  { "key": "limit", "type": "number", "label": "Runs shown", "default": 20, "min": 1, "max": 100 },
  { "key": "failedOnly", "type": "toggle", "label": "Failed runs only", "default": false },
  { "key": "order", "type": "select", "label": "Order", "options": [{ "value": "new", "label": "Newest first" }], "default": "new" },
  { "key": "token", "type": "secret", "label": "Token", "secret": "ci-token" }
]
```

- A setting the user has not set reads as its `default`, or `null` without
  one. Clearing a text or number field sets it back to that.
- A stored value that no longer fits the field (after you change `min`, or
  remove an option) reads as the default.
- A `secret` field holds no value. Helm shows whether the secret it names is
  stored and lets the user add or change it. It is left out of
  `helm.settings.get()`; a page asks `helm.secrets.state(key)` instead.
- Settings are stored per plugin id, so they survive reloads, turning the
  plugin off and on, and restarts.

## network

```json
"network": ["https://ci.example.com", "https://*.ci.example.com", "http://127.0.0.1:8080"]
```

The origins `helm.fetch` may reach. Each entry is a scheme, a host and an
optional port, nothing more:

- The scheme is `http` or `https`.
- `*.` in front of a domain means every subdomain of it, and **not** the
  domain itself. List both if you need both. A wildcard is allowed only at the
  front, and not over an IP address or a single-label host such as
  `localhost`.
- The port must match exactly. Leave it out for 443 (`https`) or 80 (`http`).
- No path, query, fragment or `user@`. A trailing `/` is allowed.
- Duplicates are merged. Helm shows each origin in Settings as the user's
  record of what the plugin can reach.

Matching is exact on scheme and port. `https://api.example.com` does not allow
`http://api.example.com` or `https://api.example.com:8443`.

A bad entry fails with:

```
network[0] must be an origin such as https://api.example.com, https://*.example.com or http://127.0.0.1:8080
```

The plugin's own [service](#service) needs no entry here.

## secrets

```json
"secrets": ["ci-token"]
```

The keys of the secrets the plugin may use, as `{{ci-token}}` in requests and
in `exec` and `service` environments. Each key is listed once. The user stores
the values in Helm and chooses the hosts and plugins each may go to; the
manifest only says which keys the plugin asks for. See
[secrets](Plugin-Network-Secrets-and-Programs#secrets).

Every `{{key}}` in an `env` value must be declared here, or the manifest is
refused:

```
exec.lint.env.CI_TOKEN uses {{ci-token}}, which secrets does not declare
```

## exec

```json
"exec": {
  "git": "git",
  "lint": { "command": "tools/lint.cmd", "args": ["--json"], "env": { "CI_TOKEN": "{{ci-token}}" } }
}
```

Programs a page may run with `helm.exec(name, args)`. The key is the name the
page uses; the page never names a path.

The value is either a program as a string, or an object:

| Field | Rules |
|---|---|
| `command` | Required. A program: a name looked up on `PATH` (`git`), a path with a slash relative to the plugin folder (`tools/lint.cmd`), or an absolute path. Up to 260 characters, no leading or trailing spaces. Not a command line. |
| `args` | Optional. Up to 64 strings put before the arguments the page passes. |
| `env` | Optional. Up to 64 environment variables added to the program's environment. Values may use `{{key}}`. |

How programs are found and run is in
[programs](Plugin-Network-Secrets-and-Programs#programs).

## service

```json
"service": { "node": "service/main.mjs", "start": "demand", "env": { "CI_TOKEN": "{{ci-token}}" } }
```

One long-running process that Helm starts, watches and stops, and that pages
reach as `helm.fetch('service:/path')`. `null` is the same as leaving it out.

| Field | Rules |
|---|---|
| `node` | A `.js`, `.mjs` or `.cjs` script in the plugin folder, run by the Node.js inside Helm. The user needs no Node install. |
| `command` | Any program, found as for `exec`. |
| `args` | Optional. Up to 64 strings. |
| `env` | Optional. Up to 64 variables; values may use `{{key}}`. |
| `start` | `"demand"` (the default) starts it on the first `service:` request. `"enable"` starts it when the plugin is turned on. |

Exactly one of `node` and `command`. Helm gives the process
`HELM_SERVICE_PORT`, `HELM_SERVICE_TOKEN` and `HELM_PLUGIN_ID`. See
[services](Plugin-Network-Secrets-and-Programs#services).

## How validation reports problems

- **Every problem at once.** The validator does not stop at the first error,
  so you can fix them in one pass. `helm-plugin validate` prints one per line;
  Settings shows them joined with `; `.
- **`apiVersion` first and alone**, as above.
- **Files after fields.** Files are looked for only once the fields are valid.
  `helm-plugin validate` lists every missing file; Helm's own load reports the
  first one it meets.
- **Unknown top-level fields are warnings.** Helm loads the plugin and says
  `"colour" is not a manifest field and is ignored`, in `validate` and on the
  plugin's Settings page. Unknown fields inside a section are ignored without
  a warning.
- **The JSON itself**: `helm-plugin.json is not valid JSON: ...`,
  `helm-plugin.json must be a JSON object`, or
  `helm-plugin.json is larger than a manifest can be` past 256 KB.

Common errors:

| Message | Cause |
|---|---|
| `id must be 1-63 lower-case letters, digits and dashes, starting with a letter or digit` | Upper case, spaces, underscores or a leading dash in `id`. |
| `name must be a non-empty string` | `name` missing or blank. |
| `rail.panel must name one of the panels - "main" is not one` | `rail.panel` is not a key of `panels`. |
| `panels key "Main" must be 1-32 lower-case letters, digits and dashes` | A key with upper case or other characters. |
| `panels.runs.entry must be a .html file` | The entry is not an `.html` file. |
| `panels.runs.entry must be a relative path that stays inside the plugin folder` | An absolute path or `..`. |
| `panels.runs.actions[0].icon must be one of refresh, plus, search, ...` | An icon outside Helm's set. |
| `commands[0].tab must name one of the tabs` | `tab` is not a key of `tabs`. |
| `settings[1].default is outside min and max` | A `number` default out of range. |
| `settings[3].default must be one of the options' values` | A `select` default that is not an option. |
| `settings[4].secret must name a key from secrets` | A `secret` field naming an undeclared key. |
| `service must have exactly one of command and node` | Both, or neither. |
| `service.start must be "enable" or "demand"` | Any other value. |
| `icon: icon.svg is over 64 KB` | A large icon. Simplify it or use a small PNG. |
| `agent.tools are answered by the background page, so the manifest needs a background` | `agent` without `background`. |
| `agent.tools key "listRuns" must be 1-48 lower-case letters, digits, dashes and underscores, starting with a letter` | Upper case or other characters in a tool's name. |
| `agent.tools.list_runs.inputSchema must be a JSON Schema whose type is "object"` | A schema for a single value, such as `{ "type": "string" }`. Make it an object with one property. |
| `agent.tools.<name>: a session sees it as ..., which is 69 characters; Claude takes at most 64` | The plugin's id and the tool's name together are too long. Shorten either. |

## Editor support

Point `$schema` at the SDK's schema for completion and inline errors:

```json
{ "$schema": "./node_modules/@coledtaylor/helm-plugin-sdk/helm-plugin.schema.json" }
```

`helm-plugin create` writes exactly this, and `npm install` puts the schema
there. The schema checks shapes, names and limits. It cannot check rules
that span fields (`rail.panel` naming a panel, a command's `tab` naming a tab,
`{{key}}` naming a declared secret, `agent` needing `background`, a tool's full
name fitting in 64 characters) or files on disk, so run
`helm-plugin validate` too. One difference: the schema marks an unknown
top-level field as an error, where Helm only warns.

For a build step that checks the manifest, import the validator itself:

```js
import { readFileSync } from 'node:fs'
import { validateManifest } from '@coledtaylor/helm-plugin-sdk/manifest'

const result = validateManifest(JSON.parse(readFileSync('helm-plugin.json', 'utf8')))
for (const warning of result.warnings) console.warn(`warning: ${warning}`)
if (!result.ok) {
  for (const error of result.errors) console.error(`error: ${error}`)
  process.exit(1)
}
```

`@coledtaylor/helm-plugin-sdk/folder` exports `checkPluginFolder(path)`, which adds the
file checks: what `helm-plugin validate` runs.
