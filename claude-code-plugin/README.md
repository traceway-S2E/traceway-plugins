# Traceway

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
| Before Claude runs a command from one of these programs: `git`, `gh`, `glab`, `vercel`, `kubectl`, `helm`, `terraform`, `aws`, `gcloud`, `az`, `npm`, `npx`, `pnpm`, `yarn` | The command is checked against the rules below. |
| Before Claude writes a file named as an audit or inventory, or changes `.traceway/guard.json` | The file's path is checked. |
| Before Claude calls a connected tool, from any server, whose name says it signs, approves or decides | The tool's name is checked. |
| Before Claude calls a connected tool whose name says it changes a ticket, deploys or migrates, or creates a company, environment, workspace or account | The tool's name, and which ticket, status and environment it names. No title, text or other argument is sent. |
| Before Claude starts a helper agent | The helper's type is checked. |

Nothing else is sent or delayed, with one exception: Claude Code cannot split some commands, such as a loop, and checks those whatever they run.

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

**This plugin warns. It stops nothing.** When a rule is met, you and Claude see which one and what to do instead, and the action goes ahead. When Traceway cannot be reached, or you are signed out, everything goes ahead unchecked.

**To have actions blocked**, install the add-on, `traceway-guard`. Its own README lists what it stops. It sends nothing this plugin does not.

**What it cannot see.** Commands are read as written, so a script that does something else inside is not seen, and neither is a command passed to another shell, such as `sh -c`, or a deploy tool that is not listed above.

**Rules this plugin does not check.** These read your files, your git history, a record of the session or what Claude says: A1, A5, B1, C1, D1, D6, E6, F3, F6, G3, G4, I1, I5, K2, L1, L2. Two of them are about Claude's words alone: A1, sending a ticket's work to a session that holds another, and I5, saying work has started or a decision is in effect when the record says otherwise. Those words could hold a password or key, and a plugin with no program cannot take it out, so they are never sent. Traceway's repository setup checks all of these through hooks kept in the repository, which read on your own machine.

## What it sends, and where

- **The connector** sends the tool calls Claude makes, and your sign-in, to Traceway. It does not send your conversation.
- **The hooks** send Traceway the one thing being checked: the command, the file's path, the connected tool's name or the helper's type. For a tool that changes a ticket or uses an environment they also send the ticket's key, the status it moves to and the environment's name. They do not read your files, and send no other argument. They never send Claude's messages, a ticket comment or a helper's instructions. Traceway looks the ticket and your signed decisions up in your own workspace to answer. It does not keep what is sent for a check. A command is sent as Claude wrote it, with any text inside it such as a commit message, and nothing is taken out, so keep passwords and keys out of commands.
- Nothing goes to any other service.

## Privacy and support

[Privacy policy](https://traceway.com/privacy) · [Terms](https://traceway.com/terms) · [Setup guide](https://traceway.com/connector-setup) · [Support](https://app.traceway.com/support)
