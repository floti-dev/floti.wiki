# Overlays and composed skills

Claude Code reads `.claude/` configuration from the folder a session starts in.
An **overlay** lets a session started in one folder, usually a harness root,
also load another project's skills, commands, agents and `CLAUDE.md`. Helm does
it with flags the `claude` CLI already has, and a **profile** saves the whole
combination so it launches in one click.

## The problem

Skills, commands, agents and `CLAUDE.md` all come from where you started the
session, so every launch is a choice:

| Launch from | You get | You lose |
|---|---|---|
| A harness root | Access to every repository, the harness's own tooling | Every skill and agent that lives inside a repository |
| One repository | That repository's skills, agents and instructions | Access to the others, and the harness's tooling |

Nothing warns you about the second column. The skills are simply not there.
[Why Helm is built around harnesses](Why-Floti-Is-Built-Around-Harnesses) has
the longer version of this argument. Overlays are the answer: start at the
harness root and compose the repositories you need.

## How a project becomes a plugin

Claude Code can load a plugin from a folder for one session with
`--plugin-dir`. A plugin is a folder with a small manifest and `skills/`,
`commands/` and `agents/` beside it, which is what a project's `.claude/`
folder already almost is. So for each project you compose, Helm builds a small
plugin folder around the real one, called a **shim**:

```
<Helm data>\overlays\overlay-api\
  .claude-plugin\plugin.json    generated
  .helm-overlay.json            generated: what it was built from, and who is using it
  skills\    -> junction to  C:\Users\you\work\repos\api\.claude\skills
  commands\  -> junction to  C:\Users\you\work\repos\api\.claude\commands
  agents\    -> junction to  C:\Users\you\work\repos\api\.claude\agents
```

The manifest names the plugin after the project and nothing more:

```json
{
  "name": "api",
  "version": "0.0.0",
  "description": "Helm overlay for C:\\Users\\you\\work\\repos\\api"
}
```

Only the folders the project actually has are linked. The links are
**junctions**, which need no elevation on Windows, and they are not copies: a
junction *is* the source folder, so a session reads the project's skills as
they are on disk, and Helm never writes into your project.

If a junction cannot be created - the data folder is on a drive with no
reparse points, such as a FAT-formatted stick or some network shares - Helm
copies the folder instead. It does not say so on screen; the shim's
`.helm-overlay.json` records `"mode": "copy"`.

Before every launch, Helm fingerprints each composed project: the name, size
and modification time of every file under its three folders, and the contents
of its `CLAUDE.md`. If nothing changed, the shim is reused. If anything did, the
shim is deleted and built again, which is also what refreshes a copied one.

## What the session is launched with

A composed launch runs `claude` in the profile's root with these arguments,
in this order:

| Argument | From |
|---|---|
| `--add-dir <dirs...>` | The projects ticked for **Access**. Duplicates are dropped, and a folder that no longer exists is skipped with a warning |
| `-n <name>` | The session name: the profile's name, made unique against the tabs already open (`API + web 2`) |
| `--plugin-dir <shim>` | One per composed project |
| `--append-system-prompt-file <file>` | The composed `CLAUDE.md` document, when at least one composed project has a `CLAUDE.md` |
| `--model`, `--effort`, `--permission-mode`, `--agent` | Each one only when the profile sets it |
| The opening prompt | Last, as the session's first message |

Helm also passes `--session-id` when the installed CLI supports it, so it knows
the conversation's id from the start, and `--mcp-config` when Helm's own agent
tools are switched on. The
order is not cosmetic: `--add-dir` takes every argument up to the next flag,
so `-n` always follows it to end the list, and the opening prompt goes last,
where nothing can mistake it for a folder.

Put together, a profile that composes two repositories looks like this:

```
cd C:\Users\you\work
claude --add-dir C:\Users\you\work\repos\api C:\Users\you\work\repos\web ^
  -n "API + web" ^
  --plugin-dir <Helm data>\overlays\overlay-api ^
  --plugin-dir <Helm data>\overlays\overlay-web ^
  --append-system-prompt-file <Helm data>\overlays\memory-api-web.md ^
  --model opus --effort high --permission-mode acceptEdits ^
  "/recap"
```

