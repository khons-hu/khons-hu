<a href="https://khns.dev/"><img src="assets/khonsu-moonlight-banner.svg" alt="Patrick. Or khonsu. A midnight-navy banner with a moon over a quiet ridge." width="100%" /></a>

Hi, I'm Patrick. I build small tools and workflows around AI agents, with a focus on reusable skills and checking what agents actually did. My own projects are where I test what works and keep the failures easy to review.

By day I'm a **Customer Support Partner L2** at [Luigi's Box](https://www.luigisbox.com/), which builds search and product discovery for online shops. L2 is second-line technical support. I audit implementations, investigate browser and API behaviour, product feeds and analytics, and turn failures into cases engineering can reproduce.

[khns.dev](https://khns.dev/) is my portfolio, kept as a night log: one numbered index of 22 projects with notes you can page through and share, demo videos, a dated release log, a terminal and a chat guide. Its interface reads in 17 languages, and its [source is public](https://github.com/khons-hu/portfolio) too.

### Current projects

| Project | What it is |
| --- | --- |
| [Khonsu Moonlight](https://marketplace.visualstudio.com/items?itemName=khons-hu.khonsu-moonlight) · [source](https://github.com/khons-hu/khonsu-moonlight) | A midnight-navy VS Code theme with seven optional interactive companions, reversible setup tools, a focus timer and matching Vim, Neovim and terminal colours. |
| [Feedcairn](https://relay.khns.dev/) · [source](https://github.com/khons-hu/feedcairn) | An RSS inbox for AI news, releases and service status, with saved links, backups checked before import and an optional Jev reading order. |
| [Trialkeep](https://github.com/khons-hu/trialkeep) | Six small tools for agent benchmarks, browser tasks, skill comparisons, release checks, claim checks and draft review. Failures stay visible. Source only. |
| [Reasonrook](https://solve.khns.dev/) · [source](https://github.com/khons-hu/reasonrook) | Coding, debugging, logic, prompt and agent-skill exercises, with hints when you need them. Drafts stay in your browser. |
| [Stakeglass](https://odds.khns.dev/) · [source](https://github.com/khons-hu/stakeglass) | A read-only Polymarket research desk with a leaderboard, wallet positions and activity, watchlists, notes and a checklist of official AI company sources. No trades or wallet connection. |
| [Lootlatch](https://github.com/khons-hu/lootlatch) | A Steam item watchlist with EUR price checks, fee estimates and local notes. No Steam login. Source only. |
| [Moonhold](https://github.com/khons-hu/moonhold) | An earlier prototype for pausing before sending something impulsive. Set a timer, write, then decide. The note and the countdown stay in your browser, even after a reload. Source only. |
| [Receipts After Dark](https://yfm-po.itch.io/receipts-after-dark) | An early Godot browser game about inspecting evidence and making the call. |

### Lately

- **31 Oct, small upgrades across nine projects.** Each project's existing tests passed and were re-run in a separate review. Not every change was checked visually or on the live site.
  - Live: Stakeglass exports the shown leaderboard as CSV, Feedcairn gets `/` and `Escape` for search, Reasonrook translates its motion setting, Dots keeps your best score per level and khns.dev opens folded log entries when printing.
  - In public source: Lootlatch shows the change since the previous price check, Moonhold puts the countdown in the tab title and can undo a cleared note, and Trialkeep's draft check no longer flags plain words like `best`.
  - On `main`, not yet on the Marketplace: Moonlight's focus timer takes a custom length.
- **26 Oct, backups that check first.**
  - Live: Reasonrook, Feedcairn and Stakeglass check a backup before it changes anything and refuse invalid or oversized data. Reasonrook also shows how many drafts an import would replace.
  - In public source: Trialkeep's claim reviews keep their evidence, its Agent Bench compares two reports side by side, Lootlatch restores more strictly and a Moonhold timer survives a reload.
- **26 Oct, khns.dev as a night log.** One numbered index for all 22 projects, notes you can page through and a masthead that loads already translated in every language.
- **7 Oct, Moonlight 0.8.0.** All seven companions got new artwork, and the editor's hints, sticky scroll and focus outlines were refined. [Screenshots and the 64-second demo](https://khns.dev/#project/khonsu-moonlight) · [Release notes](https://github.com/khons-hu/khonsu-moonlight/releases/tag/v0.8.0)

The full dated log is on [khns.dev](https://khns.dev/#shipped).

### In progress, private

These two are private, so their links go to my portfolio rather than to source code.

<a href="https://khns.dev/#moonshift-story"><img src="assets/moonshift-learned-crew-46s-poster.jpg" alt="Watch the 46-second Moonshift film on khns.dev. The recorded paths of four salvage robots across Reactor Relay." width="560" /></a>

- [Moonshift](https://khns.dev/#moonshift-story) is my Godot and Python prototype about salvage robots learning to work as a crew. The current 46-second film shows two evaluation missions on Reactor Relay with four robots. A learned coordinator picks each robot's job and route, a policy trained with demonstrations and PPO moves them, and no teacher runs. Both missions delivered all six loads and extracted every robot. A third development mission timed out, so this coordinator has not passed the full qualification and fully learned mission coordination is still unfinished. The earlier 41-second film with teacher-guided coordination is in the [archive](https://khns.dev/#shipped).
- [Queuefolk](https://khns.dev/#project/queuefolk) is a co-op workplace comedy about a fictional support queue. Version 0.19.2 is a private alpha, and a newer browser prototype covers the tutorial, support shifts and lodge activities. The redesign is unfinished and online co-op still needs testing.

### How I work with agents

I build and review personal projects with Codex and Claude, reusable skills and MCP tools. Independent agent reviewers get a bounded question, relevant files and evidence. I make focused fixes, run the required checks and record what is local, tested, deployed or verified live. Jev helps with small decisions and relevance ordering while keeping the sources. The [public skill templates](https://khns.dev/#skills) capture these checks.

My latest [Haiku 5.5 vs GPT-6 Luna evaluation](https://github.com/khons-hu/portfolio/tree/main/reports/haiku-luna-2026-10-08) records 192 primary outcomes on 24 frozen synthetic Python and structured-text tasks, with two repeats at Low and Max. It includes failures, timeouts and sanitized evidence. Native desktop Code and Codex CLI use different hosts, tools and context, so the results describe those workflows and have narrow limits.

I also write [practical model reviews on Unbenchmark](https://unbenchmark.com/user/khons-hu?tab=reviews). They cover coding, writing, small agent decisions and an early computer-use test, with the setup and limits included. The ratings reflect my own usage.

### Earlier work

Master's in Computer Science from TUKE, with a thesis on PPO agents for a multiplayer game and LLM-generated maps. I've also worked on language-learning games, card-personalization software and IBM DOORS NG extensions.

[Dots](https://dots.khns.dev/) · [source](https://github.com/khons-hu/Dots) is a 2023 React and Spring Boot game, now playable in the browser. I refreshed its browser interface in October with matching light/dark themes and phone controls. Guest play needs no account. Reloading starts a new game, and your best score for each level stays in your browser. Other older repositories are kept for reference and are not necessarily maintained.

---

[khns.dev](https://khns.dev/) · [LinkedIn](https://www.linkedin.com/in/patrick-obrtal/) · [X](https://x.com/ptr1337_) · [Steam](https://steamcommunity.com/id/khons_hu/) · [Unbenchmark](https://unbenchmark.com/user/khons-hu?tab=reviews) · Discord: khons.hu
