# Kiro weekly research (2026-12-11)

Findings from headless Kiro CLI sessions for each surface.


---

# Kiro CLI: weekly findings (2026-12-11)

## What is new

**Kiro CLI 3.10.2 (Dec 10, 2026)**
- `/context show` now marks steering files that are too large.
- Typed text appears sooner at the end of the prompt.
- `kiro-cli crew` now downloads the Kiro Crew installer itself over HTTPS.
- Fixes for Windows clipboard and startup, sign-in, `/settings`, mouse, and shell command issues.

**Kiro CLI 3.10.1 (Dec 9, 2026)**
- In a local V3 session, `/mcp` accepts an MCP server's OAuth client secret. Press `Enter` on the server's row to enter it. Press `Ctrl+T` to add, replace, or remove it later.
- You can add MCP servers that sign in without a browser with `kiro-cli mcp add --oauth-mode client-credentials`, plus the client ID and issuer. Kiro never takes the secret on the command line or writes it to the configuration file.
- Each turn's steps fold into one row above the answer.
- The status line shows Jujutsu (jj) changes.
- You can choose when Kiro reviewer runs.
- Fixes for `/settings`, ACP, and terminal status issues.

**Kiro CLI 3.10.0 (Dec 8, 2026)**
- In fullscreen on macOS and Linux, `!` commands run in a live terminal card. Progress bars update in place, and full-screen programs such as the pager behind `git log` or `man` open over the whole screen. Press `Ctrl+\` to switch typing between the program and the chat.
- Setting `chat.mouseCapture` to `off` lets your terminal or tmux keep the mouse in new sessions. `PageUp` and `PageDown` still scroll the conversation.
- In fullscreen, double-click copies the word, path, or URL under the pointer. Triple-click copies the whole row.
- More shell commands are checked against your permission rules.
- Each MCP server gets its own sign-in.
- File path rules stay the same in agents upgraded from V2.

**Kiro CLI 3.9.0 (Dec 7, 2026)**
- In V3 sessions, long shell commands and most subagents run as background jobs. Press `Ctrl+B` to move a running command to the background yourself. Press `Ctrl+G` to watch jobs and subagents.
- Powers built on Agent Plugins 1.1 can ship their own hooks in a `hooks.json` file. These hooks run commands on your machine, so review them before installing a power.
- The `/model` picker was redesigned.
- There is a new workspace-trust flag for ACP clients.

**Models (Dec 9, 2026):** Amazon Ergo Preview is now available to Kiro Enterprise organizations with a profile in `eu-central-1`. An administrator must approve it on EU profiles. It has a 1M-token context window and a 1.2x credit multiplier. Restart the CLI to load the new model list.

**Headless mode docs**
- Run `kiro-cli chat --no-interactive "your prompt"`, or pipe the prompt through stdin.
- A local headless run that names no harness uses V2 by default. Add `--v3` or `--v2` so the run does not depend on the default.
- Use `--trust-all-tools` or `--trust-tools=<list>` because no one is there to approve tool calls.
- A sub-agent's tool call is denied in headless mode unless the parent session's policy also allows it.
- A stored login takes precedence over `KIRO_API_KEY`. Run `kiro-cli logout` to use the API key.
- API keys work only for Pro, Pro+, Pro Max, and Power subscribers.
- Administrator governance rules (MCP restrictions, model access, web fetch) apply to headless sessions. Rules with the status "Client rollout" apply only on V3.

**Recent blog posts**
- Nov 23, 2026: "Your agents run for days: now Kiro CLI keeps up".
- Oct 9, 2026: "Kiro CLI V3 is rolling out as the default experience".
- Oct 20, 2026: "Introducing memory in Kiro IDE and CLI".
- Oct 14, 2026: "Local sandboxing in Kiro: keep agent commands within boundaries".

## Why it matters

- Background jobs mean a slow build or test run no longer blocks the conversation.
- MCP sign-in without a browser makes it possible to connect service-to-service MCP servers, including on machines with no browser.
- Headless runs depend on the harness default. Pinning `--v3` or `--v2` keeps CI behavior predictable, and Enterprise "Client rollout" rules only apply on V3.
- Oversized steering file warnings help you spot context that is costing you tokens.

## What to try this week

- Update to 3.10.2 and run `/context show` to see whether any steering files are flagged as too large.
- Start a long build in a V3 session and press `Ctrl+B` to send it to the background. Use `Ctrl+G` to check on it.
- In fullscreen, run `!git log` to try the live terminal card.
- If you use tmux, set `chat.mouseCapture` to `off`.
- In CI, run `kiro-cli chat --v3 --no-interactive --trust-tools=read_file,grep_search "Find all TODO comments in src/"`, which is the docs' example for limiting a headless run to specific tools.

## Sources

- https://kiro.dev/changelog/
- https://kiro.dev/blog/
- https://kiro.dev/docs/cli/headless/


---

# Kiro IDE: weekly findings (2026-12-11)

## What is new

**IDE 1.7.2 (Dec 9, 2026), from the changelog:**
- You can drag chat session tabs to reorder them. Kiro keeps the order after you reload the window.
- You can rename a session by right-clicking it in the Sessions view and choosing Rename Session. Sessions stored in the cloud can't be renamed there, so rename those from their tab.
- The Remote Environments view now lists dev container configurations in a Dev Containers group. You can open one in the current window or a new window, and each is labeled with its folder.
- Kiro now asks before running commands that set variables.
- Remote SSH failures now come with an explanation.
- MCP servers that need a client secret can now sign in.
- Kiro now shows skills that MCP servers serve.

**IDE 1.6.42 (Dec 4, 2026):** Cloud sessions and cloud configuration are limited to Kiro addresses over HTTPS. MCP install links that are too large to review are now rejected.

**Docs and blog items, seen as titles or navigation only:**
- The docs have an "IDE 1.x" section ("What's new in 1.0", Remote development, Editor, Chat, Experimental).
- The docs list Specs, Bugfix Specs, Steering, Hooks, MCP, Permissions, Custom agents, Workflows, Agent Skills, Powers, Cloud sessions, Memory, Compaction, Kiroignore, and Checkpoints and rewind as shared features. The docs say one agent harness powers the IDE, VS Code, CLI, Web and Mobile, and that your `.kiro/` configuration is shared across them.
- Recent blog titles:
  - "Introducing Kiro for VS Code" (Nov 20)
  - "Remote workspaces bring the IDE to where your code and compute already live" (Nov 20)
  - "Introducing 'Approve for me' in Kiro" (Nov 10)
  - "Introducing memory in Kiro IDE and CLI" (Oct 20)
  - "Local sandboxing in Kiro: keep agent commands within boundaries" (Oct 14)
  - "Spec it safe: shift left and harden your specs with security requirements" (Oct 30)
  - "Kiro powers now support Agent Plugins" (Aug 7)
- The Dec 9 changelog says Amazon Ergo Preview is now available on EU profiles (`eu-central-1`) for Enterprise organizations. It has a 1M-token context window and a 1.2x credit multiplier. To load the latest model list, restart the IDE.

I read only the titles of these blog posts, not their contents, so I can't give details beyond what the titles say.

## Why it matters

- Tab ordering and session renaming help when you run several chat sessions at once.
- Listing dev containers in Remote Environments removes the need to search the Command Palette for the right configuration.
- The prompt before variable-setting commands and the MCP install and cloud connection limits add safety checks.
- MCP client secret support lets the IDE connect to more MCP servers.
- The docs say the IDE shares its `.kiro/` configuration (specs, steering, MCP) with the other surfaces, so setup you do in one place carries over.

## What to try this week

- Update to IDE 1.7.2. Drag your chat tabs into a new order, reload the window, and check that the order holds.
- Right-click a local session in the Sessions view and rename it.
- If your project has dev container configurations, open the Remote Environments view and try the Dev Containers group.
- If you use an MCP server that needs a client secret, try signing in again.
- Read the docs pages for Steering, Hooks, and Specs, and the "Spec it safe" blog post, if you want to add security requirements to your specs.

## Sources

- https://kiro.dev/docs/
- https://kiro.dev/changelog/
- https://kiro.dev/blog/


---

# Kiro WEB: weekly findings (2026-12-11)

## What is new

I found no Kiro Web entry dated within the last week. The newest Web changelog entry is from Nov 30, 2026. The Dec 9, 2026 changelog entry about Amazon Ergo does mention Web: refresh Web in your browser to load the latest model list.

Recent Kiro Web changelog entries, newest first:

- **Nov 30, 2026, Memories in Kiro Web.** You can see and delete the memories in your Kiro account from Web. Open Agent Config, then Memory. You can search and filter by type and by scope. This includes what Kiro learned in the IDE or CLI on any synced device.
- **Nov 16, 2026, Terminal in Kiro Web.** You can run commands in the session's workspace. The terminal opens beside or below the conversation, so you can run builds and tests.
- **Nov 13, 2026, Kiro Web in Europe (Frankfurt).** Web now supports Kiro profiles in `eu-central-1`.
- **Nov 6, 2026, Approve for Me.** This is a model safety check for agent actions. Turn it on in Agent Config > Tool approvals. A model approves safe actions, blocks unsafe ones, and asks you when it is unsure. It applies to new sessions only. It does not apply to autonomous sessions, including sessions started from GitHub comments and scheduled tasks.
- **Oct 28, 2026, Session recaps, guided workflows, reorganized settings.** Agent Config (steering, skills, workflows, memory and more) is now separate from Settings (account, sandbox, API keys and more). Schedule replaces Automations. Workflows now ask for input during planning and review.
- **Oct 12, 2026, Model fallback and workflow step models.** You can choose a fallback model. You can also change the model for a single workflow step.
- **Sep 30, 2026, Workflows in Kiro Web.** Workflows run reusable multi-step agent plans in cloud sessions. Three bundled recipes are `investigate`, `feature-pipeline`, and `publish-pr`.

The Web docs page (updated Nov 17, 2026) describes three ways to work:

- Default interactive mode.
- Spec mode, which covers requirements, a technical design, and an implementation plan.
- Autonomous mode, which plans, implements, and opens a pull request or merge request.

Kiro never merges changes automatically. Web is available on Pro, Pro+, Pro Max, and Power plans. It supports GitHub and GitLab.

Blog posts relevant to Web:

- Sep 14, 2026: "Tackling technical debt at scale with autonomous mode in Kiro Web".
- Aug 18, 2026: "Close the laptop, keep the agent: building with cloud sessions".
- Nov 20, 2026: "Kiro cloud sessions now reach private networks".

## Why it matters

- Specs in the browser end in a pull request that you review. Kiro does not merge it for you.
- Memories carry across the IDE, CLI, and Web, so context is not lost between surfaces.
- Frankfurt support helps teams that need an EU profile.
- Approve for Me and the in-browser terminal reduce interruptions during long sessions.

## What to try this week

- Open Agent Config > Memory in Kiro Web and review what Kiro has stored.
- Start a Spec mode session on a small change. Let it plan requirements, design, and tasks, then open a PR.
- Turn on Approve for Me in Agent Config > Tool approvals and watch which actions get approved or flagged.
- Try the `publish-pr` workflow recipe after enabling Workflows in settings.
- Set up a Schedule task that opens PRs on a cron.

## Sources

- https://kiro.dev
- https://kiro.dev/docs/
- https://kiro.dev/docs/web/
- https://kiro.dev/changelog/
- https://kiro.dev/changelog/web/
- https://kiro.dev/blog/

I did not fetch https://kiro.dev/docs/cli/headless/ because it is not about Web.


---

# Kiro CREW: weekly findings (2026-12-11)

## What is new

- **Crew 0.14.2 (Dec 4, 2026).** Kiro's Chromium can now sign in through its own session when background sign-in fails. You can repair a Bot's changed agent file. A script cron job can close the sessions it opened. The release also fixes MCP server startup, the chat list, and desktop app sign-in.
- **Crew 0.14.1 (Dec 2, 2026).** Fewer chat startup timeouts. The gateway uses less CPU by default when it compares vectors. Browser sign-in is better, with fixes for MCP servers, agent permissions, headless runs, and Remote Crews.
- **CLI 3.10.2 (Dec 10, 2026).** `kiro-cli crew` now downloads the Kiro Crew installer itself over HTTPS.
- **Shared Kiro Crew (blog, Nov 30, 2026).** A whole team can share one crew. Everyone uses the same memory, skills, schedules, webhooks, connected tools, identity, and inference budget. Every request, correction, and approval is recorded against the person who made it. Personal work and private conversations stay out of the shared crew.
  - The crew turns corrections into skills. Skills are files that anyone on the team can read, edit, or retire. You choose whether the crew updates skills on its own or needs approval first.
  - Memory is stored on the crew's disk in a SQLite database with embeddings. You can inspect it, back it up, and export it.
  - The post suggests example crews: code review (can comment and request changes, but can't approve or merge), dependency updates, on-call, bug reproduction, and feedback triage.
- **Conductor mode (blog, Nov 19, 2026).** You give your default Crew agent a goal. It splits the goal into tasks and hands them to worker agents.
  - The conductor does not edit files itself. It delegates all changes.
  - Workers report with `work_report` as progress, done, blocked, or question, with a link to evidence such as a pull request. The conductor reads the whole board with one `work_ledger_read` call.
  - In the team's own test run, the conductor sent a security trade-off to a person instead of deciding it.
  - The post gives a decision guide. Use a bot for recurring or never-ending work. Use conductor mode for a goal that splits into parallel tasks. Use a chat for one focused task.
- **Bots in Kiro Crew (blog, Nov 5, 2026).** Bots take on ongoing responsibilities. I saw only the headline and the Nov 30 post's description of bots. I did not open the full post.
- **Memory sync (blog, Nov 30, 2026).** Memories now carry across Kiro apps and devices and into Kiro Crew. I saw only the headline and the homepage summary.
- **Amazon Ergo (changelog, Dec 9, 2026).** After you add a model, run `kirocrew restart` for Crew to load the latest model list.
- **Homepage.** Crew is described as persistent agents that watch your backlog, codebase, or CI and act when work appears.

## Why it matters

- Teams can now share one agent environment, so a lesson one person teaches is available to everyone.
- Conductor mode covers the middle ground between a single chat and a long-running bot.
- The December releases focus on reliability: sign-in, startup timeouts, and Remote Crews.

## What to try this week

- Update Kiro Crew to 0.14.2 and check that browser sign-in works.
- Set up a shared Crew for a small team and try a code review crew. Decide whether skill updates need approval.
- Give conductor mode a goal with several parallel tasks. Check progress on its board.
- Run `kiro-cli crew` with CLI 3.10.2 to see the installer download.

## Sources

- https://kiro.dev
- https://kiro.dev/docs/cli/headless/
- https://kiro.dev/changelog/
- https://kiro.dev/blog/
- https://kiro.dev/blog/crew-for-teams/
- https://kiro.dev/blog/conductor-mode/
