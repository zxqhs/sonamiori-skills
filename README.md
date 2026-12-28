<div align="center">

# sonamiori-skills

"Lazy" AI skills for prompts, skills, code, reviews, logic and <a href="https://github.com">GitHub</a>:<br>smallest solution, short replies.

<a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square"></a>
<a href="#-lazy"><img alt="Skills: 7" src="https://img.shields.io/badge/skills-7-8A2BE2?style=flat-square"></a>
<a href="#-installation"><img alt="Install: npx skills" src="https://img.shields.io/badge/install-npx%20skills-2ea44f?style=flat-square"></a>

<p><a href="#-lazy">Skills</a> · <a href="#-installation">Installation</a> · <a href="#-usage">Usage</a> · <a href="#-license">License</a></p>

</div>

Modes go after the skill name: `/co-prompter lazy`. A dash means the skill has no modes.

<h2 align="center">💤 Lazy</h2>

|Skill|What it does|Modes|
|---|---|---|
|[lazy-cowgirl](skills/lazy-cowgirl/SKILL.md)|Writes and improves skills.|`normal` · `lazy`|
|[lazy-bugs](skills/lazy-bugs/SKILL.md)|Finds and fixes bugs, ranked by danger.|—|
|[lazy-review](skills/lazy-review/SKILL.md)|Gives a short review of the work done in the current chat.|—|
|[lazy-logic](skills/lazy-logic/SKILL.md)|Finds logical errors and reasons strictly before answering.|`check` · `strict` · `lazy`|

<h2 align="center">🧰 Other</h2>

|Skill|What it does|Modes|
|---|---|---|
|[orchestrator](skills/orchestrator/SKILL.md)|Plans a task and writes prompts for a weaker AI in another app. You carry messages between them.|`normal` · `lazy`|
|[co-prompter](skills/co-prompter/SKILL.md)|Writes and shortens prompts.|`normal` · `lazy`|
|[github-work](skills/github-work/SKILL.md)|Explores and downloads GitHub repos, reviews and writes READMEs.|—|

<h2 align="center">📦 Installation</h2>

With the [skills](https://github.com/vercel-labs/skills) CLI (needs [Node.js](https://github.com/nodejs/node) 22.20 or newer):

```bash
npx skills add zxqhs/sonamiori-skills
```

The CLI asks which skills and agents to use. It installs into the current project; add `-g` to install for all projects.

Without the CLI: download a `SKILL.md` and attach it to a chat with your AI.

`lazy-bugs` fixes confirmed bugs without asking first, except fixes that delete or migrate data, change a public API or add a dependency. Commit your work before you run it.

<h2 align="center">📄 License</h2>

[MIT](LICENSE)
