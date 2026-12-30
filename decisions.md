# Decisions

Why the method is the way it is today, where the method and the
examples do not say it themselves. An entry is here only if it holds
an alternative we declined, a cost we accepted, an overrule, or
something still open. What the method or an example already says is
not repeated here. One entry per subject, dated when last settled.
When a decision changes, its entry is rewritten. When what it covers
is gone, the entry goes too. Git keeps the rest.

## The method is principles — 2026-12-30

Why: the method used to require two gates, three named roles and rules
about who writes tests. That is one way of working, and a team can
work in the method's spirit without any of it. What is true for a team
of any size fits on one page, so the method is that page, and the rest
belongs in an example. There is no separate manifesto, because a page
of beliefs beside a page of principles says the same thing twice. The
cost is accepted: "we work by Living Requirements" promises less than
it did, since a team can follow every principle with no gates and no
QA. `next/many-teams.md` says where the gates and roles are.

## Software products, not any shared work — 2026-12-30

Why: most of the principles would hold for other work toward a common
goal. But every setting the method comes from builds software, and
principle 1 says not to build for needs we imagine. It is widened when
it has worked for something else.

## The hook names the product — 2026-10-06

Why: "what the product should do" is the promise itself, and one
subject covers both halves: building to learn finds what it should do,
proof shows it still does. A hook about the team, "knowing what to
build", needed two objects to say the same.

## It works when it works for us — 2026-12-30

Why: measuring the method by whether a newcomer can understand the
files was considered and declined: it would mean building it for
someone else. That a newcomer, a person or an agent, picks up the
context quickly is expected to follow, so the method does not say it.

## An example for each size, one written — 2026-12-30

Why: a single "default" read as the right way unless you object, and
how work moves differs by size. Only the one-person example is
written, because it is the only one in practice. How far each has been
tried is said in the README and not in the example, because the
example becomes a project's `method.md`, where it would mean nothing.
An example is one file, not a shared file with a file per size beside
it: what repeats is pulled out when a second example shows what really
repeats.

## The agent finds text by its structure — 2026-12-30

Why: an agent pays for every line it reads. Three alternatives were
declined. Keeping test cases in a file apart from rules: rules have no
ID, so each test case would have to name its rule by a new ID or by
repeating it, and two files would have to be kept in agreement. A
feature map in the product file: the list of files is the map, and a
second list drifted from it. A rule on how a rule's first line is
worded: the fixed word in front is enough to list it, and more would
dictate how people write. It is not yet measured on a large product.

## A picture for each example — 2026-12-30

Why: a picture of the principles would only repeat their headings, so
the picture is of an example, where there is a flow to show: how a
change goes and who does what. The living understanding sits at the
centre of the loop, because the loop alone looks like any agile loop.
It leaves nuances out, because it is there to be grasped at a glance,
and the text wins where they differ. The HTML is its source, so it can
be corrected when the method changes, which a generated image cannot.

## A project owns its method — 2026-12-30

Why: before, a project kept copies it could not edit, a file of
differences beside them and a personal file on top, with rules for
which one wins. That was more to read and to explain than what it
protected was worth. How one person likes to work lives where their
agent already reads its user instructions, and the method names no
file for it. The cost is accepted: a project's file drifts from this
repository by design, so updating is a comparison of what changed here
since the commit it started from, not a replacement.

## Scenarios keep their steps — 2026-12-30

Why: a scenario's steps repeat some of what the rules say. Overrule:
keeping only the person and their situation, without the steps, was
proposed and declined. It avoided saying a promise twice, but lost the
overview and the end-to-end test. The repetition is accepted, because
each scenario has a test that walks it, so it cannot go stale unseen.
No number of scenarios is fixed; a limit would be arbitrary.

## Capability, rule, test cases — 2026-10-09

Why: these words were chosen over others people will suggest.
Capability over user story, which is a unit of work, and over use
case, which mixes the flow with the promise. Rule over acceptance
criteria, which name the checks one change must pass, not a promise
the product keeps; rule is the word Example Mapping and Gherkin use
beside their examples. Test cases over proof: it is the word people
already use, and proof stays as the idea they serve.

## Slug IDs for features and test cases — 2026-10-09

Why: numbers would say nothing to a reader. A path in front of an ID
would rename test cases whenever features are split or moved. Rules
and capabilities have no ID, because nothing links to them but through
their test cases.

## Test cases name where they are observed — 2026-10-13

Why: a product offering the same capability through web, API and MCP
needs to know how much is proven on each, and prose like "in the UI"
cannot be counted. Surfaces, not test levels: a test case that holds
everywhere lists every surface, so no surface counts as covered by
another's test. Tags sit beside the ID and not in it, so a test case
does not change its ID when it gains a surface. `@` is shared with
`@open`, so no surface is named open. Open: there is no build check
yet, and a web-only test case cannot yet be told from one proven so
far only on the web.

## What this repository holds — 2026-12-30

Why: a stranger should be able to start from here alone, so it holds
only what anyone needs to start. It is text only, with no tool or
script: an example gives its instructions in words, so any agent can
follow them.

## Adopting writes one file — 2026-12-30

Why: it is a copy and not a link, so it can be read on GitHub, by any
agent and by a teammate who just cloned the project. The commit it
started from is noted, so an update can show what changed since. Here
the principles stay written once, in `method.md`: an example that
repeated them would drift from it, so the two are put together only
when a project adopts.

## Adopting asks only what a person can answer — 2026-12-30

Why: a person who does not build software cannot say which step ships
a product, so the agent reads the project and asks only how people use
it and how the person wants to try a change. Naming default hosting or
other services was considered and declined: services change, the
method is for any tool, and an agent can help a person choose one
without being told how here. What a person prefers belongs in their
project's `method.md`.

## CC BY 4.0 — 2026-09-23

Why: the repository is prose, and CC BY is the usual license for it.
MIT is for software; CC0 gives up the credit.
