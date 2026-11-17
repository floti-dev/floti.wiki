# Overlays and composed skills

Claude Code reads `.claude/` configuration from the folder a session starts in.
An **overlay** lets a session started in one folder, usually a workspace root,
also load another project's skills, commands, agents, workflows and
instructions. Floti does it with flags the `claude` CLI already has, and a
**profile** saves the whole combination so it launches in one click.

## The problem

Skills, commands, agents and `CLAUDE.md` all come from where you started the
session, so every launch is a choice:

| Launch from | You get | You lose |
|---|---|---|
| A workspace root | Access to every repository, the workspace's own tooling | Every skill and agent that lives inside a repository |
| One repository | That repository's skills, agents and instructions | Access to the others, and the workspace's tooling |

Nothing warns you about the second column. The skills are simply not there.
[Why Floti is built around workspaces](Why-Floti-Is-Built-Around-Workspaces)
has the longer version of this argument. Overlays are the answer: start at the
workspace root and compose the repositories you need.

## How a project becomes a plugin

Claude Code can load a plugin from a folder for one session with
`--plugin-dir`. A plugin is a folder with a small manifest and `skills/`,
`commands/`, `agents/` and `workflows/` beside it, which is what a project's
`.claude/` folder already almost is. So for each project you compose, Floti
builds a small plugin folder around the real one, called a **shim**, in the
session's [launch folder](#where-shims-live-and-when-they-are-removed):

```
<launch folder>\overlays\api\
  .claude-plugin\plugin.json    generated
  skills\     -> link to  C:\Users\you\work\repos\api\.claude\skills
  commands\   -> link to  C:\Users\you\work\repos\api\.claude\commands
  agents\     -> link to  C:\Users\you\work\repos\api\.claude\agents
  workflows\  -> link to  C:\Users\you\work\repos\api\.claude\workflows
```

The manifest names the plugin after the project and nothing more:

```json
{
  "name": "api",
  "version": "0.0.0",
  "description": "Floti overlay for C:\\Users\\you\\work\\repos\\api"
}
```

Only the folders the project has are linked. A project that keeps
its skills in `.agents/skills` instead gets `skills\` linked there. One with
skills in both gets a real `skills\` folder holding a link per skill, and where
both have a skill of the same name, the one in `.claude/skills` is used and the
launch says so.

The links are **junctions** on Windows, which need no elevation, and symlinks
on macOS and Linux. They are not copies: a link *is* the source folder, so a
session reads the project's skills as they are on disk, and Floti never writes
into your project.

If a link cannot be made - the data folder is on a drive with no reparse
points, such as a FAT-formatted stick or some network shares - Floti copies the
folder instead. It does not say so on screen.

Every launch builds its shims afresh in a launch folder of its own, so no two
sessions share one, and a copied shim is never older than the launch that made
it.

## What the session is launched with

A composed launch runs `claude` in the profile's root with these arguments,
in this order:

| Argument | From |
|---|---|
| `--add-dir <dirs...>` | The projects ticked for **Access**. Duplicates are dropped, and a folder that no longer exists is skipped with a warning |
| `-n <name>` | The session name: the profile's name, made unique against the tabs already open (`API + web 2`) |
| `--remote-control <name>` | The session name, when the profile has **Remote Control** on |
| `--plugin-dir <shim>` | One per composed project |
| `--append-system-prompt-file <file>` | The launch's `instructions.md`, when it holds anything: the [composed instructions](#claudemd-travels-in-a-file), and any Floti adds for the session, such as how to use its agent tools |
| `--settings <file>` | The launch's `settings.json`, always. It tells Claude Code to load `AGENTS.md` files as well as `CLAUDE.md` files |
| `--session-id <id>` | Always, so Floti knows the conversation's id from the start |
| `--mcp-config <file>`, `--allowedTools ...` | Floti's agent tools for this session, when it gets any |
| `--model`, `--effort`, `--permission-mode`, `--agent` | Each one only when the profile sets it |
| `-- <opening prompt>` | Last, as the session's first message |

`--mcp-config` names the launch's `mcp.json`, which registers the agent tools
this session may use: `floti-browser` (**Settings > Browser**),
`floti-sessions` (**Settings > Sessions**), `floti-agents` (**Settings >
Agents**, and the profile's **Sessions can start agents**) and one
`floti-plugin-<id>` per plugin whose tools are on. `--allowedTools` lets the
read-only ones run without asking. The order is not cosmetic: `--add-dir`
takes every argument up to the next flag, so `-n` always follows it to end the
list, and the opening prompt goes last, after `--`, where nothing can mistake
it for a folder or a flag.

Put together, a profile that composes two repositories looks like this:

```
cd C:\Users\you\work
claude --add-dir C:\Users\you\work\repos\api C:\Users\you\work\repos\web ^
  -n "API + web" ^
  --plugin-dir <launch folder>\overlays\api ^
  --plugin-dir <launch folder>\overlays\web ^
  --append-system-prompt-file <launch folder>\instructions.md ^
  --settings <launch folder>\settings.json ^
  --session-id <id> ^
  --mcp-config <launch folder>\mcp.json --allowedTools ... ^
  --model opus --effort high --permission-mode acceptEdits ^
  -- "/recap"
