# Kiro weekly research (2026-12-24)

Findings from headless Kiro CLI sessions for each surface.


---

# Kiro CLI: weekly findings (2026-12-24)

## What is new

- **Kiro CLI 3.13.0 (changelog, Dec 18, 2026).** The changelog entry is titled "Approve for Me Limits and Smoother Fullscreen over SSH".
  - Approve for me now asks you about a flagged action after one blocked step in a row, where it used to wait for three. You can change how many blocks it allows before it asks, or have it ask about every one. A change applies the next time you start Kiro CLI.
  - The fullscreen terminal UI now usually redraws only the parts of a row that changed. SSH and tmux sessions carry far less output. Inside tmux, the cursor no longer jumps across the screen during redraws.
  - The release also shows notices from Kiro in the chat, adds an MCP sign-in setting for Microsoft Entra ID, and tightens the sandbox on macOS and Windows.
- **Blog posts about the CLI.**
  - "Introducing kmux and themes in Kiro CLI" (Dec 17, 2026). The docs also have a page called "Use kmux to manage multiple Kiro CLI sessions".
  - "Sign in once to access multiple MCP servers in Kiro" (Dec 21, 2026).
  - "Approve for me: balancing safety and autonomy" (Dec 17, 2026).
  - "Introducing the validation agent in Kiro" (Dec 17, 2026).
  - "Your agents run for days: now Kiro CLI keeps up" (Nov 23, 2026).
  - "Kiro CLI V3 is rolling out as the default experience" (Oct 9, 2026).
  - "Introducing memory in Kiro IDE and CLI" (Oct 20, 2026).
  - "Local sandboxing in Kiro: keep agent commands within boundaries" (Oct 14, 2026).
  - I only read the blog titles and dates, not the posts themselves.
- **Headless mode docs.**
  - Run it with `kiro-cli chat --no-interactive "your prompt"`, or pipe the instruction through stdin.
  - Authentication uses a stored login or the `KIRO_API_KEY` environment variable. A stored login takes precedence over the key. Run `kiro-cli logout` to use the key, or unset `KIRO_API_KEY` to keep the stored login.
  - API key authentication is only available for Kiro Pro, Pro+, Pro Max, and Power subscribers. If an administrator manages your subscription, they must enable API key generation first.
  - A local headless run that names no harness runs V2. Add `--v3` or `--v2` so the run does not depend on the default.
  - Since nobody can approve tool calls, V3 sessions can use `--trust-all-tools` or `--trust-tools` with a comma-separated list of tool IDs. Example: `kiro-cli chat --v3 --no-interactive --trust-tools=read_file,grep_search "Find all TODO comments in src/"`.
  - In Kiro CLI 3.3.0 or later, `--trust-tools` can also take V2 tool names, `@server` or `@server/tool` for MCP tools, `@builtin`, or `*` and `?` patterns. In 3.6.2 or later, `web_search` and `@builtin` also trust V3 web search. A `use_aws` entry prints a warning that it has no effect on V3.
  - A sub-agent's tool call runs without approval only if the parent session's policy also allows it. Otherwise a headless run denies it with a `[denied]` error. Adding the sub-agent to `trustedAgents` does not change this. Add its `allow` rules to the parent agent's `permissions.rules` or to `permissions.yaml`, or use `--trust-all-tools`.
  - In Kiro CLI 2.33 or later, a first message starting with `@<prompt-name>` runs that prompt, and `@agent-sop:<name>` runs the named SOP. This works in interactive sessions and with `--no-interactive`.
  - Governance rules from your Kiro administrator, such as MCP server restrictions, model access policies, and web fetch permissions, apply to headless sessions. With Kiro Enterprise Management, rules with the status "Client rollout" apply only on the V3 harness.
- **CLI docs sections.** The docs list pages for Terminal UI, Fullscreen mode, Voice mode, Headless mode, ACP, Auto complete, Choose an agent harness, Upgrade from CLI 2.x, plus CLI commands, Slash commands, Built-in tools, Exit codes and Settings.

## Why it matters

- Approve for me now interrupts you sooner by default. It asks after one blocked step instead of three, and you can tune the limit.
- The fullscreen change makes remote and tmux work smoother.
- In CI, a headless run that does not name a harness runs V2 on a local machine. Pass `--v3` or `--v2` explicitly so your pipeline behaves the same everywhere.
- Rules from your Kiro administrator also apply to headless runs, so a pipeline can be blocked by policy.

## What to try this week

- Update to Kiro CLI 3.13.0. Check how Approve for me behaves with the new "ask after one block" default, and adjust the setting if it is too strict for you.
- If you use fullscreen over SSH or tmux, compare how it feels now.
- Run a headless test in a scratch repo: `kiro-cli chat --v3 --no-interactive --trust-tools=read_file,grep_search "Find all TODO comments in src/"`.
- Read the kmux blog post and docs page if you run several CLI sessions at once.

## Sources

- https://kiro.dev/blog/
- https://kiro.dev/changelog/
- https://kiro.dev/docs/cli/headless/


