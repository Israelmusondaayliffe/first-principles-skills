# Scope

The plugin has one job: make an agent reason from first principles,
grade its evidence, and say the result plainly.

## In scope

- The eight skills in `skills/`, each a single `SKILL.md` that works
  pasted into any chat.
- One shared vocabulary: the five evidence grades.
- Install files for Claude Code and Codex, and nothing a skill needs
  at run time beyond its own file.

## Out of scope

- Dependencies on any other plugin, skill pack, script or service.
- Tools that act: creating tickets, files, commits, messages or
  posts. Skills propose; the user acts.
- Persistent state such as learning paths, memory files or logs kept
  between sessions.
- Engineering-only branches (git history, test suites, subagent
  swarms). The skills are for general work.
- Separate verdict words. A check that does not settle a claim leaves
  it at its grade.

## Adding a skill

Add one only when all three hold:

1. A real request failed, more than once, because no existing skill
   fit it. Name the requests.
2. Its question is not one the router table already answers.
3. It ships with a router row, a collision rule if needed, an
   Evidence block, an `agents/openai.yaml`, a test request in
   `evals/router-cases.md`, and a before-and-after in the README.

Otherwise, improve an existing skill or leave it out.

## Releasing a change

Raise the version number in all three manifests on every change to a
skill: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`
and `plugin.json`. Claude Code only refreshes an installed copy when
the version changes; without it, `claude plugin update` reports the
plugin as already up to date and keeps the old files.
