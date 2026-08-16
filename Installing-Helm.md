# Installing Helm

Windows 10 or 11, x64. **Neither option needs administrator rights.**

You also need Claude Code itself. Helm runs the real `claude` CLI; it does not
bundle one, and it never handles your credentials. If you have not signed in,
first run says so and asks you to run `claude` once in a terminal. That is the
entire flow, and there is no login screen anywhere in the application.

## Two artefacts, one build

Both files come out of the same build on the same clean runner. Pick whichever
suits the machine.

| File | What it is |
|---|---|
| `Helm-<version>-portable.exe` | One file, about 95 MB. No install. Keeps its data in a `helm-data\` folder beside itself. |
| `Helm-<version>-setup.exe` | A one-click installer. Per-user, no elevation. Keeps its data in `%APPDATA%\Helm`. |

### Portable

Download it, put it wherever you like, run it. It writes a `helm-data\` folder
next to the exe and keeps everything there: the database, the Chromium profile
for the browser pane, the synthesised overlay directories, screenshots and your
harness templates.

The whole install therefore travels on a USB stick, and removing it is deleting
two things. Nothing is written to `%APPDATA%`, `%LOCALAPPDATA%` or the registry.

### Installed

Run `Helm-<version>-setup.exe`. It installs **for your user only**, into
`%LOCALAPPDATA%\Programs\Helm`, and puts your data in `%APPDATA%\Helm`.

- No elevation is asked for, and the installer is configured so that a change
  which *would* need elevation fails the install rather than quietly putting a
  UAC prompt in front of you.
- A start-menu entry, no desktop shortcut.
- **Uninstalling removes the program and keeps your data.** `%APPDATA%\Helm`
  holds your profiles, your session index, your archived conversations and
  every config snapshot Helm has taken on your behalf, and uninstalling the
  program is not a request to destroy those. Delete the folder yourself if that
  is what you want.

Harness templates are the one thing outside that split: they live in
`~/.config/helm/templates` for an installed build, because they are folders you
write and edit by hand and probably keep in git. A portable install keeps them
in its own `helm-data\templates`, so a stick still leaves nothing behind on a
machine you plug it into. See [Where your data lives](Where-Your-Data-Lives).

## "Windows protected your PC"

Expect this either way.

These builds are **not code-signed**. SmartScreen has no publisher to check, so
it warns about every download:

> **More info** → **Run anyway**

That warning is doing its job, and you should not wave it away for software you
have no reason to trust. Version 1.0 does not change this; code-signing is not
part of the release.

If you would rather check than trust: both files are built from the tagged
commit by the repository's release workflow on a clean Windows runner, and the
workflow run is linked from the release page. Nothing is built on anybody's
laptop. You can also build them yourself - see
[Building from source](Building-from-Source).

## Which one should I use

Use the installer unless you have a reason not to. Use the portable build if:

- you want the whole thing on a removable drive,
- you are trying Helm out and want deleting it to be complete,
- you want to run a second copy alongside an existing install without the two
  sharing a database.

The two do not share data. Running the portable exe on a machine that already
has Helm installed gives you a second, independent Helm with its own profiles.

## Where to get the files

The releases page. Inside the application, **Settings → Updates → Release
notes** opens it, and it works offline because it is a link handed to your own
browser rather than a request Helm makes.

## Uninstalling

- **Portable**: delete the exe and the `helm-data\` folder beside it.
- **Installed**: uninstall from Windows Settings, or from the start-menu entry.
  That removes the program directory, the shortcut and the uninstall registry
  entry, and leaves `%APPDATA%\Helm` alone. Delete that folder too if you want
  your profiles and session index gone. Harness templates in
  `~/.config/helm/templates` are also left alone.
