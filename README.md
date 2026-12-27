# Awesome T3 Code

A curated list of community resources for [T3 Code](https://t3.codes).

For the basics, see the official [install guide](https://t3.codes/docs/install), [user guide](https://t3.codes/docs), and [releases](https://github.com/pingdotgg/t3code/releases).

Links and project descriptions checked December 27, 2026.

## Contents

- [Learn](#learn)
- [Host and connect](#host-and-connect)
- [Orchestrate work](#orchestrate-work)
- [Customize the interface](#customize-the-interface)
- [Integrate tools](#integrate-tools)
- [Community](#community)
- [Credits and thanks](#credits-and-thanks)
- [Contributing](#contributing)

## Learn

- [A deep dive into T3 Code](https://flaviocopes.com/t3-code/) — long-form guide to setup, remote access, orchestration, and exercises.
- [T3 Code Handbook](https://flaviocopes.com/ebooks/t3-code-handbook/?preview=1) — structured companion with exercises, readable online without signup.
- [T3 Code cheat sheet](https://flaviocopes.com/t3-code-cheat-sheet/) — reference for shortcuts, composer commands, and CLI flags.
- [Getting started in screenshots](https://t3code.org/guides/getting-started) — illustrated walkthrough from provider setup to a first PR.
- [T3 Code tutorials](https://t3code.wiki/tutorials) — community index covering setup, worktrees, and remote use.
- [T3 Code Atlas](https://github.com/erfnzdeh/t3code-atlas) — interactive architecture map tied to a specific source commit.
- [Setup to first PR](https://www.youtube.com/watch?v=2KP_kolv7SQ) — Hal Shin's video walkthrough of providers, worktrees, review, and remote work.
- [Git workflow video](https://www.youtube.com/watch?v=Z5Ki5T4rMmw) — demonstration of worktrees, diffs, commits, and pull requests.
- [Fazt Code video](https://www.youtube.com/watch?v=dxTdFiE-dQI) — Spanish-language introduction.
- [Japanese-language video](https://www.youtube.com/watch?v=oqR2-dmZ1Q8) — community coverage for Japanese-speaking viewers.
- [T3 Code 小白操作手册](https://www.agidt.com/wp-content/uploads/2026/11/t3-code-manual.pdf) — Simplified Chinese beginner manual from November 2026 (PDF).

## Host and connect

- [T3 Connect guide](https://t3code.org/guides/t3-connect) — independent walkthrough of remote connection.
- [DigitalOcean Marketplace guide](https://docs.digitalocean.com/products/marketplace/catalog/t3-code/) — deployment instructions for its marketplace image.
- [t3code-docker](https://github.com/dizys/t3code-docker) — container image with agents and tooling for a self-managed Docker deployment.
- [wodby/t3code](https://github.com/wodby/t3code) — Debian-based server image for amd64 and arm64.
- [t3flare](https://github.com/spiritledsoftware/t3flare) — experimental self-hosted Cloudflare environment maintained on a best-effort basis.
- [VM Bridge](https://github.com/vkpdeveloper/vmbridge) — runs agent environments on cloud VMs that can sleep when idle.

## Orchestrate work

- [Worktrees guide](https://t3code.org/guides/worktrees) — practical introduction to parallel work and branch isolation.
- [T3 Code Orchestrator V2](https://www.youtube.com/watch?v=gM5z0VV6cpo) — Alexito demonstrates cross-provider delegation, persistent threads, and MCP.
- [Godot workflows](https://github.com/win4r/t3code-workflows-godot) — example review loop and scheduled export-size watch for Godot 4.
- [t3-pstack](https://github.com/chhoumann/t3-pstack) — skills for T3 orchestration and multi-model review.
- [p3-stack](https://github.com/uzairansaruzi/p3-stack) — skills for delegation, worktrees, PR watching, and scheduling.
- [Worker and reviewer templates](guides/orchestration.md#worker-brief) — copyable briefs for delegating implementation and review.

## Customize the interface

Custom frontends and CSS themes can depend on the T3 Code version they target.

- [Captains](https://github.com/SoulSniper-V2/captains) — custom frontend for persistent agent personas and their threads.
- [refurnish](https://github.com/maria-rcks/refurnish) — alternative desktop interface with changed thread and approval layouts.
- [T3 Code Kanban](https://github.com/fingerless-527/t3code-kanban) — attention-oriented board frontend with version-specific releases.
- [T3 Usage Card](https://github.com/augiefra/t3-usage-card) — macOS custom frontend with a persistent sidebar usage card.
- [T3 Usage Monitor](https://github.com/cl4uneck/t3-usage-plugin) — custom frontend for provider quotas and activity.
- [ZiHao256/t3code-extensions](https://github.com/ZiHao256/t3code-extensions) — unofficial extension host and marketplace.
- [T3 Themes](https://t3themes.com) — community theme gallery with [source and submission instructions](https://github.com/chadhs/t3-themes).
- [Dracula](https://github.com/dracula/t3code) — dark theme for T3 Code.
- [T3 Clawd](https://github.com/rohit3a/t3-clawd) — light and dark theme with custom CSS.
- [T3 Code themes](https://github.com/Dave93/t3code-themes) — five light and dark themes.
- [Nyx](https://github.com/Deepusleepy/t3-nyx-theme) — night-sky themes, including a variant with layout changes.

## Integrate tools

- [Deck for T3 Code](https://github.com/hsalazr/deck-for-t3code) — Stream Deck integration for thread status and actions.
- [T3 Code Bar](https://github.com/eliophan/t3code-bar) — macOS and Linux menu-bar view of threads, notifications, and usage.
- [t3-import](https://github.com/paulomanrique/t3code-import) — selective import of supported CLI sessions.
- [maddada/t3code-extensions](https://github.com/maddada/t3code-extensions) — preview-panel web apps and agent skills configured through project hooks.

## Community

- [GitHub discussions](https://github.com/pingdotgg/t3code/discussions) — questions and ideas.
- [Discord](https://discord.gg/jn4EGJjrvv) — community chat.
- [r/t3code](https://www.reddit.com/r/t3code/) — community discussion and examples.

## Credits and thanks

The tutorials, tools, and projects featured here come from generous people in the T3 Code community. I put this list together so their work is easy to find in one place. A big thank-you to everyone who took the time to create and share it.

## Contributing

Suggestions and corrections are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for inclusion criteria. Original list and documentation text is dedicated to the public domain under [CC0-1.0](LICENSE). Linked projects and other third-party material retain their own terms.
