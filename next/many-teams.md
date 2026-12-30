# Next: the many-teams example

## What and why

Write `examples/many-teams.md`: how many teams build one product together, in a company of about a hundred people or more, where the people who decide, build, prove and implement for customers rarely sit in one room.

At this size, named accountabilities, gates and dates earn their place. Leaders need to judge without reading everything, and the people who implement for customers need to know what the product promises today.

## Settled

Until 2026-12-30 this was the method itself. Its text is `method.md` and `default.method.md` at commit `3fb22d3`, with its reasons in `decisions.md` and its picture, `assets/one-pager.html`, at the same commit. It holds:

- **Two loops and two gates:** shape and learn, the commit gate, build and prove, the release gate.
- **Three accountabilities:** Product for intent, QA for proof, Engineering for delivery. A gate passes when all three are satisfied and have said so.
- **Statuses:** Idea, Shaping, Building, Live.
- **Timeboxes:** a commit date and a release date, as commitments others can plan around.
- **Feature changes:** an entry for each change to a Live feature's promises, removed when the change is Live.
- **Defects** sorted by where the gap was: rules to Product, test cases to QA, code or tests to Engineering.

## Open

- It is being tested with many teams and is not proven yet. What the test shows decides which of these stay.
- Two things the principles ask that this text does not say:
  - Whoever makes a change tries it before anyone else does. The text only asks QA to make sure a feature has been tried.
  - How plans and commitments to customers are kept current. The text covers features, tests and dates.
- How it builds on the smaller examples, so that it adds to them and does not repeat them.

## Waits for

What the test with many teams shows.
