# Data and storage

Helm does not manage a plugin's data. It has no storage API, gives a plugin no
data folder, and never reads, migrates, backs up or deletes what a plugin
keeps. Where data lives, and who can find it, is the plugin's decision.

That leaves two places to keep it:

| | Browser storage | A file your service owns |
|---|---|---|
| Needs | Nothing. Every plugin page has it. | A [service](Plugin-Network-Secrets-and-Programs#services) |
| Good for | UI state, caches, small record sets | Relational data, anything the user should own as a file |
| Lives in | Helm's browser profile, as the plugin's origin | Wherever the plugin puts it |
| The user can | Not see it, copy it or open it outside Helm | Find it, back it up, open it with other tools |
| Durable | Best-effort (see [below](#how-long-it-lasts)) | As durable as the disk |

The rule of thumb: **browser storage for state and caches, a file for records
the user would be upset to lose.**

## Browser storage

A plugin page is a web page on its own origin, `helm-plugin://<id>/`, and
Chromium gives every origin storage. Helm adds nothing to it and takes nothing
away. Use the standard web APIs directly.

| API | Use it for | Notes |
|---|---|---|
| `localStorage` | Small state: folds, the last tab, filters, a draft | Synchronous, strings only, a few MB |
| IndexedDB | Records: lists, notes, cached API results, anything you query | Asynchronous, stores objects, has indexes and transactions |
| Origin private file system | Blobs and files of your own format | `navigator.storage.getDirectory()` |
| Cache API | Caching `Response` objects | Keys must be `http(s)` URLs. A relative key resolves to `helm-plugin:` and `put` throws. |
| `BroadcastChannel` | Telling the plugin's other pages something changed | Not storage, but what you pair it with |

**Every page of a plugin shares it.** Panels, tabs and the background page are
all the same origin, so they read and write the same data. Another plugin
cannot see it.

### IndexedDB in practice

The raw IndexedDB API is awkward. A small wrapper such as
[`idb`](https://www.npmjs.com/package/idb) or Dexie works in a plugin page,
since neither uses `eval`. Bundle it with your pages.

```js
import { openDB } from 'idb'

const db = await openDB('notes', 1, {
  upgrade(db) {
    const notes = db.createObjectStore('notes', { keyPath: 'id' })
    notes.createIndex('byUpdated', 'updated')
  }
})

await db.put('notes', { id: crypto.randomUUID(), text: 'Hello', updated: Date.now() })
const recent = await db.getAllFromIndex('notes', 'byUpdated')
```

Bump the version and handle it in `upgrade` whenever the shape changes. Users
keep their data across plugin updates, so an old database will meet new code.

### Patterns it supports

- **A cache in front of `helm.fetch`.** Store each result with the time it was
  fetched, draw the stored copy at once, and refresh it in the background. The
  panel opens instantly and still shows something when the server is down.
- **One writer, many readers.** Let the background page fetch and write, and
  send the new data to open pages on a `BroadcastChannel`. Put the data in the
  message, not a "changed, go and read it" signal: pages run in separate
  processes, and a page's view of storage can lag behind a message. The
  [pull request guide](Guide-A-Pull-Request-Plugin) does exactly this.
- **Tools that read it.** A plugin's [tools for sessions](Plugin-Tools-for-Sessions)
  are answered by its background page, which can read the same IndexedDB the
  panels write.

### How long it lasts

Measured on Helm 2.3.0:

- **It survives restarts, plugin updates and reloads.**
- **It survives removing the plugin.** Removing a plugin does not clear its
  storage. Adding a plugin with the same `id` again finds the old data.
  Nothing in Helm clears it; if your plugin should leave nothing behind, give
  it a way to clear its own.
- **It is best-effort.** `navigator.storage.persist()` resolves `false` in a
  plugin page, because Helm grants plugin origins no permissions beyond
  clipboard writing. Chromium may evict best-effort storage, a whole origin at
  once, when the disk runs low on space. Treat anything you cannot fetch again
  as at risk.
- **It belongs to one Helm.** An installed Helm, a portable Helm and a
  development build each have their own browser profile, so each has its own
  copy.
- **It is not encrypted.** Chromium writes it to disk in plain form. Keep
  tokens and passwords in [secrets](Plugin-Network-Secrets-and-Programs#secrets).

## A file your service owns

When data is relational, large, or something the user should be able to back
up and take elsewhere, keep it in a file a [service](Plugin-Network-Secrets-and-Programs#services)
owns. Pages reach it through `helm.fetch('service:/...')`.

SQLite is the usual choice. A service declared with `"node"` runs on the Node
inside Helm, which includes `node:sqlite`, so it needs no npm dependency and
no native build.

SQLite cannot run in a page instead: builds of it for the browser (sql.js,
wa-sqlite) are WebAssembly, and a plugin page's policy stops WebAssembly from
compiling.

### Conventions

Helm checks none of these. They are what keeps a plugin's data easy to find
and hard to break.

- **Put the file outside the plugin folder,** in a folder named after the
  plugin's `id`, such as `%LOCALAPPDATA%\<id>\`. Never inside the plugin
  folder: Helm reloads the plugin when files there change, which restarts the
  service, and a reinstall replaces that folder.
- **Let an environment variable override the path,** for tests and for a user
  who wants the file somewhere else, for example on a synced drive.
- **Expect more than one Helm.** An installed Helm and a portable or
  development one can each start your service against the same file at the
  same time. Use WAL mode and a busy timeout, and keep transactions short.
- **Version the schema.** Keep a schema version in the database (SQLite's
  `user_version` does), migrate forward when the service starts, and refuse
  to open a file newer than the code rather than guess.
- **Say where the data is.** Removing a plugin leaves its file in place, and
  that is the point: the user owns it. Name the path in your README, and
  consider showing it in the plugin's own UI.
- **Back up with SQLite, not a file copy.** A copy taken while the database is
  in WAL mode can miss recent writes. `VACUUM INTO 'backup.db'` writes a
  consistent copy.
- **Keep secrets out of it.** Pass them to the service through its `env` and
  the [secret store](Plugin-Network-Secrets-and-Programs#secrets).

```js
// service/db.mjs
import { mkdirSync } from 'node:fs'
import { dirname, join } from 'node:path'
import { DatabaseSync } from 'node:sqlite'

const id = process.env.HELM_PLUGIN_ID
const file = process.env.NOTES_DB || join(process.env.LOCALAPPDATA, id, `${id}.db`)

mkdirSync(dirname(file), { recursive: true })
export const db = new DatabaseSync(file)
db.exec('PRAGMA journal_mode = WAL')
db.exec('PRAGMA busy_timeout = 5000')

const MIGRATIONS = [
  'CREATE TABLE notes (id TEXT PRIMARY KEY, text TEXT NOT NULL, updated INTEGER NOT NULL)'
]
const { user_version: version } = db.prepare('PRAGMA user_version').get()
if (version > MIGRATIONS.length) throw new Error(`${file} was written by a newer version of this plugin`)
for (let next = version; next < MIGRATIONS.length; next++) {
  db.exec('BEGIN IMMEDIATE')
  db.exec(MIGRATIONS[next])
  db.exec(`PRAGMA user_version = ${next + 1}`)
  db.exec('COMMIT')
}
```

## What Helm does not provide

- A storage or database API for pages.
- A data folder, or a variable naming one.
- SQL in a page, or WebAssembly to run it.
- File access from a page. A page reaches files only through its service or
  a program.
- Clearing a plugin's storage or files when it is removed.
- Backup, sync or migration of a plugin's data.
