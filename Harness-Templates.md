# Harness templates

A template is a folder. When you create a harness from it, Helm copies the
folder into the new harness and fills in four placeholders in the files whose
names end in `.tpl`. That is the whole mechanism.

Helm's built-in scaffold, **Minimal**, writes a `harness.yaml`, an empty
`repos/` and an empty `.claude/`, and nothing else. A starter layout is one
person's way of working, so Helm does not ship one. A template is where yours
goes: a `CLAUDE.md`, skills, settings, a notes folder, whatever your harnesses
should start with. If you are new to harnesses, read
[What is a harness](What-Is-a-Harness) first.

## Where templates live

| Run | Templates folder |
|---|---|
| Installed | `C:\Users\you\.config\helm\templates` |
| Portable | `helm-data\templates`, beside the portable exe |

Each template is one folder inside it, and the folder's name is the template's
id. Settings > Workspace > **Harness templates** shows the path (click it to
open it in Explorer), and so does the New harness dialog, under the template
list.

The installed build keeps templates in `.config` rather than with Helm's other
data because they are files you write by hand and may well keep in git. The
portable build keeps them beside the exe, so they travel with it.

### Keeping templates in git

Helm offers every folder in the templates folder as a template, dot-folders
included, so a `.git` folder created by `git init` inside it shows up in the
picker as a template called `.git`. Make the repository one level up instead:
`C:\Users\you\.config\helm` holds both `templates` and
[`themes`](Custom-Themes).

## The shipped README and example

When Helm starts and the templates folder does not exist, it creates it and
writes two things into it:

```
templates/
  README.md                  how templates work, in short
  example/
    template.yaml            label "Example", order 10
    CLAUDE.md.tpl            "# {{NAME}}" and a line naming the template
    dot-claude/skills/.gitkeep
    repos/.gitkeep
```

This happens **only when the folder is absent**, and nothing in it is ever
overwritten. Helm keeps no record of what it wrote, so it cannot tell an
edited file from an untouched one, and an improved example overwriting your
edited copy is the one failure this must not have. The consequence is that a
newer shipped example never reaches a folder that already exists. To get the
originals back, delete the whole templates folder; Helm writes them again at
its next start.

## The format

```
templates/
  client-work/               one template, named by its folder
    template.yaml            what the picker shows (optional)
    CLAUDE.md.tpl            substituted, written as CLAUDE.md
    dot-claude/              written as .claude/
      settings.json.tpl      substituted, written as .claude/settings.json
      skills/
        standup/
          SKILL.md           copied byte for byte
    notes/
      .gitkeep               makes an empty notes/ folder
```

### `template.yaml`

All three keys are optional, and so is the file.

```yaml
label: "Client work"
description: "One sentence, shown under the label in the picker."
order: 20
```

| Key | Meaning |
|---|---|
| `label` | What the picker shows. Without it, the folder name |
| `description` | One sentence under the label |
| `order` | A number. The picker sorts by it, lowest first; templates without one come after every template with one, sorted by label |

A `template.yaml` that is not valid YAML, or is not a set of keys, skips **that
one template**. The rest of the picker keeps working, and a sentence under the
list says which template was skipped and why. `template.yaml` itself is never
copied into a harness.

### The rules for everything else

**Files ending in `.tpl` are filled in, and the extension is dropped.**
`CLAUDE.md.tpl` is written as `CLAUDE.md`, `settings.json.tpl` as
`settings.json`. These four placeholders are replaced:

| Placeholder | Replaced with | Example |
|---|---|---|
| `{{NAME}}` | The harness name typed in the dialog | `acme` |
| `{{CREATED_AT}}` | When the harness was created, as an ISO 8601 UTC timestamp. The same value as `created:` in its `harness.yaml` | `2025-01-31T09:30:00.000Z` |
| `{{TEMPLATE}}` | The template's folder name, not its label | `client-work` |
| `{{PATH}}` | The new harness's absolute folder, with forward slashes | `C:/Users/you/work/acme` |

There are no other placeholders, and no conditionals or loops. A `{{...}}`
Helm does not recognise is left exactly as written, so a typo shows up as a
typo. Use `{{PATH}}` wherever a file has to name something inside the new
harness, such as a hook command or a status line in `settings.json.tpl`, or a
server in `.mcp.json.tpl`. Forward slashes keep the value valid in JSON, where
a Windows backslash would be an escape character.

A `.tpl` file is read and written as UTF-8 text. Do not add `.tpl` to an image
or any other binary file; it would arrive corrupted.

**Every other file is copied byte for byte.** A GitHub Actions workflow full of
`${{ ... }}` arrives exactly as you wrote it. That is why substitution is
opt-in: replacing placeholders in every file would silently corrupt any
template that legitimately contains braces.

