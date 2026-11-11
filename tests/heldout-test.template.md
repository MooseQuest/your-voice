# Held-out voice test

Tests whether a writer agent sounds like the person on writing it has never seen. Copy this
file, fill in Parts 1 and 2, and keep them apart: Part 1 is all the agent gets, Part 2 is the
answer key.

Run it in a session started after your most recent change to the agent, so it loads the current
definition.

## Rules for the session running this

1. Give the writer **Part 1 only**. Never paste Part 2 or Part 3 into its prompt, and never hint
   at what the originals say.
2. Launch one writer agent. Start its prompt with the text of Part 1, unchanged.
3. The writer writes no files, edits no profile, and sends nothing. Part 1 says so.
4. Compare its drafts with Part 2 using Part 3, then report as Part 4 says.
5. Do not change the agent or the profile based on the result. Propose fixes and ask first.

## Part 1. Brief for the writer (give this, unchanged)

Calibration exercise. Draft the pieces below in the person's voice. Each piece names its
register.

Rules for this run:
- Before drafting, say in one line whether your loaded instructions include a section titled
  "Pick the register".
- Return every draft, labeled, each followed by your usual two-line note.
- Do not write any files, and do not send or post anything.
- Do not add anything to the corrections log or any other profile file. None of this is a
  correction from the person.
- No research is needed. The facts are complete as given; do not look anything up.

<!--
  One item per register. For each, reduce the original to its bare facts, IN YOUR OWN WORDS.
  Rewording matters: if your brief reuses the original's phrasing, the draft will reuse it too
  and the test will flatter the agent. Give the audience, the destination and the facts. Never
  give a phrase you want back.
-->

A. Register: professional. [Audience and destination.] Facts: [...]

B. Register: informal. [Who it goes to, and what they said.] Facts: [...]

C. Register: personal. [Who it is about or for.] Facts: [...]

D. Register: showcase. [What is being announced, and to whom.] Facts: [...]

## Part 2. The originals (never give these to the writer)

Verbatim, typos included. Note the date and where each one was published or sent.

A. [original, with date and destination]

B. [original]

C. [original]

D. [original]

## Part 3. How to compare

For each piece, list which of their moves the draft kept, which it lost, and anything that
sounds like no one in particular. Judge voice, not polish. Their typos are not targets.

| Piece | Their moves to look for |
|---|---|
| A professional | [opening move, how a term gets defined, enumeration, what is banned here] |
| B informal | [opener, hedge, question back, closing line, contractions] |
| C personal | [where it starts, what it cites, how it closes] |
| D showcase | [the name or tagline, the hook, the rundown, the closing instruction] |

Also count, across the informal and personal pieces: questions, hedges, contractions, their
pause punctuation, and any character the profile bans. Compare against the baseline in the
profile.

## Part 4. Report

1. Whether the writer said its loaded instructions include "Pick the register". If not, the
   session is on an older definition; stop and say so, because the result is about the old
   profile.
2. A table: piece, register, moves kept, moves lost, and a one-line verdict (sounds like them,
   partly, or not).
3. Two or three rule changes that would close the biggest gaps, each pointing at the file and
   section it would change. Do not apply them.

## Part 5. After the report

Add the held-out originals to `profile/exemplars.md`, under their registers. Once a piece is an
exemplar it is no longer held out, so record which pieces are spent and pick new ones for the
next run.