## Namespaces

Claude Code prefixes everything a plugin contributes with the plugin's name,
and Helm chooses that name. A skill called `review` in a project composed as
`api` is invoked as **`/api:review`**, and an agent called `reviewer` is
`api:reviewer`.

The name is the project's folder name, lower-cased, with every run of
characters other than letters, digits, `.`, `_` and `-` turned into one dash,
and leading or trailing `.`, `_` and `-` removed. A name with nothing left is
`overlay`. When two composed projects in one launch end up with the same name,
the second gets `-2`, the third `-3`, and so on.

| Project folder | Namespace |
|---|---|
| `C:\Users\you\work\repos\api` | `api` |
| `C:\Users\you\work\repos\My API` | `my-api` |
| `D:\clients\my-api`, composed after the one above | `my-api-2` |
| `Web_App.v2` | `web_app.v2` |

Because every overlay has its own prefix, two projects that both define
`review` both resolve, as `/api:review` and `/web:review`. Overlay names cannot
collide with each other or with the root's own skills and your personal ones,
which keep their bare names.

## `CLAUDE.md` travels in a file

A plugin does not carry the composed project's `CLAUDE.md`, and neither does
`--add-dir`. So Helm reads each composed project's `CLAUDE.md`, joins them into
one document, writes it to `<Helm data>\overlays\memory-<session name>.md`, and
passes that file with `--append-system-prompt-file`. Each block is labelled
with its project's path, because the instructions inside often say "this repo"
and the session's working directory is a different one:

```markdown
# Composed project instructions

The following CLAUDE.md files belong to projects composed into this session as
overlays. The session's working directory is not theirs, so each block says
which project it governs.

## Project instructions: C:\Users\you\work\repos\api

These apply to work in `C:\Users\you\work\repos\api`, composed into this
session as the `api` overlay.

...the api repository's CLAUDE.md...

---

## Project instructions: C:\Users\you\work\repos\web

...
```

It is a file rather than text on the command line because two projects'
instructions can easily pass the 32,767 characters Windows allows a command
line.

Only the `CLAUDE.md` at the root of each composed project is included. Helm
writes the document at launch, so an edit to a project's `CLAUDE.md` reaches
the next session you start.

## Compose and Access

A profile asks two separate questions about each project:

- **Compose** loads the project's skills, commands and agents under its
  namespace, and its `CLAUDE.md`. It does not let the session touch the
  project's files.
- **Access** passes the folder to `--add-dir`, so the session may read and
  write it. It does not load the project's skills.

In the profile editor, ticking Compose also ticks Access, because composed
skills that cannot touch their own project are rarely useful. You can untick
Access afterwards.

## What does not compose

Only `skills/`, `commands/` and `agents/` are linked, plus the root
`CLAUDE.md`. Everything else stays with its project:

- **Hooks.** A plugin can carry hooks, but a project's hook commands are
  written against its own folder, and the session runs somewhere else.
  Composing them would run commands against paths that are not there.
- **Settings.** The project's `.claude/settings.json` and
  `.claude/settings.local.json` do not apply. The session uses the root's
  settings and your own.
- **MCP servers.** A project's `.mcp.json` does not apply. The session loads
  the servers configured for its root.
- **Any other folder under `.claude/`**, such as `rules/`.
- **Any other `CLAUDE.md`**: `.claude/CLAUDE.md`, `CLAUDE.local.md`, or one in a
  subfolder.

## Where shims live, and when they are removed

| Run | Shim folder |
|---|---|
| Installed | `C:\Users\you\AppData\Roaming\Helm\overlays` |
| Portable | `helm-data\overlays`, beside the portable exe |

The composed `CLAUDE.md` documents (`memory-*.md`) are written to the same
folder.

