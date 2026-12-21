<h1 align="center">Agile Agent Canvas</h1>

<p align="center"><b>A kanban board in VS Code where your coding agent works each card.</b><br>
Claude Code, Codex, Gemini CLI, Copilot, Cursor CLI, OpenCode, Pi or Aider picks up a story,<br>
builds it on its own branch, runs your tests, and waits for your approval.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=msayedshokry.agileagentcanvas"><img alt="Install from the VS Code Marketplace" src="https://img.shields.io/badge/VS%20Code-Install-007ACC?logo=visualstudiocode&logoColor=white"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=msayedshokry.agileagentcanvas"><img alt="Installs" src="https://img.shields.io/visual-studio-marketplace/i/msayedshokry.agileagentcanvas?label=installs"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=msayedshokry.agileagentcanvas&ssr=false#review-details"><img alt="Rating" src="https://img.shields.io/visual-studio-marketplace/r/msayedshokry.agileagentcanvas?label=rating"></a>
  <img alt="No API keys" src="https://img.shields.io/badge/API%20keys-none%20needed-f9e2af">
</p>

![The Agents board: an Inbox, epic progress in the sidebar, and stories across Backlog, In Progress and Done, each worked by a coding agent](images/agentic-kanban.png)

## Why people use it

- **Your agent gets a plan, not a prompt.** Every card carries its acceptance criteria, the requirements it traces to, the architecture to respect and your project rules.
- **You approve, it builds.** One branch per story, tests after every step, nothing merges until you say so. Spend is capped per story and per day.
- **No new account, no API key.** It drives the agent CLI you already have, on its own sign-in. No CLI? GitHub Copilot works too.
- **The plan lives in your repo.** Briefs, PRDs, architecture, epics and stories are plain JSON and Markdown in git.

## Try it in 3 clicks

1. [Install it](https://marketplace.visualstudio.com/items?itemName=msayedshokry.agileagentcanvas) in VS Code.
2. Open any repo and press **Start from this repo**. Your agent drafts epics and ready stories; you confirm.
3. Drag a story to **In Progress** and watch your agent work it.

No repo handy? **Try It in 3 Clicks** loads a sample project and runs one story for you.

![The Floor: the agents drawn as pixel art at their desks, one asking a question you can answer from the card](images/floor.png)

## Watch them work

The **Floor** shows your agents at their desks: who is building, who is reviewing, who is waiting on your answer. The **Goal Plan** turns one sentence ("every morning a user sees their top three tasks") into ordered stories with size and risk.

![The Goal Plan page: why this order, where to start, what to watch out for, and the steps in order](images/goal-plan.png)

## Like it?

**⭐ Star this repo** so other developers find it, and [leave a rating](https://marketplace.visualstudio.com/items?itemName=msayedshokry.agileagentcanvas&ssr=false#review-details) on the Marketplace. Both help more than you'd think.

## Report a bug or suggest an idea

[Open an issue](https://github.com/msayedshokry/AgileAgentCanvas/issues). Please include your VS Code version, the extension version, your OS, and the agent CLI you use.

## Where's the source?

The development repository is private for now. The extension is free to use, and every released version keeps the license it shipped with: [LICENSE](LICENSE), with Project rules under [their own terms](ee/LICENSE.md). This repository has the [changelog](CHANGELOG.md), the issue tracker and the Marketplace images.