---

# Kiro IDE: weekly findings (2026-12-24)

## What is new

- **IDE release 1.7.76 (Dec 22, 2026).** This is the latest IDE entry in the changelog.
  - Approve for me now hands fewer routine actions back to you for approval, including when Kiro checks several actions at once. When Kiro blocks an action and would also block the agent's next try, it asks you what to do. The approval card names the reason.
  - A new setting, `kiroAgent.compaction.autoCompactionThreshold`, sets the context usage percentage at which Kiro compacts a conversation. If you leave it unset, Kiro keeps the model's default. A new value applies to chats you start or reopen, not to a chat that is already running.
  - The release notes also say your own MCP servers stay stopped in untrusted workspaces. They say there is more control over Hooks, workflows, and Skills, and that sandbox, MCP, and custom agent issues are fixed. I saw only the summary line for these items, not the details.
- **Validation agent (blog post, Dec 17, 2026).** After the coding agent finishes a change, Kiro can run a separate validation agent with a fresh context. The validation agent splits your request into claims, usually one per requirement. It checks each claim with evidence such as a shell command, a codebase search, or a test. It uses LLM judgment only for matters of taste. Failed claims get one round of fixes before you see the result.
- **Approve for me (blog posts, Nov 10 and Dec 17, 2026).** Both posts are listed on the blog. I read only the titles, not the posts.
- **Memory in Kiro IDE and CLI (blog post, Oct 20, 2026).** I saw the title only.
- **Docs layout.** The docs list an "IDE 1.x" section with "What's new in 1.0", remote development, and Chat. The Features list includes Specs, Steering, Hooks, MCP, Permissions, Custom agents, Workflows, Agent Skills, Powers, Memory, Compaction, Kiroignore, and Checkpoints and rewind. The docs home page says one agent harness powers every surface and your `.kiro/` configuration is shared across them.
- **Kiro for VS Code.** The VS Code extension has its own docs and releases. The Dec 18, 2026 extension release (1.7.54) retired Tab Autocomplete, so the `kiroExtension.enableTabAutocomplete` setting is now ignored.
- **Memory and profiles (docs update, Dec 18, 2026).** If you use more than one Kiro profile on the same device, memories stored on that device can be used under another profile. They can also be uploaded to that profile's memory store in the Kiro cloud, which may be in a different AWS Region.

## Why it matters

- Fewer approval prompts mean less interruption in long agent runs. Kiro still stops and asks when an action is risky.
- The compaction threshold lets you decide how early long chats get summarized, which helps keep them within context limits.
- The validation agent targets requirements that get dropped or half-finished, even when the code builds and passes tests.
- The memory and profile note affects where your data is stored if you switch between profiles.

## What to try this week

- Update to IDE 1.7.76. Try Approve for me on a routine task and read the reason on any approval card.
- Set `kiroAgent.compaction.autoCompactionThreshold` to a lower value for a long chat. Then reopen the chat so the value applies.
- Give Kiro a request with several parts and see whether the validation agent reports a pass or fail for each requirement.
- If you use more than one Kiro profile, read the Dec 18 memory documentation update.

## Sources

- https://kiro.dev/changelog/
- https://kiro.dev/blog/
- https://kiro.dev/docs/
- https://kiro.dev/blog/validation-agent/


---

# Kiro WEB: weekly findings (2026-12-24)

## What is new

