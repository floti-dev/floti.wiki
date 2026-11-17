# Guide: a pull request plugin

Floti does not include a pull request view. This guide builds one as a plugin, on top of your own `gh` CLI. When you finish you will have:

- a rail button with a badge counting your open pull requests,
- a sidebar panel that lists them, most recently updated first,
- a tab for each pull request with its state, checks, review decision and description,
- buttons that open the pull request on GitHub, copy a review prompt for a Claude Code session, and copy a checkout command,
- a status bar item, and a settings page for what to show, which repositories, how often to check, and the review prompt,
- a plain sentence, never a blank panel, when `gh` is missing, signed out, offline or slow.

Everything goes through `gh`. Floti never sees a GitHub token: `gh` owns your sign-in, and the plugin only runs it. The plugin is plain HTML and JavaScript with nothing to build.

If you have not made a plugin before, read [Plugin quick start](Plugin-Quick-Start) first. This guide explains each part as it uses it and links the reference pages for the rest.

## Before you start

- **gh**, installed from [cli.github.com](https://cli.github.com) and signed in. Run `gh auth login` in a terminal, then `gh auth status` to confirm.
- **Floti**, with Settings > Plugins.
- Optional, for the checks in step 10: Node.js 22 or later, which fetches the plugin SDK from npm. See [Plugin quick start](Plugin-Quick-Start).

Install gh before you start Floti. Floti's host runs a plugin's programs, and it finds them on the `PATH` it had when it started. The host keeps running when you close Floti, so if you install gh later, sign out of Windows and back in to start the host again with the new `PATH`.

## How it fits together

```
pull-requests\
├── helm-plugin.json    the manifest: surfaces, settings, and gh as the one program
├── icon.svg            the rail icon
├── background\
│   └── main.js         checks on a timer, sets the badge and the status bar item
└── pages\
    ├── gh.js           every gh command the plugin runs, and what gh's answers mean
    ├── store.js        the latest list, passed between the background and the panel
    ├── dom.js          small DOM helpers
    ├── panel.*         the rail panel: the list
    ├── pr.*            the tab for one pull request
    └── style.css       layout only; colours and controls are Floti's
```

The background is the only part that lists pull requests. It runs `gh search prs` on a timer, sets the badge and the status bar item, and sends the result to the panel. The panel draws what it sent. A tab runs `gh pr view` for its own pull request when it opens.

The pages are ES modules (`<script type="module">`). A plugin page may load scripts from its own origin, so `import` between the files works with no bundler. The background is an ES module too, with no page around it: Floti's host runs it on its own. It may import only the plugin's own files, by relative path, which is how it uses `gh.js` and `store.js`.

## Step 1: Create the folder

Make a folder for the plugin, for example `C:\Users\you\floti-plugins\pull-requests`, with a `background` folder and a `pages` folder inside it.

Keep the code in folders rather than at the root. Floti watches the manifest and the top folder of each file the manifest names, and reloads the plugin a moment after a file there changes. `gh.js` and `store.js` sit in `pages\` beside the pages, so a change to them reloads the plugin too.

## Step 2: The manifest

**`helm-plugin.json`**

```json
{
  "apiVersion": 2,
  "id": "pull-requests",
  "name": "Pull requests",
  "version": "1.0.0",
  "description": "Your open GitHub pull requests, through your own gh CLI.",
  "icon": "icon.svg",
  "rail": { "title": "Pull requests", "panel": "list" },
  "panels": {
    "list": {
      "title": "Pull requests",
      "entry": "pages/panel.html",
      "actions": [{ "id": "refresh", "title": "Refresh", "icon": "refresh" }]
    }
  },
  "tabs": {
    "pr": { "title": "Pull request", "entry": "pages/pr.html" }
  },
  "background": "background/main.js",
  "commands": [{ "id": "refresh", "title": "Refresh pull requests" }],
  "settings": [
    {
      "key": "scope",
      "type": "select",
      "label": "Show",
      "options": [
        { "value": "involves", "label": "Pull requests involving me" },
        { "value": "author", "label": "Pull requests I opened" },
        { "value": "review-requested", "label": "Pull requests waiting for my review" },
        { "value": "all", "label": "Every open pull request in the repositories below" }
      ],
      "default": "involves"
    },
    {
      "key": "repos",
      "type": "text",
      "label": "Repositories",
      "description": "owner/name, separated by spaces or commas. Leave it empty to search every repository you can see.",
      "placeholder": "octo-org/widgets, octo-org/gadgets"
    },
    {
      "key": "interval",
      "type": "number",
      "label": "Check every (minutes)",
      "default": 5,
      "min": 1,
      "max": 60
    },
    {
      "key": "reviewPrompt",
      "type": "text",
      "label": "Review prompt",
      "description": "What Copy review prompt puts on the clipboard. {url} becomes the pull request's address.",
      "default": "/code-review {url}"
    }
  ],
  "exec": { "gh": "gh" }
}
```

What each part does:

- **`apiVersion`**: `2`. Pages get the bridge as `floti`, on the origin `floti-plugin://pull-requests/`, and the background is an ES module. [API versions](Plugin-API-Versions) compares the two versions.
- **`exec`** declares the one program the plugin may run. `"gh": "gh"` means the plugin calls it `gh` and Floti finds `gh` on `PATH`. The plugin can run only the programs named here, by their key, never by a path. A plugin with `exec` is marked in Settings as one that runs programs on this computer, because what it runs runs with your rights.
- **`rail`** and **`panels.list`**: a rail button that opens the `list` panel. Floti draws the panel's header, including the **Refresh** action, and delivers a press to the page as an `action` event.
- **`tabs.pr`**: the tab for one pull request. The panel opens it with parameters that name the pull request.
- **`background`**: `background/main.js`, the module that runs while the plugin is on, whether or not any of its pages are open.
- **`commands`**: **Refresh pull requests** in the command palette (Ctrl+Shift+P). It has no `tab`, so Floti delivers it to the background as a `command` event.
- **`settings`**: Floti draws these in Settings > Plugins > Pull requests. The background and the pages read them with `floti.settings.get()`. A setting you have not changed reads as its `default`, or `null` when it has none.

There is no `network` and no `secrets`. The plugin never makes a request itself; gh does, with its own sign-in, so the plugin needs no origins and holds no token.

Every field is described in [Manifest reference](Plugin-Manifest-Reference).

## Step 3: The icon

**`icon.svg`**

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="#000" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><circle cx="6" cy="5" r="2"/><circle cx="6" cy="19" r="2"/><circle cx="18" cy="19" r="2"/><path d="M6 7v10M18 17V9a3 3 0 0 0-3-3h-4M13 4l-2 2 2 2"/></svg>
```

Floti draws the icon as a mask, so only its shape matters and it takes the rail's own colours. It must be an `.svg` or `.png` of 64 KB at most.

## Step 4: Run gh

`pages/gh.js` is the only file that calls `floti.exec`. The background and the tab ask it for data and get either the data or a `GhError` that says what went wrong.

**`pages/gh.js`**

```js
// Every gh command the plugin runs, and what gh's answers mean. The
// background and the tab import from here; neither calls floti.exec itself.

/** How long one gh call may take before Floti stops it. */
const TIMEOUT_MS = 30_000

/** The most pull requests one search returns. */
export const LIST_LIMIT = 100

const LIST_FIELDS = 'number,title,url,repository,author,isDraft,updatedAt'
const VIEW_FIELDS = [
  'number',
  'title',
  'url',
  'state',
  'isDraft',
  'author',
  'body',
  'headRefName',
  'baseRefName',
  'reviewDecision',
  'statusCheckRollup',
  'additions',
  'deletions',
  'changedFiles'
].join(',')

/** What gh prints when it could not reach GitHub. Signing in again fixes none of these. */
const OFFLINE_MARKERS = [
  'error connecting to',
  'dial tcp',
  'connectex',
  'no such host',
  'i/o timeout',
  'context deadline exceeded',
  'handshake',
  'connection refused',
  'connection reset'
]

/** What gh prints when GitHub answered but would not accept its token. */
const SIGNED_OUT_MARKERS = ['gh auth login', 'bad credentials', 'http 401']

/**
 * @typedef {'missing' | 'signed-out' | 'offline' | 'timeout' | 'rate-limited' | 'no-repos' | 'failed'} ProblemKind
 * @typedef {{ kind: ProblemKind, detail: string }} Problem
 */

/** Thrown when gh could not answer. `problem` is plain data, so it can be sent to the panel. */
export class GhError extends Error {
  /** @param {Problem} problem */
  constructor(problem) {
    super(problem.detail || problem.kind)
    this.name = 'GhError'
    this.problem = problem
  }
}

/**
 * Runs gh with these arguments and returns what it printed.
 *
 * @param {string[]} args
 * @returns {Promise<string>}
 */
export async function gh(args) {
  let result
  try {
    result = await floti.exec('gh', args, { timeoutMs: TIMEOUT_MS })
  } catch (error) {
    // A rejection means gh never ran. `not-found`: it is not on PATH.
    if (error instanceof Error && 'code' in error && error.code === 'not-found') {
      throw new GhError({ kind: 'missing', detail: error.message })
    }
    throw new GhError({ kind: 'failed', detail: error instanceof Error ? error.message : String(error) })
  }
  if (result.timedOut) throw new GhError({ kind: 'timeout', detail: '' })
  if (result.exitCode === 0) return result.stdout
  throw new GhError(classify(result.exitCode, result.stderr))
}

/**
 * Why gh failed, from its exit code and what it wrote to stderr.
 *
 * @param {number | null} exitCode
 * @param {string} stderr
 * @returns {Problem}
 */
function classify(exitCode, stderr) {
  const said = stderr.toLowerCase()
  const detail = stderr.trim().split('\n')[0] ?? ''
  // Connection first: a dropped connection is never fixed by `gh auth login`,
  // so it must not be reported as a sign-in problem.
  if (OFFLINE_MARKERS.some((marker) => said.includes(marker))) return { kind: 'offline', detail }
  // gh exits with 4 when a command needs a sign-in it does not have.
  if (exitCode === 4 || SIGNED_OUT_MARKERS.some((marker) => said.includes(marker))) {
    return { kind: 'signed-out', detail }
  }
  if (said.includes('rate limit')) return { kind: 'rate-limited', detail }
  return { kind: 'failed', detail: detail || `gh exited with code ${String(exitCode)}` }
}

/**
 * @param {string} stdout
 * @returns {any}
 */
function parse(stdout) {
  try {
    return JSON.parse(stdout)
  } catch {
    throw new GhError({ kind: 'failed', detail: 'gh printed something that is not JSON' })
  }
}

/**
 * @typedef {object} Settings
 * @property {'involves' | 'author' | 'review-requested' | 'all'} scope
 * @property {string[]} repos  owner/name
 * @property {number} interval  minutes between checks
 * @property {string} reviewPrompt
 */

/** @type {Settings['scope'][]} */
const SCOPES = ['involves', 'author', 'review-requested', 'all']

/**
 * The values `floti.settings.get()` returns, read into the shape the code uses.
 * A setting the user has not changed reads as its default, or null.
 *
 * @param {Record<string, string | number | boolean | null>} values
 * @returns {Settings}
 */
export function readSettings(values) {
  const repos = typeof values.repos === 'string' ? values.repos.split(/[\s,]+/).filter((repo) => repo !== '') : []
  const prompt = typeof values.reviewPrompt === 'string' ? values.reviewPrompt.trim() : ''
  return {
    scope: SCOPES.find((scope) => scope === values.scope) ?? 'involves',
    repos,
    interval: typeof values.interval === 'number' && values.interval >= 1 ? values.interval : 5,
    reviewPrompt: prompt === '' ? '/code-review {url}' : prompt
  }
}

/**
 * @typedef {object} PullRequest  one row of `gh search prs --json`
 * @property {number} number
 * @property {string} title
 * @property {string} url
 * @property {{ nameWithOwner: string }} repository
 * @property {{ login: string }} author
 * @property {boolean} isDraft
 * @property {string} updatedAt  ISO 8601
 */

/**
 * The open pull requests the settings ask for, most recently updated first.
 *
 * `gh search prs` searches every repository you can see without a checkout,
 * which matters: a plugin's programs run in the plugin's own folder. Every
 * value goes in as `--flag=value`, so a repository name typed into Settings
 * can never be read as a flag.
 *
 * @param {Settings} settings
 * @returns {Promise<PullRequest[]>}
 */
export async function listPullRequests(settings) {
  if (settings.scope === 'all' && settings.repos.length === 0) {
    throw new GhError({ kind: 'no-repos', detail: '' })
  }
  const args = ['search', 'prs', '--state=open', '--sort=updated', `--limit=${String(LIST_LIMIT)}`, `--json=${LIST_FIELDS}`]
  if (settings.scope !== 'all') args.push(`--${settings.scope}=@me`)
  for (const repo of settings.repos) args.push(`--repo=${repo}`)
  return parse(await gh(args))
}

/**
 * @typedef {object} Check  one entry of statusCheckRollup. A check run reports
 *   `status` and `conclusion`; a commit status reports `state` instead.
 * @property {string} [status]
 * @property {string} [conclusion]
 * @property {string} [state]
 */

/**
 * @typedef {object} PullRequestDetail  `gh pr view --json`
 * @property {number} number
 * @property {string} title
 * @property {string} url
 * @property {'OPEN' | 'CLOSED' | 'MERGED'} state
 * @property {boolean} isDraft
 * @property {{ login: string }} author
 * @property {string} body
 * @property {string} headRefName
 * @property {string} baseRefName
 * @property {'APPROVED' | 'CHANGES_REQUESTED' | 'REVIEW_REQUIRED' | ''} reviewDecision
 * @property {Check[]} statusCheckRollup
 * @property {number} additions
 * @property {number} deletions
 * @property {number} changedFiles
 */

/**
 * One pull request, in full.
 *
 * @param {string} repo  owner/name
 * @param {number} number
 * @returns {Promise<PullRequestDetail>}
 */
export async function viewPullRequest(repo, number) {
  return parse(await gh(['pr', 'view', String(number), `--repo=${repo}`, `--json=${VIEW_FIELDS}`]))
}

/**
 * Opens the pull request in the default browser of the plugin's computer,
 * through gh. (floti.open would open it in Floti's Browser tab instead.)
 *
 * @param {string} repo
 * @param {number} number
 */
export async function openInBrowser(repo, number) {
  await gh(['pr', 'view', String(number), `--repo=${repo}`, '--web'])
}

const FAILED = new Set(['FAILURE', 'ERROR', 'TIMED_OUT', 'CANCELLED', 'ACTION_REQUIRED', 'STARTUP_FAILURE', 'STALE'])
const PASSED = new Set(['SUCCESS', 'NEUTRAL', 'SKIPPED'])

/**
 * statusCheckRollup, counted. A check that has not finished, or reports a
 * value this code does not know, counts as pending rather than passed.
 *
 * @param {Check[]} checks
 */
export function countChecks(checks) {
  let failing = 0
  let pending = 0
  for (const check of checks) {
    const verdict = check.status === undefined ? check.state : check.status === 'COMPLETED' ? check.conclusion : 'PENDING'
    if (verdict !== undefined && FAILED.has(verdict)) failing += 1
    else if (verdict === undefined || !PASSED.has(verdict)) pending += 1
  }
  return { total: checks.length, failing, pending }
}

/**
 * What the plugin says about a problem: a heading, one sentence that names
 * the way out, a few words for the status bar, and whether trying again can
 * help. It cannot until gh is installed or a repository is chosen.
 *
 * @param {Problem} problem
 * @returns {{ title: string, text: string, status: string, retry: boolean }}
 */
export function describe(problem) {
  switch (problem.kind) {
    case 'missing':
      return {
        title: 'GitHub CLI not found',
        text: 'Install gh from cli.github.com, then sign out of Windows and back in so Floti sees the new PATH.',
        status: 'gh not found',
        retry: false
      }
    case 'signed-out':
      return {
        title: 'gh is not signed in',
        text: 'Run gh auth login in a terminal, then try again.',
        status: 'gh signed out',
        retry: true
      }
    case 'offline':
      return {
        title: 'Cannot reach GitHub',
        text: 'Check your connection. The list refreshes on its own once GitHub answers.',
        status: 'offline',
        retry: true
      }
    case 'timeout':
      return {
        title: 'GitHub did not answer',
        text: 'gh did not finish within 30 seconds. The next check tries again.',
        status: 'no answer',
        retry: true
      }
    case 'rate-limited':
      return {
        title: 'GitHub rate limit reached',
        text: 'GitHub is refusing requests for now. Check less often in Settings > Plugins > Pull requests.',
        status: 'rate limited',
        retry: true
      }
    case 'no-repos':
      return {
        title: 'No repositories chosen',
        text: 'Every open pull request needs a list of repositories. Add them in Settings > Plugins > Pull requests.',
        status: 'no repositories',
        retry: false
      }
    default:
      return { title: 'gh reported an error', text: problem.detail, status: 'gh error', retry: true }
  }
}

/**
 * A tab title for a pull request. Floti takes up to 120 characters.
 *
 * @param {number} number
 * @param {string} title
 */
export function tabTitle(number, title) {
  const text = `#${String(number)} ${title}`
  return text.length > 120 ? `${text.slice(0, 119)}…` : text
}
```

### What floti.exec does

`floti.exec('gh', args, { timeoutMs })` runs the program the manifest calls `gh`. The background and a page call it the same way:

- **No shell.** The arguments reach gh as an array. Text from Settings is an argument, never a command.
- **On the plugin's computer, in the plugin folder**, with your environment. A plugin cannot point a program at another directory, which is why the plugin uses only commands that need no checkout. See [Limits and caveats](#limits-and-caveats).
- **A non-zero exit is an answer, not an error.** The promise resolves with `{ exitCode, stdout, stderr, timedOut }` whatever gh's exit code is.
- **It rejects only when the program could not run or answered with too much**: `not-found` when gh is not on `PATH` or could not be started, `not-declared` for a name the manifest does not list, `invalid` for arguments that are not strings or for more than 16 MB on either output stream, and `unavailable` when the plugin is being turned off or already has 8 programs running.
- **Timeouts.** `timeoutMs` defaults to 60 seconds and may be at most 10 minutes. When it runs out, Floti stops gh and everything it started and resolves with `timedOut: true` and `exitCode: null`. This plugin allows 30 seconds.

What gh prints comes back to the code that called `floti.exec` and nowhere else. It does not appear in the plugin's log in Settings, so an error the plugin does not recognise is shown as gh's own first line of stderr.

More in [Network, secrets and programs](Plugin-Network-Secrets-and-Programs).

### The two commands

The list is one `gh search prs`:

```
gh search prs --state=open --sort=updated --limit=100 --json=number,title,url,repository,author,isDraft,updatedAt --involves=@me --repo=octo-org/widgets
```

`--involves=@me` becomes `--author=@me` or `--review-requested=@me` depending on **Show**, and is left out for "Every open pull request". There is one `--repo=` for each entry in **Repositories**.

Why search: a plugin cannot see the projects Floti knows about, and its programs run in its own folder, so anything that reads the repository from the current directory is out. `gh pr list -R octo-org/widgets` would work without a checkout too, but it takes one repository per call. `gh search prs` covers every repository you can see, or the ones you name, in one request.

Each value is passed as `--flag=value`, so a repository name typed into Settings can never be read as a flag.

The tab runs:

```
gh pr view 42 --repo=octo-org/widgets --json=number,title,url,state,isDraft,author,body,headRefName,baseRefName,reviewDecision,statusCheckRollup,additions,deletions,changedFiles
```

Run either command in a terminal to see its JSON. `gh search prs --help` and `gh pr view --help` list every field. The ones that need care:

| field | what it holds |
| --- | --- |
| `repository.nameWithOwner` | `octo-org/widgets`. Search results only. |
| `state` | `OPEN`, `CLOSED` or `MERGED` from `gh pr view`. Search results spell it in lower case. |
| `reviewDecision` | `APPROVED`, `CHANGES_REQUESTED`, `REVIEW_REQUIRED`, or an empty string when GitHub has no decision to report. |
| `statusCheckRollup` | One entry per check. A check run has `status` (`COMPLETED` once it has finished) and `conclusion` (`SUCCESS`, `FAILURE`, `SKIPPED` and others). A commit status has `state` instead. |

A trimmed example of what `gh pr view` prints:

```json
{
  "number": 42,
  "title": "Retry uploads that time out",
  "state": "OPEN",
  "isDraft": false,
  "author": { "login": "octocat" },
  "headRefName": "upload-retry",
  "baseRefName": "main",
  "reviewDecision": "REVIEW_REQUIRED",
  "statusCheckRollup": [
    { "__typename": "CheckRun", "name": "build", "status": "COMPLETED", "conclusion": "SUCCESS" },
    { "__typename": "CheckRun", "name": "test", "status": "IN_PROGRESS", "conclusion": "" }
  ]
}
```

### When gh fails

`classify` reads gh's exit code and stderr. These are the cases and what the plugin says:

| what happened | how it shows up | what the plugin says |
| --- | --- | --- |
| gh is not installed | `floti.exec` rejects with `code: 'not-found'` | GitHub CLI not found. Install gh from cli.github.com, then sign out of Windows and back in so Floti sees the new PATH. |
| gh is not signed in | exit code 4, and stderr tells you to run `gh auth login` | gh is not signed in. Run gh auth login in a terminal, then try again. |
| the sign-in was revoked or expired | a non-zero exit with `HTTP 401: Bad credentials` | the same |
| no connection | exit code 1, with `error connecting to api.github.com` or a `dial tcp` line | Cannot reach GitHub. Check your connection. |
| gh took longer than 30 seconds | `timedOut: true` | GitHub did not answer. |
| a rate limit | stderr mentions `rate limit` | GitHub rate limit reached. |
| anything else | any other non-zero exit | gh's first line of stderr, as it wrote it |

Two rules sit behind the table:

- **Offline is checked before signed out.** Signing in again does not fix a dropped connection, so the plugin never tells you to run `gh auth login` when the problem is the network. For the same reason it does not ask `gh auth status` whether you are signed in: with no connection, that command can report a good sign-in as invalid. The failed command's own error is the better evidence.
- **The remedy is a sentence, not an action.** `gh auth login` is interactive and the sign-in is yours. The plugin names the command and leaves it to you.

## Step 5: Share the list with the panel

**`pages/store.js`**

```js
// The latest list, passed between the background and the pages on one
// BroadcastChannel. The background keeps it and sends it; the panel asks for
// it when it opens, and draws each one that arrives.

const channel = new BroadcastChannel('pull-requests')

/**
 * @typedef {object} Snapshot
 * @property {import('./gh.js').PullRequest[]} pulls  the last list gh returned
 * @property {number | null} fetchedAt  when it returned, in ms; null before the first time
 * @property {import('./gh.js').Problem | null} problem  why the latest check failed, if it did
 * @property {boolean} checking  whether a check is running now
 */

/**
 * What a page has before the background answers, and what the background
 * starts from.
 *
 * @type {Snapshot}
 */
export const NO_SNAPSHOT = { pulls: [], fetchedAt: null, problem: null, checking: false }

/**
 * Sends the snapshot to the pages that are open. It travels in the message
 * itself: the background has no storage a page could read it from.
 *
 * @param {Snapshot} snapshot
 */
export function publishSnapshot(snapshot) {
  channel.postMessage({ type: 'snapshot', snapshot })
}

/** @param {(snapshot: Snapshot) => void} listener */
export function onSnapshot(listener) {
  channel.addEventListener('message', (event) => {
    if (event.data.type === 'snapshot') listener(event.data.snapshot)
  })
}

/** Asks the background for the snapshot it has, for a page that has just opened. */
export function requestSnapshot() {
  channel.postMessage({ type: 'send-snapshot' })
}

/** @param {() => void} listener */
export function onSnapshotRequest(listener) {
  channel.addEventListener('message', (event) => {
    if (event.data.type === 'send-snapshot') listener()
  })
}

/** Asks the background to check now. */
export function requestCheck() {
  channel.postMessage({ type: 'check' })
}

/** @param {() => void} listener */
export function onCheckRequest(listener) {
  channel.addEventListener('message', (event) => {
    if (event.data.type === 'check') listener()
  })
}
```

The background and the panel talk over one `BroadcastChannel`, named `pull-requests`. The background sends a snapshot when a check starts and again when it ends. A panel asks for one as it opens, so a panel opened between checks draws the list at once rather than waiting for the next check. Floti relays the channel through its host, so the panel's messages reach the background, and the background's reach the panel, wherever the panel is drawn.

Put the data in the message rather than sending a "changed, go and read it" signal. A version 2 background has no `localStorage` or IndexedDB, so the snapshot lives in the background's memory and in the messages it sends, and nowhere a page could read it. When the background starts again, after a reload or a restart, it starts from an empty snapshot and checks at once.

A message carries plain data: objects, arrays, strings, numbers, booleans and `null`. gh's JSON is already that. A class instance such as a `GhError` cannot be sent, which is why the snapshot holds the error's `problem` rather than the error.

## Step 6: The background

**`background/main.js`**

```js
import { describe, GhError, LIST_LIMIT, listPullRequests, readSettings } from '../pages/gh.js'
import { NO_SNAPSHOT, onCheckRequest, onSnapshotRequest, publishSnapshot } from '../pages/store.js'

// The background module. Floti's host runs it while the plugin is on,
// whether or not its panel is open. It is the one place the list is fetched:
// it checks on the interval from Settings, keeps the rail badge and the status
// bar item current, and sends what it found to the panel. It has no window and
// no localStorage, so the latest list lives in `snapshot` and nowhere else.

/** What the status bar item counts, by the Show setting, for its tooltip. */
const COUNTED = {
  involves: 'Open pull requests involving you',
  author: 'Open pull requests you opened',
  'review-requested': 'Open pull requests waiting for your review',
  all: 'Every open pull request in your repositories'
}

let snapshot = NO_SNAPSHOT
let timer = 0
let again = false

async function check() {
  if (snapshot.checking) {
    // A refresh or a settings change arrived mid-check: run once more after it.
    again = true
    return
  }
  clearTimeout(timer)
  snapshot = { ...snapshot, checking: true }
  publishSnapshot(snapshot)
  let minutes = 5
  try {
    const settings = readSettings(await floti.settings.get())
    minutes = settings.interval
    await update(settings)
  } finally {
    snapshot = { ...snapshot, checking: false }
    timer = setTimeout(() => void check(), minutes * 60_000)
    if (again) {
      again = false
      void check()
    } else {
      publishSnapshot(snapshot)
    }
  }
}

/** @param {import('../pages/gh.js').Settings} settings */
async function update(settings) {
  try {
    const pulls = await listPullRequests(settings)
    snapshot = { ...snapshot, pulls, fetchedAt: Date.now(), problem: null }
    const count = `${String(pulls.length)}${pulls.length === LIST_LIMIT ? '+' : ''}`
    await floti.badge.set(pulls.length)
    await floti.status.set({
      text: `${count} ${pulls.length === 1 ? 'pull request' : 'pull requests'}`,
      tone: pulls.length > 0 ? 'accent' : 'neutral',
      tooltip: COUNTED[settings.scope]
    })
  } catch (error) {
    if (!(error instanceof GhError)) throw error
    // Keep the last list: it is still true about the moment it was fetched,
    // and the panel says how old it is.
    snapshot = { ...snapshot, problem: error.problem }
    const { status, text } = describe(error.problem)
    await floti.status.set({ text: `Pull requests: ${status}`, tone: 'warn', tooltip: text })
  }
}

floti.on('command', ({ id }) => {
  if (id === 'refresh') void check()
})
floti.on('settings', () => void check())
onCheckRequest(() => void check())
// A panel that has just opened asks for the list rather than wait for the next check.
onSnapshotRequest(() => publishSnapshot(snapshot))

void check()
```

- **One check at a time.** `check` never overlaps itself. A refresh or a settings change that arrives during a check runs one more check after it, so the newest settings are always used.
- **The timer is set again after every check**, from **Check every** in Settings, so a change to the interval applies at once.
- **The panel hears each check twice**: as it starts, with `checking: true`, which the panel shows as "Checking…", and as it ends, with the result.
- **A failed check keeps the last list.** A list from ten minutes ago is still true about ten minutes ago, and the panel says how old it is. The status bar item turns into a warning with the reason in its tooltip, and the badge keeps the last count.
- `floti.badge.set(0)` removes the badge, and Floti draws a count over 99 as 99+. Pressing the status bar item opens the plugin's rail panel. Its tooltip says what is counted, from **Show**.
- **What the module has.** The host runs it in an isolate with `floti`, `BroadcastChannel`, timers and the language's own globals. It has no DOM, `window` or `localStorage`, so it calls `setTimeout` rather than `window.setTimeout`, and keeps the latest list in a variable. The calls that need a window, such as `floti.tabs.open`, reject here; opening a tab is the panel's job.
- **An error the code does not expect**, such as a bug in it, is written to the plugin's log in Settings, and the timer is still set for the next check.
- The badge and the status bar item belong to the plugin, not to the background. If the background crashes, Floti removes both rather than keep showing what stopped code said, and Settings > Plugins says it stopped, with **Reload**.

How the background relates to the other surfaces: [Surfaces](Plugin-Surfaces).

## Step 7: The panel

First, the helpers the panel and the tab share:

**`pages/dom.js`**

```js
// Small DOM helpers the panel and the tab share. Text always goes in through
// textContent, never innerHTML: titles and descriptions are written by anyone
// who can open a pull request.

/**
 * @param {string} tag
 * @param {string} [className]
 * @param {string} [text]
 * @returns {HTMLElement}
 */
export function el(tag, className = '', text = '') {
  const node = document.createElement(tag)
  if (className !== '') node.className = className
  if (text !== '') node.textContent = text
  return node
}

/**
 * A mark in one of Floti's tones: `helm-state`, `helm-chip` or `helm-dot`.
 *
 * @param {string} className
 * @param {string} text
 * @param {'' | 'accent' | 'success' | 'warn' | 'danger'} tone
 */
export function mark(className, text, tone) {
  const node = el('span', className, text)
  if (tone !== '') node.dataset.tone = tone
  return node
}

/**
 * @param {string} label
 * @param {() => unknown} onClick
 * @param {'' | 'primary' | 'ghost'} [variant]
 */
export function button(label, onClick, variant = '') {
  const node = document.createElement('button')
  node.type = 'button'
  node.className = 'helm-button'
  if (variant !== '') node.dataset.variant = variant
  node.textContent = label
  node.addEventListener('click', () => void onClick())
  return node
}

/**
 * Floti's empty state: what is missing, one sentence, and the way on.
 *
 * @param {string} title
 * @param {string} text
 * @param {HTMLElement[]} actions
 */
export function empty(title, text, ...actions) {
  const box = el('div', 'helm-empty')
  box.append(el('p', 'helm-empty-title', title), el('p', 'helm-empty-text', text))
  if (actions.length > 0) {
    const row = el('div', 'helm-empty-actions')
    row.append(...actions)
    box.append(row)
  }
  return box
}

/**
 * "5 min ago", from a time in ms.
 *
 * @param {number} at
 */
export function ago(at) {
  const minutes = Math.round((Date.now() - at) / 60_000)
  if (minutes < 1) return 'just now'
  if (minutes < 60) return `${String(minutes)} min ago`
  const hours = Math.round(minutes / 60)
  if (hours < 24) return `${String(hours)} h ago`
  const days = Math.round(hours / 24)
  return `${String(days)} ${days === 1 ? 'day' : 'days'} ago`
}
```

Everything in a pull request, its title, description and branch names, is written by whoever opened it. These helpers only ever set `textContent`, so none of it can become markup or script.

**`pages/panel.html`**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Pull requests</title>
    <link rel="stylesheet" href="style.css" />
    <script type="module" src="panel.js"></script>
  </head>
  <body></body>
</html>
```

**`pages/panel.js`**

```js
import { ago, button, el, empty, mark } from './dom.js'
import { describe, LIST_LIMIT, tabTitle } from './gh.js'
import { NO_SNAPSHOT, onSnapshot, requestCheck, requestSnapshot } from './store.js'

// The sidebar panel. It draws what the background last sent and asks it to
// check again; it never runs gh itself. Floti draws the header above it, with
// the Refresh action from the manifest.

const root = document.body.appendChild(el('main', 'panel'))
let snapshot = NO_SNAPSHOT

function render() {
  const { pulls, fetchedAt, problem } = snapshot
  /** @type {HTMLElement[]} */
  const parts = []
  if (problem !== null) {
    const { title, text, retry } = describe(problem)
    if (pulls.length > 0) parts.push(notice(title, text))
    else parts.push(retry ? empty(title, text, button('Try again', refresh)) : empty(title, text))
  }
  if (fetchedAt === null) {
    if (problem === null) parts.push(el('p', 'helm-meta pad', 'Asking gh for your pull requests…'))
  } else if (pulls.length > 0) {
    const list = el('ul', 'helm-list')
    list.append(...pulls.map(row))
    parts.push(list)
  } else if (problem === null) {
    parts.push(empty('No open pull requests', 'Nothing matches what Settings > Plugins > Pull requests asks for.'))
  }
  if (fetchedAt !== null) parts.push(footer(fetchedAt, pulls.length))
  root.replaceChildren(...parts)
}

/** @param {import('./gh.js').PullRequest} pull */
function row(pull) {
  const repo = pull.repository.nameWithOwner
  const details = [`${repo} #${String(pull.number)}`, pull.author.login, ago(Date.parse(pull.updatedAt))]
  if (pull.isDraft) details.push('draft')

  const text = el('span', 'grow')
  text.append(el('span', 'line', pull.title), el('span', 'helm-meta line', details.join(' · ')))
  const open = el('button', 'helm-row pull')
  open.setAttribute('type', 'button')
  open.title = pull.title
  open.append(mark('helm-dot', '', pull.isDraft ? '' : 'accent'), text)
  open.addEventListener('click', () => {
    void floti.tabs.open('pr', { repo, number: pull.number }, { title: tabTitle(pull.number, pull.title) })
  })

  const item = el('li')
  item.append(open)
  return item
}

