---
title: "Slaying the Spire with Sequential Decision Making"
excerpt: "Mini-Spire lets you play the same three fights as an AI agent and compare your decisions turn by turn."
collection: portfolio
header:
  teaser: portfolio/mini-spire.jpg
course_project: "Stanford AA228/CS238 Course Project"
date: 2026-12-16
---

**Shou-Yi (Ray) Hung**, [Guoxuan (Jason) Xu](https://g7xu.dev/), [Yueer Zhou](https://zhouyueer7.github.io/)<br>
*{{ page.course_project }}, {{ page.date | date: "%Y" }}*

[Report (PDF)]({{ '/assets/mini-spire-report.pdf' | relative_url }}) · [Live App](https://mini-spire.vercel.app/) · [Code](https://github.com/g7xu/mini-spire)

{{ page.excerpt }}

We tested seven agents on the same 1,000 held-out runs. An agent that used depth-first search to plan one turn at a time cleared all three fights in 99.6% of runs, compared with 56.8% for the greedy agent.

![Mini-Spire's Versus mode shows a human and the greedy agent facing the same enemy with the same hand.]({{ page.header.teaser | prepend: '/images/' | relative_url }})