```

## Namespaces

Claude Code prefixes everything a plugin contributes with the plugin's name,
and Floti chooses that name. A skill called `review` in a project composed as
`api` is invoked as **`/api:review`**, and an agent called `reviewer` is
`api:reviewer`.

The name is the project's folder name, lower-cased, with every run of
characters other than ASCII letters, digits, `.`, `_` and `-` turned into one
dash, and leading or trailing `.`, `_` and `-` removed. A name with nothing
left is `overlay`. When two composed projects in one launch end up with the
same name, the second gets `-2`, the third `-3`, and so on.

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

A plugin does not carry the composed project's `CLAUDE.md` or `AGENTS.md`, and
neither does `--add-dir`. So Floti reads each composed project's instruction
files, joins them into one document, writes it to `instructions.md` in the
launch folder, and passes that file with `--append-system-prompt-file`. Each
block is labelled with its project's path, because the instructions inside
often say "this repo" and the session's working directory is a different one:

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

From each composed project, the `CLAUDE.md` at its root is included, then the
`AGENTS.md` at its root, whose block heading ends in `(AGENTS.md)`; the
document then speaks of "instruction files". A composed project that is the
session's working folder, or a folder above it, is left out, because Claude
Code already loads its instructions from there. Floti writes the document at
launch, so an edit to a project's `CLAUDE.md` reaches the next session you
start.

## Compose and Access

A profile asks two separate questions about each project:

- **Compose** loads the project's skills, commands, agents and workflows under
  its namespace, and its `CLAUDE.md` and `AGENTS.md`. It does not let the
  session touch the project's files.
- **Access** passes the folder to `--add-dir`, so the session may read and
  write it. It does not load the project's skills.

In the profile editor, ticking Compose also ticks Access, because composed
skills that cannot touch their own project are rarely useful. You can untick
Access afterwards.

## What does not compose

Only `skills/` (from `.claude/skills` or `.agents/skills`), `commands/`,
`agents/` and `workflows/` are linked, plus the root `CLAUDE.md` and
`AGENTS.md`. Everything else stays with its project:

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

Each launch gets a folder of its own, named `launch-<number>-<random>`, under
`launches` in the data folder of the host that runs the session. It holds the
shims, `instructions.md`, `settings.json` and `mcp.json`.

| Run | Launches folder |
|---|---|
| Windows | `%LOCALAPPDATA%\Floti\launches` |
| macOS | `~/Library/Application Support/Floti/launches` |
| Linux | `~/.local/share/floti/launches` |
| Portable (Windows) | `helm-data\host\data\launches`, beside the portable exe |

**Never `%TEMP%`.** A shim's folders are links into your repositories, and a
temp cleaner that followed a junction instead of unlinking it would delete the
repository's `.claude\skills`.

**Removed when the session ends.** A launch folder is removed when its session
ends, and when the launch fails to start. One that a crash left behind is
removed when the host next starts, and only when it can prove nothing is using
it:

- Each launch folder's `owners.json` lists the processes that own it: the host
  that made it and the session's own process.
- A folder is removed only when every one of them no longer exists.
- A process Floti is not allowed to inspect counts as running, and an
  `owners.json` that cannot be read means keep. Anything Floti cannot decide is
  kept and looked at again next start.

So a session that outlives a crash of its host keeps its folder. When a launch
folder is removed, its links are unlinked first, and if one cannot be unlinked
the folder is left in place rather than deleted around it. Only folders named
`launch-*` in `launches` are ever touched.

## Profiles

A profile is a saved composition. Each host keeps its own profiles in its
database. They are listed in the **Profiles** view of the sidebar, and export
to YAML.

| Field | What it becomes |
|---|---|
| **Name** | The session name (`-n`) and the row in the Profiles list. Unique, ignoring case |
| **Root** | The working directory, as an absolute path. Claude Code resolves `.claude/` from here |
| **Compose** | One `--plugin-dir` per ticked project, plus its `CLAUDE.md` and `AGENTS.md` |
| **Access** | `--add-dir` for the ticked projects |
| **Model** | `--model`: `opus`, `sonnet`, `haiku` or `fable`, or no flag on **Default** |
| **Effort** | `--effort`: `low`, `medium`, `high`, `xhigh` or `max`, or no flag on **Default** |
| **Permission mode** | `--permission-mode`: `manual`, `plan`, `acceptEdits`, `auto`, `dontAsk` or `bypassPermissions`, or no flag on **Default** |
| **Subagent** | `--agent`, picked from the subagents this root and these composed projects would resolve |
| **Opening prompt** | Submitted as the session's first message, for example `/recap` |
| **Sessions can start agents** | On, the session gets `floti-agents` whenever **Settings > Agents** allows it. Off, it never does |
| **Remote Control** | `--remote-control`, under the session's name. The agents the session starts get it too |
| **MCP servers** | Saved and exported. **Not applied at launch** |

Compose and Access share one table of every project Floti has found, with a
column each.

**Subagent is a picker, not a text box.** It lists the subagents (Claude Code's
own `agents/` files) that a session with this root and these overlays would
resolve, including an overlay's under their prefix (`api:reviewer`), which is
not a name you could guess. A saved subagent that the current composition no
longer resolves is kept and marked **unresolved**, because a profile written
before the project that supplies its subagent exists is a reasonable thing to
have.

**MCP servers are saved, not applied.** The picker lists the servers configured
for the root. Your selection is stored with the profile and written to its
export, and it is not put on the session's command line: no CLI flag selects an
already-configured server by name. A session loads whatever is configured for
its root. The editor says so beside the list.

### Making one

- **New profile** (the `+` at the top of the Profiles view) opens the editor
  with the first folder Floti scans as the root. Its button is **Save and
  start**: saving a new profile starts a session from it.
- **Save as profile** on a project's page starts one with that project as the
  root, composed and with access. To work from the workspace root with the
  project's skills composed in, change **Root** to the workspace.

### Organising them

- **Pin** a profile to move it to the top of the list. Unpinned profiles stay
  in alphabetical order below.
- **Reorder** pinned profiles by dragging, or with **Ctrl+Shift+Up** and
  **Ctrl+Shift+Down** (**Cmd** on macOS) on a focused row.
- Each row's second line counts what it composes (`3 composed · 5 access`), or
  names the root when it composes nothing. A pill names the workspace the root
  is inside.
- Hovering a row shows pin, edit, export and delete. Delete asks first and
  cannot be undone; export first if you might want it back.

## Launching a composition

**From the Profiles view**, click a profile's row. The session runs in the
profile's root, named after the profile, in the profile's permission mode.
Several sessions from one profile are fine; each gets its own name. A notice at
the top of the window then says what was composed, with the namespaces as you
will type them - for example, "Composed `api:` and `web:` with their CLAUDE.md
instructions" - and lists any warnings.

**From the new-session launcher** (**Ctrl+N**), pick a folder, a profile, and
the model, effort and permission mode. The session runs in **the folder you
picked**, named after that folder, with the profile's overlays, access,
subagent and opening prompt; the profile's own Root is not used. Each folder
starts with the profile most about it: one whose root or overlays include that
folder, preferring the one that spans the fewest folders. Model, effort and
permission mode start as the profile's and can be changed, and what the
launcher shows is what is sent.

Problems with a composition are warnings, not failures. The launch goes ahead
and says:

- `Overlay skipped - <path> is not there any more.`
- `<path> has no .claude/ or .agents/ directory and no CLAUDE.md or AGENTS.md to compose.`
- `The skill <name> is in both .claude/skills and .agents/skills of <path>; the one in .claude/skills is used.`
- `No overlay had a CLAUDE.md or AGENTS.md, so no project instructions were composed.`
- `Access directory skipped - <path> is not there any more.`

A shim that cannot be built at all stops the launch before any session starts.

### Reopening a conversation

- **From the launcher**, a folder's past conversations are listed under it.
  Reopening one with a profile applies the composition again with `--resume`,
  minus the three things that belong to a new conversation: the name (`-n`),
  `--session-id` and the opening prompt.
- **From History** (**Ctrl+H**), a conversation reopens with no profile. One
  that was started as one of Floti's agents is composed as that agent again,
  with the agent's own profile.
- **After a crash**, Floti offers back the sessions it lost, each with the
  profile it was started with, if that profile still exists.

## Checking before you launch

Two places show what a composition will do, both from the same rules the
launch uses:

- **The launcher's sentence.** Before anything runs, the launcher says what
  Enter will do, with the program, the folder and the flags you chose in mono:
  "Runs `claude` in `~\work` with the API + web profile, composing api and
  web, with access to design, and `--model opus --effort high
  --permission-mode acceptEdits`. It opens by saying `/recap`." It names
  composed projects by their folder names; the namespace is the lower-cased
  form shown in [Namespaces](#namespaces).
- **The profile editor's Subagent and MCP server pickers**, which list what
  this root and these overlays would resolve and mark anything saved that they
  do not.

## Export and import

**Export** (on a profile's row) writes YAML, to a file named after the profile
(lower-cased, with dashes) and ending `.floti-profile.yaml`, such as
`api-web.floti-profile.yaml`:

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
session_agents: null
remote_control: null
```

