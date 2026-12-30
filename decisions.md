# Decisions

Why the method is the way it is today. One entry per subject, dated
when last settled. An entry names what it covers and gives the why;
the method files say the rest. When a decision changes, its entry is
rewritten. When what it covers is gone, the entry goes too. A past
choice stays only where it explains why not to go back to it. Git
keeps the rest. Overrules are marked.

## The method is principles — 2026-12-30

Why: the method used to require two gates, three named roles and rules
about who writes tests. That is one way of working, and a team can
work in the method's spirit without any of it. What is true for a team
of any size fits on one page, so the method is that page. It is
checked against four sizes: one person, two people, a small team and
many teams. What holds in only some of them belongs in an example. The
manifesto and the method became one file, because a page of beliefs
beside a page of principles says the same thing twice. The cost is
accepted: "we work by Living Requirements" promises less than it did,
since a team can follow every principle with no gates and no QA. The
gates, roles, statuses and dates are not lost. `next/many-teams.md`
says where they are.

## Software products, not any shared work — 2026-12-30

Why: most of the principles would hold for other work toward a common
goal. But every setting the method comes from builds software, and
principle 1 says not to build for needs we imagine. It is widened when
it has worked for something else.

## The opening says how we learn — 2026-12-30

Why: the hook promises knowing what the product should do, so the text
under it says how we come to know it. People mostly do not know what
they want until they have it, so we build and put it in front of them.
Then it says what "living" means: the understanding that AI helps us
keep and everyone shares.

## The hook names the product — 2026-10-06

Why: "what the product should do" is the promise itself, and one
subject covers both halves: building to learn finds what it should do,
proof shows it still does. A hook about the team, "knowing what to
build", needed two objects to say the same.

## It works when it works for us — 2026-12-30

Why: the method is for the people building and the people using the
product. Measuring it by whether a newcomer can understand the files
would mean building it for someone else. That a newcomer, a person or
an agent, picks up the context quickly is expected to follow, so the
method does not say it. The closing also says what to do when it does
not work, change how we work, because nothing else in the method says
that the method itself keeps changing.

## Everyone who builds meets the people it is for — 2026-12-30

Why: an engineer knows what is possible and feasible, and sees risks
and edge cases that can be asked about in the same conversation. If
only whoever leads product talks to customers, that is lost. It holds
at every size, so it is in principle 1.

## Whoever makes a change reviews it first — 2026-12-30

Why: AI makes it cheap to produce work and pass it on unread. So
whoever makes a change reviews both the understanding and the product,
and asks nothing of another person that they have not done first.
"Whoever makes a change", not "the builder", so that it holds for a
product manager as it does for an engineer. Saying what you want back
is in the same principle, because a handover without it leaves the
other person guessing. That a handover between people is input and not
an instruction is not in the method yet, because it is not tried.
`next/two-people.md` holds it.

## A promise is proven before release and outlives the code — 2026-12-30

Why: having a way to prove a promise is not having proved it, so
principle 5 asks for both. That the code can change while the promise
stays is what makes the code cheap to replace, and nothing else in the
method says it.

## Shared understanding includes plans and what we promised customers — 2026-12-30

Why: people outside the team act on plans and commitments, not on
rules and tests. The principle asks for a consistent story that people
can rely on, not for every part to be updated in step, which is more
upkeep than anyone would do.

## An example for each size, one written — 2026-12-30

Why: how work moves differs by size. One person at a gate agrees with
themselves; many teams may need the gate. A single "default" read as
the right way unless you object. The README says how far each has been
tried, so that advice nobody has tested does not read as proven. The
example itself does not say it, because it becomes a project's
`method.md`, where it would mean nothing. Only the one-person example
is written, because it is the only one in practice. The others are
plans in `next/`. It is one file, not a shared file with a file per
size beside it: what repeats is pulled out when a second example shows
what really repeats. An example is written for an agent and says what
the agent does at each step, because it is what a team gives its
agent.

## One person needs no gates, roles, dates or status — 2026-12-30

Why: there is nobody to hand over to and nobody else to plan around a
date. A feature file says what is live and a plan says what is next,
so a feature needs no status. A feature file keeps no change log,
because git keeps how it changed.

## `next/` holds what comes next — 2026-12-30

Why: work is often bigger than a person wants to build at once. The
rest needs a place that is not the living files, which never describe
what is not built, and not a conversation, which is lost. It is called
"next" because it looks only as far as what we mean to build next; a
backlog that only grows is history. A plan is read against the product
as it now is before it is started, because the earlier parts teach
something. It is deleted when it ships, because what it settled is
then in the living files and here. This repository uses `next/` the
same way.

## The agent finds text by its structure — 2026-12-30

