# your-voice

Agent tooling that writes in one person's voice, in four registers, from a profile built out of
what that person wrote before they used AI tools.

An agent that drafts under your name has a problem: it writes like an agent. The usual fix is a
style guide, which flattens every register into the same careful prose, so your chat replies
start reading like a design document. This takes a different approach. It derives your voice
from evidence, splits your writing into four registers, and scopes each rule to the register it
was learned in.

The measurement behind it: on one person's corpus, the messages agents drafted under their name
had about a third as many questions, a tenth as many hedges, and none of their humor markers,
compared with the messages they typed.

## Quick use

| I want to | Invoke, in an agent session |
|---|---|
| Build a profile the short way | `onboard-voice --quick` |
| Build a profile from everything, later | `onboard-voice` |
| Draft a message, email, feedback or an invite | `voice <register> <request>` |
| Test a draft on readers who know nothing about it | `voice-proofread <register> <path>` |
| Hand over text to paste somewhere | `paste-out` |
| Answer a one or two line message | Write it yourself, using the register table |

**These are skill names, not shell commands.** You invoke them inside an agent session, however
your runtime invokes a skill, usually by typing `/` and picking the skill from the list. There is
nothing here to run in a terminal, and nothing to install with a package manager. The only shell
commands this project uses are the ones `onboard-voice` runs while collecting evidence, such as
`git log`.

The writer agent those skills launch is the one `onboard-voice` builds from
`agents/voice-writer.template.md`. It is named `voice-writer`, which is the name every skill in
here suggests.

## The four registers

| Register | Destinations | What wins |
|---|---|---|
| professional | Documents a reviewer reads, design records, runbooks, tickets to other teams | Your house writing standard |
| informal | Chat, quick email to colleagues | Your voice |
| personal | Peer feedback, thank-yous, mentoring, notes to leaders | Your voice, first person |
| showcase | Invites, talk abstracts, announcements, slide text | Your voice, most of all |

Every rule records the register it came from. That one habit is what keeps a formal review from
silently rewriting the way you talk to a colleague.

## Before you start

Two of the four evidence sources need tooling most installs do not have. That caps what the
profile can contain, which is worth knowing before an onboarding run rather than during one.

**Needed.**

- An agent runtime that can load skills and launch a subagent. Everything here is Markdown that
  such a runtime reads; there is no code to build and nothing to compile.
- Writing you produced before you started using AI tools: long documents on disk, and commits in
  repositories you can reach with `git log`. Neither needs tooling beyond the machine you are on.
- `git`, for the commit source.

**Wanted, and usually missing.** The other two evidence sources are chat messages you typed and
email you sent. Collecting those needs an agent that can search a chat tool and read a mail tool.
Without them:

- The professional register still has its evidence. Documents and commits are where it lives.
- The informal and personal registers do not. Their evidence is chat and mail, so those rows of
  your register table end up as inference rather than measurement, and `onboard-voice` marks them
  `evidence: none` instead of guessing.
- The typed-versus-drafted measurement cannot run, because both halves of it come from chat. You
  get no baseline number for your chat voice, and the writer checks informal drafts against
  exemplars rather than against a count.
- The substitute that needs no tooling: paste twenty or thirty of your own messages into a file
  yourself. You will pick flattering ones, so it gets labeled self-selected, and that is still
  better than an empty register.

**Not needed.** A house writing standard, if you have one, gets pointed at rather than copied in.
The professional register defers to it.

## Install

The skills and agents are linked into the agent configuration folder rather than copied, so a
`git pull` here updates them everywhere:

```
REPO=~/repo/your-voice
for s in onboard-voice voice voice-proofread paste-out; do
  ln -s "$REPO/skills/$s" ~/.claude/skills/$s
done
ln -s "$REPO/agents/technical-writer.md" ~/.claude/agents/technical-writer.md
```

What each piece is:

```
agents/   technical-writer.md, plus the template the writer agent is built from
skills/   onboard-voice, voice, voice-proofread, paste-out
rules/    writing-in-your-voice.md
```

Two pieces are deliberately not linked:

