# How Floti finds your projects

Floti scans only the folders you give it, which it calls **scanned folders**.
It reads what is in them, sorts what it finds into three kinds of project, and
lists them in the sidebar. Nothing is scanned until you choose a folder, and
scanning never writes anything.

## Three kinds of project

| Kind | What it is | Where it appears |
|---|---|---|
| **Workspace** | A folder with a `workspace.yaml` or a `harness.yaml` in it. See [What is a workspace](What-Is-a-Workspace). | The heading of its own group, and the first row in that group |
| **Repo** | A subfolder of a workspace's repos folder | Under its workspace |
| **Folder** | Anything found outside a workspace: a repository or folder inside a scanned folder, or the scanned folder itself | Under **Folders**, after the workspace groups |

The kind says where a project sits, not whether it uses git. A git repository
outside any workspace is a Folder, and a folder inside `repos/` with no git in
it is a Repo. Git details show for any of them that is a repository.

## Scanned folders

**First run** asks where your work is and offers three ways to answer: **Add an
existing folder**, **Create a new workspace**, or **Turn a folder into a
workspace**. Floti has no default location. It may list suggestions under
**Found on this machine**, and you choose whether to use them:

- if Floti's host was started from inside a workspace, the folder that holds
  that workspace
- `C:\Users\you\.harness`, if that folder exists

Often the list is empty, which is fine.

**Later**, add a folder with the sidebar's **Add a folder to scan** button or
**Settings → Workspace → Add a folder**. The picker accepts several folders at
once. Creating a workspace adds it for you, unless a folder you already scan
contains it.

Each host scans folders on its own computer. **Add a folder to scan** and
**Settings → Workspace** work on This PC's host. A host on another computer
keeps its own scanned folders, and Floti adds one there only when you create a
workspace on that host.

## How a scanned folder is read

Floti applies these rules to each scanned folder, in order, and stops at the
first one that fits:

1. **The folder is a workspace.** Floti lists the workspace and its
   repositories.
2. **One or more of its subfolders is a workspace.** Floti lists each of those
   workspaces with its repositories. The other subfolders are not listed.
3. **One or more of its subfolders looks like a project**, meaning it contains
   `.git` (a folder, or the file a worktree has), `.claude` or `CLAUDE.md`.
   Floti lists **every** subfolder as a Folder, including the ones without a
   marker.
4. **None of the above.** Floti lists the scanned folder itself, as one Folder.

| You scan | Floti lists |
|---|---|
| `C:\Users\you\.harness`, holding the workspaces `my-workspace` and `client-work` | Two workspace groups |
| `C:\Users\you\.harness\my-workspace` | One workspace group |
| `C:\code`, holding the repositories `api` and `web` and a `scratch` folder | Three Folders: `api`, `scratch`, `web` |
| `C:\code\api`, one repository | One Folder: `api` |

The markers in rule 3 are those three and no others, because they are what
Floti has something to say about: git state, a `.claude` folder, an
instructions file. A longer list of `package.json`, `pyproject.toml` and
whatever comes next would be wrong for every ecosystem not on it.

Two consequences are worth knowing before they surprise you:

- **One workspace changes how a folder is read.** If a scanned folder holds
  even one workspace, rule 2 applies and only workspaces are listed from it.
  Creating a workspace inside a folder of plain repositories makes those
  repositories drop out of the sidebar. The New workspace dialog offers your
  first scanned folder as the place to create one, so check where it is going.
  To keep the repositories listed, create the workspace elsewhere or move them
  into its `repos/` folder.
- **A repository with marked subfolders is read as a container.** If you add a
  single repository and one of its top-level subfolders has its own
  `CLAUDE.md`, `.claude` or `.git` (a monorepo with instructions per package,
  say), rule 3 applies and Floti lists the subfolders instead of the
  repository. Add the folder that holds the repository instead.

## How deep it looks

- **For workspaces:** the scanned folder itself, and its immediate subfolders.
  A workspace two levels down is not found; scan its parent folder instead.
- **Inside a workspace:** one level into its repos folder. A workspace inside
  another workspace's `repos/` is listed as one of its repositories.
- **Overlapping scanned folders:** a project found twice is listed once.

## What it skips

- Subfolders whose names start with a dot.
- `node_modules`, `dist`, `build`, `out`, `.next`, `.turbo`, `.venv` and
  `__pycache__`.
- Subfolders that are links: a symlink or a junction is not listed, even when
  it points at a repository.

These rules apply to the subfolders of a scanned folder and to a workspace's
repos folder, so a repository named `build` or `out` is not listed, and
neither is one you linked into `repos/`. A scanned folder is never skipped for
its own name: scanning `C:\Users\you\.harness` works.

