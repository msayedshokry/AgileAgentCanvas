# Changelog

What changed in each release of [Agile Agent Canvas](https://marketplace.visualstudio.com/items?itemName=msayedshokry.agileagentcanvas). The newest release is first. Found a problem? [Open an issue](https://github.com/msayedshokry/AgileAgentCanvas/issues).

## 0.6.14 (2026-12-25)

- **Message a working agent without stopping it.** With Claude Code, **Send now** reaches the agent at its next step, and the page shows when it has read it. It works on cards, Canvas runs and in the chat.
- **Comment on an agent's work.** Press the **+** beside a line of a change, or select text in a document, a card or a reply. Collect your comments and send them to the agent together. A card on its own branch now lists the files it changed, also while the agent works.
- **Chat with the agent anywhere.** A floating chat window opens over Plan, Thread and Agents with the speech bubble at the top or Ctrl+Shift+A. Earlier chats are kept, and one click makes a message about the card you selected.
- **See why runs fail.** **Agents → Usage** shows how many runs failed and why, which agents it hit, and the fix beside it: sign in, switch agent, or what to change.
- **Five more agents, or bring your own.** Grok CLI, Kimi Code, Qwen Code, Factory Droid and Kiro CLI can run your board, chat and Canvas actions. For any other agent CLI, pick **Custom command** and type its command.
- **One clean look.** Plan, Thread and Agents share one top bar and the same text sizes, corners and labels. Canvas cards show their status, what blocks them and their next step; point at the foot of a card for the rest. Connection lines show for the card you point at.
- **Calmer boards and card pages.** Column icons fill as work moves on, and colour on a card means its state. A card's page starts with its state, what blocks it and your next step; the rest folds to one line each until something needs you.
- **Stopped means stopped.** **Stop All Agents** now also ends Canvas runs, chat answers and plans being written. A run you stop says so on its card and is never retried by itself.
- **Failures show at once.** When an agent is signed out, missing or crashes, its card stops within seconds and says why, with the fix, instead of looking busy for up to 15 minutes.
- **Refused means not merged.** When the board won't let an approved card into Done, its code stays on its own branch until the card gets there. If the card's text or its branch changed since the review, it is reviewed again first.
- **Steadier.** A new card is no longer lost, and a card no longer gets stuck, when the board reloads at that moment. A card's next step waits for the last agent to finish. Approved cards survive a short GitHub outage, and Canvas actions save their result where the card shows it.

## 0.6.13 (2026-12-21)

- **Try It in 3 Clicks finishes a story.** The sample project has a small starter story that needs nothing else, so the agent Try It starts can build it, test it and end COMPLETED in about a minute. Before, it picked a story that depended on code the sample doesn't have, and the agent always stopped there.
- **No blank wait.** Try It opens the started story's card as soon as the sample loads, instead of showing nothing while it checks your agent.
- **Fewer refusals in safe mode.** A sandboxed agent that can't run the project's tests is told up front that the board runs them after its run, so it no longer tries and fills the run page with refusals.

## 0.6.12 (2026-12-20)

- **Plan to a goal.** Pick a goal your project states (a success criterion, the vision, an open epic) or type one, and the board's agent works out which cards it needs and in what order. **Why this order** explains the plan: where to start, what to watch out for, and each step's size and risk. A story that isn't ready yet gets a "prepare for development" step, so a plan always has something to start.
- **Goals on the board and canvas.** A goal chip names the goal you focus on and its progress, starts its next step, and dims or hides the cards outside it. Right-click a board or canvas card to add it to a goal or plan one from it.
- **The Floor.** A new view shows your agents as small people at work in a pixel-art world: a card run walks its agent to a desk, tool calls show as icons, and a question raises a red light you can answer from. Switch worlds, describe a new one and let your agent build it, or **Present** the Floor full size on a second screen.
- **Budgets and long sessions.** Give each agent a budget over 5 hours, a day or a week; runs are told what is left, warned near the cap and stopped at it. Claude Code agents can set where their conversation is summarised, and cost estimates now price each Claude model at its own rate.
- **Clearer conversations.** Run and card pages read as questions and answers, use more of a wide window, show tables and code properly, and offer **Jump to latest**. **Send now** gives the agent a message while it works. Code blocks, answers and step output copy with one click.
- **Link a Chat App.** Claude Code or Claude Desktop on this computer can list what your agents are waiting on and answer or approve it for you.
- **Steadier.** Help runs the skill you ask for in the same conversation; an answer shows once, not twice; a question an agent waits on stays in the Inbox; graph updates no longer run during a whole agent session or open the Output panel; and a story whose agent stopped tracking a file is no longer failed by its review every round.

## 0.6.11 (2026-12-17)

- **Find anything, see what you can do.** **Go to Anything** (Ctrl+Alt+G, or Ctrl+K on the canvas) finds any card, document, diagram or recent run by id, title or path; type **>** for actions. **What Can I Do Here?** lists the actions that fit where you are and the card you have open.
- **An easier start.** **Try It in 3 Clicks** loads a sample board and runs one story on your agent. The empty canvas names your agent and offers to start from your repo or an idea. **Set Up Agents** builds a starter team (Dev, Reviewer, Tester) on the agent CLIs you have installed, and **Initialize git here…** sets up a folder that has no repository yet, warning about files that look like secrets.
- **A faster board.** Move around and act on cards from the keyboard (press **?** for the shortcuts). Select several cards to start, assign or move them at once. **Run next N** runs ready stories one after another, each once the one before is approved, with **Stop chain**. A **Board Settings** page and **Careful / Balanced / Hands-off** presets put the main settings in one place.
- **Know who is working and how long it takes.** Runs show the agent's face and name. Buttons and card pages say how long a run usually takes and what it costs on your agent. Connected agents show a dot on the cards they are working on, and Connect an Agent checks that the connection works.
- **Stay in the loop.** You get a notification when a run finishes while VS Code is in the background, and a summary when a `git pull` brings board changes. A card resumed after a usage limit tells you how it ended. You get a heads-up when an agent is close to its limit, with the option to pick a fallback agent.
- **Documents that follow the work.** Drag research or a diagram onto a story or epic, or tick it under **Read first…** on the card's page, and that card's agent runs read it first. A story also reads its epic's documents.
- **What changed since the last run.** A card page shows which fields changed after its last run, and what each one was and is now, with **Run again**. A diagram names what changed on its card, and **Redraw N stale** redraws all outdated diagrams in one run.
- **A tidier Discovery lane.** **Use** on a document suggests what to ask, and remembers what you typed. You can rename sessions, hide older items, and filter long lists (press **/**). Sessions are titled by what you asked (their buttons show when you point at a row, so the title is not cut short), documents can start a new run, and you can pin sessions and documents or show older ones.
- **Steadier.** Agent CLIs installed while VS Code is open show up without a restart. A card opened while VS Code is in the background no longer waits on its spinner. An optional setting commits a story's changes when it reaches Done. Moving a card right after an agent run no longer fails, and a review that sends a card back from Done always does.
- **Usage limits, handled.** The board reads your agent's own limit signal, so a spent limit is caught at once. While auto-advance waits for a reset, the board says when it resumes, and a card on a spent agent waits with **Start at reset** or **Start now** before it even starts.
- **Run on another agent.** A card stopped by a usage limit can run once on another installed agent instead of waiting; name a fallback agent in settings and auto-advance hands limited cards to it by itself. The board keeps its own agent.
- **Canvas AI runs and autopilots wait for the reset too.** A Refine or Help run stopped by a limit offers **Resume at reset**, also after VS Code restarts; an autopilot runs again after the reset.
- **See what is running.** A new status-bar item shows how many runs are going and how many wait for a reset, each opening its card or run page.
- **Diagram from the board,** and a diagram tells you when its card changed since it was drawn, with **Redraw**.

## 0.6.10 (2026-12-14)

- **Resume when your agent's usage limit resets.** A card stopped by its agent's usage limit says when the limit resets and offers **Resume at reset**. The planned resume survives a VS Code restart. A run that stops on an error now names the cause and its fix.
- **Diagrams look like the rest of the Canvas,** follow your VS Code theme, and gain two kinds: timelines (what happened when) and waterfalls (where time went in a request or a run). Pressing Diagram on a card that has one opens it.
- **A tidier Discovery lane.** AI sessions and the documents they wrote fold into one Sessions and one Documents card, in the lanes and the mind map. A card's diagrams show as chips on that card.
- **Hide what you no longer need.** Hide a session or document from the canvas; its files stay. Bring it back with "N hidden · Show" or **Show Hidden Canvas Items**.

## 0.6.9 (2026-12-14)

- **Connect your own agent to the board.** Connect an Agent gives Claude Code, Codex or Cursor started outside VS Code the board tools a card run has: read a card, leave notes, ask you, propose cards. Copy one setup line; revoke it any time.
- **Work on the board from any agent.** Tell Other Agents About This Board adds a short section to AGENTS.md so Claude Code, Codex, Cursor or a cloud session know where the board is, what to pick up and how to check their changes. A new guide covers the rest.
- **Antigravity CLI.** Pick Google's Antigravity CLI as the agent for your cards, with its own models and sign-in.
- **Commit a run's work in one click.** A finished Canvas AI run page has **Commit changes**: it commits only the files that run changed, with a suggested message you can edit. A board you just drafted from a repo has **Commit the new board**, and Turn This Repo into a Board lets you choose which agent and model draft it.
- **Diagrams on any card.** A Diagram button draws a card as an interactive map in its tab. Click a part to open its code, follow what it reaches, and export SVG or PNG.
- **Code Health, architecture drift and branch walkthroughs.** Find import loops, hub files and complex code that changes often, and turn them into tech-debt stories without AI; compare your Architecture card with the code; draw what a branch changed and get a PR summary.
- **Security on the board.** Each story's review checks its change for security. A high or critical finding keeps the story out of Done until a review finds it fixed, and the canvas, the board and the epic pages show which stories have one.
- **Leaner code and better reviews.** Agents follow the Ponytail rules (the smallest change that fully solves the task), stories and epics get **Ponytail Review**, and reviews get the change you name (a pull request, a branch, a commit), even when it is long.
- **Runs wait only when your agent asks.** Every reply ends with a short status line, so a finished run is never left waiting because of how it was worded, and the agent's suggested answers become buttons.
- **Easier to read.** Coloured and dim text across the canvas, board and run pages now reads clearly in light, dark and high-contrast themes.

## 0.6.8 (2026-12-13)

- **Watch cards appear while an agent works.** AI run pages open beside the canvas, and the cards a run creates or changes show up as the agent writes them, marked New or Updated, with the canvas following each new one. The run page lists the cards so far; click one to see it on the canvas. Prefer the old way? Switch off **Runs beside** in the canvas bar.
- **A minimap that matches the canvas.** It shows the lanes and cards as drawn, with a clear box for the part you're looking at, and hides or shows with M.
- **Tidier Plan view.** Lanes pack their cards without gaps or overlap, empty lanes shrink, and a lane whose cards sit under collapsed cards says so, with a button to show them. On a narrow canvas the shortcuts and zoom bars fold into small chips.
- **Cards open where you expect.** A card picked in the Artifacts tree, Next Up or search opens in the view you used last, and the Plan view moves to it, even past a filter or a collapsed card. Each view opens in one tab only.
- **Documents read like documents.** Research, brainstorming and other Markdown a session wrote open as a formatted page with an outline.
- **Turn This Repo into a Board** shows its draft on a page with Create and Discard, and lists what it created.
- **License:** still free to use for any purpose, including at work; redistributing or modifying the extension is no longer allowed. Versions up to 0.6.7 keep their MIT license.

## 0.6.7 (2026-12-12)

- **A fresh Marketplace page** with new screenshots and a quick visual tour.
- **Faster, roomier card tabs.** A card opens faster and uses the whole editor width, with its sections in two columns.
- **Plan view facelift.** Shorter story cards, progress bars on each lane, and lanes that grow to fit an expanded card.
- **Loading spinners** instead of an empty board while a project loads.
- **Answer agents in one click.** The Inbox, card page and Thread view show what an agent asks, with its likely answers as buttons, and your answer reaches the run.
- **Next Up in the Inbox** says what each item is missing.
- The Codeburn spend tracker was removed; card runs still show their own token use.

## 0.6.6 (2026-12-12)

- **Project rules.** Write the rules every skill and agent must follow, such as HIPAA, GDPR or your team's API conventions, or describe them and let your agent draft them. They're saved in an `AGENTS.md` section that every agent reads. On the board, the review step checks each card against the rules, and a card that breaks one can't move to Done. Its tile says which rule it broke, and a board filter lists those cards.
- **Go-to-market skills.** Recent Signal, Positioning and Launch Plan, in a new Go-to-Market tab of Workflows.
- **Shorter, clearer skills.** The core planning, implementation and test skills were rewritten to state their goal first and follow a short checklist.
- **Jira from the board.** Create Jira issues for cards that have none, send changes back field by field, and see which cards differ from Jira.
- **Agent and Workflow Builder.** New agents and workflows are saved in your project's output folder, and the memory of agents you build is shared with your team through git.
- **Schema check from the command line.** `aac schemas` checks your artifact files against their schemas and lists every wrong field, so a CI job can catch a file the board would reject.
- **Fixes:** skills read your settings again and Teach Me Testing starts again; the run page keeps the agent's last line in view; plus fixes to Party Mode, Advanced Elicitation, the sprint scripts, sandboxed Claude Code, Agent Sessions, autopilots and the builders' quality reports.

## 0.6.5 (2026-12-10)

- The Canvas's AI buttons (Refine, Break down, Elicit, …) run on your own agent and open a **run page**. Answer the agent's questions in one click, allow a tool it was refused, or turn on **Speedy** to let it decide and list its assumptions at the end.
- AAC skills and expert roles (Analyst, Product Manager, Architect, Developer and others) are available in Copilot Chat.
- Replies continue the agent's own session on Claude Code, Copilot CLI, Pi, Codex and OpenCode, even after VS Code restarts.
- Documents your AI sessions write appear on the Canvas, and Agent Sessions says what each run was.
- Pick the model each agent runs with. Buttons show they're working and say why they failed.

## 0.6.4 (2026-12-08)

- **Send now:** message an agent while it's still running.
- See what each card and epic cost in agent usage.
- **Autopilots:** add ready-made agents that run on a schedule or on board events and run only the commands they list. Manage them under **Agents → Autopilots**.
- Cards open as full pages, and every agent run has its own page showing what the agent did.
- Card runs start on macOS again.

## 0.6.3 (2026-12-05)

- Watch an agent work from its card: each step on one line with what it returned, a **Chat | Terminal** switch, and a live terminal you can type into (now on by default).
- Cards you drag to start are checked with your tests.

## 0.6.2 (2026-12-02)

- **Start from the code you have.** Open a repo and press one key: your agent reads it and drafts epics and ready stories for you to approve.
- Faster saves that always match the artifact schemas.
- GitHub Issues sync imports each issue once.

## 0.6.1 (2026-12-01)

- Agents on a team can ask their teammates questions.
- Cards you drag to start now hear back from their agent.

## 0.6.0 (2026-12-01)

- **Agentic Kanban on any coding agent.** The board runs stories on the agent CLI you already have (Claude Code, Codex, Gemini CLI, Copilot CLI, OpenCode, Pi and more). Each card gets its own git branch, your tests run after every step, and nothing merges until you approve it. The extension keeps no API keys.
- Follow, steer and undo each card's agent from its page. Agents can lead a team or work on their own.
- **Traceability.** Project validation traces every requirement through stories and tests to code, with a traceability matrix, sign-offs, baselines and CI checks.

## Earlier releases

### 0.5 (June–July 2026)

- **Ideas drawer** for capturing notes next to the canvas (0.5.7).
- **Agentic Kanban auto-advance**: a card can move through its steps on its own, with a structured verdict at each step (0.5.5).
- Visual plans: request changes with comments, then approve a plan to turn it into an epic with stories (0.5.5).
- Agent teams, an agent-to-agent message bus, a run trace for every session and a first Kanban view (0.5.3).
- A 3D view of your project's artifacts with search and filter, a redesigned mind map and a smaller webview bundle (0.5.1).
- More reliable AI output: artifacts are always saved as JSON, and invalid JSON is repaired or retried (0.5.0).

### 0.4 (March–June 2026)

- Your own skill folders and skills from any git repository, in a Skill Catalogue (0.4.3).
- `/help` suggests the right skill for what you describe (0.4.3).
- Code knowledge graph (graphify) and AI usage tracking (Codeburn) integrations (0.4.2, 0.4.4).
- **Jira Cloud**: fetch epics and stories and sync them back (0.4.1).
- One status field per artifact and more reliable saves (0.4.0, 0.4.1).

### 0.3 (March 2026)

- Review and audit workflows: security audit, scope review, design review, verification loop, end-to-end testing and more (0.3.7, 0.3.9).
- Acceptance criteria with progress on story cards, and a tabbed story page for tasks, tests and criteria (0.3.5).
- Each story and epic saved in its own file (0.3.2, 0.3.6).
- Test-case tracking, visible artifact IDs on cards and a rewritten canvas export (0.3.3, 0.3.7, 0.3.8).

### 0.2 (March 2026)

- First release on the Marketplace (0.2.1): the visual canvas and AI-guided planning workflows inside VS Code.