/**
 * A problem shown above a list that is still worth reading.
 *
 * @param {string} title
 * @param {string} text
 */
function notice(title, text) {
  const head = el('p', 'notice-title')
  head.append(mark('helm-dot', '', 'warn'), el('span', '', title))
  const box = el('div', 'notice')
  box.append(head, el('p', 'helm-meta', text))
  return box
}

/**
 * @param {number} fetchedAt
 * @param {number} count
 */
function footer(fetchedAt, count) {
  const when = snapshot.checking ? 'Checking…' : `Updated ${ago(fetchedAt)}`
  const cap = count === LIST_LIMIT ? ` · the ${String(LIST_LIMIT)} most recently updated` : ''
  return el('p', 'helm-meta pad footer', when + cap)
}

function refresh() {
  // Says so at once; the background's next snapshot confirms it.
  snapshot = { ...snapshot, checking: true }
  requestCheck()
  render()
}

floti.on('action', ({ id }) => {
  if (id === 'refresh') refresh()
})
onSnapshot((next) => {
  snapshot = next
  render()
})
// The background has the latest list: ask for it rather than wait for the next check.
requestSnapshot()
// Keeps "Updated 5 min ago" and each row's age true while the panel is open.
window.setInterval(render, 60_000)
render()
```

- The page has no markup of its own. `panel.js` builds a `<main>` and redraws it from the latest snapshot.
- As it opens, the panel asks the background for the snapshot it has. Until one arrives with a list, it says "Asking gh for your pull requests…".
- **Refresh** in the panel header arrives through `floti.on('action', ...)`. The panel asks the background to check and shows "Checking…" in its footer at once. The background's snapshots confirm it, then bring the new list.
- When a check fails with no list to show, the panel shows the problem with **Try again**. When there is a list, it shows the problem above the list. There is no **Try again** when gh is missing or no repositories are chosen, because trying again cannot help until gh is installed or the setting changes.
- A row opens the `pr` tab with `{ repo, number }`. The parameters are the tab's identity: opening the same pull request again brings its tab forward instead of opening a second one, and Floti reopens the tab on the same pull request after a restart. A tab title is at most 120 characters, which `tabTitle` keeps to.
- The footer says when the list was fetched, and the redraw once a minute keeps that true.

## Step 8: The pull request tab

**`pages/pr.html`**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Pull request</title>
    <link rel="stylesheet" href="style.css" />
    <script type="module" src="pr.js"></script>
  </head>
  <body></body>
</html>
```

