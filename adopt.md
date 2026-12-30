# Adopt Living Requirements

For an agent asked to make a project work by Living Requirements.
Read `method.md` and `examples/` first. They are at
https://github.com/aivarsak/living-requirements.

## In the project

1. Ask what the starting point is, if the person has not said: one
   person, two people, a small team or many teams. Only the
   one-person example is written. For the others, say that its example
   is not written yet, show what `next/` has settled for it, and offer
   the one-person example as the place to start.
2. Create `method.md` at the root of the project. It holds the whole
   of `method.md`, then the whole of the example for the starting
   point, both from the latest commit on `main`. Nothing else is
   copied. If the project already has a `method.md`, ask before
   touching it.
3. Fit the file to this project. Read the project first, and ask the
   person only what it does not show, in plain words they can answer
   without knowing how software is built:
   - **How people use the product:** on the web, through an API or
     through MCP, and on what: a phone, a tablet or a desktop browser.
     These become the names test cases are tagged with.
   - **How they want to try a change before it ships:** on their own
     computer, at a link they can open anywhere, or both.
   - **What else they do differently** from what the file says.

   Do not ask how the product is deployed. If the project can already
   be deployed, write down how. If it cannot, say so, and set it up
   with the person when the first change is ready to ship.

   Write the answers into the file. From here on it is the project's
   own.
4. Add the block below to the project's `CLAUDE.md`, or to
   `AGENTS.md` if the project uses that. Create `CLAUDE.md` if there
   is neither. Put the commit in place of `<commit>`.
5. Documents the project already has, a PRD, notes, tickets, are
   inputs. Do not convert them now. The living files grow from them as
   the work begins.

```md
## Living requirements

We work by Living Requirements. Read this before anything else:

@method.md

It started from
https://github.com/aivarsak/living-requirements at `<commit>` and is
ours to change.

- It says how we work today. When something in it gets in the way or
  is missing, propose a change to it. I decide.
- What would be true for anyone, offer as a pull request to the
  repository above.
- "Update the method" means: fetch the latest, show what changed
  there since `<commit>` and what that conflicts with in ours, and on
  approval take the changes we want and replace the commit above.
```

## Then

6. Tell the person what was created. Nothing else needs setting up:
   the product file, features and tests come as the work begins, in
   `living-requirements/`, as their `method.md` describes.
