# Awesome T3 Code

An unofficial field guide and curated list for [T3 Code](https://t3.codes), from your first project to remote environments, agent orchestration, and custom interfaces.

## Start here

1. [Getting started](guides/getting-started.md) — install, connect a provider, and start a first thread.
2. [Remote access](guides/remote-access.md) — reach an environment from another device and understand the access choices.
3. [Orchestration](guides/orchestration.md) — coordinate agents, worktrees, and reviews.
4. [Customization](guides/customization.md) — adapt appearance and explore custom interfaces.

Links and project descriptions checked December 27, 2026.

## Contents

- [Upstream and community](#upstream-and-community)
- [Official documentation](#official-documentation)
- [Community learning](#community-learning)
- [Community projects](#community-projects)
- [Contributing](#contributing)

## Upstream and community

- [T3 Code repository](https://github.com/pingdotgg/t3code) — source, development instructions, and the upstream issue tracker.
- [Desktop downloads](https://t3.codes/download) — official installers for macOS, Windows, and Linux.
- [Latest stable release](https://github.com/pingdotgg/t3code/releases/latest) — current stable downloads and release notes.
- [All releases](https://github.com/pingdotgg/t3code/releases) — stable and prerelease builds with their respective changes.
- [Web app](https://app.t3.codes) — upstream browser client for connecting to an environment.
- [iOS app](https://apps.apple.com/us/app/t3-code-remote-claude-more/id6787819824) · [Android app](https://play.google.com/store/apps/details?id=com.t3tools.t3code) — control threads from your phone.
- [Discussions](https://github.com/pingdotgg/t3code/discussions) — upstream GitHub space for questions and ideas.
- [Issues](https://github.com/pingdotgg/t3code/issues) — search known bugs and feature requests before filing one.
- [Discord](https://discord.gg/jn4EGJjrvv) — upstream-linked community chat, subject to its own membership rules.
- [r/t3code](https://www.reddit.com/r/t3code/) — community discussion and examples, with advice that may age quickly.

## Official documentation

The [upstream user guide](https://t3.codes/docs) explains the environment, project, and thread model. Check [release notes](https://github.com/pingdotgg/t3code/releases) for the build you run.

### Setup and providers

- [Install](https://t3.codes/docs/install) — desktop and command-line installation options.
- [Updating](https://t3.codes/docs/updating) — update channels and installed components.
- [Welcome page](https://t3.codes/docs/welcome-page) — first-run setup and provider discovery.
- [FAQ](https://t3.codes/docs/faq) — common setup and usage questions.
- [Permission modes](https://t3.codes/docs/permission-modes) — understand agent access and approval behavior before granting it.
- [Claude](https://t3.codes/docs/providers-claude) — configure the Claude provider and its prerequisites.
- [Codex](https://t3.codes/docs/providers-codex) — set up the Codex provider and sign-in.
- [Copilot](https://t3.codes/docs/providers-copilot) — provider-specific setup and capabilities.
- [Grok](https://t3.codes/docs/providers-grok) — provider-specific setup and requirements.
- [Antigravity](https://t3.codes/docs/providers-antigravity) — connect and configure this provider.
- [ACP](https://t3.codes/docs/providers-acp) — connect compatible agents through the Agent Client Protocol.
- [OpenCode](https://t3.codes/docs/providers-opencode) — configure an OpenCode provider.
- [Pi](https://t3.codes/docs/providers-pi) — provider setup and supported options.
- [Kiro](https://t3.codes/docs/providers-kiro) — Kiro setup and provider-specific behavior.
- [Muse Code](https://t3.codes/docs/providers-muse) — sign-in, models, and agent capabilities.
- [fx](https://t3.codes/docs/providers-fx) — setup for the fx provider.
- [Tools](https://t3.codes/docs/tools) — available agent tools and integration concepts, including MCP.
- [Secrets](https://t3.codes/docs/secrets) — manage values requested by tools and agents.

### Remote access, T3 Connect, and mobile

- [Remote access](https://t3.codes/docs/remote-access) — connect to machines and choose an access method.
- [T3 Connect setup](https://t3.codes/docs/remote-access#t3-connect-recommended) — use one account to connect a desktop or headless host to your devices.
- [T3 Connect troubleshooting](https://t3.codes/docs/t3-connect-troubleshooting) — diagnose pairing and connection problems.
- [Background service](https://t3.codes/docs/background-service) — keep an environment available as a service.
- [Desktop-managed SSH](https://t3.codes/docs/remote-access#desktop-managed-ssh) — let the desktop client start or reuse a remote server over SSH.
- [Linked environments](https://t3.codes/docs/remote-access#link-another-environment) — grant a host permission to delegate work to another machine.
- [Devices](https://t3.codes/docs/devices) — inspect apps on simulators and connected devices from a thread.
- [Mobile notifications](https://t3.codes/docs/mobile-notifications) — configure notifications for work needing attention.

### Orchestration and daily work

- [Subagents](https://t3.codes/docs/subagents) — delegate work and understand child-agent behavior.
- [Outside agents](https://t3.codes/docs/outside-agents) — launch and follow T3 threads from an external MCP client or host script.
- [Portable handoffs](https://t3.codes/docs/portable-handoffs) — understand which context carries over to a new provider session.
- [Workflows](https://t3.codes/docs/workflows) — durable multi-step automation, including schedules and signals.
- [Scheduled tasks and webhooks](https://t3.codes/docs/project-settings#scheduled-tasks-and-webhooks) — run a prompt on a timer or webhook.
- [Source control](https://t3.codes/docs/source-control) — branches, changes, pull requests, and review features.
- [Diffs](https://t3.codes/docs/diffs) — inspect a turn or compare a branch against its base.
- [Multi-repo projects](https://t3.codes/docs/multi-repo-projects) — work with projects containing multiple repositories.
- [Project settings](https://t3.codes/docs/project-settings) — project overrides and worktree options.
- [t3.json](https://t3.codes/docs/t3-json) — project configuration, actions, and setup recipes.
- [Thread sidebar](https://t3.codes/docs/thread-sidebar) — track and organize work across threads.
- [Browser](https://t3.codes/docs/browser) — use browser tools and inspect web work from a thread.
- [Browser import](https://t3.codes/docs/browser-import) — import browser data with the documented scope and limitations.
- [HTML renders](https://t3.codes/docs/html-renders) — display generated HTML in the client.
- [CLI](https://t3.codes/docs/cli) — commands for environments, threads, and other operations.
- [Diagnostics](https://t3.codes/docs/diagnostics) — collect information for troubleshooting.
- [Usage](https://t3.codes/docs/usage) — inspect usage information available from connected providers.
- [Telemetry](https://t3.codes/docs/telemetry) — review upstream telemetry behavior and controls.

### Customize

- [Appearance](https://t3.codes/docs/appearance) — themes, display preferences, and custom CSS.
- [Custom frontends](https://t3.codes/docs/custom-frontends) — load an alternative interface and understand the integration.
- [Keybindings](https://t3.codes/docs/keybindings) — configure shortcuts for recurring actions.
- [Workflow skill](https://github.com/pingdotgg/t3code/blob/main/skills/t3-workflows/SKILL.md) — upstream agent instructions for durable workflow tasks, tied to the repository's current branch.

## Community learning

Independent guides and videos can lag the current interface. Check upstream docs for current settings and behavior.

- [A deep dive into T3 Code](https://flaviocopes.com/t3-code/) — Flavio Copes covers setup, providers, remote access, orchestration, and exercises in a long-form guide.
- [T3 Code Handbook](https://flaviocopes.com/ebooks/t3-code-handbook/?preview=1) — a structured companion with exercises, readable online without signup.
- [T3 Code cheat sheet](https://flaviocopes.com/t3-code-cheat-sheet/) — Flavio Copes's reference for keyboard shortcuts, composer commands, and CLI flags.
- [Getting started in screenshots](https://t3code.org/guides/getting-started) — illustrated walkthrough from provider setup to your first PR.
- [T3 Connect guide](https://t3code.org/guides/t3-connect) — independently maintained walkthrough of remote connection.
- [Worktrees guide](https://t3code.org/guides/worktrees) — practical introduction to parallel work and branch isolation.
- [T3 Code tutorials](https://t3code.wiki/tutorials) — community index covering setup, providers, worktrees, and remote use.
- [T3 Code walkthrough](https://www.youtube.com/watch?v=uLGxb4F3SyI) — upstream walkthrough for seeing the product in action.
- [Setup to first PR](https://www.youtube.com/watch?v=2KP_kolv7SQ) — Hal Shin's 25-minute walkthrough of providers, worktrees, review, and remote work.
- [Git workflow video](https://www.youtube.com/watch?v=Z5Ki5T4rMmw) — community demonstration of worktrees, diffs, commits, and pull requests.
- [Alexito Orchestrator video](https://www.youtube.com/watch?v=gM5z0VV6cpo) — community video on orchestration, useful as a visual example.
- [Fazt Code video](https://www.youtube.com/watch?v=dxTdFiE-dQI) — Spanish-language community introduction.
- [Japanese-language video](https://www.youtube.com/watch?v=oqR2-dmZ1Q8) — community coverage for Japanese-speaking viewers.
- [T3 Code 小白操作手册](https://www.agidt.com/wp-content/uploads/2026/11/t3-code-manual.pdf) — Simplified Chinese beginner manual from November 2026 (PDF).
- [DigitalOcean Marketplace guide](https://docs.digitalocean.com/products/marketplace/catalog/t3-code/) — deployment instructions for its marketplace image, specific to that hosting platform.
- [Git worktree documentation](https://git-scm.com/docs/git-worktree) — underlying Git behavior and commands for separate working trees.
- [Tailscale HTTPS certificates](https://tailscale.com/docs/how-to/set-up-https-certificates) — set up the HTTPS prerequisite for the Tailscale route.
- [T3 Code Atlas](https://github.com/erfnzdeh/t3code-atlas) — interactive community architecture map tied to a specific source commit, so details can drift.

## Community projects

Check each project's installation instructions, permissions, and supported T3 Code version before running community code.

### Hosting and remote environments

- [t3code-docker](https://github.com/dizys/t3code-docker) — container image with agents and tooling for a self-managed Docker deployment.
- [wodby/t3code](https://github.com/wodby/t3code) — Debian-based server image for amd64 and arm64, with stability tags documented by its maintainer.
- [t3flare](https://github.com/spiritledsoftware/t3flare) — experimental self-hosted Cloudflare environment for T3 Code clients, maintained on a best-effort basis.
- [VM Bridge](https://github.com/vkpdeveloper/vmbridge) — runs agent environments on cloud VMs that can sleep when idle, with provider-specific setup and costs.

### Workflows and integrations

- [Godot workflows](https://github.com/win4r/t3code-workflows-godot) — example review loop and scheduled export-size watch, written for Godot 4 and a documented nightly build.
- [t3-pstack](https://github.com/chhoumann/t3-pstack) — skills for T3 orchestration and multi-model review, requiring configured providers.
- [p3-stack](https://github.com/uzairansaruzi/p3-stack) — a T3-oriented skill collection for delegation, worktrees, PR watching, and scheduling.
- [Deck for T3 Code](https://github.com/hsalazr/deck-for-t3code) — Stream Deck integration for thread status and actions, requiring compatible hardware and software.
- [T3 Code Bar](https://github.com/eliophan/t3code-bar) — macOS and Linux menu-bar view of threads, notifications, and usage.
- [t3-import](https://github.com/paulomanrique/t3code-import) — selective import of supported CLI sessions, with broader session selection described by its maintainer. Check the current upstream importer before choosing it.
- [maddada/t3code-extensions](https://github.com/maddada/t3code-extensions) — preview-panel web apps and agent skills configured through project hooks.

### Frontends and extensions

Custom frontend builds can be sensitive to the T3 Code version they target.

- [Captains](https://github.com/SoulSniper-V2/captains) — custom frontend for persistent agent personas and their threads.
- [refurnish](https://github.com/maria-rcks/refurnish) — alternative desktop interface with changed thread and approval layouts.
- [T3 Code Kanban](https://github.com/fingerless-527/t3code-kanban) — attention-oriented board frontend, with releases tied to specific T3 Code versions.
- [T3 Usage Card](https://github.com/augiefra/t3-usage-card) — macOS custom frontend with a persistent sidebar usage card.
- [T3 Usage Monitor](https://github.com/cl4uneck/t3-usage-plugin) — custom frontend for provider quotas and activity, with prebuilt releases targeting specific T3 Code versions.
- [ZiHao256/t3code-extensions](https://github.com/ZiHao256/t3code-extensions) — unofficial extension host and marketplace with its own installation and compatibility requirements.

### Themes

- [T3 Themes](https://t3themes.com) — community gallery for browsing and importing theme JSON, with [source and submission instructions](https://github.com/chadhs/t3-themes).
- [Dracula](https://github.com/dracula/t3code) — dark theme for T3 Code.
- [T3 Clawd](https://github.com/rohit3a/t3-clawd) — light and dark theme with substantial custom CSS, which can depend on UI structure.
- [T3 Code themes](https://github.com/Dave93/t3code-themes) — five light and dark themes, with CSS support dependent on the installed build.
- [Nyx](https://github.com/Deepusleepy/t3-nyx-theme) — night-sky themes, including a variant with layout changes.

## Contributing

Suggestions and corrections are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for inclusion criteria and the information to include. Original list and documentation text is dedicated to the public domain under [CC0-1.0](LICENSE). Linked projects, trademarks, and other third-party material retain their own terms.
