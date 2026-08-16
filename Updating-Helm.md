# Updating Helm

**There is no auto-updater, on purpose.** What Helm does instead is *tell* you.

## How you find out

Helm asks GitHub whether a newer release exists and puts a line beside the
version in the status bar when there is one:

> `1.1.0 available`

Clicking it opens the releases page. **Helm downloads nothing, replaces nothing
and restarts nothing.** Getting the new version is still something you do.

It asks two ways and no others, and never on a timer:

1. **On launch, at most once a day**, when **Settings → Updates → Tell me about
   new releases** is ticked. That tick is on by default and off in one click,
   because a machine that must not talk to anything is a real requirement and
   not an exotic one.
2. **Whenever you press Check now** in that same group. This is never
   throttled, and it works whether the tick is on or off. The setting governs
   whether Helm asks *by itself*, not whether you may.

Pressing **Check now** does not reset the once-a-day launch throttle. The bound
is what earns the application the right to ask on its own, and a button that
moved it would let you silently buy Helm another day of not asking.

## The Updates group

**Settings → Updates** shows this build's version, the newest one Helm has
heard of, one sentence saying which of five things is true of the pair, and two
buttons.

| State | What the sentence says |
|---|---|
| Asking | `Asking GitHub…` |
| Never asked since launch | `Helm has not asked GitHub since it started.` |
| A newer release | `1.1.0 is available. This build is 1.0.0.` |
| Up to date | `1.0.0 is the newest release. Asked 5m ago.` |
| Could not ask | `Could not ask GitHub - <reason>.` |

**"Could not ask" is information, not a warning.** Offline is an expected
answer: nothing is broken, nothing is known to be out of date, and a machine on
a train has done nothing wrong. A warning triangle would be Helm blaming your
network for a question Helm asked. The sentence names the reason and says what
could not be *asked*, never what failed.

**Release notes** opens the releases page and works in exactly the three states
that produce no check result - up to date, could not ask, never asked - which
are also the three where you most want to go and look. It is a link handed to
your own browser rather than a request Helm makes, so it works offline.

## Installing an update

Download the new artefact from the releases page and run it.

- **Installed build**: run the new `Helm-<version>-setup.exe`. It installs over
  the previous one and your data in `%APPDATA%\Helm` is untouched.
- **Portable build**: replace the exe. Keep the `helm-data\` folder beside it -
  that is your profiles, your session index and your archive.

Expect **"Windows protected your PC"** again. The builds are not code-signed
and 1.0 does not change that. See [Installing Helm](Installing-Helm#windows-protected-your-pc).

Your database keeps working. See
[Where your data lives](Where-Your-Data-Lives#compatibility).

## Why there is no auto-updater

Three reasons, any one of which would be enough.

1. **The build is unsigned.** The usual updater mechanism downloads a
   replacement installer and runs it. An unsigned replacement puts a
   SmartScreen prompt in front of *every* update, and an update mechanism whose
   happy path is a scary dialog teaches people to dismiss scary dialogs.
2. **It could only cover half the users.** The portable exe has no install
   location to replace, so an updater would apply to the installer build alone.
3. **The application hosts long-lived sessions.** A background updater that
   restarts Helm ends somebody's `claude` session, possibly mid-turn.

Code-signing would retire reason 1. It would not touch 2 or 3.

## What the check actually sends

One request to the GitHub releases API, carrying a `User-Agent` and an `Accept`
header **and nothing else**. No token, because Helm handles no credentials. It
fetches no artefact, replaces nothing and restarts nothing; the whole outcome is
a version number and a URL.

See [Privacy and what Helm talks to](Privacy-and-What-Helm-Talks-To).

## What 1.0 means

1.0 does not mean finished. It means Helm is no longer a preview of itself, and
that what shipped is the shape it was meant to have.

**The compatibility promise is exactly one sentence: an existing `helm.db`
keeps working.** A newer Helm opens the database an older one wrote, and
settings it does not recognise are ignored rather than fatal, in both
directions.

Everything else - the internal file layouts, the exported profile format, what
the application keeps where - is Helm's own and may change in a patch release.

Two things people reasonably expect from a 1.0 are **not** here, and saying so
is the point of this section: **the builds are not code-signed**, and **there
is no auto-updater**. Both are covered above.

None of this promises anything about the Claude Code CLI, which is a separate
product on its own release schedule. The tested range is a measurement, not a
dependency bound: outside it Helm warns and starts anyway.
