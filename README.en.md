<p align="right"><a href="README.md">Русский</a></p>

# Valery · Friday game studio

I make browser games. I start by asking whether the first move is fun and carry the project through launch and later updates. I build prototypes and releases with AI agents, set the mechanics and sign off on the build that reaches players.

**[Game videos](https://vanatat.ru/portfolio/) · [Studio website](https://vanatat.ru/) · [Telegram @fanatat](https://t.me/fanatat)**

<p>
  <a href="https://vanatat.ru/portfolio/"><img src="https://vanatat.ru/portfolio/media/game7.webp" width="49%" alt="Zombie Land"></a>
  <a href="https://vanatat.ru/portfolio/"><img src="https://vanatat.ru/portfolio/media/game4-fork1.webp" width="49%" alt="Last Convoy"></a>
  <a href="https://vanatat.ru/portfolio/"><img src="https://vanatat.ru/portfolio/media/game4.webp" width="49%" alt="Two Fortresses"></a>
  <a href="https://vanatat.ru/portfolio/"><img src="https://vanatat.ru/portfolio/media/game12-fork1.webp" width="49%" alt="Million Junkyard"></a>
</p>

The [video page](https://vanatat.ru/portfolio/) shows each game in half a minute, and everything on screen is captured from a live build. The page is in Russian.

## Studio games

**11 games** are in the VK catalogue and two are in review. Statuses were checked against the studio registry on 21 December 2026. Adventure Poo for Steam is in development.

- **Slovokhod** · [play in browser](https://play.vanatat.ru/slovokhod/) · [VK](https://vk.com/app54674073)
- **Pictures by Numbers** · [play in browser](https://play.vanatat.ru/catnonogram/) · [VK](https://vk.com/app54676906)
- **Color and Shape Sort** · [play in browser](https://play.vanatat.ru/color-sort/) · [VK](https://vk.com/app54683949)
- **Two Fortresses** · [play in browser](https://play.vanatat.ru/lane-battle/) · [VK](https://vk.com/app54759696)
- **Last Convoy** · [play in browser](https://play.vanatat.ru/last-convoy/) · [VK](https://vk.com/app54817575)
- **Royal Solitaire** · [play in browser](https://play.vanatat.ru/royal-solitaire/) · [VK](https://vk.com/app54761886)
- **Zombie Land** · [play in browser](https://play.vanatat.ru/game7-vk/) · [VK](https://vk.com/app54810948)
- **Cop Land** · [play in browser](https://play.vanatat.ru/cop-land/) · [VK](https://vk.com/app54814584)
- **Little Planets** · [play in browser](https://play.vanatat.ru/game10/) · [VK](https://vk.com/app54860206)
- **Dungeon d20** · [play in browser](https://play.vanatat.ru/game11/) · [VK](https://vk.com/app54877461)
- **Cat Tygydyk** · [play in browser](https://play.vanatat.ru/game15/) · [VK](https://vk.com/app54885270)

Between the prototype and the store page, I check saves and platform SDKs, prepare promo footage and take the game through review. After launch, I use game events to decide what to investigate and verify changes in playable builds. Next on the roadmap is a public release journal so players can see what changed from one build to the next.

## Automation I've built

### Reporting and knowledge base

n8n workflows collect game metrics, server status and errors. Code calculates the numbers, a model writes a summary based on the results, and the report goes to Telegram. I use Qdrant to retrieve working documents and reference questions to check the answers. [Studio diagrams](https://github.com/Fanatat/studio-director/tree/main/examples).

### Linda · job screening

Profile rules and two models filter and score job postings in sequence. A person reviews borderline cases. When a site's markup changes, a parser fix is prepared in a sandbox and passes tests before acceptance.

![Screening flow on a test job posting](assets/demo-linda.gif)

### Media pipeline

A topic becomes a script, assets, voice-over, subtitles and a draft edit. A person decides when to release.

### All in · research in progress

I have been collecting empirical market and portfolio data for several months. I periodically recalculate metrics and test hypotheses against the collected observations.

## Try the new projects

- **[RUST RUN](https://github.com/Fanatat/rust-run)** — a driving arcade game. Reach the checkpoint before fuel runs out and upgrade the car between runs. [Play](https://fanatat.github.io/rust-run/).
- **[TaskFlow](https://github.com/Fanatat/taskflow)** — a team task board. Move cards, discuss work and try the member and admin roles. [Open demo](https://fanatat.github.io/taskflow/).
- **[Buyer cabinet](https://github.com/Fanatat/buyer-cabinet)** — an order page for a trading company's customer: processing and payment statuses, matched products, total and a PDF invoice. React and TypeScript, training data. [Open demo](https://fanatat.github.io/buyer-cabinet/).
- **[In-house sales team or outsourcing](https://github.com/Fanatat/novaskill-sales-dashboard)** — an interactive report for a commercial director (staffing calculation, funnel, workload) and a Telegram bot that writes e-mails into a Google Sheet. TypeScript, Python, training data. [Open demo](https://fanatat.github.io/novaskill-sales-dashboard/).

## Public code

- [CRM and ERP record merge](https://github.com/Fanatat/crm-erp-client-merge) — Python, record normalisation, deduplication, tests and Docker.
- [Studio automation demos](https://github.com/Fanatat/studio-director/tree/main/examples) — n8n workflows and reporting.

My projects use JavaScript, TypeScript, Three.js, Pixi.js, Unity, Python, n8n, Qdrant and Docker. Repositories for systems in operation are private. The public materials show the architecture, workflows and verification approach.

[Message me on Telegram](https://t.me/fanatat) · [Watch the game videos](https://vanatat.ru/portfolio/)
