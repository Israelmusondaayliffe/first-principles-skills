# First Principles

Eight small skills that make an AI agent reason from first principles,
grade its evidence, and say the result plainly. They work in Claude
Code and Codex as a plugin, and any skill also works pasted into an
ordinary chat.

Each skill is one plain text file, `skills/<name>/SKILL.md`. Nothing
runs at install time, nothing calls the network, and no other plugin
is needed. Read the files before you install them, as you should with
any skill from the internet.

## Install

**Claude Code.** In a session, run:

```
/plugin marketplace add Israelmusondaayliffe/first-principles-skills
/plugin install first-principles@first-principles
```

On Claude Code 2.1.275 or later, one line does both:

```
/plugin install first-principles --marketplace Israelmusondaayliffe/first-principles-skills
```

From a terminal, the same steps are:

```
claude plugin marketplace add Israelmusondaayliffe/first-principles-skills
claude plugin install first-principles@first-principles
```

Start a new session afterwards.
Skills appear as `/first-principles:<skill>`, for example
`/first-principles:metric-drop`.

**Codex.** From a terminal, run:

```
codex plugin marketplace add Israelmusondaayliffe/first-principles-skills
codex plugin add first-principles@first-principles
```

Then start a new Codex session. `codex plugin list` should show
`first-principles@first-principles` as installed and enabled.

To update later in Claude Code, run `claude plugin marketplace update
first-principles`, then `claude plugin update
first-principles@first-principles`. In Codex, run `codex plugin
marketplace upgrade first-principles`. To remove it, run `claude
plugin uninstall first-principles@first-principles` or `codex plugin
remove first-principles@first-principles`.

**Any other chat.** On GitHub, open
https://github.com/Israelmusondaayliffe/first-principles-skills/tree/main/skills,
then the skill's folder, then `SKILL.md`. Press Raw (or the copy
button) so that you copy the plain text, including the `---` block of
name and description at the top. GitHub's normal view shows that block
as a table, which does not copy correctly. Paste it above your
request:

```
Follow the skill below for this task. Task: [what I want done, on
what material, for whom]. Material follows the skill.

[paste the whole SKILL.md here]

[paste the material here]
```

## How to use it

Ask in your own words. The agent may pick a skill when your request
matches its description, but that varies by app and by what else is
installed: in the tests in `evals/results.md`, Codex picked the
matching skill far more often than Claude Code, which often answered
simple asks without loading one. To be sure, name the skill, or name
the router (`/first-principles:first-principles-router` in Claude
Code, or "use the first-principles-router skill" in Codex). It picks
one skill, says why in its first line, and follows it. It never runs
several skills in a row on its own, and no skill creates files,
tickets or messages. Skills propose; you act.

Claude Code caps the list of skills the model sees at 1% of its
context window by default. When many skills are installed and the list
is full, it drops the descriptions of the skills used least, so a
newly installed plugin's skills can show by name only. In the 2026-12-09
test all eight were listed that way, and Claude Code seldom picked
them on its own. Name the skill or the router, or raise the
`skillListingBudgetFraction` setting (for example to 0.02).

| Skill | Use it when |
| --- | --- |
| first-principles | You doubt the goal, the plan or its assumptions, or work keeps failing. |
| de-clever | Your own writing is fancier than it needs to be. |
| plain-english | Someone without the background needs to understand specialist material. |
| metric-drop | A number moved and you want to know what can be established about why. |
| act-engineer | The goal is clear and you need work someone can start. |
| progress | Work has drifted, or you need a status, catch-up or handoff. |
| encode-lesson | The same mistake has happened again and you want it fixed for good. |
| first-principles-router | You are not sure which of the above fits. |

## The five evidence grades

Every answer from every skill ends with a short Evidence block, five
lines or fewer. Each claim the answer rests on gets one grade:

| Grade | Means |
| --- | --- |
| Direct | A source that was read, or the user, states it. The source is named. |
| Supported | Several separate pieces point the same way. They are named. |
| Inferred | The agent's own reasoning. The chain is shown. |
| Speculative | A guess that other explanations fit as well. |
| Unknown | Not supplied or not found. Where the agent looked is said. |

Answers stay under about 400 words unless you ask for more. Three
rules go with the grades. At least one Unknown is named, or the agent
says nothing material is unknown. Words like "because" are only used
for Direct or Supported claims. A check the agent proposes is not
evidence until it has run.

