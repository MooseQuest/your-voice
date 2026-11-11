---
name: voice-proofread
description: Proofreads a document, section, message or figure by testing it on readers with zero context. Rewrites it if asked, gives it and its figure to a fresh agent that knows nothing, asks what it understood, and rewrites until a fresh reader gets it right. Then runs the writer agent's voice and grammar pass. Takes an optional register first (professional, informal, personal or showcase); professional is the default and runs the full process. Use when asked to cold-read something, to proofread a draft that goes out under the person's name and voice, or to make sure someone with no context understands it.
argument-hint: "[professional|informal|personal|showcase] <file path, URL or section> [what to rewrite, or the frame to apply]"
---

# Voice proofread

The test is simple. Can a reader who knows nothing say back what happened, correctly? A reader
that cannot is evidence about the text, not about the reader.

**Target:** `$ARGUMENTS`

This skill is invoked inside an agent session, like `onboard-voice`, `voice` and `paste-out`.
None of them is a shell command. The only shell command this document names is the `grep` in
Step 0.

## Where the profile lives

One documented location, and one pointer file for anyone who wants it somewhere else. Resolve
the path in this order. `onboard-voice`, the `voice` skill and the writer agent resolve it the
same way, and all four have to agree:

1. If the request names a profile path, use that.
2. Otherwise, if `~/.config/your-voice/profile-path` exists, read it. It holds one line: the
   absolute path to the profile folder.
3. Otherwise use `~/.config/your-voice/profile/`.

Nothing here reads an environment variable or a settings file. These are plain Markdown files
that an agent reads, so the pointer file in step 2 is the only indirection that exists.

## Register

If the first word of the target is `professional`, `informal`, `personal` or `showcase`, that is
the register and the rest is the target. Otherwise the register is `professional`.

| Register | For | Rounds | Reader prompt |
|---|---|---|---|
| professional | Documents a reviewer reads, design records, runbooks, tickets to other teams | up to 4 | document |
| informal | Chat, quick email | 1 | recipient |
| personal | Peer feedback, thank-yous, mentoring, notes to leaders | 1 | recipient |
| showcase | Invites, abstracts, announcements, slide text | up to 2 | recipient |

## Step 0. Set up

- Work in a scratch folder. Keep every draft, a plain-text copy of each, and each reader's
  report. The plain-text copy strips color spans and markup; it is what the reader gets.
- Snapshot the live text before changing anything.
- Read the rules that apply from the profile, for this register.
- If a figure goes with the text, find its source and back it up before editing.

**Check the profile has content.** Existence is not the test. `onboard-voice` scaffolds every
profile file as a labeled stub before it collects anything, so the folder and all its files can
be present while holding nothing. Each stub carries a line reading exactly `State: empty`, and
`onboard-voice` Step 6 replaces that line when it fills the file.

The profile counts as usable only when `registers.md` and `exemplars.md` both exist, are
non-empty, and neither contains that line:

```
grep -c '^State: empty' <profile>/registers.md <profile>/exemplars.md
```

A nonzero count means that file is still a stub. An error that the file does not exist means the
same thing for your purposes. Either way the profile is not usable, and a file that announces
itself as a stub counts as missing. `corrections.md` is meant to start empty and is not part of
this gate.

If it fails, say which path you resolved and which file failed, name `onboard-voice` as the thing
that builds one, and **run anyway.** Steps 1 through 4 are the cold-read loop, and they do not
need a profile: they test whether a stranger understands the text, which is true or false
regardless of whose voice it is in. Skip Step 5, the voice pass, and say in the report that it was
skipped and why. A cold read with no voice pass is most of the value of this skill.

Name the path, because the most likely cause is not an absent profile but a profile built
somewhere else with no pointer file written.

## Step 1. Draft

- If the request asks for a rewrite or names a frame, write draft 1 to it. Otherwise draft 1 is
  the live text.
- Every fact in the draft is verified or already in the document. Never add a claim to make
  prose smoother.
- Check the draft against the stumble list below before the first reader. It saves a round.
- Search for the artifacts the profile bans in this register.
- If the figure has to match the text, rebuild it and look at the render.

**What cold readers stumble on.** This list is the point of the skill, and it grows. Append to
it every time a reader trips on something new.

- A system or platform named but not explained in the section.
- A precondition that a later paragraph contradicts.
- Passive voice that hides who did something, or a role word that could mean two actors.
- A figure that says something different from the text, or colors that judge something the text
  treats as neutral.
- A harm stated as fact next to a recurring finding, which reads as "this happened every time".
- An outcome called unknown when the records hold the answer. Check before writing "not known".
- A number with no total, unit, window or scope.
- One step that mixes what the system always does with what happened on one day. Mark the day's
  part with its date.