Why: a person skips what they do not need, and an agent pays for every
line it reads. Feature files grow large mostly through their test
cases. Keeping test cases apart from rules was considered and
declined: rules have no ID, so each test case would have to name its
rule by a new ID or by repeating it, and two files would have to be
kept in agreement. So there is one file per feature, and the agent
lists features, capabilities and rules by their fixed words and reads
only the sections it needs. The feature map left the product file,
because the list of files is the map and a second list drifted from
it. A feature file names what it depends on right under its opening
sentence, so the agent learns it while listing features. An open
question sits next to the text it is about, so whoever reads that text
meets it. Nothing is asked of how a rule is worded to make it
listable: the fixed word in front is enough, and more would dictate
how people write. The instruction is given in words and needs no tool,
so any agent can follow it. It is not yet measured on a large product.

## The one-pager waits — 2026-12-30

Why: it pictured gates and roles, and a wrong picture at the top
misleads more than none. It was removed and not redrawn in the same
change, to keep that change small. This is an exception to keeping it
true in the same change, a rule that returns with the picture.
`next/one-pager.md` holds the redraw.

## A project owns its method — 2026-12-30

Why: Living Requirements is a starting point, and a project adapts it
to its needs. So a project gets one file, its own `method.md`, and
changes it freely. Before, a project kept copies it could not edit, a
file of differences beside them and a personal file on top, with rules
for which one wins. That was more to read and to explain than what it
protected was worth. How one person likes to work lives where their
agent already reads its user instructions, and the method names no
file for it. The cost is accepted: a project's file drifts from this
repository by design, so updating is a comparison of what changed here
since the commit it started from, not a replacement.

## How is input the first time — 2026-09-23

Why: an agent that takes the first word on how as instruction stops
thinking where it is strongest, in implementation and in wording
rules. Asking once for its own plan costs little; complying when the
person holds keeps them in charge. The overrule is written so the next
reader knows it was a choice.

## Living files identify no one outside the team — 2026-11-03

Why: living files are read by every agent on the product and shared
with the whole team, and many are public. A name, an email or a phone
number written there stays in the history after it is removed, and the
people outside the team never agreed to it. Examples need someone for
things to happen to, so they get made-up people, and a reserved domain
so a made-up email reaches no one. The team's own people may be named:
their names are already on every commit. Companies are not people, so
they may be named, unless naming one identifies a person.

## The agent writes plainly — 2026-12-30

Why: a person reads every change to the living files, and principle 4
asks them to. Text that is clever, or so compressed that the reader
has to work out what was meant, makes that review slow and easy to
skip. Plain words and short sentences respect the reader's time. The
same holds for what the agent proposes and hands back.

## Where living files go — 2026-12-30

Why: for one person they sit with the code, in the same repository,
because that is where the agent works and searches. They have a folder
of their own, `living-requirements/`. The project's `method.md` and
`next/` sit outside it, at the root: one says how the project works
and the other what is not built, and neither is what the product does
today, so an agent listing features does not meet them. The living
files refer to each other, and tests to test cases, by ID, so moving
them breaks nothing. An accidental removal shows up as drift, because
the tests left behind carry test case IDs that have no test case.

## The product file's own shape — 2026-09-19

Why: the root has no rules and no proof of its own. The feature-file
shape forced on it produced empty sections. Its job is vision and
alignment.

## Scenarios tell how a feature is used — 2026-12-30

Why: people naturally ask for something as a story of someone using
the product, and telling it exposes the experience: steps that are
missing, steps nobody needs, and whether the person gets what they
came for. Kept in the feature file, scenarios are the quickest way to
understand how a feature works, for a person and for an agent. Their
steps repeat some of what the rules say. That is accepted, because
each scenario has a test that walks it, so it cannot go stale unseen,
and it proves that the capabilities work together, which no single
rule does. Keeping only the person and their situation, without the
steps, was proposed and declined: it avoided saying a promise twice,
but lost the overview and the end-to-end test. No number of scenarios
is fixed; a limit would be arbitrary. A step says what the person does
and sees, not a screen or a button, so a redesign does not make it
wrong. They are encouraged and not required, because a small feature
may not need one.

## Capabilities are named by what someone does — 2026-11-02

Why: headings named after things and qualities ("A company",
"Superadmins") made readers rebuild from the rules what a feature lets
them do. Verb first, from the actor's side, says it in the heading.
Definitions and feature-wide promises pulled headings toward nouns, so
each has a place under a capability. Ordered where there is an order,
not told as one flow from first step to last: some capabilities are
alternatives rather than steps. The flow is told in a scenario.

## Capability, rule, test cases, and the words in front of them — 2026-10-09

