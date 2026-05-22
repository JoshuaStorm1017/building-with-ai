# Building With AI — Field Notes

A few honest notes on what I've been building, and what it's actually taught me.

## What I'm doing

I have a real internal operations app running in production — built for a small
business, used every day for real orders, inventory, and reporting. Not a demo.
Real data, real people depending on it.

Lately I started something bigger: instead of renting a stack of SaaS
subscriptions, building custom software to do those same jobs — shaped to
exactly how the business actually works. Not to sell it, at least not yet. Just
to own it outright. Rented software, replaced by something built for the job.

## What it's actually like

The hype version is "describe an app, get an app." That is not what this is.

It's a constant back-and-forth — and most of the time I'm not the developer in
the room. I'm the **demanding stakeholder, the product owner, and the business
analyst, all at once.** The AI will write the code, but it does not understand
the business well enough to know what *should* be built. It needs requirements,
context, and correction — continuously. That part is entirely on the human.

So the real work looks like this:

- Thinking out the system architecture before a line is written.
- Deciding what's good enough for an MVP *now* versus what the long-term plan
  actually needs.
- Asking the unglamorous questions: how does this scale? Was this thought
  through ahead of time, or are we about to paint ourselves into a corner?
  What about logging, versioning, environments, isolation?
- Feeding the AI requirements it didn't know to ask for — over and over.
- Catching its mistakes. It is fast, confident, and sometimes wrong.

## The 90 / 10 — and what people get wrong about it

If I'm honest about the split: the coding — the actual *syntax* — was maybe 10%
of it. That 10% used to be a huge bottleneck. For a small operation, the time
and cost of writing software was often the entire reason "build it yourself"
was off the table. Removing it genuinely changes what is possible. That is not
a small thing.

But here is what I want to be precise about, because it is easy to get wrong:
**the other 90% is not "business vision." It is technical work.** It just isn't
typing.

Coding was never the engineering — it was the *manual labor* of engineering.
The thinking was always the engineering, and the thinking is all still here:

- Knowing how the pieces fit, what depends on what, where it breaks under load.
- Seeing the failure before it happens — the race, the bad merge, the migration
  that isn't safe.
- Knowing what to even *ask about*: versioning, environments, logging,
  isolation; what is good-enough-for-now versus what has to scale.
- Reading the output and judging whether it is *right* — not just whether it runs.

None of that is product taste. It is pure technical reasoning. So the honest
version is the opposite of "I don't write code anymore, so I'm less technical."
The rote part got stripped out. What is left is *more* concentrated technical
thinking — higher altitude, faster cadence, no filler.

**AI killed syntax. It didn't kill engineering — it distilled it.**

It is also why this isn't something just anyone can pick up. A fast, confident
builder with no instinct for how systems fail will produce a fast, confident
mess. The entire value of the human is the critical, technical judgment sitting
on top of it — deciding, checking, steering.

## The honest version

AI took down the wall. It didn't take away the work — it *moved* it. Less
typing, more deciding. Less "can this be built," more "should it, this way, now."

Every decision carries real tradeoffs, and in the abstract they look balanced.
It is only against *your* actual situation that one becomes the right call.
Seeing that, correctly, again and again, is the whole game. The winners here
aren't the ones who can code — they're the ones who reason well, call after
call, all the way down.

A motivated person with real technical judgment can build what used to take a
team — as long as they stay in the loop, and understand that the loop *is* the
job.

That's the work now. And honestly? It's a good one.

---

*Field notes, written as I go. More to come.*