**Never `%TEMP%`.** A shim's folders are junctions into your repositories, and
a temp cleaner that followed a junction instead of unlinking it would delete
the repository's `.claude\skills`.

**Removed only when Helm starts.** A launch never removes another shim, and
neither does a session ending, because a running session may still be reading
one. At start, Helm removes a shim only when it can prove nothing is using it:

- Each shim's `.helm-overlay.json` lists the Helm processes using it, with
  when each one started.
- A shim is removed only when every one of them is provably gone: the process
  no longer exists, or it started before the computer last booted.
- A process Helm is not allowed to inspect counts as running. Anything Helm
  cannot decide is kept and looked at again next start.

So two copies of Helm sharing one data folder cannot remove each other's
shims. When a shim is removed, its junctions are unlinked first, and if one
cannot be unlinked the shim is left in place rather than deleted around it.
Only folders named `overlay-*` that carry Helm's own `.helm-overlay.json` are
ever touched. The `memory-*.md` documents are removed at every start.

## Profiles

A profile is a saved composition. Profiles live in Helm's database, are listed
in the **Profiles** view of the sidebar, and export to YAML.

| Field | What it becomes |
|---|---|
| **Name** | The session name (`-n`) and the row in the Profiles list. Unique, ignoring case |
| **Root** | The working directory. Claude Code resolves `.claude/` from here |
| **Compose** | One `--plugin-dir` per ticked project, plus its `CLAUDE.md` |
| **Access** | `--add-dir` for the ticked projects |
| **Model** | `--model`: `opus`, `sonnet`, `haiku` or `fable`, or no flag on **Default** |
| **Effort** | `--effort`: `low`, `medium`, `high`, `xhigh` or `max` |
| **Permission mode** | `--permission-mode`: `manual`, `plan`, `acceptEdits`, `auto`, `dontAsk` or `bypassPermissions` |
| **Agent** | `--agent`, picked from the agents this root and these composed projects would resolve |
| **Opening prompt** | Submitted as the session's first message, for example `/recap` |
| **MCP servers** | Saved and exported. **Not applied at launch** |

Compose and Access share one table of every project Helm has found, with a
column each.

**Agent is a picker, not a text box.** It lists the agents a session with this
root and these overlays would resolve, including an overlay's agents under
their prefix (`api:reviewer`), which is not a name you could guess. A saved
agent that the current composition no longer resolves is kept and marked
**unresolved**, because a profile written before the project that supplies its
agent exists is a reasonable thing to have.

**MCP servers are saved, not applied.** The picker lists the servers configured
for the root. Your selection is stored with the profile and written to its
export, and it is not put on the session's command line: no CLI flag selects an
already-configured server by name. A session loads whatever is configured for
its root. The editor says so beside the list.

### Making one

- **New profile** (the `+` at the top of the Profiles view) opens the editor
  with the first folder Helm scans as the root.
- **Save as profile** on a project's page starts one with that project as the
  root, composed and with access. To work from the harness root with the
  project's skills composed in, change **Root** to the harness.

### Organising them

- **Pin** a profile to move it to the top of the list. Unpinned profiles stay
  in alphabetical order below.
- **Reorder** pinned profiles by dragging, or with **Ctrl+Shift+Up** and
  **Ctrl+Shift+Down** on a focused row.
- Each row's second line counts what it composes (`3 composed · 5 access`), or
  names the root when it composes nothing. A pill names the harness the root is
  inside.
- Hovering a row shows pin, edit, export and delete. Delete asks first and
  cannot be undone; export first if you might want it back.

## Launching a composition

**From the Profiles view**, click a profile's row. The session runs in the
profile's root, named after the profile, in the profile's permission mode.
Several sessions from one profile are fine; each gets its own name. A notice at
the top of the window then says what was composed, with the namespaces as you
will type them - for example, "Composed `api:` and `web:` with their CLAUDE.md
instructions" - and lists any warnings.

