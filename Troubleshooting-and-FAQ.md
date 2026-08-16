# Troubleshooting and FAQ

## Starting up

### "Windows protected your PC"

Expected. The builds are not code-signed, so SmartScreen has no publisher to
check. **More info** → **Run anyway**. See
[Installing Helm](Installing-Helm#windows-protected-your-pc).

### "claude was not found on PATH or in the usual install directory"

Helm looks in those two places only. If Claude Code is installed somewhere
unusual, point at the file yourself: **Settings → Claude CLI → Locate
manually…**. Whatever you pick is run with `--version` before it is accepted,
so a mis-click is refused here rather than becoming a terminal that opens and
closes.

If you chose one and it has since moved or been deleted, the pane says so
rather than quietly falling back to discovery - you chose it, and Helm taking
over silently would leave you looking at a version you did not select. **Clear
override** goes back to discovery.

### "Not signed in yet"

Open a terminal and run `claude` once. It will walk you through signing in, and
the login it writes is the one Helm's sessions use. Then press **Check again**.

Helm has no login screen and stores no token. This is not a limitation being
worked around; there is nothing for Helm to do here.

### A warning strip about the version

Helm was tested against **2.1.0 up to (not including) 2.2.0**. Outside that,
you get a strip and **nothing is blocked** - a newer CLI is far more likely to
work than not. If a launch misbehaves, this is the first thing to suspect.

### A session starts and immediately exits

Usually one of:

- **Not signed in.** Check step 2 above.
- **The wrong executable.** Check **Settings → Claude CLI** shows a real
  version.
- **A startup gate you have not answered.** Claude Code can present a folder
  trust prompt or an MCP enablement prompt before its input prompt. Those are
  the CLI's own dialogs, inside the pane; answer them there.

The tab stays open when a session ends, with a bar saying the exit code and how
long it ran. The scrollback is the record, and a session that dies immediately
is exactly the one worth reading.

## The launcher

### I added a folder and the sidebar filled up with its subdirectories

Helm decided that folder is a *container* of projects. It does that when a
child carries `.git`, `.claude` or `CLAUDE.md`. With no such child, the folder
you picked is the thing that appears, as one project.

If that is wrong for your layout, remove the root from that folder's own
project pane and add the specific directory you meant instead.

### I dropped a `harness.yaml` into my repos folder and everything vanished

A harness lists `repos/*` and nothing else. If your repositories sit at the
harness's **top level**, add:

```yaml
repos: "."
```

The **Turn a folder into a harness** action writes that for you.

An absolute `repos:` path, or one that climbs out with `..`, is refused and
falls back to `repos/`.

### A pinned project's row says the folder is gone

The pin remembers the path. An unplugged drive, a re-clone or a rename will do
this. **Settings → Workspace → Pinned projects** lists the raw paths, which is
where you clear one.

### Removing a folder - does it delete anything?

No. Removing a scanned folder is a change to a setting: the rows go from the
tree and from the discovery cache, and nothing on disk is touched. Adding it
back brings everything with it. It does close that project's terminal.

## Profiles and composition

### A skill from a composed repo is not where I expected it

It is namespaced. A skill called `think` in a repo composed as `api` is
**`/api:think`**. The prefix is the project's folder name, lower-cased and
reduced to safe characters.

Two repos that both define `think` both resolve, each under its own prefix.
Collisions cannot happen.

Check the exact name before launching: config console → **Effective**, pointed
at the profile.

### The composed repo's `CLAUDE.md` is not being applied

It should be. Helm concatenates every composed project's `CLAUDE.md` into one
document and passes it with `--append-system-prompt-file`. The launch toast
says `with their CLAUDE.md instructions` when it did.

If it does not, the toast will name why:

- `<path> has no .claude/ directory and no CLAUDE.md to compose.`
- `No overlay had a CLAUDE.md, so no project instructions were composed.`

Note that ticking a repo under **Access** alone is not enough. `--add-dir` does
not carry an overlaid repo's `CLAUDE.md` - that was measured - which is exactly
why the composed document exists.

### My profile's MCP servers are not loaded

They are not meant to be. `mcp` on a profile is **saved and exported and never
placed on the session's command line**: no CLI flag selects an
already-configured server by name. A session loads whatever is configured for
its root, and configuring that is the config console's MCP view. The field says
so in the editor.

### "Overlay skipped - … is not there any more"

The path in the profile no longer exists. Edit the profile and untick it, or
put the repository back. The launch continues without it rather than failing.

### A hook from a composed repo does not fire

Helm composes `skills/`, `commands/` and `agents/`, and deliberately **not**
`hooks/`. A hook's commands are written against the repo's own working
directory, and the whole point of an overlay is that the session's working
directory is somewhere else - so composing one would run commands against paths
that are not there.

## Sessions and the terminal

### Shift+Enter submits instead of adding a line

It should not; Helm binds it. If you are seeing this, you are almost certainly
looking at a terminal that is not Helm's.

### Ctrl+C copies when I wanted to interrupt

Ctrl+C copies **only while a selection is live**, and any other keystroke drops
a stale selection. Press a key, then Ctrl+C. **Ctrl+Shift+C** always copies and
**Ctrl+Shift+V** always pastes.

### The font I chose is not being used

The row will say so if the family is not installed. Helm **prepends** your
family to `Cascadia Mono` and `Consolas` rather than replacing them, so a font
with gaps loses one glyph at a time instead of taking the TUI down - which
means a family that is entirely missing simply never wins.

### Can I change the terminal colours?

No. The palette is fixed in both themes so the colours you see are the ones
Claude Code chose.

### Resume is greyed out, or fails

Two things have to be true, and the row's badge says which one is not:

| Badge | What to do |
|---|---|
| `history only` | Nothing. Claude Code reaped the transcript. The prompts are still there |
| `archived` / `dropped` | Nothing resumable, but Helm may still have the conversation to read |
| `folder gone` | Put the directory back at exactly its recorded path. `--resume` is resolved against the working directory |

## Pull requests

### Nothing at all appears

- No `gh` on the machine gets a sentence naming where to get one. That is the
  **only** condition that stops a fetch pass.
- No repository whose `origin` is on **github.com** has been discovered. Only
  `origin` is mapped; `upstream` and renamed remotes are not.
- Polling is off (`Off - only when I ask` in Settings). The pane still refreshes
  when you ask it to.

### It says I am signed out, and I am not

Helm should not do this. `gh auth status` cannot tell "signed out" from "cannot
reach GitHub" - with no route it exits 1 and calls a perfectly good token
invalid - so Helm treats the **fetches** as the verdict and the exit code as an
opinion, and only suggests `gh auth login` for a real credential problem.

If you *do* see `gh auth login` suggested while online and authenticated,
that is a bug worth reporting.

### One repository is missing from the list

Check **Settings → GitHub → Repositories**. An unticked repository is skipped
before the fetch, and the Pulls pane names it in its **Ignored** section rather
than dropping it silently. Clicking the chip there ticks it back on.

### The rows are old

That is by design and the age is always on screen. A failed fetch leaves the
cached rows where they are with the reason on the repository that failed,
because a pull request that was open two hours ago is a true fact about two
hours ago.

### The review button will not check the branch out

Checkout is refused outright on a dirty tree, with a count of the changed
files. Helm does not stash.

## The browser pane

### A page will not load

- **`This machine only`** is set and the address is not localhost. The refusal
  says so and names the setting.
- **A bad certificate on a real host.** There is no click-through anywhere in
  Helm. Self-signed certificates are accepted for loopback and nowhere else.
- **A dev server that has not started.** A refused connection retries for about
  30 seconds with a backoff, and the pane says it is retrying.
- **The scheme is not `http` or `https`.** Nothing else is opened.

### I typed a word and it refused

The address bar never searches. Type a URL, or a port number for a dev server
on this machine. Handing an unrecognised string to a search engine would be a
network request you did not ask for, made out of a typo, to a third party.

### A download did nothing

Downloads are refused here and the URL is handed to your real browser instead,
which has a downloads folder and a manager.

### My logins here are separate from my real browser

Yes. The pane has its own profile under Helm's data directory. **Clear
storage** in the pane empties it, and that is the only thing Helm ever does to
it.

## Claude driving the browser

### Claude says it has no browser tools

**Settings → Browser → Let Claude drive the browser** is unticked. Off is a
real off: no port is bound, no token exists, and sessions start without the
tools. Tick it and start a new session - a session already running was launched
without the registration.

### Claude cannot act on a tab I opened

By design. A session drives only the tabs **it** opened. A tab you opened is a
page you chose to be on, in a profile holding your logins, so no tool reads,
scripts, photographs or closes it. Ask the session to open its own with
`browser_open`.

Listing every tab is allowed, because listing is not driving.

### Claude was refused a URL

The tools are held to the **intersection** of "where the pane may go" and
"…but only on this machine". The narrower always wins, so an agent can never
reach further than the pane it is driving. See
[the reach table](Letting-Claude-Drive-the-Browser#where-the-tools-may-go).

### A `[ref=…]` stopped working

A ref describes where an element sat when the snapshot was taken, and nothing
is written into your page to make it durable. Take a fresh snapshot after the
page changes; the tool's own error says exactly that.

## Odds and ends

### The status bar just says "Usage"

Helm paints no number it cannot stand behind. That happens when the reading is
too old, its window has already reset, or the cached figures changed shape
under a CLI release. The tooltip says which. The word stays because it is also
the control - clicking it cycles Percent, Cost and Off.

A reading that is merely *old* paints a floor rather than nothing, because a
window's usage only accumulates until it resets.

### Cost is greyed out in Settings

The transcript index has not produced an estimate yet. It appears once the
index catches up.

### The update check says "could not ask"

That is information rather than a fault - offline is an expected answer.
**Release notes** still opens the releases page, because it is a link handed to
your browser rather than a request Helm makes.

### Two copies of Helm on one machine

A portable Helm and an installed Helm are independent: separate databases,
separate profiles, separate browser cookies. They do not interfere.

### Where is my data, and does uninstalling delete it?

`%APPDATA%\Helm` for an installed build, `helm-data\` beside the exe for a
portable one. **Uninstalling removes the program and keeps the data.** See
[Where your data lives](Where-Your-Data-Lives).

---

## FAQ

**Do I need a harness?**
No. A folder of ordinary repositories is enough, and Helm is useful pointed at
a directory with no harness anywhere in sight. A harness is just a folder with
a `harness.yaml`, and what it buys you is a natural root to compose several
repositories into.

**Does Helm need administrator rights?**
No, for either install option. It uses directory junctions rather than
symlinks precisely because junctions need no elevation.

**Does Helm bundle Claude Code?**
No. It runs the `claude` CLI you already have.

**Does Helm see my Anthropic or GitHub credentials?**
No. It detects that a sign-in exists and never opens one. There is no login
screen anywhere in the application.

**Does Helm send anything anywhere?**
Only the update check, which you can turn off. See
[Privacy and what Helm talks to](Privacy-and-What-Helm-Talks-To).

**macOS or Linux?**
No. Helm is Windows-first and Windows-only: junctions, no elevation
assumptions, paths with spaces.

**GitLab, Bitbucket, self-hosted?**
No, and there is deliberately no room reserved for one. A second forge would
need a different fetch mechanism, a different auth story and a different set of
fields.

**Can Helm show me a live session's messages, or answer a permission prompt for
me?**
No, and that is a boundary rather than a gap. Helm renders nothing for a live
session. It reads *archived* conversations, which is read-only, retrospective,
and never in the path of a running session.

**Will an update wipe my profiles?**
No. A newer Helm opens the database an older one wrote, and that is the whole
of the 1.0 compatibility promise.
