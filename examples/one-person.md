# One person

One way to practice the principles of Living Requirements: one person building a product with an AI agent.

The person decides what the product should do and answers for all of it. The agent does the work it is asked to do and keeps the understanding current.

There are no handoffs between people here. The handoffs are between the person and the agent, and between the person and themselves months later, which is why the understanding is still written down.

One person needs no gates, no roles, no dates and no status on a feature. A feature file says what is live. A plan says what is next.

## The living files

The living files are the understanding of the product, written down: what it should do, why, and how each promise is proved. They say what is true today, not how it came to be. Git keeps the history.

The agent writes them in clear, simple language: plain words and short sentences. It does not try to be clever with words. It says a thing in few words, but not so few that the reader has to work out what was meant. A person reads every change to these files, and their time deserves respect. The same goes for what the agent proposes and hands back.

Keep them with the code, in the same repository, in a `living-requirements/` folder. The project's `method.md` is not one of them. It says how the project works, not what the product does, and it sits at the root of the project.

There are three kinds:

- **Product file** — one for the product: its vision, the problem, the people who have it, what it leaves out, and the signals it is meant to move.
- **Feature file** — one per feature: its why, its scenarios, its capabilities, their rules and their test cases.
- **Decision file** — what the person settled about how, and why.

The list of feature files is the map of the product. No other list of features is kept.

A feature file describes only what is built. What is wanted but not built is a plan in `next/`.

Working material, such as conversations, evidence, requests, proposals and prototypes, describes a change. It is not kept current and may become history.

Living files identify no one outside the team. The person building may be named. Examples and test cases use made-up people, with emails on a domain reserved for examples, such as `.example`. Anyone else real is named by their role: "a rep", "a customer's CEO". A company may be named, unless naming it identifies a person.

### Features

Break the product into features until each can be experienced by a real person in one sitting.

Break along behaviour a person can observe, not along the implementation.

Break late. Shape the parent before describing its parts in detail.

A smaller feature inherits its parent's why and does not repeat it. Rules sit on the smallest feature where their behaviour is observed.

### A feature file

A feature file starts with its name and one sentence saying what it is for. Where it needs other features, the next line names them, after `Depends on:`. Then:

- **Why** — the problem, who has it, what success looks like, and what is outside the feature.
- **Scenarios** — how someone uses the feature, told step by step.
- **What** — its capabilities, each with its rules, each rule with its test cases.
- **Signals** — what we expect to see in real use if the feature is worth having, where there is something to see.

What is not yet decided is marked `@open` and written next to the text it is about. A question that belongs to no particular place goes in an **Open questions** section at the end.

```md
# Saved cards

Lets a person keep payment cards and choose one at checkout.

Depends on: `checkout`

## Why

...

## Scenarios

### Scenario: Replace an expired card

@web `saved-cards.replace-expired-card`

Dana is paying for an order when she sees that her saved card has
expired.

1. She removes the expired card, and confirms.
2. She adds a new card.
3. She pays with the new card, and the order is placed.

## What

### Capability: Add a card

- **Rule:** An added card is offered at checkout.

  **Test cases:**
  - @web @api `saved-cards.added-is-offered`: after adding a card,
    checkout lists it.

### Capability: Remove a card

- **Rule:** Removing a card asks the person to confirm first.

  **Test cases:**
  - @web `saved-cards.confirm-shown`: removing a card shows a
    confirmation before anything is removed.
  - @web `saved-cards.cancel-keeps-card`: cancelling the confirmation
    keeps the card.

- **Rule:** A removed card is no longer offered at checkout.

  **Test cases:**
  - @web @api `saved-cards.removed-not-offered`: after removing a
    card, checkout lists only the remaining cards.
```

### Scenarios

A scenario is a story of someone using the feature: who they are, the situation they are in, what they do step by step, and where they end up. Reading a feature's scenarios is the quickest way to understand how it works.

Scenarios are encouraged, not required. Most features have at least one: the path where everything goes well. Add more where they show something the first does not, such as a different person or a different goal.

Telling the story exposes the experience. It shows steps that are missing, steps nobody needs, and whether the person gets what they came for.

A step says what the person does and what they see, not which screen or button. The scenario then stays true when the design changes.

Each step is something a capability offers. A step may belong to another feature, as paying belongs to checkout in the example above. Then this feature depends on that one. A step that no capability offers shows a capability that is missing.