**`dot-claude/` is written as `.claude/`.** A literal `.claude/` folder works
too. The alias exists because some tools drop dot-folders when a folder is
packaged, zipped or copied. It applies to any folder named `dot-claude` at any
depth.

**An empty folder needs a `.gitkeep`.** Helm creates folders as the parents of
the files it writes, so a folder with nothing in it would never arrive. Put an
empty `.gitkeep` in it. The `.gitkeep` itself is not copied.

**Two files may not land on the same name.** `notes.md` and `notes.md.tpl` in
one template would both become `notes.md`. The first is written and the second
is reported, rather than one silently winning.

### What is refused

Each of these is skipped with a sentence saying so, and the rest of the
template is still written:

- **Links.** A junction or symlink anywhere in a template is not written and
  never followed. A template is something that travels - mailed, cloned,
  unzipped - and a link inside one could point anywhere on the next machine.
- **Paths that leave the harness.** Anything absolute, or anything that climbs
  out with `..`.
- **`harness.yaml`**, as a file or as `harness.yaml.tpl` at the root. Helm
  writes that one itself, because its `template:` line records which template
  the harness came from.
- **Anything that is neither a file nor a folder.**

### Minimal

The first row of the picker is built in. It is not a folder, it cannot be
edited or deleted, and nothing in the templates folder can change or break it:
it is the row that always works. A folder named `minimal` in the templates
folder is not offered, and the picker says why.

## Creating a harness from a template

Open the New harness dialog with **Create a new harness** at the top of the
project sidebar, or **Create a harness** on the welcome screen.