**From the new-session launcher** (**Ctrl+N**), pick a folder, a profile and a
permission mode. The session runs in **the folder you picked**, with the
profile's overlays, access, model, effort, agent and opening prompt; the
profile's own Root is not used. Each folder starts with the profile most about
it: one whose root or overlays include that folder, preferring the one that
spans the fewest folders. The permission mode starts as the profile's and
can be changed, and what the launcher shows is what is sent.

Problems with a composition are warnings, not failures. The launch goes ahead
and says:

- `Overlay skipped - <path> is not there any more.`
- `<path> has no .claude/ directory and no CLAUDE.md to compose.`
- `No overlay had a CLAUDE.md, so no project instructions were composed.`
- `Access directory skipped - <path> is not there any more.`

A shim that cannot be built at all stops the launch before any session starts.

### Reopening a conversation

- **From the launcher**, a folder's past conversations are listed under it.
  Reopening one with a profile applies the composition again with `--resume`,
  minus the three things that belong to a new conversation: the name (`-n`),
  `--session-id` and the opening prompt.
- **From session history**, a conversation reopens plain, with no profile.
- **After a crash**, Helm offers back the sessions it lost, each with the
  profile it was started with, if that profile still exists.

## Checking before you launch

Three places show what a composition will do, all from the same rules the
launch uses:

- **The launcher's sentence.** Before anything runs, the launcher says what
  Enter will do, with the program, the folder and every flag in mono: "Runs
  `claude` in `~\work` with the API + web profile, composing api and web, with
  access to design, and `--model opus --effort high --permission-mode
  acceptEdits`. It opens by saying `/recap`." It names composed projects by
  their folder names; the namespace is the lower-cased form shown in
  [Namespaces](#namespaces).
- **The profile editor's Agent picker**, which lists only agents that would
  resolve.
- **The config console's Effective view.** Pick a profile and it lists every
  skill, command and agent the session would see, under the name it would
  carry, which names appear more than once and under what prefixes, the
  `CLAUDE.md` files in the order the session receives them (yours, the root's,
  then each overlay's), and which settings file supplies each setting. It also
  warns about a composed project that is missing, or that has no skills,
  commands or agents and would contribute only its `CLAUDE.md`.

## Export and import

**Export** (on a profile's row) writes YAML, to a file named after the profile
and ending `.helm-profile.yaml`:

```yaml
name: API + web
root: ~/work
overlays:
  - repos/api
  - repos/web
access:
  - repos/api
  - repos/web
  - D:\shared\design
model: opus
effort: high
permission_mode: acceptEdits
agent: null
mcp: []
opening_prompt: /recap
```

- Paths under the root are written **relative to it**, the home folder is
  written as `~`, and anything else stays absolute. That makes an export
  portable: the same harness cloned somewhere else on another machine still
  resolves `repos/api`.
- Unset fields are written as `null` rather than left out, so the file shows
  everything that can be set.
- Pin order is not exported.

**Import** (the import button at the top of the Profiles view) reads it back
against the root. It refuses a file only when it is not YAML, not a mapping,
or has no `name` or `root`. A field whose value Helm does not accept, such as
`effort: medium-high`, is dropped and the rest is imported, since you can fix
one field in the editor afterwards. A name that is already taken gets a number,
as in `API + web (2)`. Imported profiles always arrive unpinned.

## Limits and gotchas

- **The namespace depends on order.** The `-2` suffix goes to whichever of two
  same-named projects comes second in the profile, so adding or reordering
  projects can move it.
- **Composing the root into itself loads its skills twice**: bare, from the
  working directory, and prefixed, from the overlay. **Save as profile** starts
  this way; change the root, or untick the project's Compose box.
- **A copied shim is a snapshot** of the project at launch, refreshed at the
  next launch after the project changes. Junctions have no such lag.
- **Hooks, settings, MCP servers and rules do not compose.** See
  [What does not compose](#what-does-not-compose).
- **The MCP servers field is not applied.** It is saved and exported only.
- **A session started without a profile composes nothing.** **Start session
  here** on a project's page runs `claude` in that folder alone.
