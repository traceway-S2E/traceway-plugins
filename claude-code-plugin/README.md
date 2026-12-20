# Traceway

Traceway for Agents puts guardrails on AI coding assistants: it checks their work against the decisions your team has signed. It also finds what was agreed, who signed it, and which signed decisions have no work behind them.

Your team records and signs its decisions in Traceway. Ask your assistant whether a signed decision covers the work, whether the decision you are building from is still current, or what is waiting on you. When nothing covers the work, it can draft a decision for a person to confirm in Traceway.

The Claude package includes the connector, eight skills and supported hooks for Claude Code and Cowork. A normal Claude chat does not run these checks. Checks can warn or stop covered actions only when the relevant permission or company policy is enabled. They do not cover every action; if Traceway cannot answer, work can continue.

Traceway is the system of record for how your organisation decides: every decision captured, governed, and traceable from strategy to delivery.

This plugin connects Claude to your Traceway workspace, so it can find what was agreed, check a decision is still current before building from it, see which decisions have no work behind them, and draft work or a decision for a person to confirm. You need a Traceway account. Signing and approving happen only in Traceway.

## What it adds

- **The connector**: `https://app.traceway.com/api/mcp?hooks=1`. You sign in to Traceway in your browser and choose an organisation.
- **Eight skills**:
  - `find-the-governing-decision`
  - `read-a-brief-and-stay-inside-it`
  - `propose-a-capture-worth-signing`
  - `check-coverage-before-starting`
  - `traceway-decision-lane`
  - `humanize-writing`
  - `finish-the-job`
  - `write-a-good-ticket`
- **Hooks**, in Claude Code, described below.

## What it runs on your machine

One command, `cat`, which prints `hooks/helper-limits.json` from this plugin when a helper agent starts. The plugin holds no program and no script. Every other hook asks the connector's `traceway_check_action` tool, and Traceway's server judges the action and answers.

