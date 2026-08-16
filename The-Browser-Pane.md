# The browser pane

A browser in the window, beside your session rather than in another
application. It is a **dev-server viewport** first, and it is deliberately not
a general browser.

New in 1.0.

## Opening one

The globe button at the end of the workspace tab strip. It opens on the address
that project was last looked at, so a dev server's port does not have to be
typed again every session.

Up to ten browser tabs may be open at once.

**Browser tabs are not restored when Helm restarts.** A view has a render
process behind it and does not outlive the application, so a strip that wrote
them down would restore tabs pointing at nothing. What *is* remembered is the
part you would otherwise retype: the last address per project, and the last ten
addresses overall for the dropdown.

## The address bar

Type an address and press Enter. **Ctrl+L** focuses the bar while a browser tab
is the one in front - unless the caret is inside a terminal, where the
keystroke belongs to whatever is running there.

Three things it will accept, and no fourth:

- **A URL.** `http` and `https` only.
- **A bare port number.** `5173` becomes `http://localhost:5173/`. This is the
  papercut the pane exists to remove.
- **A host, with or without a port.** `localhost:3000/app` and `example.com`
  both work. No scheme means `http://`, because the case this is for is a dev
  server, and one on https will have been typed with the scheme.

**It never searches.** Anything else gets a sentence:

> "widgets" is not an address. Helm's browser never searches - type a URL, or a
> port number for a dev server on this machine.

That is a decision rather than an omission. Handing an unrecognised string to a
search engine is a network request you did not ask for, made out of a typo, to
a third party, from an application whose whole network posture is "nothing on
its own initiative". Going to a search engine is something you do by typing its
address.

Focusing or clicking the bar opens a dropdown of the last addresses visited.

## The controls

| Control | What it does |
|---|---|
| Back / Forward | As anywhere |
| Reload | Hold **Shift** to ignore the cache |
| Find in page | Enter for next, Shift+Enter for previous, Escape to close |
| DevTools | Chromium's own, for this view |
| Open in your own browser | Hands the current URL to your real browser |
| **Phone / Tablet / Full** | Constrain the viewport to 390px, 820px, or the pane's own width |
| Zoom out / in | Shown as a percentage |
| Clear storage | Empties the cookies and storage of Helm's browser profile |

Under the page is a **console** panel: what the page logged, plus load errors,
with a box for evaluating an expression in the page.

**A refused connection is retried** for about 30 seconds with a backoff, and
the pane says it is retrying. That is what a dev server that has not started
yet looks like, and it is distinguishable from a name that does not resolve, a
certificate that was rejected, and a server that answered.

## What it deliberately will not do

None of these is a setting, and none of them ever will be. They are the
application's postures, and a posture with a switch on it is a posture somebody
turns off on the afternoon it gets in their way.

- **Nothing downloads.** A download is refused and the URL is handed to your
  real browser, which has a downloads folder and a manager. Helm has neither
  and no business being the thing that wrote an executable to your disk.
- **Every permission a page asks for is denied.** Camera, microphone,
  clipboard, notifications, geolocation, devices - all of it, named as a blanket
  refusal rather than a filtered list, because a list of permissions to allow is
  a list somebody extends.
- **Self-signed certificates are accepted for this machine and nowhere else.**
  A local dev server on https with a certificate it minted itself is exactly
  the case this pane exists for. Everywhere else the verdict goes back to
  Chromium, which refuses - and there is **no click-through anywhere in Helm**.
  A bad certificate on a real host is a page that does not load and a sentence
  in the pane.
- **The address bar never searches.** See above.

## Its own profile

Every browser tab shares one partition, `persist:helm-browser`, whose cookies
and local storage live under [Helm's data directory](Where-Your-Data-Lives). It
is **separate from your real browser**, so signing into something here does not
sign you in there and vice versa.

**Helm reads nothing out of it.** No cookie, no storage, no header. The one
thing the application ever does to that partition is `clearStorageData`, from
the **Clear storage** button in the pane. A feature that wanted to read that
profile would be a feature that made Helm handle credentials, which is the rule
the whole application is built on.

## Where it may go

**Settings → Browser → Where the pane may go**:

| Value | Meaning |
|---|---|
| **Anywhere I navigate to** (default) | Any `http` or `https` page you navigate to. Helm still opens no page you did not ask for |
| **This machine only** | Anything that is not `localhost`, `127.0.0.1` or `[::1]` is refused with a sentence, and nothing is fetched |

The default is `Anywhere` and that is a decision. The pane is framed as a
dev-server viewport, but a dev server that pulls an API, a font or a docs page
is the ordinary case, and a viewport that could not follow it is one people
would turn off on the first afternoon. `This machine only` is one click away
for the run where nothing should leave the machine.

The check is on the hostname as typed, before anything is fetched. It is not a
DNS lookup: a rule that resolved names would be a rule that made a network
request in order to decide whether a network request is allowed.

## Letting Claude use it

A session Helm hosts can drive this pane - open a page, read it, screenshot it,
click and type. That is
[its own page](Letting-Claude-Drive-the-Browser), because it is the part with a
security surface.
