<div align="center">

<img src="assets/banner.svg" alt="A painting by Alex Yin: a tall surreal figure with a stained-glass body standing in feathery black-and-white grass under a dark red sky with an orange sun" width="100%" />

# Alex Yin &nbsp;·&nbsp; 尹诗霖

**Self-taught AI researcher, London.** I build agent infrastructure for real, then publish where it breaks.

[![X](https://img.shields.io/badge/X-@AlexSLyin-000000?logo=x&logoColor=white)](https://x.com/AlexSLyin)
[![Agent Road](https://img.shields.io/badge/Agent_Road-website-d9480f)](https://agent-road.brahma-technologies.com/)
[![Apify](https://img.shields.io/badge/Apify-alexsyin-20A34E)](https://apify.com/alexsyin)

</div>

## Currently

- **[Agent Road](https://github.com/SLYysl/agent-road)** ([site](https://agent-road.brahma-technologies.com/)): lets the AI agent on your Mac run commands, move files and manage background jobs on a Windows PC, over Tailscale + SSH. Apache-2.0, Alpha. It has a **Trauma Team** watchdog whose job is to notice when the runner is unwell. The failures are documented.
- **AEGIS**: a CLI harness for black-box evaluation and evidence-linked audit. It records unknown judgments as unknown, which is less exciting than guessing and considerably more honest.
- Writing papers on multi-agent systems and evaluation: what works, what only looks like it works, and how to tell the difference.
- Building practical AI training tools for frontline teams (cafes, salons, film crews).

## Things I've built

| Project | What it is | Honest status |
| --- | --- | --- |
| [**Agent Road**](https://github.com/SLYysl/agent-road) | Remote agent execution and self-healing runner, Mac → Windows (lives on my other account, [SLYysl](https://github.com/SLYysl)) | Alpha. Works on my machines. Yours are a research question. |
| [**aegis**](https://github.com/syin31437-collab/aegis) | CLI-first black-box evaluation, adaptive test search and evidence-linked audit engine. No UI, by design. | Working components, **not** proof that arbitrary software can be evaluated automatically. The README says so too. |
| [**handoff-ring-capture**](https://github.com/syin31437-collab/handoff-ring-capture) | Code, preregistrations, raw runs and paper source for *Dumbass Republic*: one persistent adversary capturing unanchored LLM handoff rings | Everything needed to recompute the paper's numbers from the raw model calls |
| [**signal-harness**](https://github.com/syin31437-collab/signal-harness) | Local intelligence engine and dashboard: 18 bilingual sources, SQLite, a small ontology, zero dependencies | Runs on stock Python 3. Model-agnostic, including models that misread it. |
| [**china-data-for-agents**](https://github.com/syin31437-collab/china-data-for-agents) | Example scripts, MCP configs and prompts so agents can pull structured China data (Weibo, trending topics, app rankings, 股吧) from my Apify Actors | Public pages only, no login required |
| [**eu-uk-compliance-mcp**](https://github.com/syin31437-collab/eu-uk-compliance-mcp) | MCP server for live UK MHRA e-cigarette and EU flavourings/cosmetics (CosIng) regulatory records | Exists because LLMs invent ECID and CAS numbers with great confidence |
| [**247MONEYPRINTER**](https://github.com/syin31437-collab/247MONEYPRINTER) | CS2 skin price monitor across Buff and Steam, with paper trading and dip alerts | Despite the name, it prints nothing. It monitors, simulates, and never buys or sells. Not financial advice. |

## Research

Papers currently under review:

- *Discovery Needs a Hypothesis*: under review, JAIR
- *StructBind*: under review, SN Computer Science
- *Piano-Key Verification*: under review, SN Computer Science
- *Dumbass Republic*: under review, CMOT (Springer). Yes, that is the title. Yes, the maths is sober. Code and data: [handoff-ring-capture](https://github.com/syin31437-collab/handoff-ring-capture).

Related: [tests-that-can-fail](https://github.com/SLYysl/tests-that-can-fail), an agent skill on 30 measured ways AI-written tests, contracts and benchmarks quietly cannot fail.

## How I work

1. Build it for real.
2. Run it until it breaks.
3. Write down exactly how it broke, with the logs.
4. Fix it, or label it as unfixed.

Serious systems engineering, unserious titles, and deadpan humour as a load-bearing component.

## Tech

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white" />
  <img alt="MCP" src="https://img.shields.io/badge/MCP-servers_&_agents-444" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white" />
  <img alt="Apify" src="https://img.shields.io/badge/Apify-Actors-20A34E" />
</p>

## Say hello

- X: [@AlexSLyin](https://x.com/AlexSLyin)
- Agent Road: [agent-road.brahma-technologies.com](https://agent-road.brahma-technologies.com/)
- 中文：我在伦敦做 AI agent 基础设施和研究，欢迎交流。

<div align="center">

<img src="assets/art-blue.svg" alt="A painting by Alex Yin: a symmetric red, white and black ornamental mask-like figure on a bright blue background" width="220" />

<sub>All artwork on this page is mine.</sub>

</div>