- Paths under the root are written **relative to it**, the home folder is
  written as `~`, and anything else stays absolute. That makes an export
  portable: the same workspace cloned somewhere else on another machine still
  resolves `repos/api`.
- Unset fields are written as `null` rather than left out, so the file shows
  everything that can be set.
- Pin order is not exported.

**Import** (the import button at the top of the Profiles view) reads it back
against the root. It refuses a file only when it is not YAML, not a mapping,
has no `name` or `root`, or has a `root` that is not an absolute path once `~`
is expanded. A field whose value Floti does not accept, such as
`effort: medium-high`, is dropped and the rest is imported, since you can fix
one field in the editor afterwards. A name that is already taken gets a number,
as in `API + web (2)`. Imported profiles always arrive unpinned.

## Limits and gotchas

- **The namespace depends on order.** The `-2` suffix goes to whichever of two
  same-named projects comes second in the profile, so adding or reordering
  projects can move it.
- **Composing the root into itself loads its skills twice**: bare, from the
  working directory, and prefixed, from the overlay. Its `CLAUDE.md` is not
  composed a second time. **Save as profile** starts this way; change the root,
  or untick the project's Compose box.
- **A copied shim is a snapshot** of the project at launch. Links have no such
  lag.
- **Hooks, settings, MCP servers and rules do not compose.** See
  [What does not compose](#what-does-not-compose).
- **The MCP servers field is not applied.** It is saved and exported only.
- **A session started without a profile composes nothing.** **Start session
  here** on a project's page runs `claude` in that folder alone.