| When | What is asked |
|---|---|
| When a person sends a message | An opaque session and prompt reference starts the current work check. The message itself is not sent by the hook. |
| Before Claude runs a command, edits a file, or uses a connected tool whose name does not say it reads (except Traceway's own read/draft tools) | Signed coverage for the current work is checked. Only the tool name and opaque session/prompt reference are sent by this check. |
| Before Claude runs a command from one of these programs: `git`, `gh`, `glab`, `vercel`, `kubectl`, `helm`, `terraform`, `aws`, `gcloud`, `az`, `npm`, `npx`, `pnpm`, `yarn` | The command is checked against the rules below. |
| Before Claude writes a file named as an audit or inventory, or changes `.traceway/guard.json` | The file's path is checked. |
| Before Claude calls a connected tool, from any server, whose name says it signs, approves or decides | The tool's name is checked. |
| Before Claude calls a connected tool whose name says it changes a ticket, deploys or migrates, or creates a company, environment, workspace or account | The tool's name, and which ticket, status and environment it names. No title, text or other argument is sent. |
| Before Claude starts a helper agent | The helper's type is checked. |

The coverage check uses your existing signed-in connection, with no separate check key. With approved Stop, a change is refused until the agent has checked the current work and a still-current signed decision covers it. The agent can still read and send a whole decision draft for a person to sign. Warn explains the gap and permits the action; Off skips this check. Your personal proposing choices still apply.

For the command guardrails below, nothing else is sent or delayed, with one exception: Claude Code cannot split some commands, such as a loop, and checks those whatever they run.

### What is checked

| Rule | What is checked |
|---|---|
| **A2** Claimable only if a design names it (backend-only jobs excepted) | A ticket tool that takes a closed ticket, or moves it back to open. Whether a design names the job is not checked. |
| **C2** No audit documents or inventories | A new file whose name says it is an audit or inventory. Files already staged are not seen. |
| **C5** No checker agents | A helper whose type says it checks another agent's work. What it was asked to do is not seen. |
| **D3** Closes itself after deploy, only with every box true | A ticket tool that closes a ticket while a requirement recorded in Traceway has no passing result. A close made by command is seen only through the programs above. |
| **D4** Cannot close with work open | A ticket tool that closes a ticket while a change Traceway has recorded for it is still open. |
| **E4** Author recorded truthfully | A commit that names another author by hand. |
| **F1** Never sign, approve or decide | A connected tool whose name signs, approves or decides, and a review approved from the command line. An approval given in a tool's arguments is not seen. |
| **F2** Production changes need a recorded human yes, applied only by the orchestrator | A deploy, migration or infrastructure command that names production. |
| **F4** Test data only in test environments | A seed or fixture command that names production. Where a signed decision says agents may only work in named environments: a command or deploy tool that names another, and creating a company, environment, workspace or account. An instruction that sends another agent to one is not seen. |
| **F5** No destructive version control | A force-push, a hard reset, and deleting a branch or tag. Whether a command would lose uncommitted work is not seen. |
| **H7** Scripts and tests target staging | A script or test run through a package runner whose command names production. |
| **K3** Guardrail settings are administrator-owned; an agent can never remove or loosen them; changing one is itself a decision with an approver | An edit to the guard's own settings. A command that removes Traceway's hook settings or plugin, and edits to hook settings and workflows, are not seen. |

### What it stops

**When you sign in, Traceway's approval page asks to:** "Stop your coding assistant before it signs for someone, force-pushes or hard-resets, changes production, works outside approved environments, or closes a ticket without its proof." Approving that is how you ask for it. From then on Claude is refused when one of these rules is met, and told which rule and what to do instead: A2, D3, D4, F1, F2, F4, F5, H7. Every other rule warns, and the action goes ahead.

Your workspace admin can instead explicitly enable company Stop, Warn or Off. That policy applies to connected members in this workspace, including members who never personally approved stopping, and members cannot lower its mode. Use the company install link: its sign-in does not ask for a personal stopping grant. It grants no authority outside the admin-approved workspace. Without company activation, an older connection only warns until you sign in again and approve.

**Company deployment:** your Claude admin must make the Traceway plugin Required. Auto-connect is not proof the coding plugin is signed in. Your admin can see observed stopping checks in the existing connections list; no observation proves every device is covered. Ask your workspace admin to change the company mode. An unmanaged local plugin can still be removed, so company policy alone cannot guarantee device installation.

**When Traceway cannot be reached, or you are signed out, your work is not blocked.** Everything goes ahead unchecked. Only a refusal Traceway's server gives can stop an action. When Claude Code starts, it waits a few seconds for Traceway to connect, so the first action is checked too. If connecting takes longer, actions go ahead unchecked until it has.

**What it cannot see.** Commands are read as written, so a script that does something else inside is not seen, and neither is a command passed to another shell, such as `sh -c`, or a deploy tool that is not listed above.

**Rules this plugin does not check.** These read your files, your git history, a record of the session or what Claude says: A1, A5, B1, C1, D1, D6, E6, F3, F6, G3, G4, I1, I5, K2, L1, L2. Two of them are about Claude's words alone: A1, sending a ticket's work to a session that holds another, and I5, saying work has started or a decision is in effect when the record says otherwise. Those words could hold a password or key, and a plugin with no program cannot take it out, so they are never sent. Traceway's repository setup checks all of these through hooks kept in the repository, which read on your own machine.

## What your assistant sees

Your assistant receives decision addresses, capped titles, status, version, the names and dates on a decision, counts, draft receipts and links within your current access. It never receives a decision's full wording. It receives only the lines that must hold, in decisions you can open, and only where a workspace admin has turned on "Assistants may read the wording of decisions". That setting is off by default, reads are limited each hour, and the decision shows how many there were without naming anyone. When a decision your work was waiting on is signed, your assistant is told the version and how many lines must hold, not the lines. Where your assistant can show cards, a card quotes lines to you from decisions you can already read, and shows the draft you are shaping; that wording is sent for the card to show you, not for the model to read. Source excerpts are never returned.

## What it sends, and where

- **The connector** sends the tool calls Claude makes, and your sign-in, to Traceway. It does not send your conversation.
- **The hooks** send Traceway the one thing being checked: the command, the file's path, the connected tool's name or the helper's type. For a tool that changes a ticket or uses an environment they also send the ticket's key, the status it moves to and the environment's name. They do not read your files, and send no other argument. They never send Claude's messages, a ticket comment or a helper's instructions. Traceway looks the ticket and your signed decisions up in your own workspace to answer. It does not keep what is sent for a check. A command is sent as Claude wrote it, with any text inside it such as a commit message, and nothing is taken out, so keep passwords and keys out of commands.
- Nothing goes to any other service.

## Privacy and support

[Privacy policy](https://traceway.com/privacy) · [Terms](https://traceway.com/terms) · [Setup guide](https://traceway.com/connector-setup) · [Support](https://app.traceway.com/support)