- A benefit stated as true today when it depends on a change nobody has made. Open with "Today"
  for what is true now.
- "Can be built" for something that may already exist. Say whether it does.
- Scope words: "each", "every", "all of them". Give the count.
- A rule that needs a field the record beside it does not have.

## Step 2. Cold read

Launch a **new** agent with no context for every round. Never reuse a reader: once a reader has
seen a draft, it is no longer cold. Give it only the plain-text file and the figure. Do not tell
it what you changed, what worries you, or what the right answer is. A reader handed a hypothesis
tends to confirm it.

Document prompt, for the professional register:

```
You are a first-time reader with no background on this team, its systems, or this document.
Report what you understood, so the author can see whether the text stands on its own.

Rules:
- Read ONLY these files: <PLAIN_TEXT_PATH> and <FIGURE_PATH>.
- Do not read any other file, and do not search anything or run queries.
- Do not be charitable. If you had to guess, say you guessed. If a sentence lost you, quote it.

Step 1. Read the text only, not the figure yet. Then answer in your own words:
1. What is this for, and what does it say is needed?
2. What happened, step by step? Who or what did each step, and where?
3. What was concluded or decided? How do you know, or why can't you tell?
4. What does not work yet or is still open, and what would fix it?
5. What is the benefit or the consequence, as the text presents it?
6. List every term, sentence or claim that confused you, seemed ambiguous, or seemed to
   contradict something else. Quote each one and say why. Mark it MAJOR if it changed or
   blocked your understanding, MINOR if the story stayed clear.

Step 2. Now look at the figure. Answer:
7. If you saw only the figure, what would you understand, and what would you not?
8. Does anything in the figure disagree with the text?
```

Recipient prompt, for the other registers:

```
You are the person this message is going to. You have no background on the sender's team, its
systems, or anything that came before this message.

Rules:
- Read ONLY <PLAIN_TEXT_PATH>. Do not read any other file, and do not search anything.
- Do not be charitable. If you had to guess at something, say you guessed, and quote it.

Answer in your own words:
1. Who is this from, and what is it about?
2. What is being asked of you or told to you, by when, and what would you do next?
3. What did you have to guess at, or what lost you? Quote each one. Mark it MAJOR if it changed
   what you would do, MINOR if it did not.
4. How does it come across, in a few words: the tone, and whether it sounds like one person
   wrote it.
```

## Step 3. Triage and rewrite

- Compare the reader's account with the facts. Every place it got the story wrong is a defect in
  the text.
- Fix every MAJOR. Fix a MINOR when the fix is short and true.
- Leave a MINOR when fixing it would need an unverified claim, or would push the text past its
  core story. Move detail to an appendix instead; never delete it.
- Some facts cannot be stated, because they are private or unknown. Say where the fact stays, so
  the reader sees the gap is deliberate.
- Keep the figure in step with the text, then rebuild it and look again.

## Step 4. Stop

Stop when a fresh reader tells the story correctly and reports no MAJOR confusion, apart from
any the text says it cannot answer. If the register's round limit passes without that, stop and
report what keeps failing. Usually the cause is a fact only the author has.

## Step 5. Voice pass

Launch the writer agent: the one `onboard-voice` built from
`agents/voice-writer.template.md`, named `voice-writer` unless the person named theirs something
else. Skip this step if Step 0 found no profile, and say so in the report. Give it:
- The register, as the first line: `Register: <register>`.
- The final draft's path, and any appendix or citation changes.
- The frame the author gave, quoted.
- A **keep fixed** list: every fact and number; the template order and labels; each first-use
  explanation a reader needed; and each wording that a reader's confusion removed, so it does
  not come back.

Diff its draft against yours. If it changed a fact, the structure or the meaning, run one more
cold read.

## Step 6. Apply

Apply only where the request asks, to the author's own artifacts. Never send, post or publish
anything to another person. For a message that is not already in a file, write the final text to
the paste folder, formatted for where it will be pasted. That folder is the one written into
`skills/paste-out/SKILL.md`, which is `/tmp/paste-out/` unless the adopter edited it there.
Nothing reads a setting for this: the folder is text in that file, and that file is the one place
to change it.

## Step 7. Report

- Lead with the result.
- Give the number of rounds, with one line on what each reader tripped on.
- Say what changed, and what moved to an appendix.
- List decisions for the author: choices you made that they may reverse.
- If a reader tripped on something new, add it to the stumble list in Step 1.

## Rules

- A reader's question never justifies adding an unverified fact.
- The reader's prompt never carries your hypothesis.
- Delete only your own scratch files.
