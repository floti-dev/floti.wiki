# Helm

A portable Windows desktop shell **on top of** Claude Code.

Helm is not a Claude Code client and not a reimplementation. It runs the real
`claude` CLI in an embedded terminal, exactly as your own terminal would, and
owns everything that happens *before* and *after* a session: what directory it
starts in, which projects' skills it can reach, what you launched last week,
what your `.claude` trees actually resolve to, and what Claude wrote while you
were not looking.

**Version 1.0.0, released 2026-08-16.** See [Updating Helm](Updating-Helm) for
what 1.0 promises and what it deliberately does not.

## The one idea

Claude Code resolves `.claude/` configuration - skills, commands, agents,
`CLAUDE.md` - relative to the working directory. That forces a choice every
time you start a session:

| Launch from | You get | You lose |
|---|---|---|
| A workspace root | cross-repo access, workspace tooling | every project-local skill and agent |
| A single repo | that repo's skills and agents | cross-repo access |

Helm dissolves the tradeoff. It synthesises a throwaway plugin for each project
you want composed in and launches `claude` **from the root you chose** with
those plugins loaded, so the session's working directory is the workspace and
its skill set is the union of every repo you named. A saved composition is a
**profile**, and one click launches it.

That is the feature the whole application was a bet on, and it has a page of
its own: [Profiles and overlay composition](Profiles-and-Overlay-Composition).

## Who it is for

Somebody who already uses Claude Code on Windows, works across more than one
repository, and would rather not assemble the same seven flags by hand every
morning. Nothing here replaces the CLI. If you have never run `claude`, start
there.

## What it is not

Being clear about this is more useful than a feature list.

- **It does not render a session.** Helm parses no output, draws no messages,
  and handles no permission prompts. It supplies the argv, the working
  directory and the environment, then gets out of the way. What you see in a
  session tab is the unmodified `claude` TUI.
- **It never handles your credentials.** Not Claude's, not GitHub's. There is
  no login screen anywhere in the application. Helm detects that a sign-in
  exists and never opens one; the remedy for "not signed in" is always to run
  `claude` yourself. See [Privacy and what Helm talks to](Privacy-and-What-Helm-Talks-To).
- **It does not update itself.** There is no auto-updater, on purpose. Helm
  tells you when a newer release exists and hands you a link. See
  [Updating Helm](Updating-Helm).
- **The builds are not code-signed.** Windows will warn about the download.
  That warning is doing its job. See [Installing Helm](Installing-Helm).
- **Windows only, x64.** Junctions rather than symlinks, no elevation
  assumptions.
- **Pull requests are GitHub.com only**, through your own `gh` CLI, and there
  is deliberately no provider abstraction behind that.

## Map of this wiki

**Getting started**

- [Installing Helm](Installing-Helm) - the two artefacts, portable against
  installed, and what SmartScreen will say
- [First run](First-Run) - finding the CLI, the sign-in check, choosing folders

**The surfaces**

- [The launcher and projects](The-Launcher-and-Projects) - harnesses, scanned
  folders, pinning, the project pane
- [Profiles and overlay composition](Profiles-and-Overlay-Composition) - the
  core idea, in full
- [Sessions and the terminal](Sessions-and-the-Terminal) - tabs, the split,
  every keystroke Helm binds
- [Session history and the archive](Session-History-and-the-Archive) - every
  session on the machine, resumable or not
- [The config console](The-Config-Console) - any `.claude` tree as an
  interface, plus what a session would really see
- [The content viewer and the editors](The-Content-Viewer-and-the-Editors) -
  notes, docs, artifacts, and editing in place
- [Pull requests](Pull-Requests) - open pull requests across every repository
  Helm scans
- [The browser pane](The-Browser-Pane) - a dev-server viewport in a tab
- [Letting Claude drive the browser](Letting-Claude-Drive-the-Browser) - the
  ten tools, tab ownership, and the settings that gate them
- [Harness templates](Harness-Templates) - your own scaffold, as a folder

**Reference**

- [Settings reference](Settings-Reference) - every setting, with its default
- [Where your data lives](Where-Your-Data-Lives) - the four modes, and what to
  back up
- [Updating Helm](Updating-Helm) - and why there is no auto-updater
- [Privacy and what Helm talks to](Privacy-and-What-Helm-Talks-To)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- [Building from source](Building-from-Source) - for verifying a download

## License

MIT.
