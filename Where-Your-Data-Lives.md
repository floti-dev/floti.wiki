# Where your data lives

Helm keeps everything in one directory, and which directory that is depends on
how it was started. One signal decides it, and there is no second override
mechanism.

## The four modes

| Run | Data directory | Status bar says |
|---|---|---|
| **Installed** | `%APPDATA%\Helm` | nothing - this is the ordinary case |
| **Portable** | `helm-data\` beside the exe | `portable` |
| From a source checkout | its own directory under `%LOCALAPPDATA%\Helm` | `dev` |
| From a source checkout, against the installed app's data | `%APPDATA%\Helm` | `dev · live` |

The last two only occur if you are [building from
source](Building-from-Source); the status bar names them because they change
what the binary is and where the data goes. An installed build is the case that
needs no label.

**Only one mode shares a directory with another Helm, and it is opt-in.** A
portable Helm and an installed Helm on the same machine are two independent
applications with separate profiles, separate session indexes and separate
browser cookies.

## What is in it

```
<data dir>/
├── helm.db                 everything Helm knows
├── overlays/               synthesised overlay plugins, swept at startup
├── mcp/                    per-session browser-tool registrations
├── templates/              portable builds only
└── …                       Chromium's own storage for the browser pane
```

### `helm.db`

One SQLite file. It holds:

- **Your profiles** - every saved composition
- **The session index** - every prompt and session read out of
  `~/.claude/history.jsonl`, plus any names you gave them by hand
- **The transcript archive** - the conversations Helm captured before Claude
  Code deleted them
- **Config snapshots** - the previous bytes of every file the config console or
  the content viewer has written, which is what every undo is made of
- **The pull-request cache** - the rows the Pulls pane paints, with their age
- **Your settings** - everything in [Settings](Settings-Reference), plus the
  window size, the tab strip and the other things Helm remembers
- **Usage bookkeeping** - the cursors that make the cost estimate incremental

### `overlays/`

Synthesised plugin directories, one per composed project, whose subdirectories
are **junctions into your real repositories**. They live here rather than in
`%TEMP%` for exactly that reason: a temp cleaner that follows a reparse point
instead of unlinking it would delete the repository's `.claude/skills`.

They are swept only when Helm starts, and only what can be proved dead is
removed. Nothing here is worth backing up; it is rebuilt on demand.

### `mcp/`

One small JSON file per running session, each carrying a bearer token for
Helm's loopback endpoint. Removed with the session it was written for, and what
a crash leaves is swept at the next start.

Here rather than in `%TEMP%` because a token in a directory every process on
the machine enumerates by habit is a token nobody should have written there.

### The browser profile

Chromium's own storage for [the browser pane](The-Browser-Pane) - its cookies,
its local storage, its cache - kept in a partition of its own under this
directory. **Separate from your real browser**, and Helm reads nothing out of
it. The **Clear storage** button in the pane empties it.

## Harness templates are the one exception

They take the same branch rather than a mechanism of their own:

| Run | Templates |
|---|---|
| Installed | `~/.config/helm/templates` |
| Portable | `helm-data\templates` beside the exe |

Not under `%APPDATA%` for an installed build, because these are files you write
and edit by hand and probably keep in git, and `~/.config` is where somebody
looks for those. See [Harness templates](Harness-Templates).

## What Helm never touches

- **`~/.claude` is Claude Code's**, and Helm only reads it, with exactly one
  exception: the config console writes, through a snapshot taken *before* the
  file is touched that aborts the write if the snapshot cannot be taken.
- **The transcript archive is not a second exception.** It reads those files
  and copies what it reads into `helm.db`. Nothing is written back, moved or
  deleted.
- **No credential is ever opened**, moved or copied. Not `.credentials.json`,
  not `hosts.yml`, not the keyring.
- **Your repositories.** Overlays are junctions, not copies, and nothing walks
  into one to delete anything.

## What to back up

**`helm.db`.** That is the whole answer for most people. It is your profiles,
your session index, your archived conversations and every undo Helm holds.

**Your templates directory**, if you have written templates. It is ordinary
files, so git works.

Everything else is derived: `overlays/` is rebuilt on demand, `mcp/` exists
only while sessions are running, and the browser profile is cache and cookies.

Close Helm before copying `helm.db`. The database uses write-ahead logging, so
copying it while the application is running can capture a partial state.

## Moving to another machine

- **Portable**: copy the exe and its `helm-data\` folder. That is the entire
  install, including templates.
- **Installed**: install Helm on the new machine, then copy `%APPDATA%\Helm\helm.db`
  over the new one before the first run, and copy `~/.config/helm/templates` if
  you have any. Profiles record absolute paths for anything outside their root,
  so a workspace at a different path will need those fixed - which is easier
  from an exported profile than from the database, since exports write paths
  relative to the root wherever they can.

## Uninstalling

Uninstalling the installed build **removes the program and keeps the data**.
`%APPDATA%\Helm` and `~/.config/helm/templates` are both left alone. Delete
them yourself if that is what you want.

Removing the portable build is deleting the exe and the `helm-data\` folder.

## Compatibility

**1.0 promises one thing about your data: an existing `helm.db` keeps
working.** A newer Helm opens a database an older one wrote.

That holds by construction rather than by intention. Migrations only ever roll
forward, are journalled, and each runs in its own transaction, so a failure
leaves the file on the last complete migration rather than half-way through
one. Settings reads are tolerant in both directions, so a database written by
an older *or a newer* build loads.

Everything else is Helm's own and may change in a patch release: the overlay
directory layout, the per-session MCP document, the set of settings keys, the
shape of an exported profile, and the layout of the templates directory. None
of those is a format anything outside Helm is asked to write - and for the two
you *do* edit by hand, what protects you is the same rule rather than a version
number. See [Harness templates](Harness-Templates#compatibility) and
[Profiles](Profiles-and-Overlay-Composition#export-and-import).
