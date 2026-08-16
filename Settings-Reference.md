# Settings reference

Helm's own settings, behind the **gear in the title bar**. One scrolling page
of grouped cards, in the order below.

This is **not** the [config console](The-Config-Console). That pane edits the
`.claude` trees that belong to Claude Code and are shared with every other
client on the machine. This one is the application's own configuration.

Two controls elsewhere write settings this pane also writes - the theme toggle
in the title bar and the usage segment in the status bar - and both stay. A
quick accessor beside the thing it changes is worth having; what was missing
was somewhere to find the setting when you are not already looking at it. They
cannot disagree.

---

## Claude CLI

*The executable Helm hands a terminal to. Found on `PATH` unless you point it
somewhere else.*

| Row | Default | Notes |
|---|---|---|
| Path, Version, Config | discovered | Whatever `--version` reported, and the config directory in force |
| Check again | - | Re-runs the detection |
| Locate manually… | - | Pick the file yourself. It is run with `--version` before it is accepted |
| Clear override | - | Forget the executable you picked and go back to discovery. Disabled when there is nothing to clear |

A version outside the tested range (**2.1.0 up to, not including, 2.2.0**) gets
a warning strip. **Nothing is blocked.** See [First run](First-Run#1-claude-code).

---

## Workspace

| Row | Default | Notes |
|---|---|---|
| Scanned folders | none | Add a folder, or remove one with its ×. Removing only stops Helm scanning it; nothing on disk is touched |
| Pinned projects | none | The raw paths, as stored. Pins are *made* with the star on a project's row; this is where the whole set is legible at once, including a path whose folder has gone |

---

## Harness templates

| Row | Default | Notes |
|---|---|---|
| The templates directory | `~/.config/helm/templates`, or `helm-data\templates` beside a portable exe | The path is a button; it opens the folder in Explorer |
| Manage templates | - | Create, rename, describe, delete, import a skill, import a folder |

See [Harness templates](Harness-Templates).

---

## Appearance

| Row | Default | Values |
|---|---|---|
| Theme | System | System (follows Windows), Light, Dark |
| Usage in the status bar | Percent | Percent, Cost, Off |

**Percent** shows your plan limits as percentages, read from Claude Code's own
cached figures. **Cost** shows an estimate in dollars of what the transcripts
would have cost, and says it is an estimate; it is offered only once the
transcript index has an estimate to give. **Off** shows nothing.

A reading Helm cannot stand behind shows **nothing at all** rather than a stale
number. Age alone is the one exception: a reading that is merely old paints a
floor, because a window's usage only accumulates until it resets, so an old
reading can only understate it. The word "Usage" stays on the bar either way,
because it is also the control - clicking it cycles the mode.

---

## Content viewer

| Row | Default | Range |
|---|---|---|
| Wrap long lines | Off | The default for a file opened as source. Every document keeps its own toggle in its header |
| Wrap indent | 4 | 0 to 16 columns. Zero lines continuations up, which is what a plain editor does |

---

## Browser

*A dev-server viewport, not a browser. Nothing is downloaded, every permission
is refused, and the address bar never hands anything to a search engine.*

| Row | Default | Values |
|---|---|---|
| Where the pane may go | Anywhere I navigate to | Anywhere I navigate to, This machine only |
| Let Claude drive the browser | On | Off means no port is opened, no token exists, and sessions start without the tools |
| …but only on this machine | Off | Holds Claude's tools to localhost even where the pane may go further |

The last two intersect and **the narrower always wins**, so an agent can never
reach further than the pane it is driving. See
[Letting Claude drive the browser](Letting-Claude-Drive-the-Browser#where-the-tools-may-go).

Everything else about the pane - downloads refused, permissions denied,
self-signed certificates accepted for loopback and nowhere else, an address bar
that never searches - is not a setting and never will be.

---

## Updates

*The only request Helm's own process makes. It reads a version number and hands
you a link.*

| Row | Default | Notes |
|---|---|---|
| Version / Latest | - | This build, and the newest one Helm has heard of. `Latest` is empty after a check that could not complete |
| Tell me about new releases | On | Asks on launch, at most once a day |
| Check now | - | Never throttled, and live whether the tick is on or off |
| Release notes | - | Opens the releases page. Works offline, because it is a link rather than a request |

The outcome is one sentence in five states: asking, never asked since launch, a
newer release exists, this is the newest, or could not ask. "Could not ask" is
toned as information rather than as a warning: a machine on a train has done
nothing wrong. See [Updating Helm](Updating-Helm).

---

## Terminal

*Applies to every open terminal as you change it - session panes and project
shells alike.*

| Row | Default | Range |
|---|---|---|
| Font | the built-in stack | One family name, **prepended** to `Cascadia Mono` and `Consolas`. Says so when the family is not installed |
| Size | 14 | 8 to 32 |
| Cursor | Block | Block, Underline, Bar |
| Blink the cursor | On | |
| Scrollback | 10,000 | 500 to 200,000 lines. Shrinking discards what is already past that point |
| Shell for project panes | Detect automatically | Claude sessions are unaffected. A project pane can override this for itself |
| Shell height | 30 | 10 to 50 percent of a project page |
| Session split | 45 | 20 to 80 percent of the window |

Colour is deliberately absent - see
[Sessions and the terminal](Sessions-and-the-Terminal#colour-is-not-a-setting-on-purpose).

The last two are not terminal preferences and never reach a terminal; they are
here because this is the group somebody looks in for the shell under a project.
Both are normally set by dragging, and are typeable here for when a drag lands
somewhere silly.

---

## Transcript archive

*Claude Code deletes conversation transcripts on its own schedule and keeps the
prompts for ever. Helm reads each one before that happens and stores the
messages here, compressed. It never writes to Claude's files.*

| Row | Default | Values |
|---|---|---|
| Kept / Stored / Dropped | - | Conversations and messages held, bytes used against the ceiling, and how many conversations the ceiling has dropped |
| Keep at most | 1 GB | 256 MB, 512 MB, 1 GB, 2 GB, 4 GB, 8 GB |

There is **no on/off switch**, deliberately. See
[Session history and the archive](Session-History-and-the-Archive#the-transcript-archive).

---

## GitHub

*Pull requests are fetched by running your own `gh` CLI. Helm stores no GitHub
credential and never sees your token.*

| Row | Default | Values |
|---|---|---|
| Path, Version | discovered | With **Locate manually…** and **Clear override**, the same shape the Claude CLI group takes |
| Check for pull requests | Every 5 minutes | Off, 5, 15, 30 minutes, Hourly, Every 4 hours, Daily |
| Call a pull request stale after | 2 days | Off, a day, 2, 3 days, a week, 2 weeks |
| Repositories | all ticked | A tick per repository. Ticked is fetched |
| Review prompt | `/code-review {number}` | `{number} {url} {branch} {title} {slug}` are substituted |
| Check the branch out first | Leave my tree alone | Or check the pull request out. Refused on a dirty tree |
| Review model | Claude Code's default | opus, sonnet, haiku, fable, or a name you write in the database yourself |
| Review effort | Claude Code's default | low, medium, high, xhigh, max |

**Null passes no flag at all** for the last two, which keeps a Helm nobody has
configured launching exactly what `claude` would have launched. The disclosure
sentence on a pull request names a flag only when there is one to name.

See [Pull requests](Pull-Requests).

---

## What is remembered but not shown

These live in the same table and are deliberately absent from the pane. They
are things Helm remembers, not things anyone chose:

- The window's size and position
- The workspace tab strip - which panes were open, in what order, which was in
  front
- When first run was finished
- When the last update check reached GitHub, which is what the once-a-day
  throttle is measured from
- The last ten addresses the browser pane visited, and the last address per
  project

The **session** tab strip is deliberately not remembered either. No session
survives quitting Helm, and a strip of tabs pointing at processes that no
longer exist is not a workspace restored.

## How settings behave across versions

Writes are strict: a bad value writes none of a patch. Reads are tolerant in
both directions - an unknown key is ignored and a missing one falls back to its
default - so a database written by an older **or a newer** build loads.

A row from another build is a fact about the past; a malformed write is a bug
happening now.