**`pages/pr.js`**

```js
import { button, el, empty, mark } from './dom.js'
import { countChecks, describe, GhError, openInBrowser, readSettings, tabTitle, viewPullRequest } from './gh.js'

// One pull request, in a tab. The tab's parameters say which one, and Floti
// keeps them with the tab, so it reopens on the same pull request.

const repo = String(floti.context.params.repo ?? '')
const number = Number(floti.context.params.number)
const root = document.body.appendChild(el('main', 'page'))
/** Where the buttons report what they did. */
const note = el('p', 'helm-meta')

async function load() {
  if (!/^[\w.-]+\/[\w.-]+$/.test(repo) || !Number.isInteger(number)) {
    root.replaceChildren(empty('Not a pull request', 'This tab was opened without a repository and a number.'))
    return
  }
  root.replaceChildren(el('p', 'helm-meta', 'Loading…'))
  try {
    const pull = await viewPullRequest(repo, number)
    floti.surface.setTitle(tabTitle(pull.number, pull.title))
    render(pull)
  } catch (error) {
    if (!(error instanceof GhError)) throw error
    const { title, text, retry } = describe(error.problem)
    root.replaceChildren(retry ? empty(title, text, button('Try again', load)) : empty(title, text))
  }
}

/** @param {import('./gh.js').PullRequestDetail} pull */
function render(pull) {
  const facts = el('div', 'row')
  facts.append(stateMark(pull), checksMark(pull.statusCheckRollup))
  const review = reviewMark(pull.reviewDecision)
  if (review !== null) facts.append(review)

  const actions = el('div', 'row')
  actions.append(
    button('Open on GitHub', () => openOnGitHub(pull.url), 'primary'),
    button('Copy review prompt', async () => {
      const { reviewPrompt } = readSettings(await floti.settings.get())
      await copy(reviewPrompt.replaceAll('{url}', pull.url), 'Copied. Paste it into a Claude Code session.')
    }),
    button('Copy checkout command', () =>
      copy(`gh pr checkout ${String(number)} --repo ${repo}`, `Copied. Run it in a terminal, in your clone of ${repo}.`)
    ),
    button('Refresh', load, 'ghost')
  )

  const changes = `+${String(pull.additions)} -${String(pull.deletions)} in ${plural(pull.changedFiles, 'file')}`
  note.textContent = ''
  root.replaceChildren(
    el('p', 'helm-meta helm-mono', `${repo} #${String(pull.number)}`),
    el('h1', '', pull.title),
    facts,
    el('p', 'helm-meta', `${pull.author.login} · ${pull.headRefName} into ${pull.baseRefName} · ${changes}`),
    actions,
    note,
    el('hr', 'helm-rule'),
    el('p', 'helm-caps', 'Description'),
    // Plain text, not rendered markdown: anyone can write a description, and
    // text set through textContent cannot run.
    pull.body.trim() === '' ? el('p', 'helm-meta', 'No description provided.') : el('div', 'body', pull.body)
  )
}