- **`agents/voice-writer.template.md`** is a template with placeholders. `onboard-voice` Step 7
  fills it in and writes the real `voice-writer` agent into the agents folder. Linking the
  template would load an agent whose name and profile path are still placeholders.
- **`rules/writing-in-your-voice.md`** changes how every session writes text that goes out under
  your name. Turn it on after a profile exists, by linking it into the configuration's rules
  folder; before that, every draft it routes would come back labeled as not yet in your voice.

Then build the profile. There are two routes, and the first one is the point:

1. **`onboard-voice --quick`.** Documents and commits only, the boundary date taken from your own
   answer, no measurement pass, three characteristics on two quotes each, and one held-out piece
   to check it. It writes every profile file and marks the profile provisional. You can draft
   with the result as soon as it finishes.
2. **`onboard-voice`.** All four sources as far as your tooling reaches, the boundary dated from
   evidence, the drift measured, four quotes per characteristic, and a held-out piece per
   register. Run this when there is time, or when the chat and mail tooling arrives.

Neither route has a measured duration, so this README does not claim one, and neither does the
skill. The quick path reads less and counts nothing; the full pass reads everything and measures
it. If you find a figure in hours anywhere in this repository, it was invented.

Either way the skill scaffolds the profile folder before it collects anything, so stopping
partway leaves you a labeled skeleton at a known path rather than nothing.

### Where the profile goes

One documented location:

```
~/.config/your-voice/profile/
```

If you want it somewhere else, you set that in one place: `onboard-voice --profile <path>` writes
a pointer file at `~/.config/your-voice/profile-path` holding one line, the absolute path. The
writer agent, `voice` and `voice-proofread` all resolve the profile the same way, in this order:
a path named in the request, then the pointer file, then the documented location.

Nothing reads an environment variable or a settings file. Everything here is plain Markdown that
an agent reads, so that pointer file is the only indirection the project has.

The skills also test the profile for content rather than for existence. Because `onboard-voice`
writes every file as a labeled stub up front, the folder can be fully populated and still empty,
so a file that announces itself as a stub counts as missing and the skills say so instead of
drafting against nothing.

Before the profile exists, the skills still do something, and they say what. `voice` offers a
plain draft labeled as not yet in your voice. `voice-proofread` runs its whole cold-read loop,
which does not need a profile at all, and skips only the final voice pass.

## Building a profile

`skills/onboard-voice/SKILL.md` carries the method. In outline:

1. **Scaffold the profile first.** Every file gets written as a labeled stub before any
   collecting starts, so there is always something at a known path.
2. **Date the boundary.** Find when AI writing tools entered your workflow. Everything before
   it is clean evidence; everything after is contaminated, because a profile built from
   AI-assisted text copies the AI back onto you. The best signal is the earliest transcript or
   history file a tool kept, because that file's own content carries the date. A tool folder's
   timestamp works too, but only the creation field: the skill gives the per-platform commands,
   because the default listing shows modification time and a tool in daily use was modified
   today, which dates the boundary to now and inverts the method.
3. **Collect the corpus.** Two required sources that need no tooling, long documents and commits,
   and two optional ones that need a chat tool and a mail tool, messages you typed and email you
   sent. Verbatim, with dates and authorship evidence, and an explicit note on which sources were
   out of reach.
4. **Separate typed from drafted** in your recent writing, and measure the gap. That gap is what
   the profile has to close. This step needs chat, so it is skipped when chat is unreachable and
   on the quick path.
5. **Find the roots.** Where you are from, how you were trained, what craft formed you. Not a
   biography, just why the writing sounds the way it does.
6. **Derive three characteristics.** Each one needs verbatim quotes spanning the whole window,
   four on the full pass and two on the quick path, and should show up in more than one register
   and more than one year. Three is the target, not a gate: where the corpus supports one or two,
   the skill writes those and marks the profile provisional rather than padding the third.
7. **Fill the profile:** background, registers with the evidence behind each row, exemplars by
   register, rules, and an empty corrections log the writer appends to.
