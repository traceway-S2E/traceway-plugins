---
name: check-coverage-before-starting
description: "Check coverage before starting in Traceway. Ask what already exists before proposing work, which is the single cheapest way to avoid a duplicate decision."
---

Check coverage before starting. Ask what already exists before proposing work, which is the single cheapest way to avoid a duplicate decision.

Use traceway_check_coverage. Follow the published lane traceway-decision-lane@v3, which your Traceway connection already carries, and pass lane: "traceway-decision-lane@v3" on either propose tool.

## When to use this

Before starting work, before proposing a work item or a decision, and when someone asks what has been decided but not acted on.

## Steps

1. Choose the question you are asking:
   - **"Does a decision cover this work?"** Call `traceway_check_coverage` with `question` set to the work in plain words.
   - **"Is anything already being done about this decision?"** Pass its `decision_id`.
   - **"What has nobody acted on?"** Pass a `scope`, or leave everything out for the whole workspace.
2. Read the answer:

| Answer | What it means | What to do |
|---|---|---|
| Covered | A signed decision allows it | Read that decision's brief, then start |
| Not covered | No signed decision does. The nearest ones are named | Ask the person, or draft the question |
| Covered by a draft only | Nobody has signed it | Treat it as not covered |
| In conflict | Two decisions disagree | Give both addresses and stop |

| State of a decision | What it means |
|---|---|
| Authorised | Work already cites it. Look at that work before adding more |
| Not executed | Someone stated why no work is needed |
| Unaccounted | Nothing refers to it yet |

3. If work already exists, open it through its link before proposing more. Adding to it is usually right.
4. Only then propose. `traceway_propose_work` needs the decision's id and its current brief version.

## What to report

Give the count with its total: "3 of 41 signed decisions have no work behind them", not "a few". Say how many left the count, and how many are restricted, which the person can ask for access to in Traceway.

## If it goes wrong

- **You could not read part of the scope.** Say which part. "Not covered in what I could read" is a different answer from "not covered".
- **The work looks covered but the fit is unclear.** Ask the person to read the decision at its link. You see its address, not its wording.