/** @param {import('./gh.js').PullRequestDetail} pull */
function stateMark(pull) {
  if (pull.state === 'MERGED') return mark('helm-state', 'Merged', 'accent')
  if (pull.state === 'CLOSED') return mark('helm-state', 'Closed', 'danger')
  return pull.isDraft ? mark('helm-state', 'Draft', '') : mark('helm-state', 'Open', 'success')
}

/** @param {import('./gh.js').Check[]} rollup */
function checksMark(rollup) {
  const { total, failing, pending } = countChecks(rollup)
  if (total === 0) return mark('helm-chip', 'No checks', '')
  if (failing > 0) return mark('helm-chip', `${String(failing)} of ${plural(total, 'check')} failing`, 'danger')
  if (pending > 0) return mark('helm-chip', `${String(pending)} of ${plural(total, 'check')} pending`, 'warn')
  return mark('helm-chip', `${plural(total, 'check')} passed`, 'success')
}

/** @param {import('./gh.js').PullRequestDetail['reviewDecision']} decision */
function reviewMark(decision) {
  if (decision === 'APPROVED') return mark('helm-chip', 'Approved', 'success')
  if (decision === 'CHANGES_REQUESTED') return mark('helm-chip', 'Changes requested', 'danger')
  if (decision === 'REVIEW_REQUIRED') return mark('helm-chip', 'Review required', 'warn')
  return null
}

