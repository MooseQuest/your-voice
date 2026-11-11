---
name: paste-out
description: "Write paste-ready content to a file so the person can click the path and copy it cleanly, instead of selecting it out of chat. Use every time output is meant to be pasted somewhere else: chat messages, emails, ticket or issue bodies, pull request descriptions, queries, config stanzas, commit messages, wiki content, review comments, prompts."
argument-hint: "[slug] <what the content is for>"
---

# Paste out

Chat output is hard to copy. Markdown renders, indentation shifts, and selecting a long block in
a terminal is fiddly. When content is destined for somewhere else, write it to a file and hand
over the path.

## When this applies

**Use it whenever the person is the transport.** If the destination is a system the agent cannot
write to, or the message has to be sent as them, it goes in a file.

**Do not use it when a write path exists.** If the content can be delivered directly, through an
API or by editing a file in the repo, do that instead. Making someone copy something the agent
could have written is worse, not better.

**Do not use it for explanation.** Findings, analysis and answers belong in the reply. This is
only for content that will be moved somewhere else verbatim.

## The one rule that matters

**The file contains only what gets pasted. Nothing else.**

No title, no heading, no "here is the draft", no code fences, no separators, no trailing notes,
no commentary. The person opens the file, selects all, copies, and pastes, with nothing to trim.

Anything you want to say *about* the content goes in the reply, never in the file.

## Format for the destination, not for Markdown

Markdown that renders correctly in chat pastes as literal punctuation elsewhere.

| Destination | Write it as |
|---|---|
| Chat | Plain text. Many chat tools use single asterisks for bold, so `**bold**` pastes as visible asterisks. Prefer no markup. No tables. |
| Email | Plain prose. No Markdown. |
| Ticket or issue | Plain text, or that system's markup if you know it. Not Markdown by default. |
| Pull or merge request | Markdown is correct here. |
| Wiki | The wiki's own syntax. |
| Code, queries, config | The bare snippet, no fences and no language tag. |

When in doubt, plain text beats Markdown. A stray asterisk is more embarrassing in a message to
a colleague than a missing bold.

## Commands they will run

Copying a command out of a terminal breaks it: a long line soft-wraps, and the terminal copies
each wrap as a real newline.

1. **Put it on the clipboard** after writing the file, and say so.
2. **Keep every line under 80 characters.** Break at argument boundaries. Put long values in a
   variable on its own line first.
3. **Offer a no-paste form** for a remote host, such as piping the file over SSH. Say that it
   runs non-interactively, so anything needing a prompt stays a paste.
4. **Use a `.sh` extension** so the type is obvious.

## Destination

Write to one folder and keep everything there, so the person always knows where to look. The
folder is:

```
/tmp/paste-out/<slug>.md
```

Use `.txt` instead of `.md` when the content is plain text and a `.md` extension would imply
markup that is not there. A chat message is the common case.

**This folder is not configurable, and nothing reads a setting for it.** It is this line of this
file. To use a different folder, edit the path above; this file is the one place that defines it,
and the `voice` and `voice-proofread` skills and the writer agent all cite it here rather than
restating it. If you edit it, nothing warns the three of them, so grep the repository for
`paste-out/` and check they still point at the right place.

Some people want drafts to queue up where a local review tool watches, rather than sit in scratch
space. Point the path above at that folder. It is the same edit, not a separate feature.

## Naming

One file per destination, named with a lowercase slug descriptive enough to tell two apart at a
glance. Two messages to two people are two files, never one file with a separator. If the path
exists and holds different content, add a suffix rather than overwriting something that may not
have been pasted yet.

## What to say in the reply

The path, and one line on what it is. Do not reprint the content you just wrote to the file.
Then put the caveats and the decisions in the reply, and flag anything in the draft that commits
the person to something: an introduction, a deadline, a disclosure.
