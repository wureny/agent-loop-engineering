# Writing and using specs

Specs are the layer that says what the product does today, exactly. They are what a founder approves, what the builder builds against, what the reviewer checks the code against, and what a pivot has to rewrite. Most of the loop's value depends on them being the right size and the right kind.

## OpenSpec by default

Use [OpenSpec](https://github.com/Fission-AI/OpenSpec) unless the team already has a format. It is open source, it gives agents commands for each step, and it validates what they write.

- `openspec/specs/<capability>/spec.md` is what the product does today.
- `openspec/changes/<name>/` is one proposal: `proposal.md`, optionally `design.md`, `tasks.md`, and `specs/<capability>/spec.md` holding only the difference, under `## ADDED`, `## MODIFIED` or `## REMOVED Requirements`.
- Archiving folds the difference into `openspec/specs/` and moves the folder to `openspec/changes/archive/`. Do it in the build pull request.
- `openspec/config.yaml` carries project context and rules into every proposal. Put the two-kinds-of-requirement rule and the word limit for proposals there.
- Run `openspec validate <name> --strict` before pushing and `openspec validate --specs --strict` in the check command. Strict mode treats warnings as failures: a requirement over about 500 characters fails, and a modified requirement must repeat every scenario the current one has.
- Turn its telemetry off in project setup if the team wants that.

With a home-made format, keep the same five properties and little else matters: one folder per capability, requirements with named scenarios, a difference-only proposal that is approved before code, a machine check that the proposal is well formed, and a fold-in step in the build pull request.

## Shape

- One folder per **capability**: something a user can do or the product does for them ("importing statements", "categorization", "tax return"). Not one per screen, module or ticket. A small product has five to ten.
- Each capability is a list of **requirements**. A requirement is one behaviour stated in a sentence or two. If it needs a paragraph, it is several requirements.
- Each requirement has **scenarios**: a concrete situation and what happens, in the user's terms. Scenarios are where the edge cases go, and they are the unit that gets tied to a test.
- Write from the user's side of the screen. No table names, no function names. A founder should be able to approve it without reading code.

## Two kinds of requirement

Decide for each requirement which it is, and mark it in its title.

- **Guarantee.** Code keeps it whatever a model outputs. Every scenario is named by a test or a walk-through step; the build fails otherwise.
- **Agent quality.** What a model's output should be like. Give example inputs and what good output looks like. Measured by evals; skipped by coverage.

The test for which is which: *if the model did the wrong thing, would code stop it?* If not, it is quality, however much you want it to be a guarantee. Often a rule splits in two: the part code enforces (everything kept is shown to the user) and the part the model is trusted with (recognising what to decline).

## The boundary with the direction document

The direction document says what the product is and which principles hold, a sentence each. Specs say how each principle shows up in behaviour. One principle ("every judgement has evidence") typically becomes many scenarios across several capabilities.

- A step in the direction document that needs more than two sentences has spec content in it; move the rest down.
- A new feature adds at most a line to the direction document. Everything else is spec.
- A spec never restates a principle as prose. It states the behaviour that follows from it.
- When they disagree, the direction is newer and the specs are behind; proposals close the gap. Say so in the direction document so nobody treats the gap as a bug in the direction.

## Changing specs

- A change is a proposal: why (two or three sentences, naming the issue), what changes for the user, the requirements added, modified or removed, and tasks grouped so each group can be one pull request.
- A modified requirement replaces the whole block, so carry over the scenarios that still hold. A removed requirement says why and what replaces it.
- Before proposing, search the existing specs for requirements that depend on what you are changing. The common miss is removing a thing that another requirement still refers to.
- If two open proposals touch the same requirement, say which folds in first.
- The build pull request folds the approved change into the specs. Its spec diff should equal what was approved, nothing more.

## Using specs while working

- Before changing behaviour, read the capability's spec, not the code, to learn what is promised.
- When code and spec disagree and nobody decided the change, the code is wrong. Fix it without a proposal.
- When you find behaviour no spec mentions, either it should be specified or it should not exist. Ask which.
- In a pivot, the specs are the checklist: list every requirement that the old belief produced, and decide for each whether it is removed, modified or kept.

## Signs the specs are wrong-sized

- Too coarse: reviewers cannot tell whether the code satisfies a requirement; scenarios say "works correctly".
- Too fine: a wording change needs a proposal; scenarios mention button colours or exact numbers that are tuning values. State tuning values as "a limit" and keep the number in code.
- Wrong kind: a guarantee whose test only exercises the scripted stand-in.

`examples.md` has a weak and a strong requirement, a rule split into its two kinds, and a full proposal.
