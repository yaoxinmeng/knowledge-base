Keep `CLAUDE.md` short, put procedures in skills, and use hooks for anything that must always happen. Commit what the whole team needs, and keep personal taste in your home folder.

Checked against the Claude Code docs in December 2026.

## Which file to use
The options differ in when they load and whether Claude can ignore them.

| | Loads | Can Claude ignore it? | Use it for |
| --- | --- | --- | --- |
| `CLAUDE.md` | Every session | Yes | Facts that are always needed, such as build commands |
| Rules | Every session, or only for matching files | Yes | Conventions for one part of the code |
| Skill | Its description always, the rest when used | Yes, and it may not load at all | Procedures and checklists |
| Agent | In its own separate context | Yes | Searches with a lot of output, independent reviews |
| Hook | On an event, such as after a file edit | No, it is a script | Formatting, blocking edits to generated files |

- **A rule loads only for matching files if it has a `paths` field.** Without one, it costs as much context as `CLAUDE.md`.
- **An agent is for isolation, not for a persona.** It does the work in its own context and returns a summary, so the main session stays short.
- **GitHub Copilot has a similar idea to rules**, in `.github/instructions/`.

## Personal or project
Ask: would a teammate's output be wrong without this?

| Answer | Where | Examples |
| --- | --- | --- |
| Yes | The project, committed | Architecture, conventions, test standards, shared hooks |
| No, it is my taste | `~/.claude/` | Reply style, personal workflows |
| It only matters to me, in this repo | The project's local files, not committed | Local paths, sandbox URLs |
| Yes, in several repos | A plugin (a bundle of skills, agents and hooks) | Company-wide review checklist |

```
~/.claude/
	CLAUDE.md                  personal, in every project
	settings.json              personal settings and hooks
	skills/  agents/  rules/

orders/
	CLAUDE.md                  shared with the team
	CLAUDE.local.md            personal, add to .gitignore
	.claude/
		settings.json          shared settings and hooks
		settings.local.json    personal, add to .gitignore
		rules/python.md
		skills/release/SKILL.md
		agents/reviewer.md
```

When settings files disagree, the local file wins, then the project file, then the personal one. A company's managed settings override all three.

`CLAUDE.md` files have no such order. Claude reads all of them, and if two conflict it may follow either.

## Common approaches

| Approach | Setup | Pros | Cons |
| --- | --- | --- | --- |
| Minimal | A short `CLAUDE.md` and little else | Cheap, little to maintain | Claude has to rediscover how the project works |
| Always loaded | Key knowledge goes in `CLAUDE.md` | Claude always sees it | Costs context in every session, and long files are followed less well |
| Load on demand | A short `CLAUDE.md`, with procedures in skills | Scales to many procedures | A skill may not load when it should |
| Agent teams | Planner, reviewer and similar roles | Clean contexts, independent reviews | Uses more tokens, more to maintain |
| Enforced | Hooks, linters and CI checks | Does not depend on Claude remembering | Only works for rules a script can check |

These combine. Load on demand plus enforced is a good default, with custom agents added only when something needs isolation.

Two tests are often quoted, and both are narrow:
- [ETH Zurich](https://arxiv.org/abs/2602.11988) found that context files gave little or no gain in tasks solved, and raised cost by over 20%. It used 138 GitHub issues from 12 Python repos.
- [Vercel](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) passed 100% of its tests with the knowledge always loaded, and 79% with skills, partly because the skill was not always used. It tested only new Next.js APIs.

Together they suggest writing down what Claude cannot work out from the code, and leaving out the rest.

## When to change the setup

| Sign | Change |
| --- | --- |
| Claude keeps breaking the same written rule | Move it into a hook or CI check |
| `CLAUDE.md` keeps growing | Move procedures into skills, and delete lines Claude follows without being told |
| A skill rarely loads when it should | Say in its description when to use it, or move the key fact into `CLAUDE.md` |
| Reviews or searches fill up the main session | Add an agent |
| Teammates get different results in the same repo | Look for a personal rule that belongs in the project |

## Sharp edges
- **A good personal setup hides gaps in the project's.** The person who has it never sees the problem, so ask a teammate to try without it.
- **A hook that runs after an edit cannot prevent it.** To block an action, use a `PreToolUse` hook, which runs before it.
- **Hooks run with your permissions.** Review changes to a shared `.claude/settings.json` as you would review code.
- **Never put secrets in these files.** The project ones are committed, and Claude reads the instructions into its context.