1. Choose **A new folder**. Templates apply only to a new folder; see
   [A folder you already have](#a-folder-you-already-have).
2. Type a **Name** and choose the folder to **Create it inside**. The harness is
   created as a new folder of that name.
3. Pick a **Template**. Minimal is first, then yours, by `order` and then by
   label. Any template that could not be read is named under the list.
4. Read **What gets written**. It lists every file and folder that will land,
   computed by the same code that does the writing, followed by any entry that
   will be refused and why.
5. Press **Create**.

Helm checks the name and refuses, with nothing written, if the name is not a
usable Windows folder name, if the template is gone, or if the target folder
already exists. Otherwise it creates the folder, writes the template's files in
alphabetical order, and writes `harness.yaml` last:

```yaml
name: "acme"
template: "client-work"
version: "1"
created: "2025-01-31T09:30:00.000Z"
```

`version` is the manifest format, not Helm's version. The new harness's folder
is added to the folders Helm scans, unless a folder it already scans covers it.

**A partly written harness is reported, not rolled back.** If some files could
not be written, the harness still exists, and the dialog stays open with
"_path_ was created, but not everything in the template could be written:"
followed by each file that failed. You can look at the folder and finish it or
delete it. A rollback would be more deletes that could fail in turn.

**Nothing is re-applied, ever.** A template makes a harness, and from then on
the harness is yours and your agents' to change. Helm keeps no history of it
and has no "update from template". The `template:` line in `harness.yaml` is a
record of where it came from, nothing more.

### A folder you already have

**A folder I already have** turns an existing folder into a harness without a
template. Helm writes a `harness.yaml` with `template: "minimal"`, plus
`repos: "."` when the folder has no `repos/` subfolder so the repositories
already in it stay visible, and creates `.claude/` if it is missing. Nothing
else in the folder is touched.

## Managing templates

Open the manager from **Settings > Workspace > Harness templates > Manage
templates**, or **Manage templates...** in the New harness dialog.

There is no file editor in Helm for templates. A template is a plain folder,
and the editor you already use is better than a pane in a dialog. **Show in
Explorer** is how you edit one. What the manager does is what a file manager
cannot:

- **New** creates a template folder with only a `template.yaml` in it. Its label
  starts as the folder name.
- **Import folder...** makes a template from any folder; see
  [Saving a folder as a template](#saving-a-folder-as-a-template).
- **Folder name, Label and Description** edit the template's id and its
  `template.yaml` as a form, so a misspelled key cannot quietly drop a template
  out of the picker. Renaming a template does not change harnesses already made
  from it; their `template:` line keeps the old name.
- **Save** rewrites `template.yaml` with the label and the description only. An
  `order:` line, or anything else you wrote in that file, is dropped, so add
  it back in your editor afterwards. Templates created with **New** or saved
  from a folder start without an `order:` too.
- **The file list** shows every file in the template and what it becomes in a
  harness (`CLAUDE.md.tpl` -> `CLAUDE.md`, `dot-claude/...` -> `.claude/...`).
  `.tpl` files carry a `tpl` badge, and links are marked as not written.
- **Make substitutable** renames a file to `.tpl` so its placeholders are filled
  in. It is refused for a binary file, for `template.yaml`, and where the
  `.tpl` name is already taken.
- **Copy in a skill** from any `.claude` folder the config console can see,
  your own `~/.claude` included. A skill copies as its whole folder. Anything
  from inside a `.claude` folder lands under `.claude/` in the template, and a
  project's `CLAUDE.md` or `.mcp.json` lands at its root. The copies are plain
  files with no link back to where they came from. A file already in the
  template is replaced, and the manager says which ones were.
- **Delete** removes a template and everything in it, after asking. There is
  no undo.

A template name cannot contain `\` or `/`, cannot be `.` or `..`, cannot be
`minimal`, and cannot be the name of a template that already exists.

## Saving a folder as a template

From a harness's own page, **Save as template** freezes that harness into a new
template. Only a harness has the button. **Import folder...** in the manager
does the same for any folder, such as one somebody sent you.

**Nothing is copied until it is shown.** The dialog lists every top-level entry
in the folder with the number of files and the size that would be copied, and
the total moves as you tick and untick.

| Entry | State |
|---|---|
| `.git`, `node_modules` | Listed and **refused**, at every depth. A `.git` in a template would put one harness's history into every harness made from it |
| `harness.yaml`, `template.yaml` | Listed and refused. Helm writes both |
| Links | Listed and refused. Never copied, never followed |
| `repos/` | **Unticked**, but you may tick it. Ticking it copies whatever is in it |
| Everything else | Ticked. Untick anything that belongs to this harness rather than to the layout |

Helm cannot tell a journal from a scaffold, so it asks rather than guesses.
Counting stops at 50,000 files in one entry, and the dialog then says "more
than".

Name the template, give it a label and a description, and save. Helm copies
the ticked entries, then writes `template.yaml` last, so a copy that fails
part way leaves a folder rather than a broken row in the picker. A `dot-claude/`
folder is copied as it is; it becomes `.claude/` only when a harness is made
from the template.

**Add `.gitkeep` to empty folders afterwards.** An empty folder in the source
is copied as an empty folder, but a harness made from the template only gets
folders that contain a file. Put a `.gitkeep` in each empty folder you want new
harnesses to have.

## Junctions and links

Templates are walked by code that unlinks a junction and never walks into one,
because a walk that followed a junction while deleting could empty the
repository behind it.

| When | What happens to a link |
|---|---|
| Listing templates | A template folder that is itself a link is not offered |
| Creating a harness | A link inside a template is not written and not followed |
| Saving a folder as a template | Links are listed, refused, and not followed |
| Deleting a template | A link is removed as a link and never walked into, so nothing behind it is touched |
| Copying a skill in | Files are copied as plain files |

## A complete example

A template for client work: instructions that name the harness, a status line,
one skill, and empty `notes/` and `repos/` folders.

```
templates/
  client-work/
    template.yaml
    CLAUDE.md.tpl
    dot-claude/
      settings.json.tpl
      statusline.mjs.tpl
      skills/
        standup/
          SKILL.md
    notes/
      .gitkeep
    repos/
      .gitkeep
```

`template.yaml`:

```yaml
label: "Client work"
description: "Instructions, a status line, one skill, and empty notes/ and repos/ folders."
order: 20
```

`CLAUDE.md.tpl`:

```markdown
# {{NAME}}

This harness was created on {{CREATED_AT}} from the {{TEMPLATE}} template.
It lives at `{{PATH}}`.

- Clone each repository for this client into `repos/`.
- Write session notes into `notes/`, one file per day.
```

`dot-claude/settings.json.tpl`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "node \"{{PATH}}/.claude/statusline.mjs\""
  }
}
```

`dot-claude/statusline.mjs.tpl`:

```js
// Prints the harness name on Claude Code's status line.
process.stdout.write('{{NAME}}')
```

`dot-claude/skills/standup/SKILL.md`:

```markdown
---
name: standup
description: Summarise yesterday's notes and today's open work for a standup.
---

Read the newest two files in `notes/`, then list what was finished, what is in
progress and what is blocked. Keep it to ten lines.
```

`notes/.gitkeep` and `repos/.gitkeep` are empty files.

Creating a harness named `acme` from it inside `C:\Users\you\work` gives:

```
C:\Users\you\work\acme\
  harness.yaml
  CLAUDE.md
  .claude\
    settings.json
    statusline.mjs
    skills\standup\SKILL.md
  notes\
  repos\
```

with `{{PATH}}` in `settings.json` filled in as `C:/Users/you/work/acme`, so
the file is still valid JSON, and `statusline.mjs` printing `acme`. The status
line command assumes Node is on your `PATH`.
