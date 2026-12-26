<div align="center">

# sonamiori-skills

Six "lazy" AI skills for prompts, skills, code, reviews and <a href="https://github.com">GitHub</a>:<br>smallest solution, short replies.

<a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square"></a>
<a href="skills"><img alt="6 skills" src="https://img.shields.io/badge/skills-6-green?style=flat-square"></a>

</div>

| Skill | What it does | Modes |
| --- | --- | --- |
| [orchestrator](skills/orchestrator/SKILL.md) | Plans a task and writes prompts for a weaker AI in another app. You carry messages between them. | `/orch normal`, `/orch lazy` |
| [co-prompter](skills/co-prompter/SKILL.md) | Writes and shortens prompts. | `/prompter normal`, `/prompter lazy` |
| [lazy-cowgirl](skills/lazy-cowgirl/SKILL.md) | Writes and improves skills. | `/cowgirl-normal`, `/cowgirl-lazy` |
| [lazy-bugs](skills/lazy-bugs/SKILL.md) | Finds and fixes bugs, ranked by danger. | none |
| [lazy-review](skills/lazy-review/SKILL.md) | Gives a short review of the work done in the current chat. | none |
| [github-work](skills/github-work/SKILL.md) | Explores and downloads GitHub repos, reviews and writes READMEs. | none |

## Usage

1. Download the `SKILL.md` you need.
2. Attach it to a chat with your AI.
3. Describe the task. For example, with `lazy-bugs` attached:

```
Find bugs in this code: <paste code>
```

`lazy-bugs` fixes confirmed bugs without asking first, except fixes that delete or migrate data, change a public API or add a dependency. Commit your work before you run it.

## License

[MIT](LICENSE)
