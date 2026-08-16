# The config console

Every `.claude` tree Helm can see, as a real interface rather than a folder
listing - and, more usefully, an answer to "what would a session launched here
actually see".

This is the one surface in Helm that **writes** to a `.claude` tree.
Everywhere else, `~/.claude` and its project equivalents belong to Claude Code
and Helm only reads them.

Open it from the sidebar's **Config** row, or from a project pane's Config link
to arrive already scoped to that project.

## Scopes

A switcher at the top picks which tree you are looking at:

- **User** - `~/.claude` itself, or wherever `CLAUDE_CONFIG_DIR` points.
- **Harness** - a harness root's `.claude`, and the `CLAUDE.md` and `.mcp.json`
  beside it.
- **Project** - any discovered project, same shape.

Every scope Helm has discovered is in the list. A scope with nothing in it says
so rather than showing an empty tree.

## Four views

### Files

The list groups by **what a thing is to Claude Code**, not by directory.
`commands/spec/plan.md` is `/spec:plan`; `skills/think/SKILL.md` is `think`. A
tree that showed paths would be showing the one representation that answers no
question you have while editing them.

Files bundled beside a `SKILL.md` nest under their skill rather than landing in
`Other`.

Each row says whether the thing is **live** - shadowed by another scope,
namespaced under an overlay, or overridden downstream - so the list reads as
what a session would resolve rather than as a directory listing.

**A file opens as the object it is.**

- `settings.json` opens as a form over its real keys, not a box of JSON.
- Markdown renders, with its frontmatter as chips.
- A hook shows which event fires it and from which settings block.
- Anything else opens in the editor. See
  [the editors](The-Content-Viewer-and-the-Editors#the-editors).

**Create, rename and delete.** New scaffolds the kind you pick:

| Kind | What gets written |
|---|---|
| Skill | A folder holding a `SKILL.md`. The folder name is the skill name |
| Command | A markdown prompt invoked as a slash command. The path is the namespace |
| Agent | A subagent the main agent can hand work to |
| Rule | Markdown read alongside `CLAUDE.md` |
| `settings.json` | Settings for this scope |
| `settings.local.json` | Settings for this machine only, outranking the committed ones. Project scopes only |
| `CLAUDE.md` | Instructions every session in this scope reads |
| `.mcp.json` | MCP servers this project offers, committed with it. Project scopes only |

Names are lower-case letters, digits and single hyphens - the shape the
platform documents for a skill, applied to all four named kinds so there is one
rule to remember.

**Rename applies to skills, commands, agents and rules**, and to nothing else,
because for those four the name *is* the address. Renaming a skill moves its
whole directory. `settings.json` and its siblings are found by their exact
name, so renaming one would not rename a setting, it would hide the file - the
control says so instead of being silently absent.

**Every write is snapshotted first.** The previous bytes go into Helm's
database *before* the file is touched, and a failure to take the snapshot
aborts the write. So every edit has an undo, listed as the file's own history,
and restoring a version and undoing a delete are the same button. A delete
keeps the bytes that were there.

Two other guards, both worth knowing:

- **A write is refused when the bytes on disk are not the bytes you were
  editing.** That is an external edit, and clobbering it silently is the
  failure this exists to prevent.
- **Nothing is written outside a configuration file.**

**`.credentials.json` is never opened.** It is listed with a sentence saying
what it is - OAuth tokens, written by `claude` at sign-in - and Helm does not
show its contents. Several other CLI-owned files carry a similar note:
`history.jsonl`, `stats-cache.json`, `usage-cache.json`,
`.claude-spec-version`.

### Effective

The payoff of the composition model, and the thing no file explorer can tell
you. Point it at a [profile](Profiles-and-Overlay-Composition), or at a plain
working directory, and it answers two questions.

**Under what name does this resolve?** Every skill, command and agent the
session would see, with the prefix it would carry. An overlay's skill is
`<overlay>:<skill>`, decidable in advance because Helm chooses the plugin
manifest name. Two repos that both define `think` both appear, each under its
own prefix.

**Which layer's value wins?** Settings merge **per leaf, not per top-level
key**. A project `settings.json` setting `env.A` and a `settings.local.json`
setting `env.B` yield a session with both, and the local file wins where they
collide. The view is keyed by the leaf (`env.A`), so it cannot report `env` as
wholly replaced - which would be wrong in the direction that loses settings.

### MCP

MCP servers, managed by driving the CLI rather than by editing JSON by hand.
`claude mcp add` and `add-json` own three different files depending on scope and
write a different shape per transport; reimplementing that would be a second
implementation of somebody else's format, wrong the first time it changes.

So Helm shells out, and only *predicts* the result well enough to show you a
diff before you commit to it. After the subprocess returns, the file is re-read
and it is the re-read that the console displays - the prediction is never
mistaken for the outcome.

The target file is snapshotted like any other write.

### Health

`claude doctor`, shown rather than interpreted. The CLI is the authority on
whether its own installation is healthy, and the one thing a shell around it
must not do is paraphrase that answer into something that disagrees. The raw
output is kept; the table above it is only enough to lay `Label: value` lines
out, and anything unrecognised still appears in the output block.

## What this pane is not

**It is not Helm's own settings.** This pane edits the `.claude` trees that
belong to Claude Code and are shared with every other client on the machine.
Helm's own configuration lives behind the gear in the title bar - see
[Settings reference](Settings-Reference).
