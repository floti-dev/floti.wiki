# Data and storage

Floti does not manage a plugin's data. It has no storage API, gives a plugin no
data folder, and never reads, migrates, backs up or deletes what a plugin
keeps. Where data lives, and who can find it, is the plugin's decision.

That leaves two places to keep it:

| | Browser storage | A file your service owns |
|---|---|---|
| Needs | Nothing. Every plugin page has it. | A [service](Plugin-Network-Secrets-and-Programs#services) |
| Reached by | The plugin's pages. The background module has none. | The pages and the background module, through `floti.fetch('service:/...')` |
| Good for | UI state, caches, small record sets | Relational data, anything the user should own as a file, anything the background needs |
| Lives in | The browser profile of the Floti that draws the page, as the plugin's origin | Wherever the plugin puts it, on the plugin's computer |
| The user can | Not see it, copy it or open it outside Floti | Find it, back it up, open it with other tools |
| Durable | Best-effort (see [below](#how-long-it-lasts)) | As durable as the disk |

The rule of thumb: **browser storage for a page's state and caches, a file for
records the user would be upset to lose and for anything the background
reads.**

## Browser storage

A plugin page is a web page on its own origin, `floti-plugin://<id>/`, and
Chromium gives every origin storage. Floti adds nothing to it and takes
nothing away. Use the standard web APIs directly.

| API | Use it for | Notes |
|---|---|---|
| `localStorage` | Small state: folds, the last tab, filters, a draft | Synchronous, strings only, a few MB |
| IndexedDB | Records: lists, notes, cached API results, anything you query | Asynchronous, stores objects, has indexes and transactions |
| Origin private file system | Blobs and files of your own format | `navigator.storage.getDirectory()` |
| Cache API | Caching `Response` objects | Keys must be `http(s)` URLs. A relative key resolves to `floti-plugin:` and `put` throws. |
| `BroadcastChannel` | Telling the plugin's other pages, and its background, that something changed | Not storage, but what you pair it with. See [messages](#messages-between-surfaces). |

**Every page of a plugin shares it.** Panels and tabs are all on the same
origin, so they read and write the same data. Another plugin cannot see it.
Three things are outside that sharing:

- **The background module.** A version 2 background runs in Floti's host, not
  in a page, and has no `localStorage`, IndexedDB, Cache API or origin private
  file system. Anything it keeps goes to the plugin's service, or reaches it in
  `BroadcastChannel` messages from its pages. (A version 1 background page
  shares the pages' storage; see [API versions](Plugin-API-Versions).)
- **Other windows.** Browser storage is kept by the Floti that draws the page.
  When the plugin's host is another computer, its pages are on an origin of
  their own, `floti-plugin://<id>.<label>/`, and two computers that draw the
  same plugin each keep their own copy. Data every window should see belongs
  in the service.
- **Version 1.** A version 1 plugin's pages are on `helm-plugin://<id>/`, a
  different origin. Moving a plugin to version 2 starts its pages with empty
  browser storage: nothing they kept at version 1 carries over.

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

### Messages between surfaces

Floti relays a plugin's `BroadcastChannel` messages through its host, so a
message reaches the plugin's pages wherever they are drawn and its background
module, and theirs reach it. Three rules come with that:

- **Plain data only.** A message is `null`, booleans, numbers, strings, bytes,
  arrays and plain objects. Anything else, such as a `Date`, a `Map` or a
  class instance, throws a `DataCloneError` and nothing is sent.
- **Nothing is queued.** A message reaches the surfaces running when it is
  sent. A panel that opens later has missed it, so give it a way to ask (see
  the patterns below).
- **A surface does not hear its own message**, as with any `BroadcastChannel`.

### Patterns it supports

- **A cache in front of `floti.fetch`.** Store each result with the time it was
  fetched, draw the stored copy at once, and refresh it in the background. The
  panel opens instantly and still shows something when the server is down.
- **One writer, many readers.** Let the background fetch, and send the new data
  to open pages on a `BroadcastChannel`. Put the data in the message, not a
  "changed, go and read it" signal: the background has no storage to read
  from, and a page's view of its own storage can lag behind a message from
  another page. A page that wants the data when it next opens keeps its own
  copy in its storage. The [pull request guide](Guide-A-Pull-Request-Plugin)
  builds a plugin around this.
- **Ask the background when a page opens.** A background module has no
  storage, but it runs for as long as the plugin is on, so a variable can hold
  its latest data. A page that opens posts a request on the channel, and the
  background answers with what it holds. The variable is gone after a reload
  or a crash, so anything that must survive those goes to the service.

```js
// background/main.js
const channel = new BroadcastChannel('runs')
let latest = null
channel.onmessage = (event) => {
  if (event.data?.want === 'runs' && latest !== null) channel.postMessage({ runs: latest })
}
async function poll() {
  latest = await (await floti.fetch('https://ci.example.com/api/runs')).json()
  channel.postMessage({ runs: latest })
}

// a page
const channel = new BroadcastChannel('runs')
channel.onmessage = (event) => {
  if (event.data?.runs !== undefined) render(event.data.runs)
}
channel.postMessage({ want: 'runs' })
```

- **Tools that read it.** A plugin's [tools for sessions](Plugin-Tools-for-Sessions)
  are answered by its background, which cannot read browser storage. Keep what
  a tool reads or changes in the service, where the tool's handler and the
  pages both reach it.

### How long it lasts

- **It survives restarts, plugin updates and reloads.**
- **It survives removing the plugin.** Removing a plugin does not clear its
  storage. Adding a plugin with the same `id` again finds the old data.
  Nothing in Floti clears it; if your plugin should leave nothing behind, give
  it a way to clear its own.
- **It is best-effort.** `navigator.storage.persist()` resolves `false` in a
  plugin page, because Floti grants plugin origins no permissions beyond
  clipboard writing. Chromium may evict best-effort storage, a whole origin at
  once, when the disk runs low on space. Treat anything you cannot fetch again
  as at risk.
- **It belongs to one Floti.** An installed Floti, a portable Floti and a
  development build each have their own browser profile, so each has its own
  copy, and so does every computer that draws the plugin's pages.
- **It is not encrypted.** Chromium writes it to disk in plain form. Keep
  tokens and passwords in [secrets](Plugin-Network-Secrets-and-Programs#secrets).

## A file your service owns

When data is relational, large, something the user should be able to back up
and take elsewhere, or something the background needs, keep it in a file a
[service](Plugin-Network-Secrets-and-Programs#services) owns. Pages and the
background module reach it through `floti.fetch('service:/...')`. The service
runs on the plugin's computer, so every window that draws the plugin sees the
same data. [Plugin surfaces](Plugin-Surfaces#shared-code) has a complete
example, Notes board, whose notes live in a service's JSON file.

SQLite is the usual choice for anything bigger. A service declared with
`"node"` runs on the Node that Floti ships, which includes `node:sqlite`, so
it needs no npm dependency and no native build.

SQLite cannot run in a page or the background instead: builds of it for the
browser (sql.js, wa-sqlite) are WebAssembly, a plugin page's policy stops
WebAssembly from compiling, and a background module has no WebAssembly at
all.

### Conventions

Floti checks none of these. They are what keeps a plugin's data easy to find
and hard to break.

- **Put the file outside the plugin folder,** in a folder named after the
  plugin's `id`, such as `%LOCALAPPDATA%\<id>\` on Windows or
  `~/.local/share/<id>/` on macOS and Linux. Never inside the plugin folder:
  Floti reloads the plugin when files there change, which restarts the
  service, and a reinstall replaces that folder.
- **Let an environment variable override the path,** for tests and for a user
  who wants the file somewhere else, for example on a synced drive.
- **Expect more than one Floti.** An installed Floti and a portable or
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
import { homedir } from 'node:os'
import { dirname, join } from 'node:path'
import { DatabaseSync } from 'node:sqlite'

const id = process.env.HELM_PLUGIN_ID
const data = process.env.LOCALAPPDATA ?? join(homedir(), '.local', 'share')
const file = process.env.NOTES_DB || join(data, id, `${id}.db`)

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

## What Floti does not provide

- A storage or database API for pages or the background.
- A data folder, or a variable naming one.
- Browser storage in a background module.
- SQL in a page or the background, or WebAssembly to run it.
- File access from a page or the background. They reach files only through
  the plugin's service or a program.
- Clearing a plugin's storage or files when it is removed.
- Backup, sync or migration of a plugin's data, including from a version 1
  origin to a version 2 one.