8. **Build the writer** from the template, keeping the profile out of the agent file so a
   correction takes effect without an edit.
9. **Prove it with a held-out test.** Hold back three to five pieces, one per register, or one
   piece on the quick path, reduce each to its bare facts in your own words, and see whether the
   writer reproduces your moves.

The held-out test is the part people skip, and it is the only step that tells you whether any of
this worked. `tests/heldout-test.template.md` has the shape, including the rule that keeps the
brief and the originals in separate parts of the file so the test cannot leak its own answer.

## What is in here

| Path | What it is |
|---|---|
| `skills/onboard-voice/` | The method above, as a skill you invoke in an agent session |
| `skills/voice/` | Drafting: register, facts, writer agent, paste-ready output |
| `skills/voice-proofread/` | Cold readers who know nothing, then the voice pass |
| `skills/paste-out/` | Paste-ready files, formatted for the destination |
| `agents/voice-writer.template.md` | The writer agent, with the profile left blank |
| `agents/technical-writer.md` | A documentation agent that verifies before it writes, and hands off to the writer for voice |
| `rules/writing-in-your-voice.md` | The standing rule, so other agents follow it too |
| `profile.example/` | A filled-in profile for a fictional person, to show the shape |
| `tests/heldout-test.template.md` | The held-out test |

## What is not in here

- **A profile.** Voices are personal, and a shipped one would just be someone else's. Run
  `onboard-voice --quick`, then the full pass later. `profile.example/` shows the shape, filled
  in for a fictional person, so you can see what you are aiming at.
- **A house writing standard.** The professional register defers to whatever standard your
  organization already uses. Point the writer at it.
- **Your corpus.** The writing you gather in onboarding is sensitive. Keep it in scratch space,
  do not commit it, and delete it once the exemplars are extracted. `.gitignore` excludes the
  usual places it ends up.

## Caveats

The method needs a corpus. Someone early in their career, or who adopted AI tools immediately,
may not have enough pre-AI writing to derive three characteristics from, and forcing it produces
a caricature.

The floor is set on the required sources alone, the two every adopter can reach: **three or four
long documents, plus a year or so of your commits.** That is what the quick path reads, and it is
a complete input rather than a degraded one. Messages and mail raise the ceiling, not the floor:
without them the informal and personal registers stay `evidence: none`, which is a labeled gap,
and `onboard-voice` is told not to stop on their absence.

Chat and mail history limits bite when you do have the tooling. One run reached only about twenty
months of chat and had to reconstruct older email from quoted copies inside other people's
replies.

A register model is a simplification. Four buckets do not capture every audience, and a piece
that spans two registers has to be written in parts.

## Status

- **Working material, not a product.** There is no published package, no version tag and no
  release, and a change may alter the shape of your profile. Read the diff when you pull.
- **No tests that run, and no CI.** `tests/heldout-test.template.md` is a template a person fills
  in and judges; it is not an automated suite. Nothing checks these documents on commit, which is
  why each claim in them is supposed to carry the evidence or command that establishes it.
- **No code, and nothing that phones home.** Every tracked file is Markdown apart from
  `.gitignore`, so there is no build step, no dependency to audit, and nothing that can make a
  network call on its own.
- **Cost.** You pay whatever your agent runtime charges for the tokens these documents and your
  corpus consume. That has not been measured here, so this README gives no figure. The shape of
  it: a full onboarding run reads a lot once, and ordinary drafting reads the profile each time.

## Where the professional rules came from

The professional register's rules came out of one document review. Reading a use-case document,
the reviewer named specifically what made AI-assisted prose look unreviewed: em dashes, sentence
fragments, writerly words such as "departed", pronouns with no clear antecedent, a bare "agent"
where the actor mattered, day-first dates, and examples that had grown past their point. Those
became the professional register's rules close to verbatim.

The register model exists because of what happened next. Applied to everything, those rules
flattened chat replies and peer feedback into document prose. Scoping each rule to the kind of
writing it was learned on is the fix, and the problem only became visible because the original
rules were specific enough to over-apply. The good version of a rule is what shows you its
edges.
