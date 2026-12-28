<div align="center">

# sonamiori-skills

"Lazy" AI skills for prompts, skills, code, reviews, logic and <a href="https://github.com">GitHub</a>:<br>smallest solution, short replies.

<a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square"></a>

</div>

<h2 align="center">Lazy</h2>

|Skill|What it does|Modes|
|---|---|---|
|lazy-cowgirl|Writes and improves skills.|`/lazy-cowgirl normal`, `/lazy-cowgirl lazy`|
|lazy-bugs|Finds and fixes bugs, ranked by danger.|none|
|lazy-review|Gives a short review of the work done in the current chat.|none|
|lazy-logic|Finds logical errors and reasons strictly before answering.|`/lazy-logic check`, `/lazy-logic strict`, `/lazy-logic lazy`|

<h2 align="center">Other</h2>

|Skill|What it does|Modes|
|---|---|---|
|orchestrator|Plans a task and writes prompts for a weaker AI in another app. You carry messages between them.|`/orchestrator normal`, `/orchestrator lazy`|
|co-prompter|Writes and shortens prompts.|`/co-prompter normal`, `/co-prompter lazy`|
|github-work|Explores and downloads GitHub repos, reviews and writes READMEs.|none|

<h2 align="center">Installation</h2>

With the [skills](https://github.com/vercel-labs/skills) CLI (needs [Node.js](https://github.com/nodejs/node) 22.20 or newer):

```bash
npx skills add zxqhs/sonamiori-skills
```

The CLI asks which skills and agents to use. It installs into the current project; add `-g` to install for all projects.

Without the CLI: download a `SKILL.md` and attach it to a chat with your AI.

`lazy-bugs` fixes confirmed bugs without asking first, except fixes that delete or migrate data, change a public API or add a dependency. Commit your work before you run it.

<h2 align="center">License</h2>

MIT ([license text on opensource.org](https://opensource.org/license/mit))