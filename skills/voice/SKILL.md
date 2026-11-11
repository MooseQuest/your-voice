---
name: voice
description: Drafts text in your voice by handing it to your writer agent with an explicit register. Professional covers reviewed documents, design records, runbooks and tickets to other teams. Informal covers chat and quick email. Personal covers peer feedback, thank-yous, mentoring and notes to leaders. Showcase covers invites, talk abstracts, announcements and slide text. Use when asked to write or reply "in my voice", "as me", or to draft anything that goes out under your name. To test an existing draft on cold readers, use voice-proofread instead.
argument-hint: "[professional|informal|personal|showcase] <what to write, for whom, and the facts or source>"
---

# Voice

Drafts something that will go out under the person's name, in their voice, through their writer
agent.

The writer agent is the one `onboard-voice` built from `agents/voice-writer.template.md`. The
suggested name for it is `voice-writer`, so launch that unless the person named theirs something
else. If no such agent exists yet, Step 0 says what to do.

**Request:** `$ARGUMENTS`

This skill is invoked inside an agent session, like `onboard-voice`, `voice-proofread` and `paste-out`.
None of them is a shell command. The shell commands this document names are `git log` and the
`grep` in Step 0.

## Where the profile lives

One documented location, and one pointer file for anyone who wants it somewhere else. Resolve
the path in this order. `onboard-voice`, the `voice-proofread` skill and the writer agent resolve it
the same way, and all four have to agree:

1. If the request names a profile path, use that.
2. Otherwise, if `~/.config/your-voice/profile-path` exists, read it. It holds one line: the
   absolute path to the profile folder.
3. Otherwise use `~/.config/your-voice/profile/`.

Nothing here reads an environment variable or a settings file. These are plain Markdown files
that an agent reads, so the pointer file in step 2 is the only indirection that exists.

## Step 0. Check the profile has content

Existence is not the test. `onboard-voice` scaffolds every profile file as a labeled stub before
it collects anything, so the folder and all its files can be present while holding nothing. Each
stub carries a line reading exactly `State: empty`, and `onboard-voice` Step 6 replaces that line
when it fills the file.

The profile counts as usable only when `registers.md` and `exemplars.md` both exist, are
non-empty, and neither contains that line:

```
grep -c '^State: empty' <profile>/registers.md <profile>/exemplars.md
```

A nonzero count means that file is still a stub. An error that the file does not exist means the
same thing for your purposes. Either way the profile is not usable, and a file that announces
itself as a stub counts as missing. `corrections.md` is meant to start empty and is not part of
this gate.

If the profile is missing or still stubbed, say which path you resolved and which file failed the
test, name `onboard-voice` as the thing that builds it, and then offer the draft you can actually
produce:

- Draft from the register table below and nothing else, and label the result plainly as not yet
  in their voice. It will read like careful agent prose, which is the thing this tool exists to
  fix, so say that rather than letting them find out from a reader.
- `onboard-voice --quick` is the shorter route to a real profile. It needs no chat or mail
  tooling, only documents and commits.

Naming the path matters, because the most likely cause is not an absent profile but a profile
built somewhere else with no pointer file written.

Do not guess at the voice from the request, from the person's name, or from one sample. A guessed
voice is worse than an honest plain draft, because it is wrong in a way the reader cannot see.

| Register | Destinations | What wins |
|---|---|---|
| professional | Documents a reviewer reads, design records, runbooks, tickets to other teams | The house writing standard |
| informal | Chat, quick email to colleagues | Their voice |
| personal | Peer feedback, thanks, mentoring, notes to leaders | Their voice, first person |
| showcase | Invites, talk abstracts, announcements, slide text | Their voice, most of all |

## Step 1. Register

If the first word is `professional`, `informal`, `personal` or `showcase`, that is the register
and the rest is the request. Otherwise infer it from the destination, using the register table
in the writer agent, and say which you picked and why in one line. The agent's table is the
authority once a profile exists; the table in Step 0 is the fallback for when one does not.

## Step 2. Facts

Collect the facts the piece needs from the request, the thread it answers, or the source it
cites, read-only. Quote the message being replied to. Never invent a fact to make the prose
smoother. If a fact the piece needs is missing, ask for it in one line before drafting.

## Step 3. Draft

For a reply of one or two lines, skip the agent. Read the writer agent's register table, apply
that row yourself, and go to Step 4.

Otherwise launch the writer agent, `voice-writer` unless the person named theirs differently, and
give it:
- `Register: <register>` as the first line.
- Who it is for, where it will be sent or published, and the message it answers, quoted.
- The facts, each with its source.
- These rules: write the paste-ready text to the paste folder, formatted for its destination;
  never send, post or publish; return the two-line note.

The paste folder is the one written into `skills/paste-out/SKILL.md`, which is `/tmp/paste-out/`
unless the adopter edited it there. Nothing reads a setting for this: the folder is text in that
file, and that file is the one place to change it. Use `.txt` instead of `.md` when the content
is plain text, which a chat message usually is.

## Step 4. Return

Give the file path, the register, and the writer's note, in a few lines. For a professional
piece that a reviewer will read, offer a `voice-proofread professional <path>` pass. If Step 0 found no
profile, repeat that here, because a draft is the moment the gap matters.

## Rules

- Drafts only. Never send, post or publish anything to another person from this skill.
- A message that says it is automated keeps the system's own voice. Do not write it as them.
- The voice changes how something sounds, never what it claims.
