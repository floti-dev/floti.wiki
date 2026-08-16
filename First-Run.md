# First run

The first time you open Helm you get a setup pane rather than the launcher.
Three questions, in the order they block each other. Only the third can be
answered inside Helm.

**None of them blocks.** A machine with no CLI can still finish setup and
browse config; it is the session launch that fails later, with the same
sentence this pane is already showing.

## 1. Claude Code

Helm looks for the `claude` executable on `PATH` and in the usual install
directory. Whatever it finds is run with `--version` before it is accepted, so
a file with the right name that is not the CLI is rejected here rather than
becoming a terminal that opens and immediately closes.

The step shows the version and the path it resolved to.

- **Not found?** Install Claude Code from `https://claude.com/claude-code`,
  then press **Check again**. If it is installed somewhere unusual, press
  **Locate it manually…** and point at the file.
- **Found, but a warning strip?** Helm was tested against **2.1.0 up to (not
  including) 2.2.0**. Outside that range you get a strip saying so and
  **nothing is blocked**. Claude Code's flags are a stable public surface and a
  newer CLI is far more likely to work than not, so Helm pins a tested range,
  says when you are outside it, and otherwise stays out of the way. If a launch
  misbehaves, this is the first thing to suspect.

## 2. Signed in

Detected from the *existence* of a login, never by reading one. Helm looks at
three things, in this order, and opens none of them:

1. `ANTHROPIC_API_KEY` in the environment. If it is set, the CLI will use it.
2. `<config dir>/.credentials.json` exists and is not empty. This is where
   Claude Code puts an OAuth login on Windows.
3. `~/.claude.json` records a completed onboarding and a user id. A login that
   lives somewhere Helm cannot see still leaves those behind.

The step names which of the three answered.

**If it says you are not signed in**, the whole of the remedy is a sentence:
open a terminal and run

```
claude
```

once. It will walk you through signing in, and the session it writes to
`~/.claude` is the one Helm's sessions use. Then press **Check again**.

Helm has no login screen, stores no token, and reads no credential file. This
is not a limitation being worked around; it is the rule the application is
built on. See [Privacy and what Helm talks to](Privacy-and-What-Helm-Talks-To).

You can finish setup without this. Only launching a session needs it.

## 3. Where is your work

**Helm scans nothing until you say what to scan.** There is no background
indexer and no default location.

Three ways to answer:

- **Add an existing folder.** A folder of ordinary repositories is enough.
  There is no required layout, and Helm is useful pointed at a directory with
  no harness anywhere in sight.
- **Create a new harness.** Scaffolds a folder with a `harness.yaml`, a
  `repos/` and an empty `.claude/`, and nothing else - or a layout of your own,
  if you have written a [harness template](Harness-Templates).
- **Turn a folder into a harness.** Writes a `harness.yaml` into a directory
  you already have. Nothing is moved or renamed.

Helm may also offer a **Found on this machine** list of directories it can
justify suggesting. Often it is empty, which is fine.

Once at least one folder is chosen, **Open the launcher** becomes available.
You can add more folders later from the sidebar or from
**Settings → Workspace**.

## What a harness is

A *harness* is **any folder with a `harness.yaml` in it**. That is the whole
definition, and it is what lets one session compose several repositories'
skills at once. See [The launcher and projects](The-Launcher-and-Projects) for
the manifest keys, and
[Profiles and overlay composition](Profiles-and-Overlay-Composition) for what
composing actually does.

You do not need one. Helm works perfectly well pointed at a folder of repos.

## After setup

The setup pane does not come back. Everything it asked is reachable
afterwards:

| First-run step | Where it lives afterwards |
|---|---|
| Claude Code | **Settings → Claude CLI** - path, version, tested range, Locate manually…, Clear override |
| Signed in | Nowhere, because Helm has nothing to do with it. The status bar says whether the CLI was found |
| Folders | **Settings → Workspace**, the sidebar's **+**, or a scanned folder's own project pane |
