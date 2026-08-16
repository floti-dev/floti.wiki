# Profiles and overlay composition

This is the idea the rest of Helm is built around. It is worth the page.

## The problem

Claude Code resolves `.claude/` configuration relative to the working
directory. Skills, commands, agents and `CLAUDE.md` all come from where you
started the session. So every launch is a choice, and both answers lose
something:

| Launch from | You get | You lose |
|---|---|---|
| A workspace root | cross-repo access, workspace tooling | every project-local skill and agent |
| A single repo | that repo's skills, agents and instructions | cross-repo access, workspace tooling |

On a machine where every skill is project-local - which is the ordinary
arrangement - working from the workspace root silently drops all of them on the
floor. Nothing tells you. The skills simply are not there.

## What overlay composition does

For each project you want composed in, Helm synthesises a throwaway **plugin**
in its own data directory. The plugin is a generated manifest plus directory
junctions pointing at that project's real `.claude` subdirectories:

```
<data dir>/overlays/overlay-api/
├── .claude-plugin/plugin.json      generated
├── .helm-overlay.json              generated: what this was built from
├── skills/     ──junction──▶  repos/api/.claude/skills
├── commands/   ──junction──▶  repos/api/.claude/commands
└── agents/     ──junction──▶  repos/api/.claude/agents
```

Then it launches `claude` **from the root you chose**, with one `--plugin-dir`
per overlay, `--add-dir` for the directories the session may touch, and the
overlays' `CLAUDE.md` files concatenated into a single
`--append-system-prompt-file`.

The result is a session whose working directory is the workspace root and whose
skill set is the union of every repo you named.

Three things about that are worth knowing rather than discovering.

### Namespacing is automatic, deterministic, and collision-proof

Claude Code prefixes everything a plugin contributes with the plugin's manifest
name, and Helm chooses that name. A skill called `think` in a repo overlaid as
`api` is invoked as **`/api:think`**.

The name is the project's folder name, lower-cased and reduced to the
characters a namespace can safely use. Two projects that happen to share a
folder name inside one launch get `-2` appended to the second, so the two
overlays never share a prefix.

Because every overlay has its own prefix, **two repos that both define `think`
both resolve**. Collisions cannot happen, which means Helm predicts names
rather than detecting clashes. The config console's Effective view will tell you
the exact name before you launch.

### Instructions travel through a file, not through the plugin

Plugins do not carry the overlaid repo's `CLAUDE.md`, and neither does
`--add-dir` - both measured. So Helm composes them itself into one document and
passes it with `--append-system-prompt-file`. Each block is attributed by path,
because the instructions inside frequently say "this repo" and the session's
working directory is a different one:

```
# Composed project instructions

The following CLAUDE.md files belong to projects composed into this session as
overlays. The session's working directory is not theirs, so each block says
which project it governs.

## Project instructions: C:\work\repos\api

These apply to work in `C:\work\repos\api`, composed into this session as the
`api` overlay.

…
```

A *file* rather than an inline flag, because two repositories' instructions can
easily total more than the Windows command line will carry.

### `hooks/` is deliberately not composed

A plugin may carry hooks; Helm links only `skills/`, `commands/` and `agents/`.
A hook is executable configuration whose commands are written against the
repo's own working directory, and the whole point of an overlay is that the
session's working directory is somewhere else - so composing one would run
commands against paths that are not there. Skills, commands and agents are
declarative and do not have that problem.

### Where the shims live

Under Helm's own data directory, **never `%TEMP%`**. Their subdirectories are
junctions into your real repositories, and a temp cleaner that follows a
reparse point instead of unlinking it would delete the repo's `.claude/skills`.

They are swept only when Helm starts, and the sweep removes only what it can
prove is dead: each shim records the processes holding it, and anything whose
answer is unknown is left alone. A stale directory is collected at the next
start; a live shim deleted would be a session that had silently lost its
skills.

Junctions need no elevation. If one cannot be created, Helm copies instead and
says so.

## A profile

A profile is a saved composition. Everything above, written down once.

