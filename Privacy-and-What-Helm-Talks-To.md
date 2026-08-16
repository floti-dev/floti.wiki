# Privacy and what Helm talks to

## The posture, in one sentence

> Helm contacts nothing on its own initiative except the update check.
> Everything else on the network happens because you asked for it: the
> pull-request surface goes through your own `gh`, and the browser pane fetches
> the page you navigate to.

There is **no telemetry, no crash reporting, no fonts and no CDN**. With
**Settings → Updates → Tell me about new releases** unticked, Helm asks nothing
by itself at all; the one remaining route is a person pressing **Check now**.

## Outbound: the three routes, in full

### 1. The update check

One request to the GitHub releases API, carrying a `User-Agent` and an `Accept`
header and nothing else. No token, because Helm handles no credentials.

It happens two ways and no others, and never on a timer: at launch, at most
once a day, when the tick is on; and when you press **Check now**, which is
deliberately unthrottled and works with the tick off.

It fetches no artefact, replaces nothing and restarts nothing. The whole
outcome is a version number and a line in the status bar. See
[Updating Helm](Updating-Helm).

### 2. Pull requests, through your own `gh`

Bytes leave the machine here without the update check being involved, and it is
worth being explicit about that.

The [pull-request surface](Pull-Requests) runs **your own `gh` CLI**:

- `gh pr list` per repository, on the schedule you set - **every 5 minutes by
  default**, and `0` in Settings turns it off entirely
- `gh pr view` and `gh pr diff` when you open a pull request
- a GraphQL query for the review threads on that pull request
- `gh pr checkout` when a review is configured to check one out

**Helm opens no socket of its own for any of it, and stores no GitHub
credential.** `gh` owns the token, every fetch runs on it, and the only thing
Helm reads about your sign-in is what `gh` prints on its own streams. Nothing
opens `hosts.yml`, the keyring or `GH_TOKEN`.

A repository you have ignored is skipped **before the fetch**: no `gh` process
starts for it at all. That is a smaller network posture, not a filter over
calls already paid for.

A remote URL carrying an embedded token is a credential too, so the userinfo is
stripped before anything reaches the database.

### 3. The browser pane

[The pane](The-Browser-Pane) fetches the page you navigate to, and nothing
else. Helm opens nothing there on its own initiative, the address bar never
hands what you typed to a search engine, downloads are refused and handed to
your real browser, and every permission a page asks for is denied.

**Settings → Browser → Where the pane may go → This machine only** confines the
whole pane to `localhost`.

## Inbound: one listener, and it is loopback

New in 1.0. Helm now also **listens**, and it is worth saying out loud because
it is the only place it does.

A Claude session Helm hosts can drive the browser pane - open a page, read it,
screenshot it, click and type - and it reaches those tools through a small
server bound to **`127.0.0.1`**, on a port the operating system picks fresh for
each run of the application.

- Nothing outside this machine can reach it.
- Every request needs a bearer token that Helm mints for **one session** and
  destroys when that session ends.
- There is **no route that answers without a token**, not even a health check.
  A route that did would tell a local process which port to start guessing at.
- A request announcing a web origin is refused a step earlier still.
- **Settings → Browser → Let Claude drive the browser** turns the whole thing
  off, and off means no port is bound at all.

The same settings decide how far it may go: the tools can never reach further
than the pane itself may, and can be held to this machine while the pane is
not. See [Letting Claude drive the browser](Letting-Claude-Drive-the-Browser).

Worth knowing for a packaged build in particular: a loopback bind produces no
Windows firewall prompt.

## Credentials

**Helm never handles one - not Claude's, not GitHub's.**

- A Claude sign-in is detected only from the **existence** of an artefact:
  `ANTHROPIC_API_KEY` in the environment, a non-empty `.credentials.json`, or
  an onboarding record in `~/.claude.json`. Nothing opens any of them.
- A GitHub sign-in is read only from what `gh` prints on its own streams.
- There is no login screen anywhere in the application, and no token is stored.
- The remedy for "not signed in" is always a sentence naming `claude` or
  `gh auth login`.

The config console lists `.credentials.json` with a note saying what it is and
**does not open it**.

**The browser profile is not an exception to this rule, and it is the one place
that has to say so out loud.** The pane's partition holds cookies and logins
for whatever you visit, under Helm's data directory. Nothing in Helm reads it -
no cookie, no storage, no header - and the only thing the application ever does
to it is empty it, from the **Clear storage** button in the pane. A feature that
wanted to read that partition would be a feature that made Helm handle
credentials.

That is also why a session can drive only the tabs it opened. A tab you opened
is a page you chose to be on, in a profile holding your logins, and a tool that
could screenshot it would be this rule defeated through a picture.

## What Helm reads on your disk

- **`~/.claude/history.jsonl`** - every prompt typed on this machine, for the
  session index. Read only; a session never reads it back through Helm.
- **`~/.claude/projects/*`** - the transcripts, for resumability and for the
  archive. Copied into `helm.db`; the files themselves are not written, moved
  or deleted.
- **`~/.claude.json`** - two booleans for the sign-in check, and the cached
  usage figures the status bar paints.
- **`.claude` trees** in the scopes you browse, in the config console.
- **Your repositories**, for the launcher's git chips and inventory counts.

The only thing Helm ever writes into a `.claude` tree is a file you edited in
the config console, and it snapshots the previous bytes first.

## Other locks worth knowing

- **A link in rendered content is inert** unless it is handed to your system
  browser, and that handoff is restricted to `http`, `https` and `mailto`.
- **The application's own window cannot navigate.** Every navigation and every
  `window.open` is denied on Helm's own renderers; the browser views are the one
  exemption and they are exempted individually, inside that guard, rather than
  by widening it.
- **An HTML artifact renders with no network at all.** Its content policy names
  no `http:` anywhere, so remote content is not blocked - it has nowhere to be
  requested from. See
  [the content viewer](The-Content-Viewer-and-the-Editors#the-artifact-frame).
- **There is no certificate click-through anywhere in Helm.** A self-signed
  certificate is accepted for loopback and nowhere else; a bad certificate on a
  real host is a page that does not load.