A scanned folder that does not exist or cannot be read is skipped, and the
sidebar does not say so. If a folder you expect is missing, check its path in
**Settings → Workspace**.

## What it reads for each project

- **The `.claude` folder.** Skills are folders holding a `SKILL.md`, at any
  depth under `.claude/skills`. Commands and agents are Markdown files at any
  depth under `.claude/commands` and `.claude/agents`, so
  `commands/spec/plan.md` counts as the `/spec:plan` command. It also notes
  whether `.mcp.json`, `.claude/settings.json` (or `settings.local.json`) and
  a `.claude/hooks/` folder exist. Without a `.claude` folder, it notes only
  whether there is a `CLAUDE.md`. Junctions inside `.claude` are not followed.
- **Git.** One `git status` per project, up to eight at a time, each given ten
  seconds. That gives the branch (or a detached HEAD), the number of changed
  files including untracked ones, and how far the branch is ahead of and behind
  its upstream.

## The sidebar

From top to bottom:

- a filter box, which matches a project's name, its path, or the name of a
  session running in it
- **Pinned**, when anything is pinned
- one group per workspace, headed by its name, its project count, the template
  it was made from and how many sessions are running in it; the workspace's
  own row comes first, then its repositories
- **Folders**, for every project outside a workspace
- **Elsewhere**, for sessions Floti started in a folder that is not a project
  it found

Each project is one line: its kind, its name and its git branch. The full path
is in the tooltip. Under the pointer the branch gives way to two buttons: start
a session here, and pin. A project with sessions running in it opens out to
show them. Groups and projects fold.

The header has **New session**, **Rescan all folders**, **Create a new
workspace** and **Add a folder to scan**.

When you have added a host on another computer, the tree has one section per
host, **This PC** first, each headed by the host's name and holding its own
Pinned, workspace groups, Folders and Elsewhere. Under the pointer a host's
heading offers **New session**, **New workspace** and **Rescan** on that host.
The list ends with **Add a host**. The header's **Rescan all folders** rescans
This PC.

## Why the sidebar paints instantly

Every scan writes what it found to the host's database: each project's path,
kind, workspace, `.claude` counts and last git state, and each workspace's
template. When Floti starts, it draws the sidebar from that copy straight away
and starts a fresh scan. When the scan lands, it replaces the copy. Until then,
counts and branches are as they were last time.

A project leaves that copy only when Floti can prove it is gone:

- a scan read its scanned folder without an error and did not find it there, or
- you removed the scanned folder that held it, and no other scanned folder
  covers it.

A scanned folder that cannot be read, such as one on a drive that is not
plugged in, keeps its rows. Nothing is forgotten because a drive was
unplugged.

## When Floti looks again

| When | What is read again |
|---|---|
| Floti starts, after painting from the saved copy | Everything, including git |
| You press **Rescan all folders** | Everything |
| You add or remove a scanned folder, accept a suggestion, or create a workspace | Everything |
| Floti's window comes back to the front | Git only, for every project |
| Floti connects or reconnects to a host on another computer | Everything on that host |

The git refresh skips a turn if the previous one is still running, and waits
for the first scan to land.

That is the whole list. Floti does not watch your disk and does not rescan on a
timer. A repository you clone into `repos/` appears when you rescan. A skill
you add shows in the counts after a rescan. A commit you make in a terminal
shows the next time you switch back to Floti.

## Pinned projects

The pin button on a project's row moves it into **Pinned** at the top of the
sidebar.

- The section is flat and crosses workspaces, sorted by name. A pinned project
  is taken out of its group rather than shown twice.
- Any project can be pinned, a workspace's own row included. A workspace group
  as a whole cannot; fold it instead.
- A pin is the folder's path, compared without regard to case. Move or
  re-clone the folder and the pin does not follow it; pin it again.
- A pin whose folder has gone stays, labelled **folder gone**, with only its
  pin button. An unplugged drive is not a decision to unpin.
- Each host keeps its own pins, so a project on another computer is pinned in
  that host's section.
- **Settings → Workspace → Pinned projects** lists This PC's pinned paths, and
  is another place to unpin one. Up to 200 projects can be pinned.

## Removing a scanned folder

There are two places to do it:

- **The project's page**, when the project is itself a scanned folder on This
  PC: a scanned workspace, or a scanned folder Floti listed as one Folder. Its
  page has a **Scanned folder** panel with **Remove from Floti**.
- **Settings → Workspace**, the × beside any scanned folder. A folder that
  holds repositories or workspaces has no row of its own, so this is the only
  place to remove one of those.