A scenario is the overview, and the rules are the detail. A scenario does not cover every case. What happens when something goes wrong, and every promise worth keeping, is a rule under a capability. A scenario's steps may repeat what rules say, and that is accepted. Where a scenario and a rule disagree, one of them is wrong, and the agent says so.

Each scenario is a heading that starts with `Scenario:`. It has an ID and surface tags, like a test case, and a test that walks its steps from start to end. So a scenario is proved as a rule is, and cannot go stale unseen. It also proves what no single rule does: that the capabilities work together.

### Capabilities and rules

A capability is something a person or another system does with the product. It is named by that action, verb first and from their side: "Remove a card", not "Saved cards". It is never named after a thing or a quality. Where there is an order in which someone meets them, a feature's capabilities follow it.

A rule describes behaviour a person can observe, or a quality worth preserving. It does not describe the implementation.

What something is goes as a rule saying what it is seen to do, under the capability where it is first seen. A promise the whole feature keeps goes under the first capability where someone relies on it.

Each capability is a heading that starts with `Capability:`. Each rule starts with `Rule:`, and its test cases are listed under it, starting with `Test cases:`.

Rules are the acceptance criteria. Apart from the steps of a scenario, they are not restated anywhere else.

Behaviour that no rule promises is free to change. If behaviour changes, its rule and test cases change. If behaviour is removed, its rule and test cases are removed.

### Test cases and IDs

Every rule has one or more test cases. A test case says in prose how the rule is shown to hold.

Every feature, scenario and test case has a stable ID. The agent mints it as a short readable slug whenever one is written without it. Nobody needs to give one.

- A feature's slug is unique in the product.
- A scenario's or a test case's slug is unique in its feature.
- A test case ID is always written in full, its feature's slug in front, joined by a dot: `saved-cards.cancel-keeps-card`.
- One ID has one spelling everywhere, and is never reused for a different meaning.

Each test case names the surfaces it is observed through, as tags in front of its ID, such as `@web`, `@api` and `@mcp`. Where it matters what a person uses it on, that is a tag too, such as `@mobile` and `@tablet`. The surfaces are the product's own, and each project names its own in this file. A test case observed on several surfaces lists each, and has tests on each.

### Tests

A test is any check that can be run and shows a rule holds: an end-to-end or unit test, an assertion, or an eval with a passing threshold.

Every test carries the ID of the test case or scenario it implements. One test case may have several tests.

A rule is proven when every one of its test cases has its tests, and they pass. A scenario is proven when the test that walks it passes. A test case or scenario without a test fails the build.

Test each rule from outside, at the boundary where its promise is observed: through the UI for what a person does, through the API for what another system does, through the public interface of a library, parser or engine, by measuring the running product for a quality. Build the code so that it can be tested there.

A test that depends on how the code works inside does not prove a rule. Such tests may exist as a tool for building, and need no test case ID.

A test that sometimes fails is failing. It is fixed, not moved inside the implementation.

For behaviour that is not the same every time, use a fixed evaluation set and an explicit passing threshold.

### Decisions

A decision file holds the questions about how that the person chose to settle, and how each was answered. The agent leads the rest of the how, which lives in the code and is free to change.

An entry belongs if changing it in the code would need the person to agree first. When asked to record detail the code already carries, the agent says so, and records it if the person holds.

A decision file is current state, not a log. It has one entry per subject, with the date it was last settled. Each entry says what holds and why. When a decision changes, its entry is rewritten. A past choice stays only where it explains why not to go back to it.

A decision file sits beside the living files it applies to: one for the product, and one for a feature where it needs its own. A narrower one may refine a broader one, but never silently contradicts it. Create one only when there is a decision worth keeping.

## How the agent finds what it needs

The agent does not read feature files from top to bottom to find what a change touches.

1. **List the features.** Each feature file starts with its name, one sentence and what it depends on. Read only those.
2. **Read the scenarios** of the features that may be touched, by searching for `Scenario:`. They say how a feature works in a few lines each.
3. **List the capabilities** of those features, by searching for `Capability:`.
4. **List the rules** under the capabilities the change touches, by searching for `Rule:`.
5. **Read only the sections picked,** from a capability's heading to the next one. Add the features they depend on and the decisions that apply.
6. **Read test cases only for the rules that will change or be relied on.**
7. **Coming from a test,** search for its ID. One search finds the test case or scenario and every test of it.

People use different words for the same thing. If the lists do not show what the agent is looking for, it searches for the other words a person might use before deciding it is not there. When it reports that something is missing, it says what it searched for.

The agent reads a whole feature file only when the change rewrites most of it, or when it is asked to review the feature.

