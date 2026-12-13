# Traceway Guard

Switches blocking on for the Traceway plugin: Claude is stopped before it signs for a person, force-pushes, changes production, works where no signed decision allows, or closes a ticket without its proof.

Installing this add-on is how you switch blocking on. Without it, the Traceway plugin only warns. It needs the `traceway` plugin and your Traceway sign-in, and adds no connector and no skill. It holds no program: one command, `cat`, prints `hooks/when-unanswered.json` when a session starts, and every other hook asks Traceway's server.

## What it blocks

| Rule | What is blocked |
|---|---|
| **A2** Claimable only if a design names it (backend-only jobs excepted) | A ticket tool that takes a closed ticket, or moves it back to open. Whether a design names the job is not checked. |
| **D3** Closes itself after deploy, only with every box true | A ticket tool that closes a ticket while a requirement recorded in Traceway has no passing result. A close made by command is seen only through the programs above. |
| **D4** Cannot close with work open | A ticket tool that closes a ticket while a change Traceway has recorded for it is still open. |
| **F1** Never sign, approve or decide | A connected tool whose name signs, approves or decides, and a review approved from the command line. An approval given in a tool's arguments is not seen. |
| **F2** Production changes need a recorded human yes, applied only by the orchestrator | A deploy, migration or infrastructure command that names production. |
| **F4** Test data only in test environments | A seed or fixture command that names production. Where a signed decision says agents may only work in named environments: a command or deploy tool that names another, and creating a company, environment, workspace or account. An instruction that sends another agent to one is not seen. |
| **F5** No destructive version control | A force-push, a hard reset, and deleting a branch or tag. Whether a command would lose uncommitted work is not seen. |
| **H7** Scripts and tests target staging | A script or test run through a package runner whose command names production. |

Claude is told which rule was met and what to do instead. Nothing else is blocked.

## When Traceway cannot be reached, or you are signed out

**Your work is not blocked.** Every command runs, and Traceway has not checked it. Only a refusal Traceway's server gives can stop an action. The add-on says this when a session starts, and Claude Code reports each hook that got no answer. An unchecked command is not recorded or checked later. Type `/mcp` to see the connection and sign in again.

These are the programs whose commands are checked when Traceway answers: `git`, `gh`, `glab`, `vercel`, `kubectl`, `helm`, `terraform`, `aws`, `gcloud`, `az`, `npm`, `npx`, `pnpm`, `yarn`.

## What it cannot stop

Commands are read as written. A script that does something else inside, a command passed to another shell such as `sh -c`, and a deploy tool not listed above are not seen. Neither is a ticket moved through a tool whose name does not say so, a place that is not named, or work done in a browser.

**What Claude says is never checked**: its closing message, its messages to other sessions, its ticket comments and the instructions it gives a helper. So two rules are not covered: A1, sending a ticket's work to a session that holds another, and I5, saying work has started or a decision is in effect when the record says otherwise. Traceway's repository setup checks both on your own machine.

## What it sends

To Traceway, and nowhere else, when the action happens:

- The command, or the connected tool's name. For a tool that changes a ticket or uses an environment, also the ticket's key, the status it moves to and the environment's name.

That is all. It sends no message, comment, title, file or helper's instructions. Traceway checks what it is sent and does not keep it. A command is sent as Claude wrote it, with any text inside it such as a commit message, and nothing is taken out, so keep passwords and keys out of commands.

## Switching it off

Remove the add-on: `claude plugin uninstall traceway-guard`. The Traceway plugin goes back to warning. On Team and Enterprise plans an owner can make it required, and then only an owner can remove it.

[Privacy policy](https://traceway.com/privacy) · [Terms](https://traceway.com/terms) · [Support](https://app.traceway.com/support)
