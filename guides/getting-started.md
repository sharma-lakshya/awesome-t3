# Your first T3 Code session

[Back to the resource list](../README.md) · [Remote access](remote-access.md)

T3 Code runs a server on a **host environment** containing your project and coding agents. Desktop, web, and mobile are **clients** that connect to it. The **provider** runs the agent session with the harness and account you configure. You select a **model** for that session. [Core concepts](https://t3.codes/docs#core-concepts)

## 1. Install on the host

Choose an installer from the [official download page](https://t3.codes/download) and follow the [platform instructions](https://t3.codes/docs/install). Start with the computer where your code and agent will run. For a remote machine, see [remote access](remote-access.md).

The desktop app sets up the `t3` command on first launch. Its About settings can add it to your PATH. The install guide also covers CLI-only hosts, Windows/WSL, Linux packages, Intel Macs, and mobile clients. [Install guide](https://t3.codes/docs/install)

## 2. Set up an agent

On the Welcome page, set up one agent and complete its provider sign-in. You can also select the environment in Settings → Providers. Installation and authentication happen **on the host**, including inside the selected WSL distribution or on a remote server. Only one ready agent is needed to begin. [Welcome page](https://t3.codes/docs/welcome-page) · [Provider setup](https://t3.codes/docs/install#providers)

Choose a provider and an available model for the task. Provider subscriptions, authentication, and model availability depend on that provider. Consult its guide in the [provider index](https://t3.codes/docs#providers).

## 3. Open a project and start a thread

Add an existing folder or clone a repository with Add Project, then start a new thread for a small, well-defined task. [Projects and cloning](https://t3.codes/docs/source-control#start-clone-or-publish-a-project) · [Threads](https://t3.codes/docs/thread-sidebar#start-a-thread)

| Workspace | Choose it when |
| --- | --- |
| Current checkout | The task needs the existing folder and branch. Threads here share that checkout. |
| New worktree | The task needs its own Git working directory and branch, especially for parallel work. |

[Worktree behavior](https://t3.codes/docs/thread-sidebar) · [Permission modes](https://t3.codes/docs/permission-modes)

For a first prompt, describe the desired change, relevant constraints, and how to verify it. Pick a permission mode you understand, answer any approval requests, and ask the agent to explain its changes and checks.

```text
Review this repository's README and identify one onboarding step that a new
contributor would have to guess. Verify it against the project's configuration.
Update only README.md, then report what you changed and how you verified it.
```

## 4. Review and share

Inspect the [diff and workspace files](https://t3.codes/docs/diffs), run or inspect appropriate checks, and compare the branch against its base as well as reviewing the individual turn. For a pull request, install Git and authenticate your source-control account **on the host**. Then use the thread's Git actions to commit, push, and open a PR. Git actions may need enabling in thread details or Appearance settings. Review the PR and checks before merging. [Source control setup and PRs](https://t3.codes/docs/source-control)

## If something is stuck

- **Agent missing or not signed in:** check the selected environment and provider settings, authentication, and the host's PATH. The [install guide](https://t3.codes/docs/install#providers) covers provider-specific setup and readiness timeouts.
- **Project or remote host missing:** check which environment is selected and whether its server is running. See [remote access](remote-access.md).
- **Update or rollback:** use the [update guide](https://t3.codes/docs/updating) for your installation method and downgrade constraints. Inspect [official releases](https://github.com/pingdotgg/t3code/releases) for versions. Restarts can interrupt work.
- **Further walkthroughs:** [Flavio Copes's deep dive](https://flaviocopes.com/t3-code/) and [Hal Shin's first-PR video](https://www.youtube.com/watch?v=2KP_kolv7SQ) offer independent tours.
