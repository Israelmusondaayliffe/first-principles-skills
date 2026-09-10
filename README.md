# first-principles-skills

Six small skills for working with an AI assistant. Each skill is one plain text file, `SKILL.md`, with a short header and instructions. There is no plugin, no script and no setup. You use one skill at a time, when it fits your task.

They were written for a House of Curiosity workshop, "Using AI From First Principles". The idea behind them: go back to the goal, the facts you have, the limits you face and the assumptions you are making before you choose a method, and check what the AI produced rather than trusting how it sounds.

## The skills

| Skill | What it does |
| --- | --- |
| [first-principles](first-principles/SKILL.md) | Checks the goal, facts, limits and assumptions before proposing the smallest useful approach. Keeps an existing approach when it already fits. |
| [de-clever](de-clever/SKILL.md) | Makes prose that is fancier than it needs to be plain, while keeping meaning, voice and real uncertainty. |
| [english](english/SKILL.md) | Explains technical or specialist material for a capable adult with no background, keeping the details that affect action. |
| [metric-drop](metric-drop/SKILL.md) | Checks the measure, the data and the comparison before investigating why a number changed. Separates possible explanations from established causes. |
| [act-engineer](act-engineer/SKILL.md) | Shapes a clear idea into work someone can start: smallest real version, dependencies, what done looks like. |
| [progress](progress/SKILL.md) | Arranges work into small, checkable steps so progress is easier to see and continue. Status reports describe only work that exists. |

Each file also says when not to use the skill.

## Two ways to use a skill

**Paste it into the current chat.** Open the skill file, copy the whole thing including the header, paste it into your conversation, then add your material and say what you want done. This supplies instructions for that chat only. Nothing is installed, and the AI may still miss an instruction, so check the result. A short way to start:

```
Follow the skill below for this task. Task: [what I want done, on
what material, for whom]. Material follows the skill.

[paste the whole skill file here]

[paste or attach the material here]
```

**Install it.** Some apps store skills and load one when a task matches its description. These routes were checked against the public documentation at the time of writing. Availability depends on your plan, workspace and app version, so read the current documentation and try the skill in a fresh chat before relying on it.

- ChatGPT: on an eligible account, open Plugins in the sidebar, then Skills, then Create, then Upload from your computer. [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt/)
- Claude: make a ZIP that contains one skill folder at its root with `SKILL.md` inside, upload it under Customize, then Skills, and enable it. [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)
- Codex: put the folder at `.agents/skills/<name>/SKILL.md` inside a project, or at `~/.agents/skills/<name>/SKILL.md` for your user. [Build skills](https://learn.chatgpt.com/docs/build-skills)

The files follow the open [Agent Skills specification](https://agentskills.io/specification). Their headers were checked with a format validator. The instructions were checked by running each skill by hand on a real input. Native installation and automatic loading were not tested on every app, and a valid file does not guarantee that a given app will load it for a given task.

Before installing any skill from the internet, including these, read the file first.

## Attribution

The instructions in these six files were written independently for the workshop. The high-level ideas behind them draw on a collected list of command names whose original author could not be identified. No text was copied from that list or from any other skill collection. If you know the origin of that list, an issue on this repository would be welcome.

## License

MIT. See [LICENSE](LICENSE).