The Kiro Web changelog (https://kiro.dev/changelog/web/) has no entries after Nov 30, 2026. I found nothing new for Kiro Web in December 2026. The latest Web entries are below, newest first.

- **Nov 30, 2026, Memories in Kiro Web:** You can see and delete the memories in your Kiro account from Kiro Web. Open Agent Config, then Memory. You can search and filter by type and by scope.
- **Nov 16, 2026, Terminal in Kiro Web:** You can run commands in your session's workspace. The terminal opens beside or below the conversation, for builds, tests and checking output.
- **Nov 13, 2026, Frankfurt region:** Kiro Web is available for Kiro profiles in Europe (Frankfurt), `eu-central-1`.
- **Nov 6, 2026, Approve for Me:** This is a model safety check for agent actions. You turn it on in Agent Config > Tool approvals. The model approves actions it deems safe, blocks unsafe ones, and asks you when it is unsure. It applies to new sessions only. Autonomous sessions are not affected, including sessions started from GitHub comments and scheduled tasks.
- **Oct 28, 2026, Recaps and settings:** Each session can keep a short recap. The sidebar now separates Agent Config from Settings. Schedule replaces Automations.
- **Oct 12, 2026, Model fallback:** You can pick a fallback model and change the model for a single workflow step. Reopened sessions show the saved conversation while the sandbox starts.
- **Sep 30, 2026, Workflows:** Workflows are opt-in in Kiro Web cloud sessions. They run multi-step agent plans in the background. Three recipes ship with them: `investigate`, `feature-pipeline` and `publish-pr`. The `publish-pr` recipe opens a pull request and handles review feedback.

Other official pages mention Web too:

- The home page (https://kiro.dev) says cloud sessions move long tasks to the cloud with parallel agents that can run for hours. It also describes specs and a flow where agents open pull requests on GitHub or GitLab.
- The blog (https://kiro.dev/blog/) lists "Tackling technical debt at scale with autonomous mode in Kiro Web" (Sep 14, 2026) and "Kiro cloud sessions now reach private networks" (Nov 20, 2026).

## Why it matters

- Memory is now visible and editable in the browser, so you can review what Kiro learned in the IDE or CLI.
- The terminal lets you run tests and builds without leaving Kiro Web.
- Approve for Me reduces approval prompts while still blocking risky actions.
- Workflows, including `publish-pr`, give a repeatable path from task to pull request.

## What to try this week

- Open Agent Config, then Memory, and delete any memory that is out of date.
- Open the terminal in a session and run your tests.
- Turn on Approve for Me in Agent Config > Tool approvals and read the "Approved for you" labels on tool calls.
- Enable Workflows in Settings > Workflows and try the `publish-pr` recipe on a small change.

## Sources

- https://kiro.dev
- https://kiro.dev/changelog/
- https://kiro.dev/changelog/web/
- https://kiro.dev/blog/


---

# Kiro CREW: weekly findings (2026-12-24)

## What is new

- **Kiro Crew 0.16.0 (Dec 17, 2026), patch 0.16.1 (Dec 18, 2026).** The changelog lists these changes:
  - Each Bot can have its own "Soul". It then follows that Soul instead of the reply style in Settings. Your reply language still applies.
  - "Do not disturb" holds notifications on every device for a set time or until you turn it off. Critical notifications, approvals, and chats that ask you something or fail still come through.
  - Kiro Agent can approve routine actions for you.
  - You can sign in with a work account.
  - Local apps get their own Crew API conversations.
- **Changes to check before upgrading to 0.16.0** (from the changelog):
  - Kiro Crew installs a ready update overnight on `cli.sh` installs and on the desktop app. You can turn this off in Settings → About.
  - A shell auto-approve pattern now approves only the commands it names.
  - A script cron job's `ctx.call_tool` call stops when your deny rules or governance policy would refuse it in chat.
  - Sandboxed agents can read installed apps' source checkouts but cannot modify them.
  - The agent's browser can reach private-network addresses by default. You can turn this off in Settings → Security → Browser.
  - `memory.lesson_origin_gate` now defaults to `enforce`. A lesson learned only from unattended turns, such as a scheduled job, is stored as a finding instead of a standing rule.
  - In a Shared Crew, only the author of a message can edit it, resend it, or rewind the chat to it.
  - A proxy with an unsupported scheme, such as SOCKS, now fails instead of connecting directly.
  - Kiro Cloud Sessions profiles are removed. Several Settings pages moved.
- **Shared Kiro Crew (blog, Nov 30, 2026).** A team can share one crew with the same memory, skills, schedules, webhooks, connected tools, identity and inference budget. Each request, correction and approval is recorded against the person who made it. Personal crews and private conversations stay separate. Skills are files that anyone on the team can read, edit or retire. You can choose whether the crew updates skills on its own or needs approval first.
- **Memory across Kiro and Crew (blog, Nov 30, 2026).** Memories now carry across Kiro and into Kiro Crew.
- **Conductor mode in Kiro Crew (blog, Nov 19, 2026) and bots in Kiro Crew (blog, Nov 5, 2026).** Both are announced on the blog. I read only their titles, not the posts.
- **Crew on the kiro.dev home page.** The page shows Crew running a full delivery loop. Signals come from Slack, Teams, GitHub, GitLab, meetings and MCP. Triggers include an hourly channel watch, a scheduled scan every 6 hours, explicit requests and CI triage. Small tasks are built in a sandbox with evidence. Larger ones become specs for a human. Pull requests go through verification and review. The docs list Crew pages for installation, running 24/7, shared crews, bots, chat, capabilities, apps, API, security and troubleshooting.

## Why it matters

- A shared crew lets one correction become a skill that the whole team uses. A later on-call engineer can also start from what the previous shift found.
- Several 0.16.0 defaults are stricter: deny rules apply to cron scripts, the sandbox is tighter, and unattended lessons are gated. Some unattended jobs may behave differently after the upgrade.

## What to try this week

- Read the "Before You Upgrade" list in the Crew 0.16.0 changelog entry before you update. Then check any script cron jobs and shell auto-approve patterns.
- Give a Bot its own Soul and try Do not disturb in Settings → Notifications.
- If you work in a team, read the Shared Kiro Crew post. Then try a small shared crew, such as a code review crew or a dependency crew.
- Check that your `HTTP_PROXY` and `HTTPS_PROXY` values do not use SOCKS.

## Sources

- https://kiro.dev
- https://kiro.dev/docs/
- https://kiro.dev/changelog/
- https://kiro.dev/blog/
- https://kiro.dev/blog/crew-for-teams/
- https://kiro.dev/docs/cli/headless/
