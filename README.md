<div align="center">

# sonamiori-skills

"Lazy" AI skills for prompts, skills, code, reviews and <a href="https://github.com">GitHub</a>:<br>smallest solution, short replies.

<a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square"></a>

</div>

| Skill | What it does | Modes |
| --- | --- | --- |
| [orchestrator](skills/orchestrator/SKILL.md) | Plans a task and writes prompts for a weaker AI in another app. You carry messages between them. | `/orchestrator normal`, `/orchestrator lazy` |
| [co-prompter](skills/co-prompter/SKILL.md) | Writes and shortens prompts. | `/co-prompter normal`, `/co-prompter lazy` |
| [lazy-cowgirl](skills/lazy-cowgirl/SKILL.md) | Writes and improves skills. | `/lazy-cowgirl normal`, `/lazy-cowgirl lazy` |
| [lazy-bugs](skills/lazy-bugs/SKILL.md) | Finds and fixes bugs, ranked by danger. | none |
| [lazy-review](skills/lazy-review/SKILL.md) | Gives a short review of the work done in the current chat. | none |
| [github-work](skills/github-work/SKILL.md) | Explores and downloads GitHub repos, reviews and writes READMEs. | none |

## Installation

With the [skills](https://github.com/vercel-labs/skills) CLI (needs [Node.js](https://github.com/nodejs/node) 22.20 or newer):

```bash
npx skills add zxqhs/sonamiori-skills
```

The CLI asks which skills and agents to use. It installs into the current project; add `-g` to install for all projects.

Without the CLI: download a `SKILL.md` and attach it to a chat with your AI.

`lazy-bugs` fixes confirmed bugs without asking first, except fixes that delete or migrate data, change a public API or add a dependency. Commit your work before you run it.

## License

[MIT](LICENSE)
