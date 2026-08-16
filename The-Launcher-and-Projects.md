# The launcher and projects

The launcher is the sidebar plus whatever pane is in front of it. It is where
you say what to open, and it is the only surface that knows about your folders.

## The sidebar, top to bottom

**Global rows.** Four destinations that are about the whole machine rather than
about anything configured in Helm, so none of them can be hidden by a collapsed
group or an empty tree:

| Row | What it opens |
|---|---|
| **Session history** | Every Claude Code session on this machine. Its second line reads `N sessions · N resumable` |
| **Pull requests** | Open pull requests across every repository Helm scans. Its second line is a count, or the reason there is not one |
| **Config** | The config console, on whatever scope it last had |
| **Content** | The content viewer, on whatever scope it last had |

**Profiles.** Saved launch compositions, pinned ones first. See
[Profiles and overlay composition](Profiles-and-Overlay-Composition).

**Harnesses.** The tree of everything discovery found, with a filter box above
it and three buttons in its header: rescan every root, create a new harness,
and add a folder to scan.

**Pinned.** A section above the tree, present only when something is pinned.

## What Helm scans, and what it makes of it

Helm scans the roots you gave it and nothing else. For each root:

1. **The root is itself a harness** (it has a `harness.yaml`) - the harness and
   the projects under its repos directory appear.
2. **The root contains harnesses** - each of them appears with its projects.
   Non-harness siblings are not listed; they are whatever else happens to live
   beside them.
3. **No harness anywhere below** - the answer is read off the children. A child
   carrying `.git`, `.claude` or `CLAUDE.md` is evidence that the root is a
   *container*, and then its children are the projects. With no such child, the
   **folder you picked is the thing that appears**, as one project.

That third rule is deliberately narrow. Those three markers and no more; a list
that grew to `package.json`, `pyproject.toml` and whatever is next would be
wrong for every ecosystem not yet in it, and wrong silently.

## Harnesses

A *harness* is any folder with a `harness.yaml` in it. That is the whole
definition. Helm reads four optional keys:

```yaml
name: "work"        # what the sidebar calls it
template: "minimal" # informational - which template it was made from
version: "1"        # manifest format
repos: "projects"   # where the repositories are; omit for `repos/`
```

**`repos:` is the one that matters for an existing folder.** Without it a
harness lists `repos/*` and nothing else, so dropping a bare manifest into a
folder whose repositories sit at its **top level** would hide all of them.
`repos: "."` says they are right here, and that is the value the "turn a folder
into a harness" action writes for you.

Two values are refused rather than honoured, and both fall back to `repos/`: an
absolute path, and anything that climbs out of the harness with `..`. A
manifest is a file that travels with somebody else's workspace, and a scan root
that can be redirected to `C:\` by a line of YAML is a scan root that walks the
whole disk.

**Creating a harness scaffolds the minimum and nothing else** - `harness.yaml`,
`repos/`, an empty `.claude/`. No starter skills, notes or rules: what belongs
in a harness is yours to decide. If you want more than that, write a
[harness template](Harness-Templates).

`template:` in the manifest is **provenance only**. It is shown on the harness
row and its pane, and nothing reads it back to decide anything. Helm keeps no
record of what a template wrote and re-applies nothing; from the moment a
harness exists it is yours.

## Project rows

Each row carries what a project would contribute to a session, and shows
nothing rather than a placeholder when there is nothing to say:

- **Inventory chips** - skills, agents and commands. Counted the way Claude
  Code resolves them: a skill is a directory holding a `SKILL.md`, and commands
  and agents are markdown files at any depth, so `commands/spec/plan.md` counts
  as the `/spec:plan` command. A project with none of the three shows no chips.
- **Git chips** - branch, uncommitted-file count, ahead and behind. Nothing at
  all for a directory that is not a repository; `detached` when HEAD is.
- **A live dot** when a session is running in that directory, with the session
  names behind it. A harness header carries a count of the sessions running
  anywhere inside it.

Typing in the filter box narrows by name or path, and opens every group it
matched.

## Pinning

The star on a project's row lifts it into a **Pinned** section above the tree.

- Flat and cross-harness, sorted by name. Escaping the grouping is the point.
- A pin remembers the **folder's path**, so a project moved or re-cloned
  somewhere else comes back unpinned.
- A pinned path whose folder has gone keeps its row and says so, rather than
  vanishing. An unplugged drive is not a decision to un-pin. **Settings →
  Workspace → Pinned projects** lists the raw paths, which is where you clear
  one.
- **Harnesses are not pinnable.** The tree already gives every harness a
  collapse state, which is most of what pinning one would be. A harness *root*
  is a project like any other and does have a star.

## The project pane

Clicking a row opens a pane about that one project. It is the project's hub.

- **What it is** - kind (Harness, Repo or Folder), path, and the same inventory
  laid out as a table rather than as chips.
- **Start a session** - opens a `claude` session with this project as the
  working directory. See [Sessions and the terminal](Sessions-and-the-Terminal).
- **Save as profile** - opens the profile editor seeded with this project as
  the root.
- **Save as template** - only on a harness, because a harness is the only kind
  of project that has a layout to freeze. See
  [Harness templates](Harness-Templates).
- **Config** and **Content** - open those panes already scoped to this project,
  rather than on whatever scope they last had.
- **Pull requests** - the open pull requests of this repository, when its
  `origin` is on github.com. The panel is absent for a project the surface has
  nothing to say about, and present with a sentence when the ignore list is
  what is keeping the rows away.
- **Scanned folder** - present only when this project's own path is one of the
  scan roots. Removing it takes the rows out of the tree and out of the
  discovery cache. **Nothing on disk is touched**, which the panel says in
  those words, and adding the folder back brings everything with it. Removing a
  folder also closes its terminal.
- **A shell** - a plain terminal in the project's directory, for `git status`
  and starting a dev server. Not a session. Drag the handle above it to resize;
  the height is remembered for every project.

## Adding and removing folders

| Action | Where |
|---|---|
| Add a folder | Sidebar **+**, or **Settings → Workspace → Add a folder** |
| Create a harness | Sidebar harness button, or first run |
| Turn a folder into a harness | The New Harness dialog's **A folder I already have** |
| Stop scanning a folder | That folder's own project pane, or **Settings → Workspace** |
| Rescan everything | Sidebar refresh button |

Removing a folder is a change to a setting. Nothing on disk is deleted.
