# Helm

A Windows desktop shell **on top of** Claude Code, built around harnesses.

Helm runs the real `claude` CLI in an embedded terminal, exactly as your own
terminal would, and adds what the CLI does not have around it: it knows your
projects, which of them are harnesses, and what each one would bring to a
session. It never renders or parses a live session and never handles your
credentials.

This wiki covers the idea Helm is built on and how to extend it. Installing,
updating and the tour of every pane are in the
[README](https://github.com/coledtaylor/helm#readme).

## The one idea

Claude Code resolves `.claude/` configuration - skills, agents, commands,
`CLAUDE.md` - relative to the folder a session starts in. Start at the root of
a workspace and you can reach every repository but lose each repository's own
skills. Start in one repository and you get its skills but nothing else.

A **harness** is the workspace you keep for an agent: one root folder with its
own Claude Code setup and the repositories it works across. Helm is built
around harnesses so that you do not have to choose. It launches a session from
the root you pick and composes the other projects' configuration into it.

- [What is a harness](What-Is-a-Harness)
- [Why Helm is built around harnesses](Why-Floti-Is-Built-Around-Harnesses)
- [How Helm finds your projects](How-Floti-Finds-Your-Projects) - harnesses,
  repositories and plain folders, and how each is tracked

## Extending Helm

[Extending Helm](Extending-Floti) is the starting point. There are four ways in:

| You want to | Use |
|---|---|
| Add a panel, tab, status item or command to Helm, or tools to its sessions | [Plugins](Plugins-Overview) |
| Change how Helm looks | [Custom themes](Custom-Themes) |
| Start new harnesses from your own scaffold | [Harness templates](Harness-Templates) |
| Give a session skills from projects it was not started in | [Overlays and composed skills](Overlays-and-Composed-Skills) |

**Writing a plugin**

- [Plugins overview](Plugins-Overview) - what a plugin is, and what it may and
  may not do
- [Quick start](Plugin-Quick-Start) - from an empty folder to a panel in Helm
- [Manifest reference](Plugin-Manifest-Reference) - every field of
  `helm-plugin.json`
- [Surfaces](Plugin-Surfaces) - rail and panels, tabs and pages in one tab,
  the background page, status bar, badge and commands
- [Bridge API](Plugin-Bridge-API) - `window.helm`, member by member
- [Network, secrets and programs](Plugin-Network-Secrets-and-Programs) -
  `helm.fetch`, the secret store, `helm.exec` and services
- [Tools for sessions](Plugin-Tools-for-Sessions) - tools a plugin offers the
  Claude Code sessions Helm starts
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

MIT.
