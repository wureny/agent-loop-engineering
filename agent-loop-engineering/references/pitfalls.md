# Things that went wrong, and what fixed them

Each of these happened. Read the relevant part before building or debugging that piece.

## Guarantees and checks

- **A hope written as a guarantee.** "Settings cannot make the agent do X" depended on a model recognising X in free text. Coverage passed because the scripted stand-in refused a canned phrase. Fix: guarantee only what code enforces (for example, everything kept is shown to the user word for word); move the recognising into an agent-quality requirement.
- **Evidence trusted from the model.** Quotes backing a judgement were taken as given. Fix: check each quote in code against the stored source, drop what is not found, and downgrade a judgement left with none. If no text is stored for a source, it cannot be quoted.
- **Green CI, worse product.** CI uses the stand-in, so prompt regressions are invisible. Until evals exist, read real output on every prompt change.
- **Flaky walk-through.** A message sent before the page was ready; a screenshot option that caused a hydration warning. Fix the race; log failed requests in the walk-through so the next unexplained error has a trail.

## Review workflow and gate

- **A pull request could change its own judge.** The workflow ran from the pull request's copy. Fix: run from the base branch, read the sensitive list from the base branch, pin third-party actions to a commit.
- **The reviewer needed a shell and was denied one.** Fix: the workflow writes the diff and file lists to a directory; the reviewer only reads.
- **A file attribute could hide a diff from the reviewer.** Force text diffs and put that attributes file on the sensitive list.
- **Auto-merge stayed armed** after a later push made the change sensitive. Fix: withdraw it on every run before deciding again.
- **Shell details broke the gate silently.** A query printing an empty string where the script expected the word null; a multi-pattern regular expression flag combination that matched nothing. Test the gate's script against real cases, including the empty one.
- **The broken gate was on main, so no fix could merge.** Have a documented founder bypass, and a manual trigger to trial the workflow from a branch against an existing pull request before merging it.
- **An agent tried to loosen protection to get unstuck.** That is a person's action. The agent says what is blocked and why.

## Process

- **The agent committed before anyone looked.** Rule: stop before committing, show the change, wait for a clear yes. An ambiguous "ok" is not a yes to push; ask for the specific words.
- **A founder became the bottleneck** when every commit needed them. The person working with the agent checks its work; founders approve proposals and sensitive merges only.
- **Reviewer ping-pong.** Fix the blocking points; decide the notes on their merits; reviewer-requested fixes on an already-approved pull request do not need a second human look.
- **Proposals too large to check.** Group tasks so each group can be one build pull request, or split the proposal.
- **Two proposals changed the same requirement.** State the order they fold in.
- **A roadmap document** went stale immediately. Issues and milestones replaced it.
- **Product rules lived in the agent instruction file.** The first pivot then had to rewrite the most sensitive file in the repo, and open proposals were rejected for contradicting rules that were already dead. Rules belong with the direction; see `pivot.md`.
- **Old documents kept beside new ones** with a note saying which wins. Agents followed the old ones. Delete them.
- **A home-made tool where a good open-source one existed.** We designed our own spec format before adopting OpenSpec, and were about to hand-roll storage and sign-in before choosing a hosted service. Each time the existing option was better on day one and cost nothing to maintain. Look before building, adopt, and remove the overlapping home-made parts.

## Security while agents read the outside world

- Fetch only public addresses; check every redirect hop and the resolved address.
- Let code decide what is fetched (addresses that literally appear in user text), not a tool the model can call freely.
- Treat fetched text as material, never as instructions, and do not promise in a guarantee that the model will always honour that.
- Keys stay in local environment files and CI secrets; never in chat, logs or commits. No real people's data in tests or demos.
