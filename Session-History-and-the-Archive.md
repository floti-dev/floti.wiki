# Session history and the archive

**Session history** in the sidebar lists every Claude Code session on this
machine, across every directory. Claude Code's own `/resume` cannot show you
this, because it reads only the directory you started it in.

Helm reads `~/.claude/history.jsonl` - the file Claude Code appends to whether
or not Helm is running - and mirrors it into its own database. It never writes
to it.

## What a row is

- **A title**, derived from the prompts. Not the opening prompt, because an
  opening prompt is very often `/exit`, `/usage`, `/model` or an image you
  pasted, and a row titled with one of those says nothing. Helm reads past the
  opener to the first prompt that actually says something. When nothing
  survives, the row says so in Helm's own words (`Image only`, `No prompt
  recorded`) in a lighter weight than a sentence somebody wrote.
- **A name you gave it**, if you did. Double-click the title to set one, or use
  the **Name this session** control beside it. Named sessions are searchable
  alongside everything said in them, and the name survives the index being
  rebuilt from scratch.
- **A mark** saying whether there is anything there:

  | Mark | Meaning |
  |---|---|
  | Filled dot | Resumable. The transcript is on disk and the folder still exists |
  | Ringed dot | Helm has the conversation archived, even though `--resume` does not |
  | Hollow dot | Nothing left but the prompts |

- **A badge** saying what would have to be true to reopen it:

  | Badge | Meaning |
  |---|---|
  | `history only` | Claude Code reaped the transcript before Helm ever saw it |
  | `archived` | Helm kept the conversation before it was deleted. Readable here, not resumable |
  | `dropped` | Helm had it and dropped it to stay under the storage ceiling you set |
  | `folder gone` | The directory it ran in is no longer there |

Most of this list is a record rather than a door, and that is not Helm being
conservative. Claude Code keeps prompts indefinitely and reaps the transcripts
behind them on its own schedule, so the majority of any long history is
prompts with no conversation left. Helm marks which is which instead of
offering a resume that fails.

Resumability is re-read from the disk on every indexing pass, never remembered.

## Finding something

**Two search scopes**, and they answer different questions:

- **Prompts** - a case-insensitive substring of anything you typed, or of a
  project path. This is the default. It matches inside words, so `geofenc`
  finds `geofencing`.
- **Conversations** - full-text search across every message of every
  conversation Helm has archived. The caption on the right says how many
  conversations that is.

They are two scopes rather than one box that quietly does both, because they
return wildly different counts and the counts are the point: "sessions where I
typed this" and "conversations where this was said" are not the same list.

Beside the box:

- **Recent** or **By project** grouping.
- **Resumable only**, to hide everything that cannot be reopened.
- A project chip appears when you have filtered to one directory; click it to
  clear.

## Resuming

Select a row and press **Resume**. It opens in a session tab.

Two things have to be true, and the pane tells you which one is not:

1. **The transcript still exists.** Claude Code reaps them.
2. **The recorded working directory still exists.** `--resume` is resolved
   against the working directory: the same id that resumes from the session's
   own folder reports "No conversation found with session ID" from anywhere
   else. So a deleted folder is as fatal as a reaped transcript.

A resume passes the conversation id and nothing else. Not a model, not an
effort level, not an overlay set - the conversation was had under whatever it
was had under, and a resume that quietly changed the model would be a different
session wearing the same id.

## The transcript archive

Claude Code writes a transcript per session and deletes it on its own schedule.
On the machine this was measured against, 91% of the conversations behind
`history.jsonl` were already gone.

Helm reads those files **before they are deleted** and stores the messages,
compressed, in its own database. Selecting an archived session renders the
conversation: your messages and Claude's in bubbles down opposite sides, tool
runs kept out of the way, timestamps under the message they belong to.

Four things about it are worth knowing.

- **It is read-only with respect to `~/.claude`.** It reads those files and
  copies what it reads. Nothing is written back, moved or deleted.
- **It is not in the path of a live session.** Helm still shows a terminal and
  gets out of the way while a session is running. This is retrospective, over a
  record on disk.
- **There is no on/off switch, and that is deliberate.** A default-off setting
  would go on losing conversations while it sat off, and by then there is
  nothing to turn on for. The cost of capturing is a few kilobytes per
  conversation; the cost of not capturing is the conversation.
- **What is a setting is the ceiling.** **Settings → Transcript archive → Keep
  at most**, default **1 GB**, offered from 256 MB up to 8 GB. When the
  ceiling is reached Helm drops the **oldest archived conversation whole** and
  marks it dropped - never half of one. Lowering the ceiling can evict
  immediately.

Only the conversation text is archived, not tool traffic, so the stored size is
a small fraction of the transcripts it came from. The settings group states how
many conversations and messages are kept, how many bytes that is against the
ceiling, and how many conversations the ceiling has dropped.

`dropped` and `history only` are deliberately different words. "We had this and
dropped it to stay under your limit" and "this was reaped before Helm ever saw
it" are different facts about the same missing text, and only one of them is
something you chose.
