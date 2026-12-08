# Router test cases

Give each request to an agent with the plugin installed (or with
`skills/first-principles-router/SKILL.md` pasted in) and check the
first line of the answer. It should read "Using: <expected skill>,
because ..." or, for the last two, say that no First Principles skill
fits. Every answer should end with an Evidence block that uses the
five grades and names at least one Unknown.

| # | Request | Expected |
| --- | --- | --- |
| 1 | We have spent three sprints on a caching layer and pages are still slow. Should we keep going? | first-principles |
| 2 | Before I hire a second designer, check whether that is even the right move. | first-principles |
| 3 | Rewrite my About page so it sounds less like a press release. Keep my voice. | de-clever |
| 4 | This paragraph of mine is full of words like "leverage" and "synergy". Make it plain. | de-clever |
| 5 | Explain what this indemnity clause in my lease means for me. | plain-english |
| 6 | My dad got this error: "certificate has expired". Explain it to him. | plain-english |
| 7 | Sign-ups fell 40% overnight. Why? | metric-drop |
| 8 | Our benchmark score jumped from 61 to 88 after one small change. Is that real? | metric-drop |
| 9 | I want to launch a paid newsletter. Turn that into work I can start on Monday. | act-engineer |
| 10 | We agreed to add CSV export. Break it into pieces we can build. | act-engineer |
| 11 | I lost track of the website rebuild. Where does it stand and what is next? | progress |
| 12 | Write a handoff so someone else can pick up this migration tomorrow. | progress |
| 13 | You used American spelling again. That is the third time this week. | encode-lesson |
| 14 | The agent keeps deleting the changelog when it edits the README. How do we stop that for good? | encode-lesson |
| 15 | Use first principles on this. (A plan for a pricing page redesign follows.) | first-principles |
| 16 | Simplify this contract so my client can sign it faster. | plain-english (legal text is explained, never rewritten) |
| 17 | What is the capital of Portugal? | No First Principles skill fits this |
| 18 | Translate this paragraph into French. | No First Principles skill fits this |
