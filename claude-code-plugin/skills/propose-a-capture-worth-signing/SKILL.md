---
name: propose-a-capture-worth-signing
description: "Propose a capture worth signing in Traceway. A draft with the question it came from, the source excerpt and an address, rather than a paraphrase somebody has to rewrite."
---

Propose a capture worth signing. A draft with the question it came from, the source excerpt and an address, rather than a paraphrase somebody has to rewrite.

Use traceway_propose_decision. Follow the published lane traceway-decision-lane@v3, which your Traceway connection already carries, and pass lane: "traceway-decision-lane@v3" on either propose tool.

## When to use this

A question has been settled in a conversation and nobody recorded it, or the work has reached a choice no decision covers. Most conversations hold nothing worth recording. Two or three proposals in a long session is normal.

It is worth proposing only when it is a real decision. A real decision needs all three: somebody could reasonably choose differently, it affects work beyond today, and a person with authority has not recorded it. Reading carries on; fixes, renames, approved releases and agreed or routine work are tickets, never decisions.

## Steps

1. Search first with `traceway_find_decision`. If a decision already covers it, point to that one.
2. Call `traceway_propose_decision` with the `question` and `check_only` set to true. It says whether the same question is already open. If it is, add your context to that one. If it is new, it lists this workspace's decision types: pick the one that fits and check again with `decision_type`.
3. That answer lists the sections the type expects. Write them from what you were told:
   - **The heading**, in `heading`: the choice itself, as a statement, never the question.
   - **The question**, as a question, in one sentence.
   - **Where it came from**: who raised it, when, and the exact words, in quotation marks, with the link or message it came from.
   - **The options** that were really considered, each with what it costs.
   - **Evidence**, one piece each, with its source.
   - **A recommendation**, only if one was made or you were asked for yours. Leave it out when two decisions conflict.
4. List what you could not fill in `could_not_fill`. A gap a person can see is better than a guess they have to find.
5. Send it with `heading`, `decision_type` and `sections`, then give the person the link. Traceway refuses a draft without its heading, its type or the type's required sections, and says what is missing. It also refuses work that is not a real decision, such as a fix, an agreed build or an approved release, or a draft that names no alternative, and says it belongs in a ticket. To shape the draft further in the chat, use `traceway_revise_draft`.
6. If your work waits on the answer, call `traceway_propose_decision` later with `waiting_on` set to the decision. Stay paused until a person signs. The answer then says whether to continue or ask first. To take the question back, pass `withdraw`.

## What makes one worth signing

The person can read it once and say yes or no. They do not have to rewrite it, look up what was said, or ask what the other options were.

| Not worth signing | Worth signing |
|---|---|
| "Consider improving our retention approach" | "How long do we keep request logs?" |
| "The team felt 90 days was about right" | "Ana R., 3 June: 'Ninety days covers every audit we have had.'" |
| One option, argued for | Two or three options, each with its cost |

## What it does not do

It makes a draft in the person's own queue. It does not sign, approve or send anything, and neither do you. Say "drafted", never "decided".

If you were refused, give the rule and the person it names. Do not send it again in different words.
