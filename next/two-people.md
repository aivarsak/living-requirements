# Next: the two-people example

## What and why

Write `examples/two-people.md`: how two people build a product together, each with an AI agent. One answers for product, one for engineering.

Two people work differently from one. There are handoffs between people, and two views on what to build. The one-person example does not say how those go.

## Settled

- **Two accountabilities.** Product answers for building the right thing. Engineering answers for it working: the proof, and the code the proof shows to be right. Why: with two people, each question still needs one person who answers for it.
- **Both meet the customers.** Why: the engineer knows how the tools work, what is possible and what is feasible, and sees risks and edge cases that can be asked about in the same meeting. If only product talks to customers, that is lost.
- **Engineering is a sparring partner, not a pair of hands.** Product answers for the right thing in the end, but engineering shares in understanding, ideating, prototyping, reviewing and learning.
- **Both work with AI at everything.** Neither waits for the other to do a kind of work.
- **A handover is input, not an instruction.** A prototype, a design or a request from one is where the other starts thinking, not a specification to carry out. They come back with a better plan, or a reason the first one is best. Why: it is how the agent already treats what a person asks of it. If one only carried out what the other asked, there would be no need for a person in between.
- **Where they still disagree,** product decides what to build and engineering decides how.
- **No gates.** They build and prove, product reviews, and it is deployed.

## Open

- It is being tested and is not proven yet. Parts of it are written from what we expect, not from what we have done.
- Does "a handover is input, not an instruction" hold at every size? If it does, it moves to principle 4 in `method.md` as one sentence.
- What repeats from `examples/one-person.md`? The living files and how the agent finds and keeps them are likely the same. When this example is written, decide whether what repeats is pulled into one shared part. A project still gets one file, so adopting would then put together three parts, not two.

## Waits for

Two people working this way on a real product long enough to say what held.
