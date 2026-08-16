# Sessions and the terminal

A session tab is the real `claude` TUI, running in an embedded terminal. Helm
supplies the argv, the working directory and the environment, then gets out of
the way: it renders no messages, parses no output, and handles no permission
prompts. Everything you see inside the pane is Claude Code drawing itself.

## Starting one

| From | What it does |
|---|---|
| A project pane's **Start a session** | A plain session with that project as the working directory |
| A profile row in the sidebar | The saved composition, with all its flags. See [Profiles](Profiles-and-Overlay-Composition) |
| A row in **Session history** | Resumes that conversation, in the directory it was recorded in |
| **Review with Claude** on a pull request | A session in that repository, opened with a review prompt. See [Pull requests](Pull-Requests) |

Every session is given a name with `-n`, uniqued against the tabs already open,
so three sessions from one profile are three distinguishable rows in
`/resume` later. Resuming is the exception: it passes no `-n`, because the
conversation already has a name and Helm renaming it would be a side effect of
having opened it.

## The window

The workspace column and the session column sit side by side, each with its own
tab strip.

- **Drag the divider** between them to change the split. The percentage is
  remembered, and can be typed back in **Settings → Terminal → Session split**
  when a drag lands somewhere silly.
- **Maximize** either column with the control at the end of its strip, and
  restore the split with the same control.
- **Ctrl+Tab** and **Ctrl+Shift+Tab** cycle every tab in both strips.
- **Double-click a session tab's title** to rename it. That name is Helm's
  label for the tab; the CLI's own session name is untouched.
- The tab's second line carries the branch the working directory was on when
  the session started. It is captured once and never followed.

The workspace tab strip is remembered across restarts: which panes were open,
the order you arranged them in, and which was in front. **The session strip is
deliberately not**, because no session survives quitting Helm and a row of tabs
pointing at processes that no longer exist is not a workspace restored.

## Keys

Helm binds a small number of keystrokes. Everything else goes straight through
to the TUI.

| Key | What it does |
|---|---|
| **Shift+Enter** | Inserts a newline in the composer instead of submitting. xterm.js has no default encoding for the modifier, so without this both Enter and Shift+Enter would submit your half-written prompt |
| **Ctrl+C** | Interrupts, unless a selection is live - then it copies and clears the selection. Any other keystroke drops a stale selection, so a selection made minutes ago cannot silently swallow the next interrupt |
| **Ctrl+Shift+C** | Always copies |
| **Ctrl+Shift+V** | Always pastes |
| **Ctrl+V** | Pastes |
| **Ctrl+Tab** / **Ctrl+Shift+Tab** | Next / previous tab, across both strips |
| **Ctrl+L** | Focuses the address bar when a [browser pane](The-Browser-Pane) is in front. Ignored while the caret is in a terminal |
| **Ctrl+Shift+Up** / **Ctrl+Shift+Down** | Moves a focused pinned profile in the sidebar |

Multi-line paste arrives bracketed, and large pastes are delivered intact.
Selection is a mouse drag, as it is anywhere else.

## Ending one

A session ends when its process does, or when you end it.

- **Closing a tab whose session is running asks first.** Cancel is the default
  and has the focus, Escape and the backdrop both mean no, and the destructive
  button has to be chosen deliberately - cancelling costs a click, agreeing
  costs whatever the session had not finished saying.
- **Quitting Helm ends every session**, and asks once, naming them. Nothing
  survives the application closing.
- **A tab whose session has ended stays open.** The scrollback is the record of
  what happened, and a session that ends the moment something goes wrong is
  exactly the one worth reading. A bar across the top says whether it exited
  cleanly, with its exit code and how long it ran, and offers to close the tab.

The status bar counts the sessions currently alive, and the sidebar puts a dot
on every project one is running in.

## Terminal appearance

**Settings → Terminal.** Everything here applies **live to every open
terminal** - session panes and project shells alike - because a font is judged
by looking at the thing you are about to read in it.

| Setting | Default | Notes |
|---|---|---|
| Font | the built-in stack | One family name. It goes **in front of** `Cascadia Mono` and `Consolas` rather than replacing them |
| Size | 14 | 8 to 32 |
| Cursor | Block | Block, Underline or Bar |
| Blink the cursor | on | |
| Scrollback | 10,000 lines | 500 to 200,000. Shrinking it discards what is already past that point |

The font is **prepended** to the stack, never substituted for it. A font picked
for its letterforms is rarely picked for its box-drawing, and Claude Code's
whole interface is box-drawing - so a font with holes in it loses a glyph at a
time instead of taking the TUI down. There is deliberately no way to express
"replace the stack".

If you name a family this machine does not have, the row says so. That is
measured by rendering a probe string rather than by asking the browser, which
answers yes for families it has never heard of.

A preview well under the controls renders a sample on the terminal's own
ground, so you can see the choice before any terminal repaints.

### Colour is not a setting, on purpose

The 24-bit palette is fixed in both light and dark themes. Claude Code's TUI
emits true-colour sequences and the pane is configured to advertise that, so
the colours you see are the ones Claude Code chose. Making the palette settable
would be a change to Helm's design system rather than a row in a settings pane.

## The project shell

A project pane also carries a plain shell in the project's directory. It is for
`git status` and starting a dev server, and it is **not** a session.

- The default executable is **Settings → Terminal → Shell for project panes**,
  or `Detect automatically`. Each pane can override it for itself, and the
  running one is named in the pane's header.
- **Claude sessions are unaffected by this setting.** Helm hands the `claude`
  executable its own terminal and this never reaches it.
- **Shell height** is a percentage of the project page, dragged by the handle
  above the shell and typeable in Settings. A project page never gives the
  shell more than half.

## What Helm will not do inside a session

Stated because it is a deliberate boundary rather than a gap:

- It does not read, parse or store a live session's output.
- It does not answer permission prompts, or put anything of its own between you
  and the TUI.
- It does not change what a resumed session runs. A resume passes the
  conversation id and the working directory and nothing else - not a model, not
  an effort level, not an overlay set. The conversation was had under whatever
  it was had under.

The one thing a resume *does* add is the browser-tools registration, when those
are on, because that names a loopback port which only exists in this run of the
application. See [Letting Claude drive the browser](Letting-Claude-Drive-the-Browser).
