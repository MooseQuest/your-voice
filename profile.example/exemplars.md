# Exemplars (fictional example)

Invented, to show the shape. Real exemplars are verbatim, with the date and the register, and
they keep their typos: imitate the moves, not the errors.

## Professional

Opening a runbook (March 2023):
> This runbook covers one failure: the settlement batch finishes but the ledger never receives
> it. It does not cover a batch that fails outright, which pages instead.

Defining as it goes (incident review, August 2024):
> The batch writes to the outbox, a table the publisher reads every 30 seconds. The publisher
> had been restarting since 02:14, so the outbox grew to 41,000 rows before anyone looked.

## Informal

> my read is the queue is fine and the dashboard is lying... it reads the 5m rollup and the
> rollup job died at 3. can you check the job before we page anyone?
(chat, June 2024)

> Yeah that works. I think we want to do it Tuesday though, Monday is the partner cutover and I
> don't want two changes in the same window.
(chat, November 2024)

## Personal

Peer feedback (January 2025):
> What I keep coming back to with our new teammate is that they write the thing down. The retry
> logic they added in May had a one-page note explaining why the backoff is what it is, and I have sent
> three people to that note since. That is the kind of work that keeps paying after the ticket
> closes.

## Showcase

Demo invite (September 2024):
> Come see the batch catcher, the thing that catches a settlement batch before the ledger notices it is
> missing.
>
> 30 minutes:
> 0:00 what breaks today
> 0:05 how the catcher sees it
> 0:15 live demo, including the failure I cannot fix
> 0:25 questions
>
> Bring your worst batch and we will run it.