Why: what sits under a rule is plainly test cases, the word people
already use. Proof stays as the idea they serve: that a rule is shown
to hold. In the feature file each capability, rule and list of test
cases starts with what it is, so a reader who does not know the method
can tell them apart, and an agent can list them by searching. Rule is
the word Example Mapping and Gherkin use beside their examples;
acceptance criteria name the checks one change must pass, not a
promise the product keeps. Capability over user story, which is a unit
of work, and over use case, which mixes the flow with the promise. The
flow is told in a scenario, and the promises stay under capabilities.
A capability is an ability the product offers, to a person or another
system.

## Slug IDs for features and test cases — 2026-10-09

Why: what ties a test to the living files is the ID of the test case
it implements. With test case IDs a build finds every test case no
test implements, and every test whose test case is gone, without
anyone reading. The agent mints the IDs, since nobody else will. Rules
and capabilities have no ID, because nothing links to them but through
their test cases. A test case stays apart from the tests that
implement it, in prose, and sits under its rule, because with no rule
ID it could only point to its rule by repeating it. Unique feature
slugs keep features from colliding; numbers would say nothing. A path
in front would rename test cases whenever features are split or moved.
An ID is written in full everywhere, so a plain search from a test
finds its test case.

## Test cases name where they are observed — 2026-10-13

Why: a product offering the same capability through web, API and MCP
needs to know how much of what it promises is proven on each, and
prose like "in the UI" cannot be counted. Each test case is already
observed at a boundary; the tag makes that searchable. Surfaces, not
levels: a test case that holds everywhere lists every surface, so no
surface counts as covered by another's test. The names are the
project's, because surfaces are the product's. Tags sit beside the ID,
not in it, so a test case does not change its ID when it gains a
surface. They sit in front of it, because a tag tells a person reading
more than an ID does. `@` is shared with `@open`, so no surface is
named open. There is no build check yet. Open: a web-only test case
cannot yet be told from one proven so far only on the web.

## Tests prove a rule from outside — 2026-10-06

Why: principle 5 keeps the promise and lets the code change. A test of
internals breaks when the implementation is replaced while the promise
still holds; it proves the code, not the rule. So a rule's tests
observe it at the boundary where its promise is observed. The line is
between behaviour boundary and implementation detail, not between
end-to-end and unit: for a library, a parser or an engine, a
unit-level test at its public interface may be exactly the proof. A
flaky test is still a failing test, fixed by making the code testable
at its boundary, not by moving the test inside. A rule observed at an
API is tested there, not forced through a browser, which adds
flakiness and proves nothing more. The tests of a changed rule are
shown to catch a break of it where practical, by breaking the
behaviour and watching them fail. For an external system, a quality or
an eval, that is expensive or impossible, and the person judges from
the tests.

## Decision files are the contract on how — 2026-10-06

Why: once the agent leads the how, a person still needs one place
where the questions they chose to settle are answered and kept, the
way feature files keep what the product promises. They live with the
living files and not in the code, so the how a person settled is found
where the what is read, and survives the code being replaced. They are
current state by subject, because dated entries pile up, and three
records on one subject that say different things leave nobody sure
what holds. They are kept to agreements, because the code is the how
and is free to change; a decision file that specifies it drifts from
it. A file is created only when there is a decision worth keeping, so
no empty files are left behind.

## What this repository holds — 2026-12-30

Why: a stranger should be able to start from here alone, so it holds
only what anyone needs to start. It is text only. Nothing is built
here, so an example gives its instructions in words that any agent can
follow, and this file is the one record of why.

## Adopting writes one file — 2026-12-30

Why: one file is the least an agent has to read and a person has to
keep. It is put together when a project adopts: the principles, then
the example for the project's starting point. Here the principles stay
written once, in `method.md`; an example that repeated them would
drift from it. It is a copy and not a link, so it can be read on
GitHub, by any agent and by a teammate who just cloned the project,
with any tool, as principle 6 asks. The commit it started from is
noted, so an update can show what changed since. `adopt.md` is an
instruction and not an example `CLAUDE.md`, because what one gives an
agent is an instruction, not a template.

## Adopting asks only what a person can answer — 2026-12-30

Why: a person who does not build software cannot say which step ships
a product, and should not need to. So the agent reads the project
first and asks only what a person can answer: how people use the
product, and how they want to try a change before it ships, on their
own computer, at a link, or both. How the product is deployed the
agent finds out or sets up with the person when it is first needed.
The method names no hosting or other service: services change, the
method is for any tool, and an agent can help a person choose and set
one up without being told how here. The services a person prefers
belong in their project's `method.md` once chosen, or in their own
instructions to their agent.

## CC BY 4.0 — 2026-09-23

Why: the repository is prose, and CC BY is the usual license for it.
MIT is for software; CC0 gives up the credit.
