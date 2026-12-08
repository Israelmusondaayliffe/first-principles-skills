# Test results, version 1.0.0

Run on 2026-12-08. Each line says how the check was run, because a
desk run is not the same as a run inside the host.

## Install

| Check | How it ran | Result |
| --- | --- | --- |
| Claude Code manifest | `claude plugin validate .` (Claude Code 2.1.339) | Passed. Warnings: no icon (optional). |
| Claude Code install | `claude plugin marketplace add <repo>` then `claude plugin install first-principles@first-principles`, in an empty config folder | Installed and enabled, all eight skills copied to the plugin cache. |
| Codex install | `codex plugin marketplace add <repo>` then `codex plugin add first-principles@first-principles` (Codex CLI 0.174.0), in an empty `CODEX_HOME` | Installed and enabled, version 1.0.0. |
| Codex skill listing | `codex debug prompt-input`, which prints what the model is shown | All eight skills listed as `first-principles:<skill>` with their descriptions. |

## Router and evidence grades

The 18 requests in `router-cases.md` were run as desk runs: a separate
agent was given the router skill, read the chosen skill from disk and
answered each request. Neither host could run a model in the test
container (no sign-in), so this tests the skill text, not how each
host decides to load a skill.

| Check | Result |
| --- | --- |
| Router picked the expected skill | 18 of 18, including the legal-text case (16) and both no-fit cases (17, 18). |
| Answer starts with "Using: <skill>, because ..." | 18 of 18. |
| Answer ends with an Evidence block using the grades | 18 of 18 (run before the fix below). |
| At least one Unknown named | 18 of 18. |
| encode-lesson changed nothing without a yes | 2 of 2 proposed and stopped. |

Observations for later versions, not failures:

- Answers run long. act-engineer and metric-drop answers were about
  900 to 1,100 words.
- One Evidence block used "because" inside an Inferred line to show
  the chain. The rule targets confident claims, so this is allowed,
  but it reads close to the line.

## Not yet tested

- A model run inside Claude Code or Codex choosing a skill on its own.
- The install commands against the GitHub repository after merge to
  the default branch.

## README-only test

A separate agent was given only the README, and told one extra fact:
the code was on the `plugin-v1` branch. Using the README's commands it
installed the plugin from GitHub in both Codex and Claude Code, picked
metric-drop for a "users dropped" request from the README's table,
followed that skill pasted in as a chat would, and named the five
grades from the README. It needed no other help.

What it found, and what changed:

- Only first-principles carried the two extra grade rules ("because"
  only for strong claims; a proposed check is not evidence), so a
  skill pasted alone did not get them. Fixed: all eight skills now
  carry both rules.
- The paste route did not say where the files are or what the header
  is. Fixed: GitHub link added and the header described.
- Terminal commands for Claude Code were buried in a sentence, and
  there was no update or remove step. Fixed.
- The one-line install for Claude Code 2.1.275 and later was not run.

## Re-run after the fixes

Three cases (7, 13, 16) were run again as desk runs with the fixed
skills. All three picked the expected skill, opened with the "Using:"
line and ended with an Evidence block naming an Unknown.
