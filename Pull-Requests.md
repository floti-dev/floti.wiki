# Pull requests

The open pull requests of every repository Helm scans whose `origin` is on
github.com, a GitHub-shaped detail tab for any one of them, and a button that
starts a Claude Code session reviewing it.

**Everything goes through your own `gh` CLI.** Helm never receives, stores or
reads a GitHub token. `gh` owns it, every fetch runs on it, and the only thing
Helm learns about your sign-in is what `gh` prints on its own streams. Nothing
opens `hosts.yml`, the keyring or `GH_TOKEN`.

GitHub.com only, deliberately. There is no provider abstraction and no room
reserved for one: a second forge would need a different fetch mechanism, a
different auth story and a different set of fields, and an interface guessed in
advance would be wrong about all three.

## Getting it working

1. Install `gh` and run `gh auth login` yourself, in a terminal.
2. **Settings → GitHub** shows the executable Helm resolved and its version. If
   it is installed somewhere unusual, **Locate manually…**.
3. That is all. Repositories appear because discovery already found them; a
   fresh clone shows up without being enrolled.

A machine with no `gh` at all gets a sentence naming where to get one, and
everything else in Helm works unchanged.

## The Pulls pane

Grouped by **state of play** rather than by repository. Grouping by repository
spends most of the pane printing the names of repositories with nothing in
them, and puts the two rows that matter below the fold.

Top to bottom:

- **Open** - every open pull request across every repository, most recently
  touched first. Split into **ACTIVE** and **STALE** by the cutoff below, with
  a caption saying what stale means here.
- **Could not fetch** - the repositories that failed, each with its reason.
- **Quiet repos** - the ones checked with nothing open, as chips.
- **Ignored** - the ones you turned off, as dashed chips. Clicking one ticks it
  back on.

A row carries a state mark, `#42` and the title with `+a −d` pinned right, then
the repository, the author, the age, `head → base` and the check tally
underneath. There are no buttons on a row; the row itself opens the pull
request.

### Triage controls

- **Filter** by title, number, branch, author or repository. Both `418` and
  `#418` find pull request 418.
- **Group** by `None`, `Repo` or `Author`. `None` is the default.
- **Stale rows collapse to one-line chips** that keep their state dot and their
  check tally, so a pull request with red CI is still visible while it is
  quiet.

**The filter and the grouping do not persist and are not settings.** They are
reactions to a list that changes hourly, so they reset. The cutoff is the
opposite and is the one piece of this that is a preference:
**Settings → GitHub → Call a pull request stale after**, default **2 days**,
from one day to ninety, or **off** for a single flat Open list.

One rule decides the split and nothing else does. A pull request with red CI
that nobody has touched for three days is exactly the row worth seeing, so the
*signal* moves onto the chip rather than the *rule* growing a second clause. A
"stale unless red" rule would mean nobody could predict which section a row is
in.

No count on the pane contradicts what is beside it: section counts follow the
filter, the toolbar says `shown/total` while one is on, and the header's
`9 open` never moves, because that is a fact about the server where everything
else is Helm's arrangement of it.

## The pull request tab

Laid out as GitHub's own page is, because that is the shape you already know.

- **Header facts** - state chip, review decision in words, check tally, and
  **Open on GitHub**.
- **Conversation** - the body, the issue-level comments, each review's summary,
  and the **notes people left on individual lines of the diff**, all merged
  into one chronology. A thread is one entity: `path:line` in mono, its hunk as
  collapsed context, and the replies visibly subordinate to the note that
  started them. Threads merge in at their *first* comment, because a thread
  opened on Monday and replied to on Friday is a Monday remark. Resolved
  threads start collapsed; outdated ones do not, since outdated only means the
  diff moved.
- **Commits**.
- **Files** - the file list with the patch hanging off it. Plain mono text with
  a tint, so the tint stays the loudest thing in the row.

Every limit is counted and said. A patch over 2 MB is cut at a line boundary
and the view carries a sentence about it; a file past 1,200 rows says how many
it is not showing; a file the patch does not describe keeps its row and says it
has no patch. A diff that quietly stopped halfway would read as complete.

