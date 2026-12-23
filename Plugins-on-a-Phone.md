# Plugins on a phone

Floti's phone app shows a plugin's pages in its **Plugins** tab, full screen
under a header Floti draws. They are the same pages the desktop shows: there is
no second build and nothing to install on the phone. A page appears there once
its manifest says it works on a phone.

This needs Floti 3.5.0 or later on the computer the plugin is on, and
`@floti-dev/plugin-sdk` 2.1.0 or later to validate the manifest. An older Floti
ignores the field and loads the plugin as before.

## 1. Mark the pages

Add `"mobile": true` to each panel and tab that works on a phone:

```json
"panels": {
  "main": { "title": "Runs", "entry": "dist/panels/main.html", "mobile": true }
},
"tabs": {
  "run": { "title": "Run", "entry": "dist/tabs/run.html", "mobile": true }
}
```

It goes on a panel or a tab only, and is `false` when left out. If a marked
page opens a tab, mark that tab too, or it will not open on the phone.

Then check the manifest:

```
npx floti-plugin validate
```

## 2. Give each page a viewport

Without this the page is laid out as wide as a desktop's and shrunk to fit:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
```

## 3. Make it work at 360px, by touch

- **Let things wrap.** Give a grid's columns `minmax(0, 1fr)`, and long values
  `overflow-wrap: anywhere`.
- **Show what hovering showed.** A control that appears on hover is invisible on
  a phone but can still be tapped. Show it always or leave it out, and put
  hover styles under `@media (hover: hover)`.
- **Say what a tooltip said.** Nothing on a phone opens one.
- **Offer a tap for every drag and shortcut.** HTML drag and drop and keyboard
  shortcuts are not there.
- **Load once and filter in the page.** Every call to Floti is a round trip,
  often over a mobile network.

A tab opens as a page over the last one, and Back returns. There are no panes,
splits or previews.

## Styling for touch

On a phone, Floti sets `data-touch` on `<html>` before your first script runs.
Use it for what should differ:

```css
:root[data-touch] .toolbar { flex-wrap: wrap; }
```

```js
const onPhone = document.documentElement.hasAttribute('data-touch')
```

Floti's own [primitives](Plugin-Styling-and-React#the-primitives) are already
sized for a finger there: anything you press is at least 48px high, fields have
16px text, and a `floti-bar` wraps. Your own controls can follow the same
variables:

| Variable | What it is |
|---|---|
| `--floti-control` | A control's height |
| `--floti-line`, `--floti-row-min` | A row's height and least height |
| `--floti-text-body`, `--floti-text-control`, `--floti-text-field`, `--floti-text-small` | Text sizes |
| `--floti-safe-top`, `--floti-safe-right`, `--floti-safe-bottom`, `--floti-safe-left` | What the screen's corners and system bars cover |

`<body>` already keeps clear of the screen's corners and system bars. If you
set a `padding` on `body` yourself, that replaces it, so add the safe area back:

```css
body {
  padding-top: calc(12px + var(--floti-safe-top, env(safe-area-inset-top, 0px)));
  padding-bottom: calc(12px + var(--floti-safe-bottom, env(safe-area-inset-bottom, 0px)));
}
```

Anything you fix to an edge of the screen needs the same.

## What runs where

The page is drawn on the phone. The plugin's service, programs and background
stay on the computer its folder is on. So
[`floti.onHostComputer`](Plugin-Bridge-API#onhostcomputer) is `false` on a
phone, and anything that opens a window or shows a file on that computer should
be hidden or replaced, for example by copying the path.

## Offline

A phone keeps a plugin's pages, so they open with no connection. Their calls
still need the computer. Pages are not kept when the files beside them are more
than 2,000, in more than 2,000 folders or over 64 MB together. They still work
while connected, and the plugin's log says why they are not kept.

## Try it without a phone

1. Write `data-touch` on the page's `<html>` tag.
2. Open the page in Floti and drag its panel or pane as narrow as it goes.
3. Take the attribute off before you publish, or the desktop gets the phone's
   sizes.

## See also

- The manifest's fields: [Manifest reference](Plugin-Manifest-Reference#panels)
- Floti's stylesheet: [Styling and React](Plugin-Styling-and-React)
- Panels and tabs: [Surfaces](Plugin-Surfaces)