## How the agent keeps the understanding

- **What the person says about how is input the first time, not instruction.** This covers the code and the wording of a rule. The agent does its own thinking and comes back with a better plan or a reason theirs is best. If the person holds to theirs, the agent complies, and the decision is written with its why, marked as an overrule.
- **It proposes before it changes the understanding.** It says which rules it would add, change or remove, and what they conflict with: other rules, other features, decisions.
- **It changes the understanding and the product together.** The feature file, the test cases, the tests and the code are updated in the same change.
- **It never changes a promise because the code would be easier another way.** It proposes the change and the person decides.
- **It looks for drift** in what it touches:
  - rules that contradict each other
  - rules nothing can reach
  - the same promise made twice
  - a scenario and a rule that disagree
  - behaviour in the code that no rule describes
  - living text that is no longer true
  - decisions that contradict each other, overlap, no longer match the code, or have turned into a specification of the code

  It reports what it finds, with a fix for each.

A living file that only grows is probably becoming history.

## How a change goes

1. **The person says what they want and why.** The best way is a story: someone using the product, step by step, as the person imagines it. If the person gives less, the agent drafts the story and asks whether it is right.
2. **The agent proposes.** It finds what the change touches. From the story it draws the scenarios, capabilities and rules the change needs, and says what the story leaves open: steps that are missing, steps nobody needs, and cases it does not cover. The solution the story imagines is input, and the agent may propose a better one. Then it says what would change in the understanding and in the product, and what that conflicts with. It asks only what it cannot settle itself. The person remarks until it is right, and says to go ahead.
3. **When it is uncertain what to build, the agent makes the smallest thing the person can try,** before any rule is written. A prototype is a tool for learning, not a requirement. Whether it is thrown away or grown into the product is decided afterwards.
4. **The agent builds.** It writes the code and its tests, and updates the living files in the same change.
   - A rule it discovers while building goes into the feature file with its test cases, and the agent tells the person. It is never added silently.
   - Anything that might change what the person intended stops and goes to the person: the problem, the outcome, or how much is being built. The agent does not decide on its own that it is small enough to pass.
5. **The agent reviews its own change before handing it back.** The tests pass. Where practical, it breaks the behaviour of each rule it added or changed and confirms that the tests fail. It looks for drift.
6. **The agent hands back and says what it wants.** It says what changed in the understanding, what it checked, what it could not check, what to read and what to try.
7. **The person reviews the understanding and tries the product,** at least once for every change, as a user would, walking through the scenarios the change touches. They try it in a preview: on their own computer, at a link they can open anywhere, or both. Each project says in this file which, and how the agent starts it.
8. **Nothing ships without the person's yes.** They say it in words. Shipping means deploying the change to where people use the product. Each project says in this file how that is done, and the agent does it.

Some changes are smaller:

- **A fix that makes the code keep an existing rule** changes no living file. Its tests must pass. If the test cases missed the defect, they are fixed with the code.
- **A defect that shows a missing or wrong rule** is a change to what the product promises. It is proposed like any other.
- **Behaviour that keeps every promise but disappoints someone** is not a defect. It is a signal, and input to the next change.

After a change ships, people use the product. What they do and say is where the next change starts.

## When it is bigger than one go

Some work is bigger than the person wants to build at once.

- **Split it where a person can try something.** Each part ships on its own and leaves the living files true.
- **Build the first part now. Write the rest as plans,** one short file each in a `next/` folder at the root of the project.
- **A plan says** what and why, what is already settled and why, what is still open, and what it waits for. It is written so that an agent can start from it without the conversation it came from.
- **Only the next plan is detailed.** Later ones stay rough, because the first part will teach us something.
- **Before starting a plan, the agent reads it against the product as it now is,** and says what no longer holds.
- **When a plan ships, it is deleted.** What it settled is by then in the living files and the decisions. A plan nobody means to do any more is deleted too.

Whether the parts are built as separate pieces of work or as phases of one is the person's choice each time. Either way, each part ends in a state that could ship.

`next/` holds only what we still mean to build next. What is left in it is what is left to do.

## Making it yours

This file is a starting point. A project takes it, with the principles, as its own `method.md`, and changes it to fit how the project works.

- **The project's `method.md` says how the project works today.** When the way of working changes, the file changes with it.
- **The agent proposes a change to it** when something in it gets in the way or is missing. The person decides. The why goes in the project's decision file.
- **What would be true for anyone is offered back** as a pull request to the repository the method came from.