## Before and after

These are short, made-up examples to show the change each skill makes.
"Before" is a typical unguided answer; "after" is the same request
with the skill.

**first-principles.** Request: "Three sprints on a caching layer and
pages are still slow. Help me finish the cache."

- Before: "Here are five ways to improve your cache hit rate..."
- After: "Three attempts share one premise: the slowness is in data
  fetching. That has not been measured. Before more cache work, time
  one slow page end to end. If most of the time is spent elsewhere,
  the cache can be dropped." Evidence: three failed attempts, Direct
  (you said so). Where the time goes, Unknown (no profile supplied).

**de-clever.** Request: "Make this plain: 'We leverage cutting-edge
synergies to empower stakeholders on their transformation journey.'"

- Before: "We use advanced collaboration to help stakeholders
  transform."
- After: "We help clients change how their teams work." Plus one
  question: "Which clients and what change? The original does not
  say, so I could not keep a specific claim." Evidence: the meaning
  of "synergies" here, Unknown.

**plain-english.** Request: "Explain this to my dad: 'certificate has
expired'."

- Before: "The SSL/TLS certificate's validity period has lapsed, so
  the chain of trust fails."
- After: "Websites carry an ID card that proves they are who they
  say. This site's card is out of date, so the browser cannot confirm
  it is the real site. Do not type a password there. Usually the site
  owner has to renew it; sometimes the computer's clock is wrong, so
  check the date first." Evidence: which of the two it is, Unknown.

**metric-drop.** Request: "Sign-ups fell 40% overnight. Why?"

- Before: "Likely causes include a competitor launch, seasonality or
  a pricing change."
- After: first checks that the sign-up count and the comparison day
  are measured the same way, and whether a tracking release went out
  that night. Then three ranked explanations, each with a test: "If
  the new form broke tracking, then server-side sign-ups will be
  flat." Evidence: no cause is graded Direct until the others are
  ruled out.

**act-engineer.** Request: "I want to launch a paid newsletter."

- Before: a twelve-item launch plan with branding, SEO and a growth
  strategy.
- After: the smallest real version (one paid post to ten people you
  know), three vertical pieces in order with what blocks each, which
  steps are one-way (taking money), and a "Not yet specified" list
  (price, frequency) instead of guesses.

**progress.** Request: "Where does the website rebuild stand?"

- Before: "Good progress overall. The team is close to launch."
- After: what exists and can be checked (four of seven pages live on
  staging), what is blocked and on whom (copy for pricing, waiting on
  you), and the one next step. An earlier note said "forms done";
  that was rechecked and the contact form still fails, so it is
  listed as a gap, not a pass.

**encode-lesson.** Request: "You used American spelling again. Third
time this week."

- Before: "Sorry, I will use British spelling from now on."
- After: states the mistake and its three instances, then proposes
  the strongest fix first: set the spell-check language in the
  project's settings (a setup change), with a rule in the project
  instructions only if that is not possible. Shows that the fix
  would have caught an earlier instance, and waits for your yes
  before changing anything.

**first-principles-router.** Request: "Simplify this contract so my
client signs it faster."

- Before: rewrites the contract clauses.
- After: "Using: plain-english, because legal text is explained, never
  rewritten." Then a plain summary of what the client would agree to,
  with the original clauses unchanged.

## What is in this repository

- `skills/`: the eight skills, each with `agents/openai.yaml` for Codex.
- `.claude-plugin/`: the Claude Code plugin and marketplace files.
- `plugin.json` and `.agents/plugins/marketplace.json`: the Codex
  plugin and marketplace files.
- `evals/router-cases.md`: test requests with the skill the router
  should pick, and `evals/results.md`: what was tested and how.
- `SCOPE.md`: what the plugin will and will not grow into.
- `NOTICE.md`: credits and licenses.

## Credits

The six original skills were written by Israel Ayliffe for a House of
Curiosity workshop, "Using AI From First Principles". Version 1.0.0
renamed `english` to `plain-english`, added the router and
encode-lesson, and adapted methods from pstack by Lauren Tan and from
Matt Pocock's skills, both MIT licensed. The methods were rewritten,
not copied. [NOTICE.md](NOTICE.md) lists what came from where and
carries both license notices.

## License

MIT. See [LICENSE](LICENSE).
