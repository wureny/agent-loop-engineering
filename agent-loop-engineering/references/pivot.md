# Carrying a product change through the repository

Startups change their minds: after customer conversations, after research, after thinking. The size varies from a reworded principle to a different customer. The method is the same at every size, and the goal is always the same: **when you are done, an agent reading the repository cold could not tell the product was ever different.**

The danger is not the big rewrite. It is the half-applied change: a direction document that says one thing, a rule test that enforces the old thing, an open proposal written under the old rules, and a reviewer faithfully blocking new work for contradicting text nobody believes any more.

## 1. Pin down the change before touching a file

Write three short lists, in the conversation, not in the repo:

- **Now true.** Each as one sentence a stranger would understand.
- **No longer true.** Name the specific rule, promise or feature that dies. A pivot described only as additions leaves the old thing alive.
- **Not yet decided.** What the person has not said and you would otherwise have to invent.

Read what the person said for what they mean; a pivot is usually explained loosely and in a hurry. Restate anything ambiguous in one clause and carry on. For the undecided list, ask only the questions whose answers change what you write, say what each one blocks, and keep working on everything that does not depend on them. Never fill a gap in the direction with your own guess and never soften a decision you were given because the old rule felt safer.

Then name the size, because it sets the path:

| Size | Example | Path |
|---|---|---|
| Wording | A term we no longer use | One pull request, sweep and replace |
| Feature | A step is dropped or reshaped | Proposal, then build |
| Rule | A principle reverses ("ask first" becomes "no need to ask") | Direction change first, then proposals for each affected spec |
| Direction | Different customer, different core flow | Direction change first, then re-cut specs, open work and backlog |

## 2. Build the impact map

Walk the layers from slowest to fastest and list every place the old belief lives. Search for the vocabulary of the old belief, not only its name: the nouns the product used, the rule's wording, the names of screens and functions built for it.

Check each of these and write one row per finding:

- The direction document: what it is, who it is for, how it works, principles, what the next milestone is, the words to use and avoid.
- Agent instructions: any product statement that leaked in.
- Specs: requirements to modify, remove or add. Note which are guarantees.
- Open proposals and their pull requests, written under the old rules.
- Branches and uncommitted work in flight. Parked work too.
- Tests that enforce a rule, and the coverage mapping that names scenarios.
- Prompts: the framing a model is given often encodes the old product more deeply than any document.
- User-facing copy, the browser walk-through script, and seeded or scripted data.
- Evals and their cases.
- The reviewer's instructions and the sensitive list, where they name a rule or a file.
- Onboarding documents and the README one-liner.
- The backlog: issues and milestones that no longer make sense, and new ones that are now needed.
- Things outside the repository that you can see but should not change on your own: the website, application or pitch material. List them for the person.

`examples.md` has a filled-in map. The map is a table: place, what is stale, action (rewrite, remove, keep), and which open question blocks it, if any. Show it to the person before changing things. It is the fastest way for them to catch a misunderstanding, and it is usually longer than they expect.

## 3. Apply it in dependency order

The order matters because reviewers and other agents judge every change against what the main branch says today.

1. **Direction first.** One pull request that rewrites the direction document and its principles. A founder merges it. Until this lands, any proposal under the new direction contradicts the repository and a correct reviewer will reject it.
2. **Open proposals.** Amend each to the new direction or close it. Do not let one merge under rules that no longer exist.
3. **Specs, through proposals.** For each affected capability, remove what died, modify what changed, add what is new. A removed guarantee takes its tests with it in the same build; a new guarantee arrives with its tests. If two proposals change the same requirement, say which is folded in first.
4. **Code, prompts and copy.** Delete code for dropped features instead of hiding it behind a flag. Rewrite prompts from the new situation and purpose; do not patch the old framing.
5. **Backlog.** Close issues that no longer apply as "not planned", re-cut milestones, open what is new.
6. **Onboarding and one-liners** last, since they summarise the rest.

Small pivots collapse steps; a wording change is one pull request. But never reorder 1 and 3: specs follow direction.

If the process files (agent instructions, the checks, the review workflow) need more than a changed pointer, product content had leaked into the process. Move it into the direction document as part of this change, so the next pivot is cheaper.

## 4. One version

Rewrite in place. No "we used to", no migration notes for readers, no old-versus-new comparison, no archived copy of the old document kept "for context". Someone will read it as current. The only record of a change belongs where the spec tool keeps approved proposals, and in version control.

## 5. Sweep, then prove it

- Search again for the old vocabulary. Every remaining hit is either deliberate or a miss.
- Run every check and the browser walk-through, and look at the screenshots; old copy hides in screens.
- Confirm every guarantee in the specs is still tied to a test, and that no test enforces something no spec says.
- Read the direction document, one spec and the instruction file as a newcomer would. Do they describe one product?

Finish by telling the person what now holds, what is still stale and why (usually an unanswered question), and what outside the repository they need to change themselves.
