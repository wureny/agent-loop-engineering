# agent-loop-engineering

A skill that lets a small team put into its own repository the way of working that the Claude Code team at Anthropic, and Lauren Tan and the Grok Bot team, have described in public: agents build, people decide what gets built, and checks carry the trust. Its particular concern is what happens when the product changes direction, which in a startup is every few weeks.

It is an executable version, not another essay. Install it, then ask your agent to set the process up, audit what your repository is missing, or carry a change of direction through everything.

## Who it is for

Teams of two to ten who already build with coding agents, whose product is still moving, and who have nobody working full time on engineering process.

If you want to understand the ideas, read the original talks and posts; they are better sources. If your process is already mature or your product is stable, you will not need most of this.

## What it is for

- **Setting up or auditing the loop**: sources of truth, one check command, a browser walk-through the agent can run, spec-first changes, independent agent review, a merge gate with a short list of sensitive paths.
- **Writing and sizing specs**, with OpenSpec as the default: what is a guarantee the code must keep, and what is a quality bar for a model's output.
- **Pivots**: when the direction, a rule or a feature changes, finding every place the old belief lives and replacing it in an order that does not fight your own reviewer.
- **Pitfalls**: what went wrong for us, and what fixed it.

## What it adds

- **From knowing to doing.** The order to build the pieces in, what each one has to guarantee, and how to tell it is working.
- **Pivots.** When the direction, a rule or a feature changes: how to find every place the old belief lives (documents, specs, open proposals, tests, prompts, the reviewer's own instructions) and replace it in an order that does not set your reviewer against you.
- **Pitfalls at small scale.** What breaks when two people build this on GitHub Actions without a platform team: a pull request that can edit its own judge, a broken gate that blocks its own fix, a model's judgement written down as a guarantee.

## The idea

Nobody reads every line an agent writes, so trust has to come from checks. An agent can only be left alone on work it can verify by itself. People spend their attention on what the product should do and on the few changes that are dangerous to get wrong. Everything a startup believes about its product will change, so each belief lives in one place and the process contains none of them.

## Install

Copy the `agent-loop-engineering` folder into a skills directory:

```sh
git clone https://github.com/wureny/agent-loop-engineering
cp -R agent-loop-engineering/agent-loop-engineering ~/.claude/skills/        # for you, in every project
# or
cp -R agent-loop-engineering/agent-loop-engineering your-repo/.claude/skills/  # for everyone working in one repo
```

Then ask your agent things like "set up an agent-driven development process in this repo", "audit how we ship changes here", or "our direction changed: here is what is different now".

## What is inside

| File | Read when |
|---|---|
| `SKILL.md` | Always: the principles |
| `references/setup.md` | Setting up or auditing |
| `references/specs.md` | Writing, sizing or changing specs |
| `references/pivot.md` | The product changed |
| `references/pitfalls.md` | Building or debugging a piece of the loop |
| `references/examples.md` | You want to see what good looks like |

## Limits

- It has been used in one repository, by a two-person team, through one rebuild and one pivot. Nothing here has been measured.
- It does not yet cover how to build evals. It only keeps a place for them, by marking which requirements they will measure.
- It assumes GitHub and, by default, OpenSpec. With other tools, keep the properties listed in `references/specs.md`.

Issues and pull requests with your own pitfalls are welcome.

## Thanks

To the Claude Code team at Anthropic, and to Lauren Tan and the Grok Bot team, for sharing how they work; the principles here are theirs. To [OpenSpec](https://github.com/Fission-AI/OpenSpec), which the spec workflow is built on. The mistakes are ours.

## License

MIT
