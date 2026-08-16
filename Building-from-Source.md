# Building from source

*This page is for verifying a download or working on Helm itself. Nothing else
in this wiki needs it.*

Helm's releases are **not code-signed**, so the honest answer to "should I trust
this exe" is: check it. Both artefacts are built from the tagged commit by the
repository's release workflow on a clean Windows runner, and the workflow run
is linked from the release page. You can also build them yourself.

## Requirements

- Windows, x64
- Node 22 or newer
- pnpm 10

Nothing compiles. Both native dependencies ship prebuilt binaries, so a clean
checkout needs no C++ compiler, no Python and no build tools.

`node-linker=hoisted` is set in the repository's `.npmrc`, because packaging
native modules into a portable exe needs the flat `node_modules` shape. Do not
override it.

## Building the artefacts

```bash
pnpm install
pnpm dist:win
```

That writes both files to `packages/desktop/dist-app/`:

- `Helm-<version>-portable.exe`
- `Helm-<version>-setup.exe`

The same two commands the release workflow runs.

## Running the checks

```bash
pnpm check          # typecheck, lint and unit tests - what CI runs
```

There are also real-window drivers that open windows, click things and spawn
actual `claude` processes. They take minutes and cost tokens, and they sit
outside `pnpm check` deliberately. See the repository's own documentation.

## A note on running from a checkout

An unpackaged run keeps its data somewhere of its own and the status bar says
so, with a `dev` chip. There is one mode that deliberately shares the installed
application's database, and it announces itself loudly on the console and in
the status bar. See [Where your data lives](Where-Your-Data-Lives#the-four-modes).

## Where the reasoning lives

The repository carries its own documentation, and it is unusually detailed: a
full specification with the measured evidence behind every design decision, and
a packaging document covering what the build produces, where data goes, and why
there is no auto-updater. Read those before changing anything.
