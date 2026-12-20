---
name: read-a-brief-and-stay-inside-it
description: "Read a brief and stay inside it in Traceway. Quote constraints verbatim, carry the brief version into every write, stop at a fork instead of choosing."
---

Read a brief and stay inside it. Quote constraints verbatim, carry the brief version into every write, stop at a fork instead of choosing.

Use traceway_get_brief. Follow the published lane traceway-decision-lane@v3, which your Traceway connection already carries, and pass lane: "traceway-decision-lane@v3" on either propose tool.

## When to use this

Before building, writing or planning anything from a decision, and again before you write back to Traceway if time has passed.

## Steps

1. Call `traceway_get_brief` with the `decision_id` that `traceway_find_decision` returned.
2. Check four things before starting:
   - **Status.** If it is not signed and in force, it authorises nothing yet. Stop and say so.
   - **Superseded by.** If another decision replaced it, read that one instead.
   - **Stop flag.** If it is true, another decision in force disagrees with this one. Give both addresses and stop.
   - **Open questions.** If there are any, ask whether one of them affects this work.
3. Note the `brief_version`. Every draft you send back must carry it.
4. Read the list of binding constraints. You get their addresses, not their wording. Ask the person to open the link and tell you what binds this work, or to confirm that it allows what you plan.
5. Work inside those limits. If a step needs something they do not cover, that is a fork: stop there.
6. Before sending a draft, call `traceway_get_brief` again with `version` set to the one you noted. If it is out of date, read the new one first.

## What to report

State the decision's address and version, the brief version you used, how many constraints bind it, and anything you were not able to read.

## Quoting

Quote a constraint only when you have its exact words in front of you, from the person or from the open record. Put them in quotation marks with the address. Do not shorten or tidy them. If you have only the address, give the address.

## Example

> Built from D-204 v3, brief 7f2a. Four constraints bind it. You confirmed the second, "Customer data stays in the primary region", allows this change. I have not seen the wording of the other three.

## If it goes wrong

- **The brief changed while you worked.** Read it again, say what you had already done, and check that work still fits.
- **You were refused.** Say why, and that the person should ask for access in Traceway. Do not retry, and do not work from a copy somebody pasted without saying that is what you did.
