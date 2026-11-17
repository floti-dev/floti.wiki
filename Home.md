# Floti

A desktop app for Windows, macOS and Linux that runs **on top of** Claude Code,
built around workspaces.

Floti was called Helm, and workspaces were called harnesses, until version
3.0.0-preview.1, so a link to Helm's wiki brings you to this one.

Floti runs the real `claude` CLI in an embedded terminal, exactly as your own
terminal would, and adds what the CLI does not have around it: it knows your
projects, which of them are workspaces, and what each one would bring to a
session. It never renders or parses a live session and never handles your
credentials.

This wiki covers the idea Floti is built on and how to extend it. Installing,
updating and what each part of the app does are in the
[README](https://github.com/floti-dev/floti#readme).

## The one idea

Claude Code resolves `.claude/` configuration - skills, agents, commands,
`CLAUDE.md` - relative to the folder a session starts in. Start at the root of
a workspace and you can reach every repository but lose each repository's own
skills. Start in one repository and you get its skills but nothing else.

A **workspace** is the folder you keep for an agent's work: one root folder
with its own Claude Code setup and the repositories it works across. Floti is
built around workspaces so that you do not have to choose. It launches a
session from the root you pick and composes the other projects' configuration
into it.

- [What is a workspace](What-Is-a-Workspace)
- [Why Floti is built around workspaces](Why-Floti-Is-Built-Around-Workspaces)
- [How Floti finds your projects](How-Floti-Finds-Your-Projects) - workspaces,
  repositories and plain folders, and how each is tracked

## Extending Floti

[Extending Floti](Extending-Floti) is the starting point. There are four ways in:

| You want to | Use |
|---|---|
| Add a panel, tab, status item or command to Floti, or tools to its sessions | [Plugins](Plugins-Overview) |
| Change how Floti looks | [Custom themes](Custom-Themes) |
| Start new workspaces from your own scaffold | [Workspace templates](Workspace-Templates) |
| Give a session skills from projects it was not started in | [Overlays and composed skills](Overlays-and-Composed-Skills) |

**Writing a plugin**

Plugins are written against plugin API version 2, and every plugin page here
describes it. [API versions](Plugin-API-Versions) says what version 1 plugins
do differently and how to move one to version 2.

- [Plugins overview](Plugins-Overview) - what a plugin is, and what it may and
  may not do
- [Quick start](Plugin-Quick-Start) - from an empty folder to a panel in Floti
- [API versions](Plugin-API-Versions) - versions 1 and 2, and moving a plugin
  to version 2
- [Manifest reference](Plugin-Manifest-Reference) - every field of
  `helm-plugin.json`
- [Surfaces](Plugin-Surfaces) - rail and panels, tabs and pages in one tab,
  the background, status bar, badge and commands
- [Bridge API](Plugin-Bridge-API) - `window.floti`, member by member
- [Network, secrets and programs](Plugin-Network-Secrets-and-Programs) -
  `floti.fetch`, the secret store, `floti.exec` and services
- [Data and storage](Plugin-Data-and-Storage) - browser storage, and files a
  plugin's service owns
- [Tools for sessions](Plugin-Tools-for-Sessions) - tools a plugin offers the
  Claude Code sessions Floti starts
- [Starting and seeing sessions](Plugin-Sessions) - a plugin asks to start a
  session from a click, and sees which sessions are running
- [Styling and React](Plugin-Styling-and-React) - the theme, the primitives
  stylesheet and the SDK's React helpers
- [Frameworks](Plugin-Frameworks) - Svelte, Vue and any other framework, and
  the SDK's stores
- [Debugging](Plugin-Debugging) - where failures show, and the common mistakes
- [Guide: a pull request plugin](Guide-A-Pull-Request-Plugin) - a complete
  plugin built on your own `gh` CLI

## License

Apache License 2.0.
