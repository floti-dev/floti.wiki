# Why Floti is built around workspaces

Claude Code decides what a session knows from the folder it starts in. If your
work spans several repositories, every folder you could start in loses
something. A workspace gives that work a root, and Floti exists to start
sessions at that root without losing what each repository knows.

## The constraint

Claude Code resolves project configuration relative to the working directory:
`CLAUDE.md`, and the skills, commands and agents under `.claude/`. Start a
session in `repos/api` and you get the API's skills. Start it at the workspace
root and you get the workspace's.

So every launch is a choice:

| Start in | You get | You lose |
|---|---|---|
| The workspace root | Every repository in reach, your workspace skills and instructions | Every repository's own skills, agents and commands |
| One repository | That repository's skills, agents and instructions | The other repositories, and your workspace tooling |

Each answer is right for some work. A change that spans the API and the web
client wants the root. A change that leans on the API's own `/migrate` skill
wants the repository. A lot of real work wants both, and the cost of choosing
is invisible: a skill that was not loaded does not announce that it is
missing.

The usual workarounds each give something up. Moving skills into `~/.claude`
makes them load in every project on the machine and takes them out of the
repository they describe. Copying them into the workspace gives you two copies
that drift apart. Running one session per repository gives you agents that
cannot see each other's half of the change.

## What Floti does instead

Floti starts the session **at the root** and composes each repository you name
**into** it.

For every repository you choose, Floti builds a small plugin in a folder of
that session's own, under its data folder. The plugin's `skills/`,
`commands/`, `agents/` and `workflows/` are links (junctions on Windows) to
that repository's real folders, and Floti passes it to `claude` with
`--plugin-dir`. Claude Code namespaces everything a plugin brings, so the API's
`migrate` skill arrives as `/api:migrate`, and two repositories that both
define `think` both resolve, each under its own prefix. The repositories'
`CLAUDE.md` and `AGENTS.md` files are combined into one file passed with
`--append-system-prompt-file`. `--add-dir` grants the session the folders you
choose.

The working directory is the workspace. The skill set is the union of the
repositories you named. Nothing in those repositories is changed, and because
the plugin links to the real folders, a skill you edit in `repos/api` is what
the next session loads.

A saved composition is a **profile**: a root, the repositories to compose, the
ones to grant access to, and launch options such as the model and permission
mode. [Overlays and composed skills](Overlays-and-Composed-Skills) has the
mechanics.

## Why the workspace is the unit

Composition works from any folder; a profile's root is just a path. It needs
two things to be useful, and a workspace supplies both.

- **A root worth starting at.** A folder above the repositories, with its own
  `CLAUDE.md` and `.claude/` for the workflow that spans them.
- **A known set of parts.** `workspace.yaml` and its repos folder tell Floti
  which folders belong to this workspace, so it can list them together, offer
  them for composing, and say which workspace a profile's root sits in.

Without the manifest, Floti would have to guess which folder is the root and
which are the parts. With it, the answer is a rule you can read in
[What is a workspace](What-Is-a-Workspace).

The definition is one file on purpose. Floti does not prescribe a notes
convention, a rules folder or starter skills. A workspace it creates holds
`workspace.yaml`, `repos/` and `.claude/`, and anything more is a
[template](Workspace-Templates) you write. A workspace layout is a personal
decision, and a default that made it for you would be wrong for most people.

A workspace is also not required. Point Floti at a plain folder of
repositories and it lists them, starts sessions in them and composes them. The
workspace is the shape Floti is designed around, not a gate.

## Sessions first

Floti's sidebar is a tree of your projects with the sessions running in each
one nested underneath. A project with nothing running is one line. A project
with sessions opens out to show them, and folded, it shows the state of the
one that most needs you. A workspace's heading counts the sessions running in
it and its repositories.

That order follows the day. In a workspace with several repositories, the
question you ask most is not "which repository" but "what is running, where,
and is it waiting for me". The tree answers that in the same place you start
the next session.

It includes sessions Floti did not start. A `claude` you ran in a terminal is
listed under the project it was started in, marked as outside Floti. And a
project's page warns you before you start a session in a folder where one is
already running, because two agents editing one working tree is the mistake
that costs the most and is the hardest to see happening. The warning is a
sentence beside the button rather than a dialog in front of it, because
sometimes a second session in the same tree is exactly what you mean.

## What Floti deliberately does not do

Floti works around Claude Code, never inside it.

- **It renders nothing for a live session.** A session tab is the unmodified
  `claude` interface in a terminal. Floti supplies the command line, the
  working directory and the environment, then gets out of the way. It parses
  no output, draws no messages and answers no permission prompts. Claude Code
  changes quickly, and anything Floti put between you and it would be
  something to fall behind.
- **It never handles your credentials.** There is no sign-in screen anywhere in
  Floti. It tells whether you are signed in from the traces Claude Code leaves,
  such as a credentials file existing or an API key variable being set, and it
  never opens a credential. The remedy for "not signed in" is to run `claude`
  yourself.
- **It does not reimplement Claude Code.** The `claude` CLI is the product.
  Floti decides which folder it starts in and what it can reach, and stops
  there.
- **It does not take over your workspace.** Scanning only reads. Floti writes
  into your folders only when you ask it to, as listed in
  [How Floti finds your projects](How-Floti-Finds-Your-Projects#what-floti-never-writes-to-your-projects).
