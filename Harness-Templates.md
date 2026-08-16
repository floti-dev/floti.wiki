# Harness templates

The built-in scaffold writes a `harness.yaml`, an empty `repos/` and an empty
`.claude/`, and nothing else. That is deliberate: a starter layout is one
person's way of working, and Helm has no business having an opinion about
yours.

A **template** is where your own layout goes. It is a folder. Creating a
harness from it copies the folder in, and that is the whole mechanism.

New in 1.0.

## Where they live

| Run | Templates directory |
|---|---|
| Installed | `~/.config/helm/templates` |
| Portable | `helm-data\templates` beside the exe |

Not under `%APPDATA%` for an installed build, deliberately: these are files a
person writes and edits by hand and probably keeps in git, and `~/.config` is
where somebody looks for that. A portable install keeps them on the stick, so
it still leaves nothing behind on a machine you plug it into.

On a start that finds the directory **absent**, Helm writes a `README.md` and
one `example/` template into it. **Nothing there is ever overwritten.** Helm
keeps no record of what it wrote, so it cannot tell an edited file from an
untouched one, and an "improved" example overwriting your edited copy is the
one failure this must not have. The accepted consequence is that a better
shipped example never reaches an existing install. Deleting the whole directory
is the entirety of "reset".

## The format

```
templates/
  README.md          <- shipped, explains all of this
  example/           <- one template, named by its folder
    template.yaml    <- what the picker shows
    CLAUDE.md.tpl    <- substituted, written as CLAUDE.md
    dot-claude/      <- written as .claude/
      skills/
        .gitkeep
    repos/
      .gitkeep
```

### `template.yaml`

All three keys are optional.

```yaml
label: "Example"
description: "One sentence, shown under the label in the picker."
order: 10
```

Without a `label` the folder name is used. `order` sorts the picker, and a
template without one sorts after every template that has one. A `template.yaml`
that cannot be parsed skips **that one template** and leaves the rest of the
picker working, with a sentence saying which one and why.

### Four rules for the rest of the folder

- **`.tpl` files are filled in and the extension is dropped.** `CLAUDE.md.tpl`
  is written as `CLAUDE.md` with `{{NAME}}`, `{{CREATED_AT}}` and
  `{{TEMPLATE}}` substituted. There are no other placeholders, no conditionals
  and no loops.
- **Every other file is copied byte for byte.** A workflow file full of
  `${{ ... }}` arrives exactly as you wrote it. That is *why* substitution is
  opt-in rather than applied everywhere: a whole-file replace would silently
  corrupt any template legitimately containing braces - a GitHub Actions
  workflow, a Jinja fixture, a Go template - in a file its author never thought
  of as a template.
- **`dot-claude/` is written as `.claude/`.** A literal `.claude/` works too;
  the alias exists because some tools drop dot directories when a folder is
  packaged or copied.
- **An empty folder needs a `.gitkeep`.** Folders arrive as the parents of the
  files inside them, so an empty one would otherwise never be created. The
  `.gitkeep` itself is **not** copied - it exists to survive git, not to be
  part of your harness.

### What is refused

Absolute paths, anything that climbs out of the harness with `..`, and
junctions or symlinks. A template is a file that can travel - mailed, cloned,
unzipped - which is the same threat model the `repos:` key already refuses
those three for.

`harness.yaml` too. Helm writes that one itself, because `template:` in it
records which template a harness came from.

### Minimal

The first row of the picker is **built in and is not a folder**. It cannot be
edited, cannot be deleted, and nothing anybody puts in the templates directory
can change or break it. It is the row that always works.

## Using one

**New Harness → Template.** The picker lists Minimal first, then your own by
`order` then label, each with its description. Under it, the path they live at.

The **What gets written** box below lists every entry that will land, read from
the engine that does the writing rather than typed out in the dialog - so it
describes the layout you are actually about to get.

The picker is offered for **a new folder only**. Converting a folder you
already have writes a manifest into your work, and applying a layout on top of
that would be Helm writing into it.

**Applying is honest rather than atomic.** A dozen files can fail on the
eighth, so the writer goes in a deterministic order, reports what actually
landed, and lists the rest as problems. A rollback would be four more deletes
that can themselves fail, over a directory you can perfectly well look at,
finish or delete.

**Nothing is re-applied, ever.** A template makes a harness; from that moment
the harness is yours and your agents', to change as you please. Helm records no
history of it and there is no "update from template". Anyone who wants that
has git. `template:` in the manifest survives as provenance only.

## Managing them

**Settings → Harness templates → Manage templates**, or **Manage templates…**
in the New Harness dialog. Both, because templates are app-level and nobody
should have to start creating a harness in order to rename one.

**There is no file editor in Helm for a template**, on purpose. A template is a
plain folder, and the editor you already have is a better editor than a pane in
a modal. **Show in Explorer** is the whole of the editing story.

What the manager does is what a file manager cannot:

- **Create** a template. It writes a `template.yaml` and nothing else. A
  starter file here would be Helm's opinion arriving inside the feature whose
  whole point is that the layout is yours.
- **Rename**, **describe** and **delete**.
- **Metadata as a two-field form** rather than a YAML box, because a misspelled
  `label:` drops a template out of the picker silently.
- **`.tpl` awareness.** The file list badges a `.tpl`, shows what each file
  becomes (`CLAUDE.md.tpl` → `CLAUDE.md`, `dot-claude/` → `.claude/`), names
  the three variables, and offers the rename that opts a file in. A binary is
  refused that rename: substitution reads a file as text and writes it back, so
  marking a PNG substitutable is arranging for it to be corrupted at creation
  time.
- **Import a skill you have already written**, out of any `.claude` tree Helm
  can see - the same scopes the config console browses, `~/.claude` included.
  A skill copies as its whole directory, as **plain files with no link back**:
  a template travels, and a reference to a path on your machine produces a
  different harness on a different machine and none at all on somebody else's.

**Deleting a template has no undo.** That is stated rather than
half-provided: Helm's snapshot table holds text, and a template holds whatever
its author put there.

## Freezing a harness into a template

From a harness's own project pane: **Save as template**. Only a harness has one
- a repo is somebody else's tree and a folder is not a scaffold. The same
dialog also takes **a folder somebody sent you**, from the manager's import.

**Nothing is copied until it is shown.** The dialog lists every top-level entry
with its recursive file count and byte size, and the running total moves as you
tick.

| Entry | State |
|---|---|
| `.git`, `node_modules` | Listed and **refused**, at every depth. A `.git` in a template puts one workspace's history into every harness made from it |
| `harness.yaml`, `template.yaml` | Listed and refused. Helm writes both |
| `repos/` | Listed and **unticked**, but you may tick it. An empty `repos/` in a template is reasonable |
| Everything else | Ticked. You untick what is instance data |

Helm cannot tell a journal from a scaffold, so it asks rather than guesses.

A `dot-claude/` tree is copied **verbatim**. The alias is the author's choice,
applied when a harness is made, and normalising it on the way in would undo the
decision they made for whichever tool needed it.

## Compatibility

The layout of the templates directory is Helm's own and may change. What
protects you is not a version number: **a template is a folder of ordinary
files, and Helm's interest in it is `.tpl` substitution and nothing else.** A
directory that is only ever read cannot be broken by a change to what Helm does
with it, and nothing there is overwritten.
