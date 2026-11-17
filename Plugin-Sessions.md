# Plugin sessions

A plugin can ask Floti to start a Claude Code session, and it can see the
sessions Floti's host runs. Each is declared in the manifest's `sessions`, and
a plugin that declares neither can do neither.

| `sessions` lists | The plugin may | With |
|---|---|---|
| `"start"` | Ask Floti to start a session in a folder, with a first message, from a click in a panel or a tab. Floti shows the user what will run, and the user starts it or not. | [`floti.sessions.start`](Plugin-Bridge-API#sessionsstart) |
| `"list"` | See the sessions the host has run since it started: name, folder, and whether each is working. | [`floti.sessions.list`](Plugin-Bridge-API#sessionslist) in a page, the [`sessions` event](Plugin-Bridge-API#events) in a page or the background |

```json
"sessions": ["start", "list"]
```

Either or both. A version 1 page has the same calls as `helm.sessions`; see
[API versions](Plugin-API-Versions).

Neither one lets a plugin into a session. Once a session is running it is the
user's: a plugin cannot type into it, read it, wait on it or end it. A session
reaches a plugin only by calling its [tools](Plugin-Tools-for-Sessions).

## Starting a session

```js
startButton.addEventListener('click', async () => {
  const result = await floti.sessions.start({
    cwd: 'C:\\work\\api',
    prompt: 'work on API-12',
    name: 'API-12'
  })
  if (result === 'started') showStarted()
})
```

**Only from a click.** Call it from the handler of a click or key press the
user just made in a panel or a tab. A call from anywhere else, a timer or a
page load included, rejects with `not-allowed`. The background cannot ask at
all: in a background module the call rejects with `unavailable`.

**The user decides.** Floti shows a dialog, *<plugin> wants to start a
session*, with:

| Field | What it shows |
|---|---|
| Folder | `cwd`, as the host checked it |
| Name | `name`, or the folder's name |
| First message | `prompt` |
| Runs | The command Floti will run, such as `claude -n API-12 "work on API-12"` |

Cancel has the focus, so an Enter meant for something else does not start a
session. Escape and the backdrop cancel too. The host launches exactly what the
dialog showed; the page does not say what to run.

**What it resolves with:**

| Result | When |
|---|---|
| `'started'` | The user started it and its tab is open. |
| `'cancelled'` | The user said no, or the page went away (or the plugin was turned off or reloaded) while the dialog was up. The dialog goes with it. |

If the session cannot start, the dialog says why and the call rejects with
`unavailable`.

**The request:**

| Field | Rules |
|---|---|
| `cwd` | Required. An absolute path to a folder that exists on the plugin's computer. |
| `prompt` | Required. The session's first message. One line of up to 2000 characters, trimmed, with no `"` (a Windows command line cannot carry one intact) and not starting with `-` (`claude` would read it as a flag). |
| `name` | Optional. Names the tab and the session. One line of up to 60 characters. The folder's name when absent. |

Anything else rejects with `invalid`, with a sentence saying which rule it
broke, such as `a prompt cannot hold a double quote`. The message is said
once, as if the user typed it when the session opened. Build it from things
you control, such as an id, rather than from free text that may hold a `"`.

**One at a time.** While a request from the plugin is on screen, a second one
rejects with `busy`. A double click is the usual cause.

## Seeing sessions

```js
const render = (sessions) => {
  for (const session of sessions) {
    // session.id, session.name, session.cwd, session.state, session.activity
  }
}
render(await floti.sessions.list())
floti.on('sessions', render)
```

`floti.sessions.list()` answers with every Claude Code session the host has
run since it started, running and ended, oldest first. The `sessions` event
carries the whole list again whenever any of it changes: a session started,
ended, was renamed, or changed what it is doing. Any page of the plugin can
call it and hear the event.

A background module hears the event too, but cannot call the list:
`floti.sessions.list()` rejects there with `unavailable`. Keep the last list
the event brought. The event comes only when the list changes, so a module
that has just started has no list until the next change.

Each session:

| Field | What it is |
|---|---|
| `id` | The id a [tool call](Plugin-Tools-for-Sessions#who-is-calling) from this session carries as `session.id`. It means nothing outside Floti and does not survive a restart of the host. |
| `name` | What its tab is called now. |
| `cwd` | The folder it is working in. |
| `state` | `'running'` or `'ended'`. |
| `activity` | What Claude Code says it is doing: `'busy'` (working), `'idle'` (finished, waiting for the user's next message), `'waiting'` (for the user to answer something) or `'shell'` (running a command). `null` when it has ended, or when Floti cannot tell. |
| `activitySince` | Epoch ms that `activity` has held since, or `null`. For an idle session, when it last finished working. |
| `startedAt`, `endedAt` | Epoch ms. `endedAt` is `null` while it runs. |

- An ended session stays in the list after its tab closes, until the host
  stops.
- Only sessions the host ran. `claude` run in another terminal is not listed.
- Nothing of a session's conversation is in it: no prompts, no output, no
  transcript, and not what a waiting session is asking.
- A plugin whose `sessions` does not list `"list"` gets `not-declared` from
  `floti.sessions.list()` and never hears the event.

## Example: who is on a task

A task tracker can show which session is working on each task. The session id
is the link: a tool call carries it as `session.id`, and the list carries the
same id, so the plugin records it when a session claims a task and looks it up
in the list to show that session's state.

The manifest:

```json
{
  "apiVersion": 2,
  "id": "tasks",
  "name": "Tasks",
  "rail": { "title": "Tasks", "panel": "main" },
  "panels": { "main": { "title": "Tasks", "entry": "pages/panel.html" } },
  "background": "background/main.js",
  "service": { "node": "service/main.mjs" },
  "sessions": ["start", "list"],
  "agent": {
    "instructions": "The user's tasks, with ids like API-12. Call claim_task when you start work on one.",
    "tools": {
      "claim_task": {
        "description": "Marks a task as the one this session is working on.",
        "inputSchema": {
          "type": "object",
          "properties": { "id": { "type": "string", "description": "The task's id, such as API-12." } },
          "required": ["id"]
        }
      }
    }
  }
}
```

The tasks are kept by the plugin's service. `pages/tasks.js` reaches it with
`floti.fetch('service:/tasks')` and exports `loadTasks`, `saveTasks` and
`onTasksChanged`, and the pages and the background module all import it, as
`pages/notes.js` is shared in [Plugin surfaces](Plugin-Surfaces#shared-code).

The background module, `background/main.js`, records who claimed what:

```js
import { loadTasks, saveTasks } from '../pages/tasks.js'

floti.tools.handle('claim_task', async (args, { session }) => {
  const tasks = await loadTasks()
  const task = tasks.find((candidate) => candidate.id === args.id)
  if (task === undefined) throw new Error(`There is no task ${String(args.id)}.`)
  await saveTasks(tasks.map((t) => (t.id === task.id ? { ...t, sessionId: session.id } : t)))
  return `${task.id} is yours.`
})
```

The panel, `pages/panel.js`, shows each task with the state of the session on
it, and starts one from a click:

```js
import { loadTasks, onTasksChanged } from './tasks.js'

let tasks = []
let sessions = []

function describe(task) {
  const session = sessions.find((candidate) => candidate.id === task.sessionId)
  if (session === undefined) return 'Nobody'
  if (session.state === 'ended') return `${session.name}, ended`
  return `${session.name}, ${session.activity ?? 'running'}`
}

function render() {
  list.replaceChildren(
    ...tasks.map((task) => {
      const row = document.createElement('li')
      row.className = 'helm-row'
      row.textContent = `${task.id}: ${describe(task)}`
      const start = document.createElement('button')
      start.className = 'helm-button'
      start.textContent = 'Start a session'
      start.addEventListener('click', () => {
        floti.sessions
          .start({ cwd: task.folder, prompt: `work on ${task.id}`, name: task.id })
          .catch((error) => showProblem(error.message))
      })
      row.append(start)
      return row
    })
  )
}

onTasksChanged((changed) => {
  tasks = changed
  render()
})
floti.on('sessions', (listed) => {
  sessions = listed
  render()
})
Promise.all([loadTasks(), floti.sessions.list()]).then(([loaded, listed]) => {
  tasks = loaded
  sessions = listed
  render()
})
```

The session started from the button gets the plugin's tools, if they are on,
so it can call `claim_task` itself. The id it claims with is the id the list
shows for it.

## In Settings

A plugin that declares `sessions` has a **Sessions** group on its page in
**Settings > Plugins**, saying what it may do:

- `"list"`: *Sees the sessions Floti starts: names, folders and whether each is
  working. Never what is said in them.*
- `"start"`: *Can ask to start sessions. You see the folder and first message
  of each, and start it or not.*

## Manifest checks

| Message | Cause |
|---|---|
| `sessions must be a list of "start" and "list"` | Not an array, or something other than those two in it. |
| `sessions lists the same thing twice` | A value repeated. |
| `sessions "start" needs a panel or a tab: ...` | A warning. Only a click in a panel or a tab can ask for a session, and the manifest declares neither. |

## See also

- [Tools for sessions](Plugin-Tools-for-Sessions): how a session calls a plugin.
- [Bridge API](Plugin-Bridge-API): the signatures and error codes, and
  [what a background module has](Plugin-Bridge-API#in-a-background-module).
- [Manifest reference](Plugin-Manifest-Reference#sessions): the field.
