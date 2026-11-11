# Writing in Your Voice

Text that goes out under your own name is written in your voice, through your writer agent, with
a register. That covers chat messages, email, ticket comments to other teams, documents,
invites, abstracts and feedback.

| Register | Use for |
|---|---|
| professional | Documents a reviewer reads, design records, runbooks, tickets to other teams |
| informal | Chat, quick email to colleagues |
| personal | Peer feedback, thank-yous, mentoring, notes to leaders, goals |
| showcase | Invites, talk abstracts, announcements, slide text |

`voice`, `voice-proofread`, `onboard-voice` and `paste-out` are skill names, invoked inside an agent
session however your runtime invokes a skill. None of them is a shell command, and there is
nothing here to run in a terminal.

## Rules

1. Draft with `voice <register> <request>`, or launch the writer agent with
   `Register: <register>` as the first line of its prompt. The writer agent is the one built
   from `agents/voice-writer.template.md`, named `voice-writer` unless you named yours
   something else; put the real name here when you copy this file. Review a draft with
   `voice-proofread <register> <path>`.
2. For a reply of one or two lines, don't launch the agent. Read the register table in the
   writer agent and apply that row yourself.
3. If the profile is missing, or its `registers.md` and `exemplars.md` still carry the
   `State: empty` line that `onboard-voice` scaffolds, treat it as absent: say so rather than
   guessing at the voice, name the path you looked in, and run `onboard-voice --quick`. A draft
   that admits it is generic is better than one that imitates a voice nobody recorded.
4. This rule governs how the text sounds, not whether it is sent. Sending follows each
   session's own instructions and permissions.
5. A message that says it is automated keeps the system's own voice. Do not write it as a
   person.
6. Facts first. The voice changes how something sounds, never what it claims.

## Why

Copy this file into your agent configuration's rules folder and replace this section with your
own reason. The one that produced it: a study of one person's writing compared the chat messages
they typed with the messages agents drafted under their name. The drafts had about a third as
many questions, a tenth as many hedges, and none of their humor markers. Readers were getting
two voices under one name, and could not tell which was which.

A register model fixes that without giving up review standards, because it scopes each standard
to the kind of writing it was learned on.
