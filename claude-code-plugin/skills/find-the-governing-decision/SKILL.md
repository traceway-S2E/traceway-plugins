---
name: find-the-governing-decision
description: "Find the governing decision in Traceway. Search by node and path before by phrase, read versions, and report the denominator when nothing is found."
---

Find the governing decision. Search by node and path before by phrase, read versions, and report the denominator when nothing is found.

Use traceway_find_decision. Follow the published lane traceway-decision-lane@v3, which your Traceway connection already carries, and pass lane: "traceway-decision-lane@v3" on either propose tool.

## When to use this

Before answering "what did we agree about…", and before acting on or recommending anything a decision might govern: a policy, an architecture or vendor choice, a data or security rule, a priority, a commitment of people or money.

## Steps

1. Name the thing the decision would be about: a system, a team, a product, a policy. Traceway calls it a node. Pass it as `scope`.
2. Call `traceway_find_decision` with that `scope` and an empty `query`, which lists every decision on it. Add words only to narrow a long list.
3. If that finds nothing, search again without `scope`, with two or three different words for the topic. People rarely title a decision with the word you would use.
4. Use `owner`, `since` and `until` when the person gave you a name or a date.
5. Read the status of each result before relying on it. Only a signed decision that is still in force governs. A draft, a superseded or a contradicted decision does not; say which it is.

## What to report

- The decision's address, title, status and version, who signed it and when, and its link.
- If it was superseded, the address of the one that replaced it.
- How many decisions were searched. This is what makes "nothing was found" worth something.
- How many restricted decisions also matched, and that the person should ask for access in Traceway, which does not say who holds it. Never guess what they say.

Traceway returns addresses, and, only where a workspace admin allows it, the lines that must hold. Those lines are for this task: read them, cite the address, and do not copy them into files, commits or messages. For anything else, send the person to the link to read what was decided. Do not fill in the wording from memory or from the title.

## Example

Asked "can we use a second cloud provider?", a good answer reads:

> One signed decision governs this: D-204, "One primary cloud provider", v3, signed by Priya N. on 4 March. I searched 61 decisions. Its wording is in Traceway: <link>. One restricted decision also matched; ask for access in Traceway to see it.

## If it goes wrong

- **Nothing found.** Say what you searched and how many decisions were in scope. Do not say "nothing was decided".
- **Two decisions that disagree.** Give both addresses and stop. A person decides which holds.
- **Traceway cannot be reached.** Say the check was not done. Never treat that as "no decision".