Removing a folder takes it, and everything Floti found inside it, out of the
sidebar. Removing it from its project page also closes the shell under that
page. **Nothing on disk is deleted**, and adding the folder back brings it all
back. Pins for projects inside it are kept, and show as **folder gone** until
you unpin them.

If you remove every scanned folder, the next scan falls back to the
suggestions from first run: `C:\Users\you\.harness` is scanned again if it
exists.

## Creating a workspace

Open the New workspace dialog from the sidebar's **Create a new workspace**
button, **New workspace** on a host's heading, the **Create a workspace**
button on the welcome page, or first run. It has two modes.

**A new folder.** Choose the folder to create it inside (your first scanned
folder is offered) and a name. Floti creates the folder with
`workspace.yaml`, an empty `repos/` and an empty `.claude/`, or with the files
of a template you pick. It refuses a name that already exists, or one that is
not a usable Windows folder name. See [Workspace templates](Workspace-Templates)
for writing your own.

**A folder I already have** (first run calls it **Turn a folder into a
workspace**). Floti writes a `workspace.yaml` named after the folder, with
`template: "minimal"`, and creates `.claude/` if there is none. Nothing is
moved or renamed. If the folder has no `repos/` subfolder, the manifest gets
`repos: "."` so the folders already there stay listed, which means every
top-level folder in it becomes a Repo row, a `notes` folder included.
Templates do not apply here, and a folder that already has a `workspace.yaml`
or a `harness.yaml` is refused.

On a host on another computer there is no folder picker: you type the path
there, and the dialog starts from that host's first suggestion.

Afterwards Floti adds the workspace to your scanned folders, unless a folder
you already scan contains it, and rescans. Outside first run, once everything
has been written, it also starts a session in the new workspace.

Because a scanned folder only reveals workspaces at most one level down, a
workspace created deeper than that inside a scanned folder, or inside a
scanned workspace, does not appear. Add it with **Add a folder to scan**.

## The project page

Click a row to open its page. It shows:

- **The project:** its name, its path (click it to show the folder in
  Explorer) and its kind. A workspace made from a template says which.
- **Start session here**, which runs `claude` with this folder as the working
  directory. Beside it, **Save as profile** opens the profile editor with this
  project as the root, and on a workspace, **Save as template** freezes its
  layout into a [template](Workspace-Templates). **Files** opens the Files view
  already scoped to this project.
- **A warning** when sessions are already running in this folder, naming them
  and saying which ones Floti did not start.
- **Git:** the branch, or that HEAD is detached, and the changed, ahead and
  behind counts. "Not a git repository" when it is not one.
- **Configuration:** which of `.claude/`, `CLAUDE.md`, `settings.json`,
  `hooks/` and `.mcp.json` exist.
- **What this project would contribute to a session:** its skill, agent and
  command counts from `.claude/`. That is most of what composing it into a
  session started elsewhere would add; see
  [Overlays and composed skills](Overlays-and-Composed-Skills), which also
  links its workflows and any `.agents/skills`. At zero, the page says there
  is nothing to compose.
- **Agent worktrees**, when agents have worktrees of this repository, each with
  **Remove**, which takes the checkout away with git and keeps its branch.
- **Scanned folder**, when the project is one. See
  [Removing a scanned folder](#removing-a-scanned-folder).

A project on another computer's host has a shorter page: it says which host,
and leaves out the path link, the template line, **Save as template** and the
Scanned folder panel.

Under the page is a plain shell in the project's folder, for `git status` or a
dev server. It is a terminal, not a Claude Code session. Drag the handle above
it to resize it; the height is shared by every project.

## What Floti never writes to your projects

Finding and listing your projects only reads:

- folder listings, `workspace.yaml` or `harness.yaml`, and the contents of
  `.claude`
- `git status`, run with `--no-optional-locks` so that git does not even
  refresh its index

Everything Floti keeps about your projects, from the saved copy of the scan to
your pins and your list of scanned folders, lives in the host's own data
folder. Composing a project into a session writes nothing into it either: the
plugin Floti builds lives in the session's launch folder and links to the
project's folders.

Floti writes into a project folder only when you ask it to:

- creating a workspace, or turning a folder into one
- saving a note in the Files view, which saves the previous version of the
  file first, and refuses to save if the file changed on disk since you opened
  it
- starting an agent in a worktree of its own, which adds
  `.floti/worktrees/<name>` to the repository on a new branch `agent/<name>`,
  and `/.floti/` to its `.git/info/exclude`; and **Remove** on the project
  page, which takes that checkout away again
