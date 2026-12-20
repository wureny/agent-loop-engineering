---
name: agent-loop-engineering
description: How a startup or small team runs software development where coding agents do most of the building and people decide what gets built, and how to carry a product change or pivot through the whole repository. Use this whenever someone wants to set up, audit or repair an agent-driven development process (spec first, checks an agent can run itself, independent agent review, auto-merge with a gate for sensitive changes), asks why their agents keep producing work they cannot trust, or says the product direction, a product rule or a feature has changed and the docs, specs, code, tests and backlog need to follow. Also use it when a repo's CLAUDE.md or AGENTS.md has grown into a product document, or when it is unclear which file is the source of truth for what.
---

# Agent-loop engineering

A way of building software where people decide **what** gets built, agents build it, and machines plus an agent that did not write the change check it. It comes from running this in a real startup repository through a rebuild and a pivot. The parts are ordinary; what makes it work is how they close into a loop, and that the loop survives the product changing under it.

## The idea in four sentences

Nobody reads every line an agent writes, so trust has to come from checks, and most engineering effort goes into making the checks good. An agent can only be left alone on work it can verify by itself, so every promise the product makes needs a way for the agent to see it hold. People spend their attention where judgement is needed: what the product should do, and the few changes that are dangerous to get wrong. Everything a startup believes about its product will change, so each belief lives in exactly one place and the process itself contains none of them.

## What do you need to do?

| Situation | Read |
|---|---|
| Setting the process up in a repo, or checking what a repo is missing | `references/setup.md` |
| Writing, sizing or changing specs, or deciding what belongs in a spec versus the product document | `references/specs.md` |
| You want to see what good looks like: a requirement, a proposal, an impact map | `references/examples.md` |
| The product changed: a pivot, a changed rule, a dropped or reshaped feature | `references/pivot.md` |
| Something in the loop is misbehaving, or you are about to build a piece of it | `references/pitfalls.md` |

Read the principles below first in every case. They are short, and the reference files assume them.

## Principles

**One home for each kind of truth, sorted by how fast it changes.**

| Layer | Answers | Changes when |
|---|---|---|
| Agent instructions (CLAUDE.md, AGENTS.md) | How do we work in this repo? | Rarely. A pivot should not touch it |
| Direction (one product document) | What is the product, for whom, why, and what principles hold right now? | Every pivot |
| Behaviour (specs) | What exactly does the product do today? | Every change in behaviour, through a proposal |
| Code, tests, prompts | How is it done? | Constantly |
| Backlog (issues) | What is left, and who is on it? | Constantly |

Private notes, discussions and pitch material are not a layer. Nothing in the repository points at them.

Each layer has one version. When something changes, the file is rewritten and what no longer fits is deleted; no "previously", no old-versus-new table, no "reference only" folder. Agents read the repository as the truth, and a stale paragraph is an instruction someone will follow. Version control holds the history.

**Decide in words before building in code.** A change in what the product does starts as a short proposal: why, what changes for the user, the exact requirements and scenarios, the build steps. It is its own pull request with no code, and merging it is the approval. The build is a second pull request, checked against the proposal, and it folds the approved spec change into the specs in the same merge so that the main branch never describes something that is not built. Fixes, wording, refactors and tooling skip the proposal. Use OpenSpec for this by default; `references/specs.md` says how, and what to keep if the team uses its own format.

**Separate what code guarantees from what the model is trusted to do well.** A requirement is one or the other. A *guarantee* is something code keeps regardless of what a model outputs (a quoted line is checked against the stored text; one customer's data is unreachable by another). Every scenario of a guarantee is tied to a test or a browser step by name, and the build fails if one is not. An *agent-quality* requirement describes what a model's output should be like and is measured by evals. Writing a quality hope as a guarantee is the most damaging mistake in this whole method: the check goes green because a scripted stand-in passes it, while nothing actually holds the line.

**The agent sees its own work run.** One command runs every static check. Another drives the whole product in a real browser, with a scripted stand-in for any model call so it is free and repeatable, and saves screenshots. The same walk can run against the real model when a prompt changed. "Done" means it was seen working, not that it compiles.

**The reviewer did not write the change, and the change cannot edit its reviewer.** Every pull request is reviewed by a separate agent with read-only access, whose instructions and merge gate are taken from the main branch, not from the pull request. It returns a structured verdict. If it approves, checks pass, and nothing on the sensitive list was touched, the change merges itself. The sensitive list is short and explicit: direction and rules, people's data and who can see it, instructions to agents, proposals, and the checks themselves. Those wait for a founder. Nobody merges their own pull request.

**A person looks before a commit; a founder approves direction.** The agent stops before committing and shows what changed and how to see it. That is the person checking their own agent, and it is separate from project approval, which is the proposal merge and the sensitive gate. Keep the two apart so teammates are never blocked on one founder for ordinary work.

**A mistake made twice becomes a check.** Add a lint rule or a test with a message that says what to do instead. Do not add a sentence to the instruction file; it will grow until nobody reads it, including the agents.

**Reuse before you build.** A small team's attention is the scarcest thing it has, and every home-made tool is something agents must learn and people must maintain. Before building a piece of the process or the product's plumbing, look for something that already does it well: an open-source project, a hosted service, a feature of the platform you are already on, or a write-up of how someone else solved it. Use it as it is, or adapt it; build your own only for what makes your product different, and say what was missing from the existing options when you do. When you adopt something, remove the home-made parts it replaces instead of keeping both.

**The codebase is the largest prompt.** Agents copy what they find. Remove dead code, unused options and patterns you would not want repeated. Mark deliberate shortcuts with a tag and what the real version needs.

## Working inside the loop

For a single change, the cycle is: pick or open an issue, decide which kind of change it is (if unsure, it changes behaviour), propose if needed, build on a branch, run the checks and the walk-through and look at the screenshots, show the person, commit, open the pull request, fix what the reviewer blocks on. Treat the reviewer's blocking points as work to do and its notes as judgement calls; fix the ones that are right, say why for the ones that are not, and do not loop forever polishing.

When you are asked to write or change a prompt, look at real model output before and after. Until evals exist nothing else will tell you it got worse. This skill does not yet cover how to build evals; it only keeps a place for them, by marking which requirements they will measure.

## When reporting to the person

Lead with what is now true and how they can see it. Say plainly what was not verified. When something needs their decision, ask the specific question and say what it blocks; do not hand them a plan to approve when a question would do.
