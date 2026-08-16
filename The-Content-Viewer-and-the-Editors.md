# The content viewer and the editors

Read what Claude writes without a detour through Explorer and a text editor.
Notes, docs, skills, generated reports, HTML artifacts, and the scripts an
agent left in `tools/`.

Open it from the sidebar's **Content** row, or from a project pane's Content
link to arrive already scoped to that project.

## Two modes, because a harness and a project are different questions

A segmented control in the header picks between them, with a caption naming the
rule in force. The scope's kind picks only the **default**; either mode works
from either kind, and the choice is remembered per scope.

| | **Curated** | **Tree** |
|---|---|---|
| Default for | a harness | a project |
| Offers | `notes/`, `context/`, `.claude/skills/`, `docs/`, the scope directory itself, plus any other top-level directory a walk found content in | every entry, one directory per expand |
| Order | newest first inside a root, because a notes directory is a journal | directories then names, the way a file tree is read |
| Omits | `repos/` - each repo is a scope in its own right | nothing. Ignored paths are listed, greyed and badged |
| Carries | wikilinks, frontmatter chips, full-text search | - |

Both modes carry a count in the header - files and roots for curated, top-level
entries and ignored entries for the tree - so nothing is left out silently.

**Why the split exists.** Curation is a model that only works for a harness,
whose directories genuinely *are* the agent's knowledge layer. Applied to a
repository the same rule produces an arbitrary slice: `packages/` appears
because one package happens to carry a README, `src/` does not appear at all,
and nothing on screen says what was left out. Every rule that admits `src/`
also admits `node_modules/`.

Two consequences worth knowing:

- **Curation decides which directories are offered. It never decides which
  files inside one are shown.** A file's kind decides how it *opens*, never
  whether it is *listed*, so the `tools/*.py` an agent wrote is readable in the
  pane meant for reading what the agent wrote.
- **A named root that is empty stays listed and says so.** Dropping it would be
  the same silent omission one level further down.

**What the tree ignores is the repository's decision, not Helm's.**
`git check-ignore` is asked, so nested `.gitignore` files, `.git/info/exclude`
and negations are all exactly right. Where there is no git, a built-in list
takes over, and the pane says which of the two answered. Symlinked directories
are listed and never followed, in both modes.

## Reading

- **Markdown** renders with GFM: tables, task lists, callouts, code
  highlighting. Frontmatter becomes a header chip rather than raw YAML noise.
- **`[[wikilinks]]` resolve and are clickable**, so an Obsidian vault reads as
  one.
- **Source files** open in a highlighted source view that scrolls in both
  directions inside its own well, and stays where you scrolled it. Wrapping is
  per file, from a toggle in the document header; the default and the hanging
  indent are **Settings → Content viewer**.
- **HTML artifacts** open in a sandboxed frame. See below.
- **Binaries** are listed, badged, and offered to Explorer. They are never read.

Search across the curated roots is full-text. Typing a word switches the column
from "what is here" to "where is this" - file, match count, and the lines that
matched. The status row says which kinds had their bytes read: markdown, data,
text and source. Names are matched for every file, and a binary is never read.

Search stays the vault's feature and is not extended to everything a tree can
reach. That would make it a code search engine over `node_modules`, which is a
different product.

## The artifact frame

An HTML file Claude produced opens in a frame with **no network at all**.

That is not a policy blocking requests: the content policy names no `http:`
anywhere, so remote content has nowhere to be requested from. The frame has no
Node, no preload, no same-origin, and nothing may connect, submit a form, or
open a nested frame. Inline script and style *are* allowed, because a generated
report is one file with its CSS and its JS inside it and refusing those would
mean refusing to render the thing.

The frame's own console is collected and shown under the document, because the
window cannot reach into an opaque origin - only the process hosting both of
them can.

This is the exact opposite of [the browser pane](The-Browser-Pane), and the two
are worth keeping straight. An artifact is a file on this disk with the network
taken away. A browser view exists *to* fetch, and what makes it safe is a
partition of its own. Neither one's guarantees are the other's.

## The editors

Helm edits files in two places - here and in
[the config console](The-Config-Console) - and both are the same component.

**Edit in place**, with a split preview for markdown. Every write is
snapshotted first, so every edit has an undo, and the document header lists the
file's own history.

What the editor does:

- **Syntax highlighting** in both themes, driven by the file's extension.
- **Undo gives back what you typed**, not the whole box. Every programmatic
  edit - Tab, Enter, bracket closing - is applied as a patch so the native undo
  stack survives.
- **Brackets close**, and indentation follows the line above. Tab indents a
  selection and Shift+Tab outdents it.
- **Quotes do not auto-close in prose files.** `don't` becoming `don''t` in a
  `CLAUDE.md` is worse than a missing convenience.
- **A line-number gutter and find-in-file**, both wrap-aware by construction.

What it deliberately does not do: multi-cursor, code folding, autocomplete,
diagnostics, a minimap, or project-wide search and replace.

**On a very large file the highlighting steps aside rather than the typing
getting slow.** Past a 512 KB ceiling the coloured layer is dropped entirely,
the footer says so, and the text still edits in one colour. A megabyte-and-a-
quarter file used to take nearly two seconds to answer a keystroke and now
answers in about twelve milliseconds, without colour.

**Writes are refused when the bytes on disk are not the bytes you were
editing.** That is somebody or something else having changed the file, and
clobbering it silently is the failure this exists to prevent. The pane offers
to reload.

## Settings

**Settings → Content viewer**:

| Setting | Default | What it does |
|---|---|---|
| Wrap long lines | Off | The default for a file opened as source. Every document keeps its own toggle in the header |
| Wrap indent | 4 columns | How far a wrapped line's continuation hangs, so a continuation row cannot be mistaken for the next line. 0 to 16; zero is what a plain editor does |

The default is off because a source file is structure, and a wrapped line hides
structure. Prose is the opposite, which is why the per-file toggle exists.
