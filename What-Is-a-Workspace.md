# What is a workspace

A workspace is a folder that sits above several repositories and holds the
Claude Code configuration for working across them. You start sessions at its
root, and the repositories live inside it, usually under `repos/`.

To Floti, a workspace is **any folder with a file named `workspace.yaml` or
`harness.yaml` in it**. That is the whole test.

## A typical layout

```
my-workspace/
├── workspace.yaml    what makes it a workspace to Floti
├── CLAUDE.md         instructions for every session started here
├── .claude/
│   ├── skills/       skills about how you work, not about one codebase
│   ├── commands/
│   ├── agents/
│   └── settings.json
├── repos/
│   ├── api/          a repository, with its own .claude/ and CLAUDE.md
│   ├── web/
│   └── docs/
└── notes/            anything else the workspace keeps
```

Only `workspace.yaml` is required. Everything else is convention, and Floti
imposes none of it. A workspace Floti creates for you holds `workspace.yaml`,
an empty `repos/` and an empty `.claude/`, and nothing else. If you want a
fuller starting layout, write it once as a [workspace template](Workspace-Templates).

## Two layers of configuration

A workspace separates two kinds of Claude Code configuration that a lone
repository has to mix together:

| Layer | Lives in | Is about |
|---|---|---|
| Workspace | `my-workspace/CLAUDE.md`, `my-workspace/.claude/` | How you work: workflow skills, note-taking, hooks, permissions, conventions that hold across every repository |
| Repository | `repos/api/CLAUDE.md`, `repos/api/.claude/` | One codebase: its build commands, its architecture, skills that only make sense in that code |

The repository layer is committed with the code and often shared with a team.
The workspace layer is yours, and it stays out of repositories other people
work in.

## How Floti recognises one

- The folder contains a **file** named `workspace.yaml` or `harness.yaml`.
  `workspace.yml` and `harness.yml` do not count. A folder with both is read
  from `workspace.yaml`, and Floti renames or rewrites neither.
- The contents are optional. An empty file, or one that is not valid YAML,
  still makes a workspace; Floti falls back to its defaults.
- The workspace has to be one of the folders Floti scans, or sit directly
  inside one. A workspace deeper than that is not found. See
  [How Floti finds your projects](How-Floti-Finds-Your-Projects).

Floti reads four keys, all optional:

```yaml
name: "my-workspace" # what the sidebar calls it
template: "minimal"  # which template made it
version: "1"         # the manifest format
repos: "repos"       # where the repositories are
```

| Key | What Floti does with it |
|---|---|
| `name` | The workspace's heading in the sidebar. Without it, the folder name. |
| `template` | Shown on the workspace's heading and on its project page. It is a record of where the folder came from, and a folder turned into a workspace says `minimal`. Nothing reads it back to decide anything, and Floti never re-applies a template. |
| `version` | Read and otherwise unused. It is the format of the manifest, not a version of Floti or of your workspace. |
| `repos` | The folder, relative to the workspace, whose subfolders are its repositories. Defaults to `repos`. `.` means the workspace's own top-level folders. |

A value that is not a plain string is ignored. When Floti creates a workspace
it also writes a `created:` timestamp, which it never reads back.

`repos:` has two limits. An absolute path, and a path that climbs out of the
workspace with `..`, are both ignored in favour of `repos/`. A manifest is a
file that can travel with someone else's workspace, and one line of YAML should
not be able to point Floti's scan at the whole disk.

### Which folders count as its repositories

Every subfolder of the repos folder, whether or not it is a git repository,
except:

- names that start with a dot
- `node_modules`, `dist`, `build`, `out`, `.next`, `.turbo`, `.venv` and
  `__pycache__`
- links: a symlink or junction in the repos folder is not listed

So a repository that happens to be called `build` or `out` is not listed, and
neither is one you linked into `repos/` rather than cloned there.

Floti looks one level into the repos folder and no further. A workspace inside
another workspace's `repos/` is listed as one of the outer workspace's
repositories, not as a workspace of its own.

The workspace folder itself is a project too. It is the first row in its
group, it has its own page, and it is where you start a session when you want
the whole workspace in reach.

## What a workspace gives you that a lone repository does not

**A working directory above your code.** A session started at the workspace
root can read, search and change every repository under it. A session started
inside one repository is scoped to that repository unless you grant it more.

**A home for configuration that belongs to no single repository.** Your
workflow skills, your hooks, the instructions about how you like to work: in a
workspace these live at the root and apply to everything you start there. In a
lone repository they either go into the repository, where they do not belong,
or into your user-level `~/.claude`, where they apply to every project on the
machine.

**A place for the rest of the work.** Notes, scripts, context about how the
repositories fit together. Things you want beside the code and not committed
into it.

**A shape Floti can use.** Because a workspace names its root and its
repositories, Floti can:

- group the repositories under the workspace in the sidebar, with the
  workspace's own row first
- show which workspace a profile's root sits in, and mark workspace roots in
  the list of projects a profile can compose
- save the workspace's layout as a [template](Workspace-Templates) and create the
  next one from it

The root-versus-repository choice is the reason the workspace matters to Floti
at all. [Why Floti is built around workspaces](Why-Floti-Is-Built-Around-Workspaces)
makes that argument, and
[Overlays and composed skills](Overlays-and-Composed-Skills) shows how Floti
gives a session started at the root the skills of the repositories inside it.

## You do not need one

Floti works pointed at a plain folder of repositories. They are listed under
**Folders** in the sidebar, and sessions, profiles and composition all work the
same way. What you do not get is a root: the folder that holds them is not
itself a row, so there is nowhere in the tree to start a session above them.

To make a folder you already have into a workspace, use **Turn a folder into a
workspace** on first run, or **A folder I already have** in the New workspace
dialog. Nothing is moved or renamed; see
[Creating a workspace](How-Floti-Finds-Your-Projects#creating-a-workspace).
