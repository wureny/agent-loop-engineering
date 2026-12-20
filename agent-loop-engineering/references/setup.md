# Setting up, or auditing, the loop

Build in this order. Each step makes the next one trustworthy, and a team can stop at any point and still be better off. For an audit, walk the same list and report what is missing, weakest first.

At every step, check first whether something that exists already does the job: a spec tool, a hosted database and sign-in, the review action your model provider publishes, your platform's own scheduler. The steps below name the ones we used. Keep it proportionate. In a prototype the backend can be crude; the loop should not be. Do not add infrastructure, options or abstractions before something needs them.

## 1. Sources of truth

- A short agent instruction file: where things go, commands, how a change ships, conventions. No product description beyond a pointer.
- One direction document: what, for whom, why, current principles, the next milestone, words to use and avoid.
- A specs folder, one capability per folder, written as requirements with concrete scenarios.
- An issue tracker for what is left. Not a roadmap document; it goes stale the day it is written. Label what can be picked up now, and let anyone open and take issues.
- An onboarding document for teammates and their agents: the flow from idea to main, where each truth lives, what waits for a founder, what to do when stuck.

## 2. One command that checks everything static

Lint, types, unit tests, spec validation, and scenario coverage. Run it before every push with a hook, and in CI.

- Use lint rules to enforce the module boundaries, with messages that say what to do instead.
- Coverage: a small script that reads the specs, takes every scenario of every guarantee, and fails unless a test or a walk-through step names it. Requirements marked as agent quality are skipped; they belong to evals.

## 3. A walk-through the agent can run

A script that starts the product and drives the full flow in a real browser, desktop and phone sizes, saving screenshots. Model calls go to a scripted stand-in selected by an environment variable, living beside the real calls so both stay in step. A flag runs the same walk against the real model. Keep every model call in one module, one function per output, with its prompt next to it; this is what makes the stand-in possible.

## 4. Spec-first flow

Adopt OpenSpec (see `specs.md`). Proposal pull request (no code) → founder merges → build pull request → approved spec change folded into the specs in that same pull request. Write down which changes skip the proposal.

## 5. CI

Run the check command and the walk-through on every pull request and attach the screenshots. Treat a flaky run as a bug to fix, not to rerun.

## 6. Independent review and the merge gate

- A workflow that runs a reviewing agent on every pull request, from the main branch's copy of the workflow.
- The reviewer gets read-only file tools and the diff prepared as files. It is told what to look hardest for: code that does not match the approved proposal, a weakened principle, a spec claiming more than the code does, one customer reaching another's data, logic errors. It returns a structured verdict and whether the change is sensitive.
- A sensitive-paths file, one pattern per line, read from the main branch.
- The gate: approved, checks green and nothing sensitive → enable auto-merge. Otherwise comment with who it waits for and why.
- Branch protection: required checks, applied to admins too. Write down the manual bypass for the day the gate itself breaks.
- A way to trial a workflow change from a branch before it lands.

## 7. Evals

Until they exist, say so in the onboarding document: a prompt change that makes output worse passes every check. Give evals to a separate agent or session with its own brief, so the builder is not grading itself.

## How to tell it is working

A change that touches nothing sensitive goes from proposal to main without a founder reading code. A teammate who joined yesterday can ship with their own agent. When a check fails, its message tells the agent what to do. The instruction file is not getting longer.
