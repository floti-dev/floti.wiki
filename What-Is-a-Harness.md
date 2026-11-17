# What is a harness

A harness is a workspace folder that sits above several repositories and holds
the Claude Code configuration for working across them. You start sessions at
its root, and the repositories live inside it, usually under `repos/`.

To Helm, a harness is **any folder with a file named `harness.yaml` in it**.
That is the whole test.

## A typical layout

```
my-harness/
├── harness.yaml      what makes it a harness to Helm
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

Only `harness.yaml` is required. Everything else is convention, and Helm
imposes none of it. A harness Helm creates for you holds `harness.yaml`, an
empty `repos/` and an empty `.claude/`, and nothing else. If you want a fuller
starting layout, write it once as a [harness template](Harness-Templates).

## Two layers of configuration

A harness separates two kinds of Claude Code configuration that a lone
repository has to mix together:

| Layer | Lives in | Is about |
|---|---|---|
| Harness | `my-harness/CLAUDE.md`, `my-harness/.claude/` | How you work: workflow skills, note-taking, hooks, permissions, conventions that hold across every repository |
| Repository | `repos/api/CLAUDE.md`, `repos/api/.claude/` | One codebase: its build commands, its architecture, skills that only make sense in that code |

The repository layer is committed with the code and often shared with a team.
The harness layer is yours, and it stays out of repositories other people
work in.

## How Helm recognises one

- The folder contains a **file** named exactly `harness.yaml`. `harness.yml`
  does not count.
- The contents are optional. An empty file, or one that is not valid YAML,
  still makes a harness; Helm falls back to its defaults.
- The harness has to be one of the folders Helm scans, or sit directly inside
  one. A harness deeper than that is not found. See
  [How Helm finds your projects](How-Floti-Finds-Your-Projects).

Helm reads four keys, all optional:

```yaml
name: "my-harness"   # what the sidebar calls it
template: "minimal"  # which template made it
version: "1"         # the manifest format
repos: "repos"       # where the repositories are
```

| Key | What Helm does with it |
|---|---|
| `name` | The harness's heading in the sidebar. Without it, the folder name. |
| `template` | Shown on the harness's heading and on its project page. It is a record of where the folder came from. Nothing reads it back to decide anything, and Helm never re-applies a template. |
| `version` | Read and otherwise unused. It is the format of the manifest, not a version of Helm or of your workspace. |
| `repos` | The folder, relative to the harness, whose subfolders are its repositories. Defaults to `repos`. `.` means the harness's own top-level folders. |

A value that is not a plain string is ignored. When Helm creates a harness it
also writes a `created:` timestamp, which it never reads back.

`repos:` has two limits. An absolute path, and a path that climbs out of the
harness with `..`, are both ignored in favour of `repos/`. A manifest is a file
that can travel with someone else's workspace, and one line of YAML should not
be able to point Helm's scan at the whole disk.

### Which folders count as its repositories

Every subfolder of the repos folder, whether or not it is a git repository,
except:

- names that start with a dot
- `node_modules`, `dist`, `build`, `out`, `.next`, `.turbo`, `.venv` and
  `__pycache__`

So a repository that happens to be called `build` or `out` is not listed.

Helm looks one level into the repos folder and no further. A harness inside
another harness's `repos/` is listed as one of the outer harness's
repositories, not as a harness of its own.

The harness folder itself is a project too. It is the first row in its group,
it has its own page, and it is where you start a session when you want the
whole workspace in reach.

## What a harness gives you that a lone repository does not

**A working directory above your code.** A session started at the harness root
can read, search and change every repository under it. A session started inside
one repository is scoped to that repository unless you grant it more.

**A home for configuration that belongs to no single repository.** Your
workflow skills, your hooks, the instructions about how you like to work: in a
harness these live at the root and apply to everything you start there. In a
lone repository they either go into the repository, where they do not belong,
or into your user-level `~/.claude`, where they apply to every project on the
machine.

**A place for the rest of the work.** Notes, scripts, context about how the
repositories fit together. Things you want beside the code and not committed
into it.

**A shape Helm can use.** Because a harness names its root and its
repositories, Helm can:

- group the repositories under the harness in the sidebar, with the harness's
  own row first
- show which harness a profile's root sits in, and list the repositories you
  can compose into a session started there
- save the harness's layout as a [template](Harness-Templates) and create the
  next one from it

The root-versus-repository choice is the reason the harness matters to Helm at
all. [Why Helm is built around harnesses](Why-Floti-Is-Built-Around-Harnesses)
makes that argument, and
[Overlays and composed skills](Overlays-and-Composed-Skills) shows how Helm
gives a session started at the root the skills of the repositories inside it.

## You do not need one

Helm works pointed at a plain folder of repositories. They are listed under
**Folders** in the sidebar, and sessions, profiles and composition all work the
same way. What you do not get is a root: the folder that holds them is not
itself a row, so there is nowhere in the tree to start a session above them.

To make a folder you already have into a harness, use **Turn a folder into a
harness**. Nothing is moved or renamed; see
[Creating a harness](How-Floti-Finds-Your-Projects#creating-a-harness).