| Field | What it becomes |
|---|---|
| **Name** | The session name (`-n`), and what the launcher calls it |
| **Root** | The working directory. Config resolves from here |
| **Compose** | One `--plugin-dir` per ticked project |
| **Access** | `--add-dir` for the ticked projects |
| **Model** | `--model`, or no flag at all when left on Default |
| **Effort** | `--effort` - `low`, `medium`, `high`, `xhigh`, `max` |
| **Permission mode** | `--permission-mode` - `acceptEdits`, `auto`, `bypassPermissions`, `manual`, `dontAsk`, `plan` |
| **Agent** | `--agent`, picked from the agents this composition would actually resolve |
| **Opening prompt** | Submitted as the session's first message, for example `/recap` |
| **MCP servers** | Saved and exported. **Not applied at launch** - see below |

### Compose and Access are different questions

They share a row in the editor and differ by column, because they are genuinely
different: composing a repo's skills does not grant its files, and granting its
files does not compose its skills.

Ticking **Compose** also ticks **Access**, because composing a project's skills
and then denying the session its files produces skills that cannot do anything.
You can untick Access afterwards; it is just rarely what anyone wants.

### Agent is a picker, not a text box

The list is the agents a session at this root, with these overlays, would
actually resolve - including the ones an overlay contributes, which arrive
under a prefix you could not have guessed. A saved name the current composition
no longer resolves is kept and marked **unresolved** rather than dropped: a
profile written before the project that supplies its agent exists is a
reasonable thing to have.

### MCP servers are saved, not applied

The picker lists the servers configured for that root, with the scope each
comes from. Your selection is **persisted with the profile and carried by its
YAML export, and it is not placed on the session's command line.** No CLI flag
selects an already-configured server by name. A session loads whatever is
configured for its root, and configuring that is the
[config console's](The-Config-Console) MCP view.

The field says this in the editor rather than implying otherwise.

## Launching one

Click the profile's row in the sidebar. A toast at the top of the window says
what was composed, using the namespaces as you will type them:

> Composed `api:`, `web:` and `core:` with their CLAUDE.md instructions

and lists anything that went wrong without stopping the launch. The warnings
you can expect:

- `Overlay skipped - <path> is not there any more.`
- `<path> has no .claude/ directory and no CLAUDE.md to compose.`
- `No overlay had a CLAUDE.md, so no project instructions were composed.`
- `Access directory skipped - <path> is not there any more.`

The overlay work happens before the session row exists, so a profile pointing
at a repository that has been deleted fails loudly rather than starting a
session that quietly composes nothing.

Three sessions from one profile is a normal thing to want; the names are
uniqued against the tabs already open.

## Organising profiles

- **Pin** a profile and it moves to the top of the list, above the unpinned
  ones, which stay alphabetical.
- **Reorder** pinned profiles by dragging, or with **Ctrl+Shift+Up** and
  **Ctrl+Shift+Down** on a focused row.
- Each row's second line summarises the composition (`3 composed · 5 access`),
  or names the root when the profile composes nothing. A pill on the right says
  which harness the root sits inside.
- Hovering a row reveals pin, edit, export and delete.

## Export and import

**Export** writes YAML. The format is the one the specification prints:

```yaml
name: Product core + reporting
root: ~/work
overlays:
  - repos/core
  - repos/reporting
access:
  - repos/core
  - repos/reporting
  - repos/mobile
model: opus
effort: high
permission_mode: auto
agent: null
mcp:
  - clickup
opening_prompt: /recap
```

Paths under the root are written **relative to it**, and the home directory
contracts to `~`. That is what makes an export portable rather than merely
serialised: the same workspace cloned to a different drive on another machine
still resolves `repos/core`.

Unset fields are written as `null` rather than omitted, because the export
doubles as a format you edit by hand and a listed key shows what can be set.

**Import** reverses it against the root. It is deliberately tolerant: a
document is refused only when it is not a profile at all - not a mapping, or
missing `name` or `root`. A field whose value this build does not recognise is
*dropped*, not fatal, because refusing a whole file over one setting you can
see and fix in the editor afterwards is the worse behaviour. So a profile
written by another version imports, minus anything this one cannot honour.

Imports always arrive **unpinned**. Importing five exported profiles that each
claim to be first is not an order, it is a collision.

## Checking your work

The config console's **Effective** view is the payoff. Point it at a profile
and it answers the two questions no file explorer can:

- **Under what name does this resolve?** Every skill, command and agent the
  session would see, under the prefix it would carry.
- **Which layer's value wins?** For settings, which scope supplied each leaf.

See [The config console](The-Config-Console).
