# Extending Helm

There are four ways to extend Helm. Two of them change Helm itself: **plugins**
add surfaces to its window, and **themes** change its colours. The other two
change what a Claude Code session starts with: **harness templates** decide what
a new harness contains, and **overlays** compose other projects' skills into a
session. None of them changes the `claude` CLI. A session tab is still the real,
unmodified TUI.

## Pick one

| I want to... | Use |
|---|---|
| Add a panel, a tab, a status-bar item or a command to Helm's window | [A plugin](Plugins-Overview) |
| Show data from a web API or a local program inside Helm | [A plugin](Plugin-Network-Secrets-and-Programs) |
| Give Claude Code sessions tools that read or change something of yours | [A plugin's tools](Plugin-Tools-for-Sessions) |
| Change Helm's colours | [A custom theme](Custom-Themes) |
| Start every new harness with the same `CLAUDE.md`, skills and folders | [A harness template](Harness-Templates) |
| Use one repository's skills, agents and commands in a session started somewhere else | [Overlays](Overlays-and-Composed-Skills) |
| Launch the same root, composed projects, model and permission mode in one click | [A profile](Overlays-and-Composed-Skills#profiles) |

## Plugins

A plugin adds surfaces to Helm: a rail icon that opens a sidebar panel, tabs, an
item on the status bar, entries in the command palette (**Ctrl+Shift+P**), a
settings page, and a hidden background page. Its pages are ordinary HTML and
JavaScript in an isolated frame, and they reach Helm through a small bridge
object, `window.helm`. A plugin can call the web origins its manifest lists, run
the programs its manifest names, and use secrets you type into Helm for it -
Helm fills a secret into a request or a program's environment, and the page
never sees the value. A plugin can also offer tools to the Claude Code sessions
Helm starts, which its background page answers. From a click, it can ask Helm
to start a session with a first message, which you see and agree to first, and
open an `https` link in Helm's Browser tab. It can see which sessions Helm
started and whether each is working.

A plugin cannot send a running session anything or read its conversation, send
notifications, reach an origin its manifest does not list, or use Node. If it breaks, the failure
shows inside its own panel or tab, not in the rest of Helm.

**Where the files live:** anywhere you like. A plugin is a folder with a
`helm-plugin.json` at its root, registered in **Settings > Plugins > Add
folder**. Start with [Plugins overview](Plugins-Overview) and
[Plugin quick start](Plugin-Quick-Start).

## Custom themes

A theme is the nineteen colours Helm's chrome is painted with: the canvas, the
panels, the text, the accent and the three status colours. It cannot change the
terminal's colours, which are fixed so Claude Code renders the same under every
theme, and it cannot change spacing, corners or density, which are separate
settings. Plugin pages receive the theme too.

**Where the files live:** one `.json` file per theme in
`C:\Users\you\.config\helm\themes`, or `helm-data\themes` beside the exe for
the portable build. Saving a file repaints the window. See
[Custom themes](Custom-Themes).

## Harness templates

A template is a folder that Helm copies into a new harness when you create one.
It can hold anything a harness holds - a `CLAUDE.md`, `.claude/` skills and
settings, empty folders - and files ending in `.tpl` get four placeholders
filled in on the way. A template cannot run code, ask questions or branch, and
it is applied once: nothing re-applies it to a harness that already exists.

**Where the files live:** `C:\Users\you\.config\helm\templates`, or
`helm-data\templates` beside the exe for the portable build. Edit them in your
own editor. See [Harness templates](Harness-Templates).

## Overlays and composed skills

Overlays extend a Claude Code session rather than Helm. Claude Code reads
`.claude/` from the folder a session starts in, so a session started at a
harness root normally cannot see the skills inside the harness's repositories.
An overlay composes a project's `.claude/skills`, `.claude/commands` and
`.claude/agents`, plus its `CLAUDE.md`, into a session that runs somewhere else,
each under the project's own namespace (`/api:review`). A **profile** saves a
composition with its model, effort, permission mode and agent so it launches in
one click.

Overlays do not compose a project's hooks, settings or MCP servers.

**Where the files live:** there is nothing to author beyond each project's own
`.claude/` folder. Helm generates a small plugin folder per composed project
under its data directory, and profiles live in Helm's database and export to
YAML. See [Overlays and composed skills](Overlays-and-Composed-Skills).