/**
 * gh opens the pull request in the default browser of the computer it runs
 * on, which is the plugin's. A tab drawn in Floti on another computer opens
 * it in Floti's Browser tab instead, on the screen in front of you.
 *
 * @param {string} url
 */
async function openOnGitHub(url) {
  try {
    if (floti.onHostComputer) {
      await openInBrowser(repo, number)
      note.textContent = 'Opened in your browser.'
    } else {
      await floti.open(url)
      note.textContent = 'Opened in the Browser tab.'
    }
  } catch (error) {
    note.textContent =
      error instanceof GhError
        ? describe(error.problem).text
        : `Could not open it: ${error instanceof Error ? error.message : String(error)}`
  }
}

/**
 * Writing text to the clipboard is the one browser permission a plugin page has.
 *
 * @param {string} text
 * @param {string} done
 */
async function copy(text, done) {
  try {
    await navigator.clipboard.writeText(text)
    note.textContent = done
  } catch (error) {
    note.textContent = `Could not copy: ${error instanceof Error ? error.message : String(error)}`
  }
}

/**
 * @param {number} count
 * @param {string} word
 */
function plural(count, word) {
  return `${String(count)} ${count === 1 ? word : `${word}s`}`
}

void load()
```

- `floti.context.params` holds what the panel passed. The tab checks it before running gh with it.
- `floti.surface.setTitle` replaces the manifest's "Pull request" in the tab strip.
- The checks mark reports failing checks first, then pending, then passed. A check that has not finished, or reports a value the code does not know, counts as pending, never as passed.

### Why the description is plain text

A plugin page cannot load remote scripts, so rendering markdown means bundling a markdown library and a sanitiser into the plugin for text anyone can write. Plain text in a `white-space: pre-wrap` box is safe by construction, and markdown is written to be readable as text. Rendered markdown would also lose its images: a plugin page loads images only from its own origin and `data:` or `blob:` URLs.

If you want rendered markdown anyway, bundle a renderer and a sanitiser into the plugin's own files with a build step, as the React setup in [Styling and React](Plugin-Styling-and-React) does, and put only the sanitiser's output into `innerHTML`.

### The buttons

- **Open on GitHub** runs `gh pr view 42 --repo=octo-org/widgets --web`, which opens your default browser. gh runs on the plugin's computer, so when the tab is drawn in Floti on another computer (`floti.onHostComputer` is false), the tab calls [`floti.open`](Plugin-Bridge-API#open) with the pull request's `https` address instead, and Floti opens it in the Browser tab on the screen you are using. A plugin page cannot open windows or leave its own origin, and `floti.open` works only from a click, so the tab calls it from the button's handler.
- **Copy review prompt** copies the **Review prompt** setting with `{url}` replaced, by default `/code-review https://github.com/octo-org/widgets/pull/42`. Paste it into a Claude Code session in that repository. A plugin cannot type into a running session or read one, so the paste is yours. If your sessions use a different review command, change the setting.
- **Copy checkout command** copies `gh pr checkout 42 --repo octo-org/widgets` for you to run in a terminal in your clone. The plugin cannot run it; see [Limits and caveats](#limits-and-caveats).

Writing text to the clipboard is the one browser permission a plugin page has. It works from a click; the tab shows what happened under the buttons.

## Step 9: Styling

**`pages/style.css`**

```css
/*
 * Layout only. Colours, type, buttons, rows and marks are Floti's: its
 * primitives stylesheet is on the page before this one, and the theme is on
 * <html> as --helm-* variables that change when the user changes theme.
 */

p,
h1 {
  margin: 0;
}

/* The panel */

.panel {
  display: flex;
  flex-direction: column;
  min-height: 100%;
}

.pad {
  padding: 8px 12px;
}

.footer {
  margin-top: auto;
}

/* A two-line row: the dot keeps to the title's line, as Floti's own rows do. */
.pull {
  align-items: flex-start;
}

.pull > .helm-dot {
  margin-top: calc((1lh - 6px) / 2);
}

.grow {
  display: flex;
  flex: 1;
  flex-direction: column;
  min-width: 0;
}

.line {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.notice {
  display: flex;
  flex-direction: column;
  gap: 2px;
  margin: 8px 8px 0;
  padding: 8px 10px;
  border: 1px solid var(--helm-border);
  border-radius: var(--helm-radius);
}

.notice-title {
  display: flex;
  gap: 8px;
  align-items: center;
  font-weight: 500;
}

/* The tab */

.page {
  display: flex;
  flex-direction: column;
  gap: 12px;
  max-width: 760px;
  padding: 20px 24px;
}

h1 {
  font-size: 17px;
  font-weight: 500;
}

.row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  align-items: center;
}

.body {
  padding: 10px 12px;
  border: 1px solid var(--helm-border);
  border-radius: var(--helm-radius);
  background: var(--helm-surface-sunken);
  font-family: var(--helm-font-sans);
  line-height: 1.5;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
```

That is all the CSS. Floti injects its primitives stylesheet into every plugin page ahead of the plugin's own, and writes the theme onto `<html>` as `--helm-*` variables, so the plugin follows a light or dark theme, and a theme change, with no reload. What this plugin takes from Floti:

| from Floti | used for |
| --- | --- |
| `helm-list`, `helm-row` | the panel's list and its rows |
| `helm-dot` with `data-tone` | the mark on each row and on the notice |
| `helm-meta` | second lines, the footer, the notes under the buttons |
| `helm-state` | Open, Draft, Merged or Closed: the single word that is a pull request's status |
| `helm-chip` with `data-tone` | the checks and the review decision |
| `helm-button` with `data-variant="primary"` or `"ghost"` | the tab's buttons |
| `helm-empty` and its parts | every empty and error state |
| `helm-rule`, `helm-caps`, `helm-mono` | the divider, the Description label, the repository line |
| `--helm-border`, `--helm-radius`, `--helm-surface-sunken`, `--helm-font-sans` | the description box and the notice |

Floti's primitives are in a CSS layer, so any rule in `style.css` wins over them. More in [Styling and React](Plugin-Styling-and-React).

## Step 10: Load it and check it

1. In Floti, open **Settings > Plugins** and press **Add folder**. Pick `C:\Users\you\floti-plugins\pull-requests`.
2. The icon appears on the rail. After the first check it carries a badge, and the status bar says how many pull requests there are.
3. Open **Settings > Plugins > Pull requests** to choose what to show, which repositories, how often to check, and the review prompt.

Saving a file under `pages\` or `background\` reloads the plugin a moment later.

To check the folder the way Floti checks it on loading, without Floti, run the SDK's validator:

```
cd C:\Users\you\floti-plugins\pull-requests
npx @floti-dev/plugin-sdk validate
```

It prints `Pull requests (pull-requests): Floti would load it.`, or every problem it found.

### Optional: type-check it

The JSDoc comments give TypeScript enough to check the plugin against the SDK's types, still with no build. The pages and the background are checked apart, because each has a `floti` of its own: a page's is `window.floti`, and the background's lacks what needs a window. Add `jsconfig.json` to the plugin folder for the pages:

**`jsconfig.json`**

```json
{
  "compilerOptions": {
    "checkJs": true,
    "strict": true,
    "noEmit": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": ["ES2023", "DOM", "DOM.Iterable"],
    "types": ["@floti-dev/plugin-sdk/global"]
  },
  "include": ["pages/**/*.js"]
}
```

and one in `background\` for the background. Its `lib` has no DOM, so a `window` or `localStorage` the background does not have is an error:

**`background/jsconfig.json`**

```json
{
  "compilerOptions": {
    "checkJs": true,
    "strict": true,
    "noEmit": true,
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "lib": ["ES2023", "WebWorker"],
    "types": ["@floti-dev/plugin-sdk/background"]
  },
  "include": ["*.js"]
}
```

Then install TypeScript and the SDK, and run both:

```
npm init -y
npm install --save-dev typescript @floti-dev/plugin-sdk
npx tsc -p jsconfig.json
npx tsc -p background/jsconfig.json
```

No output means no errors. It catches the mistakes that are easy to make against the bridge, such as passing a number where `floti.exec` takes strings, or listening for the panel's `action` event in the background. Floti never watches `node_modules`, so installing does not reload the plugin. With the SDK installed, `"$schema": "./node_modules/@floti-dev/plugin-sdk/helm-plugin.schema.json"` at the top of `helm-plugin.json` gives your editor completion for the manifest too.

If something does not appear where you expect it, see [Debugging](Plugin-Debugging).

## Limits and caveats

- **No checkout, and nothing else that runs in your repositories.** A program runs in the plugin folder, and a plugin cannot see which folders Floti knows as projects. So the plugin cannot run `gh pr checkout`, or any command that needs a working tree; it copies the command for you to run.
- **It does not start the review session.** A plugin can ask Floti to start a session with a first message ([Plugin sessions](Plugin-Sessions)), but it must name the folder, and this plugin does not know where your clone is. Once a session is running, a plugin cannot type into it or read it; a session can only call the [tools](Plugin-Tools-for-Sessions) a plugin offers. The review prompt is a paste for those reasons.
- **No notifications.** A plugin cannot post them. The badge and the status bar item are how it gets your attention.
- **Rate limits.** `gh search prs` uses GitHub's search API, which allows a signed-in user about 30 requests a minute, and each check is one request. The default of one check every 5 minutes is far below that. Each tab you open or refresh is one `gh pr view`, which counts against GitHub's general API limit. If you hit a limit, the plugin says so and the next check tries again.
- **Polling costs something.** Every check starts a gh process and makes a network round trip, whether or not the panel is open, and while Floti's host runs, whether or not a Floti window is. That is the price of a live badge. If you do not need one, raise **Check every**, or turn the plugin off in Settings > Plugins.
- **100 at most.** A check lists up to 100 pull requests, most recently updated first, and the panel's footer says so when the list is full.

## Where to go next

- [Bridge API](Plugin-Bridge-API): every `floti.*` call and event.
- [Surfaces](Plugin-Surfaces): rail, panels, tabs, the background, commands, the status bar and badges.
- [Network, secrets and programs](Plugin-Network-Secrets-and-Programs): `floti.fetch`, stored secrets, `floti.exec` and services.
- [Plugins overview](Plugins-Overview) and [Extending Floti](Extending-Floti): what else a plugin can be.
