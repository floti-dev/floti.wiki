# Letting Claude drive the browser

A Claude session that Helm is hosting can drive [the browser
pane](The-Browser-Pane): open a page, read it, take a picture of it, click,
type, press keys and evaluate JavaScript.

Reading a page it has just changed, or finding out why a page is blank, no
longer means you relaying it.

New in 1.0. **On by default**, and one tick turns it off completely.

## How you use it

You do not do anything. Ask the session beside you:

> open localhost:5173 and tell me why the sidebar is empty

The tools are registered with the session when it starts, under the server name
**`helm-browser`**, and Claude calls them the way it calls any other MCP tool.
Every session Helm launches gets them - a plain session, a profile launch, a
resumed conversation, a pull-request review.

Tabs a session opens appear in your window, **labelled with the session that
opened them**, so with three sessions running you can tell whose page you are
looking at.

## The ten tools

| Tool | What it does |
|---|---|
| `browser_open` | Opens a URL in a new tab, or navigates one of this session's existing tabs. Answers with the tab id, the URL it landed on and the page title. A bare port number means a dev server on this machine |
| `browser_tabs` | Every tab open in Helm's browser: id, URL, title, whether it is loading, and which session opened it |
| `browser_snapshot` | A trimmed structural view of the page - landmarks, headings, links, controls and the text that is actually rendered - each node carrying a `[ref=…]` |
| `browser_screenshot` | A PNG of the page as rendered right now |
| `browser_console` | What the page has written to its console, and any load errors, since a cursor it hands back |
| `browser_click` | Clicks with a real mouse event, by `ref`, by CSS selector, or at a point |
| `browser_type` | Types with real key events, optionally focusing an element first, optionally clearing it, optionally pressing Enter afterwards |
| `browser_press` | Presses one key with modifiers |
| `browser_evaluate` | Runs JavaScript in the page and answers with what it evaluated to |
| `browser_close` | Closes a tab this session opened |

**`browser_snapshot` is the one that makes the rest work.** Finding an element
by reading structure is cheaper in tokens and far more reliable than squinting
at a PNG, and the tool descriptions say so, so Claude reaches for it first.

A `ref` is a position in the page's element tree, resolved by walking at the
moment of the click. Nothing is stamped into your page to make it work - a
snapshot leaves no attribute, no global and no listener behind. The cost is
that a ref is only true while the structure around it holds, and the tool says
so when one goes stale: take a fresh snapshot after the page changes.

Click, type and press exist alongside `browser_evaluate`, which makes them
technically redundant. They are there because an explicit click is more
reliable than generated JavaScript, and enormously more legible in a
transcript.

`browser_evaluate` is an escape hatch by design. A page it navigates to is
still held to the reach rules below.

## Tab ownership

**A session drives only the tabs it opened itself.**

That is wider than "close only your own", on purpose. A tab **you** opened is a
page you chose to be on, in a profile that holds your logins, and a tool that
could screenshot or script it would be the credential rule defeated sideways -
through a picture instead of a cookie jar. So a tool you opened is not read,
not scripted, not photographed and not closed by any session.

`browser_tabs` is the one exception, and it is not a hole: listing is not
driving, and a session that cannot see the tab cap being reached cannot explain
why its next `browser_open` failed.

The same rule applies between sessions. Session A cannot drive session B's
tabs, and the refusal names the session that owns the tab.

**Attribution is not something the caller claims.** It is which token arrived,
which makes "only a tab this session opened" a comparison rather than an honour
system.

**A session ending leaves its tabs standing.** The page is yours then. It also
becomes undriveable by anything, because the token that owned it is gone.

## Where the tools may go

Two settings intersect, and **the narrower always wins**.

| Setting | Default | Governs |
|---|---|---|
| **Where the pane may go** (`Anywhere` / `This machine only`) | Anywhere | The pane itself, whoever is driving |
| **…but only on this machine** | Off | Claude's tools, when the pane may go further |

An agent navigation is allowed only where **both** allow it. So:

| Pane | Tools confined | An agent may reach |
|---|---|---|
| Anywhere | off | anywhere |
| Anywhere | on | this machine only |
| This machine only | off | this machine only |
| This machine only | on | this machine only |

**An agent can never exceed the reach of the pane it is driving.** The two
settings are handed to one function rather than written twice, so the pane's
rule and the tools' rule cannot drift apart.

The second tick is deliberately **not** greyed out when the tools are off: it
is a standing preference, and somebody who has confined the tools and then
turns them off for an afternoon should find them still confined when they turn
them back on.

## Turning it off

**Settings → Browser → Let Claude drive the browser.**

Off is a real off. No port is opened, no token exists, no `--mcp-config`
reaches any session's command line, and sessions start exactly as they did
before this feature existed. Helm is then a process with no inbound listener at
all.

## The listener, stated plainly

This is the only place Helm accepts a connection, and it is worth saying out
loud.

- **Loopback, always.** The endpoint binds `127.0.0.1`, never `0.0.0.0`, on a
  port the operating system picks fresh for each run of the application.
  Nothing outside this machine can reach it.
- **A token, always.** Every request carries a bearer token or it is refused
  before anything is parsed. A token is minted per **session** and destroyed
  when that session ends.
- **There is no unauthenticated route at all**, not even a health check. A
  route that answered without a token would tell a local process which port to
  start guessing at.
- **Requests announcing a web origin are refused**, a step earlier than the
  token check. A page in a browser on this machine can reach a loopback port,
  and it has no business here whatever it carries.
- **Registration is a per-session file** under Helm's data directory, passed as
  `--mcp-config` and deleted with the session. Helm deliberately does **not**
  use `claude mcp add-json`, which would write into your `~/.claude.json` on
  every launch and leave the entry behind.
- **The endpoint is stopped before sessions shut down**, so nothing can still
  be driving a browser on behalf of a process that is gone.

For how this fits with everything else on the network, see
[Privacy and what Helm talks to](Privacy-and-What-Helm-Talks-To).

## What this is not

Nothing here reads a session's output, renders a message or answers a prompt. A
session calls a tool the way it calls any other MCP tool, and the whole of
Helm's part is to be at the other end of it. This is Helm exposing something it
already owns, on request, to a client that is still entirely Claude Code's.
