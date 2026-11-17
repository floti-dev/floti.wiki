# Custom themes

A theme is one JSON file. Put it in your themes folder, pick it in
**Settings > Appearance**, and Floti repaints. Save the file again and Floti
repaints again, with no restart.

A theme sets the twenty-seven colours Floti's chrome is drawn with, and nothing
else: nineteen for grounds, edges, text, the accent and status, and eight
[palette hues](#the-palette). Two things are deliberately left out:

- **The terminal.** Session tabs keep fixed colours, so Claude Code looks the
  same under every theme. A theme that could move them could break the TUI.
- **Shape.** Space between panes, corner radius and density are their own
  settings in Appearance, so they survive a change of theme.

## Where theme files live

| Run | Themes folder |
|---|---|
| Installed | `~/.config/floti/themes`, which on Windows is `C:\Users\you\.config\floti\themes` |
| Portable (Windows) | `helm-data\themes`, beside the portable exe |

Settings > Appearance prints the exact path under **Your own themes**, and
**Open folder** opens it.

Floti creates the folder, with a short `README.md`, when it starts and finds no
folder there. It writes the README only into a folder it creates, so delete it
or edit it as you like. If you delete the whole folder while Floti is running,
**Open folder** creates it again.

Floti reads every `.json` file directly in that folder:

- Subfolders, shortcuts, symlinks and junctions are ignored. Only regular files
  are read, so you can keep the folder in git.
- A file larger than 64 KB is refused as "not a palette".
- A UTF-8 byte-order mark is fine.
- Files are listed in name order.

## Start from a built-in

Floti ships three themes, and every user theme starts from one of them.

| Id | Name | Kind | Notes |
|---|---|---|---|
| `nocturne` | Nocturne | dark | The default dark theme |
| `graphite` | Graphite | dark | The canvas is lighter than the panels on it, so a panel reads as a recess |
| `daylight` | Daylight | light | The default light theme |

There are two ways to begin:

1. **Duplicate.** In Settings > Appearance, pick the theme closest to what you
   want, then press **Duplicate _name_**. Floti writes a complete copy of the
   theme into the themes folder as `<id>-copy.json` (or `<id>-copy-2.json`,
   and so on, if that is taken), names it "_Name_ copy" (or "_Name_ copy 2"),
   and shows the file in Explorer, Finder or your file manager. Every one of
   the twenty-seven colours is spelled out, so you can read it top to bottom
   and change any line. The copy has the theme's own accent, not one you
   picked in the [Accent](#accent) row. It is not selected for you: edit it,
   save it, then click its card.
2. **Extend.** Write a short file that names a built-in in `extends` and lists
   only the colours you change. Everything you leave out comes from the
   built-in.

```json
{
  "name": "Daylight, teal",
  "extends": "daylight",
  "colors": {
    "accent": "#1f7a70",
    "accent-soft": "rgb(31 122 112 / 0.1)",
    "accent-soft-hover": "rgb(31 122 112 / 0.2)",
    "accent-text": "#17635b"
  }
}
```

Saved as `Daylight Teal.json`, that is a light theme with the id
`daylight-teal`.

## The file format

A theme file is a JSON object with these keys:

| Key | Required | What it does |
|---|---|---|
| `kind` | Yes, unless `extends` is set | `"dark"` or `"light"`. Decides which slot the theme can fill (see [Dark and light slots](#dark-and-light-slots)) and which built-in the missing colours come from: Nocturne for dark, Daylight for light |
| `extends` | No | `"nocturne"`, `"graphite"` or `"daylight"`. Missing colours come from this built-in, and so does `kind` if you leave it out. Only a built-in can be extended, never another user theme |
| `name` | No | What the theme's card says. 1 to 48 characters. Without it, the card shows the id |
| `colors` | No | An object of [token names](#every-token) to colour values |
| `$schema` | No | Accepted and ignored, so an editor's schema line does not raise a problem |

Any other key is ignored and listed as a problem in Settings.

### The id comes from the file name

The file name, not anything inside the file, is the theme's id. Floti
lower-cases the name, drops `.json`, turns every run of other characters into
one dash, and caps it at 48 characters: `My Theme.json` is `my-theme`. The id
is what Settings stores, so:

- **Renaming a file changes its id.** If that theme was selected, Floti shows
  the built-in of the same kind until you pick the renamed one again. Rename it
  back and it returns, because the setting keeps the old id.
- **Two files with the same id**, such as `My Theme.json` and `my-theme.json`:
  the first in name order loads, and the other is reported.
- **A file named after a built-in**, such as `nocturne.json`, is refused. Rename
  it.

### Colour values

Each value is a string in one of these forms:

| Form | Example |
|---|---|
| Hex | `#3fa`, `#3fa8`, `#33ffaa`, `#33ffaa80` |
| `rgb()`, space-separated | `rgb(51 255 170)`, `rgb(51 255 170 / 0.5)`, `rgb(51 255 170 / 50%)` |
| `rgb()` or `rgba()`, comma-separated | `rgb(51, 255, 170)`, `rgba(51, 255, 170, 0.5)` |

Channels run 0 to 255. Colour names such as `red`, `hsl()` and every other CSS
colour function are refused on purpose.

**Only four tokens may be translucent:** `border`, `border-strong`,
`accent-soft` and `accent-soft-hover`. Every ground, text and palette colour
must be opaque. On Windows, `bg` and `fg-muted` are also the colours the
title-bar buttons are painted with, and Windows takes no alpha there; a
translucent panel would show whatever is behind it.

## Every token

The defaults are Nocturne's. Daylight and Graphite set the same twenty-seven.

| Token | What it paints | Nocturne |
|---|---|---|
| `bg` | The canvas: the window behind and between the panels, and on Windows behind the title-bar buttons | `#12131f` |
| `surface` | Panels (the "islands" on the canvas) | `#1a1c2b` |
| `surface-raised` | Cards, menus and popups on or over a panel; the chosen segment of a segmented control | `#202233` |
| `surface-sunken` | Wells inside a panel: text fields, filters, lists in a dialog | `#0d0e17` |
| `hover` | A row or button under the pointer | `#242639` |
| `active` | A control while it is pressed, and a few selected states | `#2b2d44` |
| `border` | Hairline edges of panels and controls. On Windows, mixed over `bg`, it is also the window's 1px edge | `rgb(233 233 237 / 0.08)` |
| `border-strong` | Stronger edges: buttons and popups | `rgb(233 233 237 / 0.16)` |
| `fg` | Body text | `#e9e9ed` |
| `fg-muted` | Secondary text, and on Windows the title-bar button glyphs | `#9397ab` |
| `fg-subtle` | Hints, captions and other quiet text | `#75798c` |
| `accent` | Marks: 2px selection bars, outlines, checkbox fills. Never a large area | `#9184d9` |
| `accent-fg` | The tick drawn on a filled accent checkbox | `#12131f` |
| `accent-soft` | The tint behind a selected row or a badge | `rgb(145 132 217 / 0.14)` |
| `accent-soft-hover` | The same tint under the pointer | `rgb(145 132 217 / 0.26)` |
| `accent-text` | Accent-coloured text | `#d2cefd` |
| `success` | Things that went right | `#8fbf7f` |
| `warn` | Warnings, and the list of theme problems in Appearance | `#d9b36c` |
| `danger` | Errors and destructive actions | `#d97c76` |
| `hue-blue` | Palette | `#6fa7ee` |
| `hue-teal` | Palette | `#4ebcb6` |
| `hue-green` | Palette | `#72b875` |
| `hue-amber` | Palette | `#dfb459` |
| `hue-orange` | Palette | `#f19560` |
| `hue-red` | Palette | `#e27a78` |
| `hue-pink` | Palette | `#e185ba` |
| `hue-violet` | Palette | `#b191ea` |

The `kind` also decides a few things that are not colours: Chromium's own form
controls, the syntax-highlighting palette in the Files view, the shadow under
modals, and how strong the tint behind a palette tag is.

### The palette

The eight `hue-` colours tell apart things of one kind that have no order and
no status: projects, tags, the series of a chart. A plugin's project colour is
one of them, and so is a note's tag. They never mean status or selection; that
is what `success`, `warn`, `danger` and the accent are for.

Each hue is drawn as text, often over a tint of itself (14% of the hue on a
dark theme, 10% on a light one), so keep each one readable on your panels.

### Contrast

Floti does not check your theme's contrast. The built-ins are held to these
floors, which are a good target for your own:

| Pair | Floor |
|---|---|
| `fg` on `surface` and on `surface-raised` | 7:1 |
| `fg-muted` on `surface` and on `surface-raised` | 4.5:1 |
| `accent-text` on `surface` and on `surface-raised` | 4.5:1 |
| `fg-subtle` on `surface` | 4.5:1 for a light theme, 3.5:1 for a dark one |
| `accent` on `surface` | 3:1 |
| Each `hue-` colour on `surface`, on `surface-raised` and on its own tag tint | 4.5:1 |

The built-ins also keep every two hues far enough apart to tell from each
other.

## A complete example

This is a full dark theme with all nineteen non-palette colours set. Save it as
`Harbor.json` in the themes folder. Its id is `harbor`. It leaves out the eight
hues, so they come from Nocturne.

```json
{
  "name": "Harbor",
  "kind": "dark",
  "colors": {
    "bg": "#0f191e",
    "surface": "#152228",
    "surface-raised": "#1b2b32",
    "surface-sunken": "#0a1216",
    "hover": "#1f3139",
    "active": "#263a43",
    "border": "rgb(220 236 240 / 0.08)",
    "border-strong": "rgb(220 236 240 / 0.16)",
    "fg": "#e3edef",
    "fg-muted": "#94a9af",
    "fg-subtle": "#73888e",
    "accent": "#4fc3b4",
    "accent-fg": "#0f191e",
    "accent-soft": "rgb(79 195 180 / 0.14)",
    "accent-soft-hover": "rgb(79 195 180 / 0.26)",
    "accent-text": "#a6e8de",
    "success": "#8fbf7f",
    "warn": "#d9b36c",
    "danger": "#e07f78"
  }
}
```

It loads with no problems and clears every floor in the contrast table above.

## Picking a theme

Settings > Appearance shows every theme as a card: the built-ins first, then
yours. Each card is a small picture of the window in that theme's colours, with
its name and kind. A ring marks the theme on screen.

### Dark and light slots

Floti does not store one theme. It stores two **slots** and a switch:

- the **dark slot** names a dark theme (Nocturne unless you change it),
- the **light slot** names a light theme (Daylight unless you change it),
- **Follow Windows** decides which slot is on screen. On, which is the default,
  Floti shows the dark slot when your system is in dark mode and the light
  slot when it is in light mode. Off, Floti stays on one slot. The switch has
  the same name on macOS and Linux, and follows the system's appearance there.

Clicking a card puts that theme into the slot of its own kind:

- **With Follow Windows on**, that is all it does. The two cards that fill the
  slots carry a tag saying when each one shows. Clicking a dark theme while
  your system is light changes nothing on screen until it switches to dark.
- **With Follow Windows off**, clicking a card also switches Floti to that
  slot, so the theme you clicked is the one on screen.

Turning Follow Windows off keeps whatever is showing at that moment.

### Accent

The **Accent** row in Appearance overrides the theme's accent with one of five
hues, or leaves the theme's own. A chosen accent is fitted to each theme: Floti
finds the shade of that hue that holds 3:1 as a mark and 4.5:1 as text on the
theme's panels, so the same swatch is a different value on a dark theme and a
light one.

The accent setting applies to every theme, yours included. If the accent in
your file does not show up, set Accent back to the theme's own (the first
swatch).

## Editing and reloading

Floti watches the themes folder while it runs. When a file in it changes, Floti
waits a moment for the save to finish, re-reads every theme file, updates the
cards, and repaints the window if the theme on screen changed. There is
nothing to reload by hand.

## When a file is wrong

There are two grades of wrong, and both are reported in Settings > Appearance,
in a list under the theme cards that names each file and says what is wrong.

**A wrong value** falls back on its own, and the theme still loads. That lets
you edit a theme with it on screen without the window reverting over one typo.
These are reported as problems:

| In the file | What happens |
|---|---|
| A colour that does not parse, such as `"fg": "red"` | That token uses the base theme's colour |
| A translucent ground, text or palette colour, such as `"bg": "rgb(0 0 0 / 0.5)"` | That token uses the base theme's colour |
| A token Floti does not use, such as `"accnt"` | Ignored |
| A key that is not a theme field, such as `"colour"` | Ignored |
| A `name` that is empty, longer than 48 characters, or not text | The id is used as the name |
| `colors` that is not an object | Every colour comes from the base theme |

**A file that cannot be read as a theme** is skipped and does not get a card:

| Cause | Message |
|---|---|
| Not valid JSON | `not valid JSON: ...` |
| Valid JSON, but not an object | `expected a JSON object with "kind" and "colors"` |
| No `kind` and no `extends` | `say whether it is a dark or a light theme: "kind": "dark"` |
| `kind` is something other than `dark` or `light` | `"kind" must be "dark" or "light"` |
| `extends` names anything but a built-in | `"extends" must name a built-in theme: nocturne, graphite, daylight` |
| The file is named after a built-in | `"nocturne" is a built-in theme's name - rename the file` |
| The id is taken by an earlier file | `has the same id as ... - rename one of them` |
| The file name has no letters or digits | `the file name has no letters or digits to make an id from` |
| The file is over 64 KB | `larger than 64 KB - not a palette` |
| The file could not be opened | `could not be read: ...` |

If a slot names a theme that is no longer there, because the file was deleted,
renamed or broken, Floti shows the built-in of the same kind instead: Nocturne
for the dark slot, Daylight for the light slot. It never switches you from dark
to light. The setting keeps the missing theme's id, so fixing the file brings
it back.

## Plugin pages follow the theme

Floti passes the theme on screen to every plugin page: its kind, all
twenty-seven colours with your Accent applied, and the corner-radius and
density settings. A page gets the colours as `--helm-<token>` CSS variables,
such as `--helm-accent` and `--helm-hue-teal`, before its first paint, and
they are kept current when the theme changes. See
[Plugin styling and React](Plugin-Styling-and-React).
