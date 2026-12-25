# Use the board from your own agent

The board is plain JSON in your project (`.agileagentcanvas-context/` by default), so any coding agent can work on it: Claude Code or Codex in a terminal, Cursor, OpenCode, a cloud session. This page shows how to point that agent at the board and keep its changes valid. You don't need VS Code open while the agent works (except for the optional board tools in step 4).

To have the board start your agent instead, pick **Custom command** on the agent chip and set `agileagentcanvas.agents.customCommand` in your user settings, for example `my-agent run --file {promptFile}`.

## 1. Tell your agents about the board

Run **Agile Agent Canvas: Tell Other Agents About This Board** in VS Code once. It adds a section to `AGENTS.md` that tells an agent:

- where the board is, and that its `README.md` says where each kind of card lives;
- how to find the next story to pick up (`node .agileagentcanvas/aac.cjs query next-up`) and what a story links to (`… trace <id>`);
- to set a story to `in-progress` when it starts and `review` when the code is done, and to put the story id in commit messages;
- to run `node .agileagentcanvas/aac.cjs validate` after changing the board and fix what it reports.

It asks before it writes anything. The rest of `AGENTS.md` stays as it was, and the section sits next to your project rules if you have them. It also writes `.agileagentcanvas/aac.cjs`, a small launcher for those commands, and git-ignores it. After that, the extension keeps the section up to date (for example when you move the board folder) but never adds it again if you delete it.

Most agent CLIs read `AGENTS.md` by themselves (Codex, Cursor, OpenCode, Gemini CLI, Antigravity, Copilot). **Claude Code** reads `CLAUDE.md`: add the line `@AGENTS.md` to it so it reads both.

## 2. Give your agent the AAC skills

**Agile Agent Canvas: Install Framework to IDE** copies the AAC skills into your agent's skills folder: `.claude/skills/` for Claude Code, `.agents/skills/` for Codex, `.cursor/skills/` for Cursor, `.agent/skills/` for Antigravity, and others. Your agent can then run the same steps the Canvas buttons run, for example `/aac-create-story` or `/aac-dev-story`, and write the results into the board.

## 3. Check what it changed

From the project folder:

```bash
node .agileagentcanvas/aac.cjs validate              # every problem on the board; exit code 1 on errors
node .agileagentcanvas/aac.cjs query next-up         # stories ready to pick up
node .agileagentcanvas/aac.cjs trace S-1.2           # a story, its requirements, tests and code
```

**Install Validation Pre-commit Hook** runs the same check before every commit, whoever makes it.

## 4. Give it the board tools (optional)

A card run gets board tools: read the card as it is now, leave a note in its Activity, ask you a question and wait for the answer, propose new cards, hand the card on, search and add to the project memory. **Agile Agent Canvas: Connect an Agent** gives the same tools to an agent you start yourself:

1. Name it ("Claude Code in my terminal"), pick how long it works (1, 7 or 30 days) and press **Connect**.
2. Copy its setup. It is shown once, because it holds the agent's token:
   - **Claude Code:** a `claude mcp add aac_board …` line to run in a terminal. Claude Code keeps it in its own settings, not in your repo.
   - **Codex:** a `codex mcp add aac_board …` line.
   - **Cursor and other MCP clients:** an `mcpServers` block for `.cursor/mcp.json`. It holds the token, so keep that file out of git.
3. The agent now has `board_get_card`, `board_note`, `board_ask` and the rest. Each one takes the card it acts on (`card: "S-1.3"`); `board_list_epic` without a card lists the epics.

The page lists each connected agent with when it last used the board and the card it last touched; **Revoke** cuts it off at once. A connection stops working when it expires; connect again for a new one.

The tools work on this computer while the project is open in VS Code. When it isn't, they answer that Agile Agent Canvas isn't running; open the project and try again. The setup points to `.agileagentcanvas/board-mcp.cjs` (git-ignored, kept current by the extension), so it keeps working after VS Code restarts or the extension updates. Cloud sessions can't reach it.

## Answer the board from a chat app

**Agile Agent Canvas: Link a Chat App** (or **Link a Chat App…** on the Connect an Agent page) gives your chat app the Inbox instead of the card tools: `board_waiting` lists what agents wait on (questions, approvals), `board_answer` and `board_approve` act on one item, `board_status` gives the board at a glance. The chat app asks you before it answers or approves, and each item is acted on once.

- **Claude Code or Claude Desktop on this computer:** copies a `claude mcp add aac_inbox …` line that works for one day while the project is open. It shows under **Chat apps** on the Connect an Agent page; **Revoke** cuts it off.
- **Claude on the web or your phone (preview):** needs a relay that forwards the chat app's calls to this VS Code. There is no hosted relay yet, so this is for trying a relay you run yourself. Claude adds it as a custom connector; ChatGPT needs a Business plan and works on the web only. The page shows the relay's address with **Unlink**.

The chat app's model reads the questions and card titles it is shown, never your code.

## 5. Back in VS Code

Changes made outside VS Code show up on their own: when the board's files change on disk and nothing is unsaved in the editor, the canvas and the board reload (setting `agileagentcanvas.autoReloadExternalChanges`). Run results, the Done gate and the Problems panel then read the new state.

## Cloud sessions

A cloud agent works on a clone of your repository, so commit the board first (**Commit the new board** after Turn This Repo into a Board, or **Commit changes** after a Canvas run). The launcher is git-ignored and points to the extension on your machine, so a cloud session can't run the checks. The section tells agents to skip them there; they run when you pull the branch and open it in VS Code.
