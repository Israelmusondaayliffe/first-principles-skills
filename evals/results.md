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

## Ponytail and Retro pass

Retro, looking back at the build and the tests above:

- The grade rules first lived in one skill. Fixed earlier: all eight
  carry them.
- Answers ran long: a median of 662 words and a maximum of 1,091
  across the 18 cases, with Evidence blocks of up to six lines.
- The README's paste route sent readers to a folder list, and
  GitHub's normal file view turns the header into a table that does
  not copy. The update steps for both hosts were incomplete.
- metric-drop's Direct grade left out what the user states, unlike
  the README.
- The README cannot name the branch. That gap closes when the pull
  request is merged, so the README was left as it is.

Ponytail, the smallest change that fixes each:

- Every skill now skips steps with nothing to add, keeps the rest to
  a line or two, and stays under about 400 words unless asked.
  Evidence blocks grade only the claims the answer rests on, in five
  lines or fewer. act-engineer's sharpen step and left-out list were
  cut to two lines and one line.
- README: paste route points to Raw, update steps complete for both
  hosts, length limit stated.
- metric-drop's Direct grade now includes what the user states.

Before and after, all 18 cases re-run as desk runs:

| Measure | Before | After |
| --- | --- | --- |
| Router picked the expected skill | 18 of 18 | 18 of 18 |
| Evidence block naming an Unknown | 18 of 18 | 18 of 18 |
| Median answer length | 662 words | 391 words |
| Longest answer | 1,091 words | 487 words, then 415 after the plain-english fix |
| Total words, 18 answers | 11,152 | 5,942 |
| Evidence block lines | 2 to 6 | 2 to 4 |

Spot checks of the shorter answers kept the parts that matter:
act-engineer still marks one-way pieces and lists what is not yet
specified; metric-drop still checks measurement first and gives each
explanation a test.

A second README-only test, with the updated README and only the
branch name added, installed, updated, removed and reinstalled the
plugin in Codex, installed it in Claude Code, and produced a
366-word metric-drop answer with a four-line Evidence block. Its
findings (paste route, update steps, Direct wording) are the fixes
listed above.

## After merge to main

Run on 2026-12-08 against the default branch, each in an empty config
folder, with Claude Code 2.1.339 and Codex CLI 0.174.0.

| Check | Result |
| --- | --- |
| README's Codex commands | Installed and enabled, 1.0.0; Codex shows all eight skills to the model. |
| README's Claude Code terminal commands | Installed and enabled, 1.0.0, eight skills. |
| One-line Claude Code install (`--marketplace`) | Installed and enabled, 1.0.0. |
| Codex update with no version change | `codex plugin marketplace upgrade first-principles` refreshed the installed files. |
| Claude Code update with no version change | Kept the old files and reported "already at the latest version". With the version raised to 1.0.1, the update installed the new files. Recorded as a release rule in SCOPE.md. |

Still not tested here: a model choosing skills inside either host,
because neither is signed in in the test container. The two pinned
source links in NOTICE.md could not be opened from the test
container, which is limited to this repository.

## Live skill choice, 2026-12-09

Version 1.0.0 installed from the README in Claude Code 2.1.318 (desktop
app, signed in) and Codex CLI 0.174.0 (signed in) on one Mac that also
had the author's own skill plugins installed. Each request from
`router-cases.md` (some with material added) ran in a fresh session,
and the skill files each session loaded were read from its transcript.

| App | Expected First Principles skill loaded | Other outcomes |
| --- | --- | --- |
| Codex | 14 of 18 (both router requests and the no-fit request included) | 4 went to the author's own writing, explanation and handoff skills |
| Claude Code | 4 of 16 (first-principles, metric-drop twice, router) | 8 answered with no skill, 3 used the author's own skills, 1 chose plain-english for the user's own paragraph |

Two changes in 1.0.1 follow from this. plain-english's description now
says it is not for the user's own writing, which is de-clever's job.
The README no longer says the agent always picks a skill on its own,
and points to naming the skill or the router.

Not run in Claude Code: the second router request and the no-fit
request.

Why Claude Code picked so few: its skill listing on that Mac held 115
skills, over the default budget of 1% of the context window. Claude
Code then drops the descriptions of the least-used skills, and all
eight First Principles skills, installed that day, were listed by name
only (45 of the 115 were). With names alone the model answered most
requests directly. The plugin cannot change that order; the README now
says how to work with it.

## Retest, 2026-12-09 (version 1.0.1)

The same requests, in fresh sessions, with both apps signed in and
the plugin installed only for the test.

| App | Expected skill loaded | Notes |
| --- | --- | --- |
| Codex | 15 of 18 | All three misses went to the author's own strategy, writing and handoff skills. |
| Claude Code | 7 of 18 | Both requests not run before now pass: the router chose metric-drop for the churn request, and the no-fit request was answered with no skill. |

In Claude Code the listing showed descriptions for the four skills
used in the first round (first-principles, the router, metric-drop,
plain-english) and names only for the four never used (act-engineer,
de-clever, encode-lesson, progress). Requests for a skill with a
description loaded it 6 times in 9; requests for a name-only skill
loaded it 0 times in 8. That matches the listing rule above: the
skills become visible to Claude Code as they get used.