Still not done, and stated rather than hidden: the Files view does **not**
anchor a review-thread marker into the diff row it belongs to. Its footer
points at Conversation instead. There is also no syntax highlighting in the
diff, no whitespace modes and no side-by-side.

## Review with Claude

The last section of the tab. One button, and a sentence that names exactly what
it will run **before** you press it:

> Runs `claude` in `C:\work\repos\api` with the opening prompt
> `/code-review 42`.

A model or an effort level is named only when one is actually passed. "On the
default model" would be Helm claiming to know which one the CLI will pick.

From the moment it starts it is an ordinary session tab, and **Helm never reads
the review's output back**.

### The settings behind it

**Settings → GitHub**:

| Setting | Default | What it does |
|---|---|---|
| Review prompt | `/code-review {number}` | The first message the session is started with. `{number} {url} {branch} {title} {slug}` are substituted; anything else in braces is passed through as written |
| Check the branch out first | Leave my tree alone | `Check the pull request out` runs `gh pr checkout <n>` before spawning |
| Review model | Claude Code's default | Adds `--model` to the review launch, and to nothing else. Empty passes no flag at all |
| Review effort | Claude Code's default | Adds `--effort`. Same rule |

Two traps worth naming:

- **`{branch}` is GitHub's head branch name**, which on a pull request opened
  from a fork does not exist in your local checkout unless checkout mode is on.
  That is why the shipped default uses `{number}` alone.
- **Checkout is refused outright on a dirty tree**, with a count of the changed
  files. Helm does not stash: a tool that moves your uncommitted work is a tool
  you stop trusting.

The prompt is a free text field rather than a picker, because what "review
this" means is yours and not Helm's. The default runs Claude Code's built-in
`/code-review` skill; a team with a review command of its own can name it.

## Fetching, and what happens when it fails

**Settings → GitHub → Check for pull requests**: a `gh` call per repository on
a schedule, **every 5 minutes** by default, or `Off - only when I ask`. The
pane still refreshes when you ask it to and when Helm comes back to the front.

Helm opens no socket of its own for any of this.

**Degradation is stale-with-age, not degrade-to-nothing** - which is the
opposite of how the [usage figures](Settings-Reference#appearance) behave, and
the difference is what the number means. A plan percentage from two hours ago
is a wrong number; a pull request that was open two hours ago is a true fact
about two hours ago. So a failed fetch leaves the cached rows exactly where
they are, puts the reason on the repository that failed, and the age caption is
mandatory rather than decorative.

**"Signed out" and "cannot reach GitHub" are different answers, and Helm does
not confuse them.** `gh auth status` cannot tell them apart: with no route to
github.com it exits 1 and reports a perfectly good token as invalid. So the
fetches are the verdict and the exit code is only an opinion. Helm reads gh's
connection vocabulary off a failed `pr list` and splits the two, and it
suggests `gh auth login` only for a real credential problem. A dropped
connection is not something a new sign-in fixes.

Only **the absence of a `gh` binary** stops a fetch pass. Every other reason is
a claim about a server, and a claim about a server may never gate the request
that would correct it.

## Ignoring a repository

**Settings → GitHub → Repositories** is a tick per repository. Ticked is
fetched.

- Unticking one is applied **before the fetch**: no `gh` process starts for it
  at all. It is a smaller network posture, not a filter over calls already
  paid for.
- It is keyed by `owner/name`, so one entry covers every checkout of a
  repository on the machine and survives it being re-cloned somewhere else.
  Matching is case-insensitive.
- **Its cached rows are kept.** Ticking it back on paints what it had, with its
  age on it, rather than an empty list.
- The Pulls pane names what it is not showing, in its **Ignored** section,
  because a list that silently dropped a repository would read as a complete
  list. Clicking a chip there is the undo. The setting itself lives in
  Settings, with the other settings.

An entry whose repository no longer maps to any scanned folder is marked `not
scanned` and kept, because an entry that vanished would be a repository ignored
for ever with no way left to say otherwise.
