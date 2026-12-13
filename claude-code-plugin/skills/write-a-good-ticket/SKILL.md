---
name: write-a-good-ticket
description: "Write a ticket someone can finish without asking what it means: a title that identifies it and nine sections, from the decision behind it to when it is done. Use when creating or rewriting a work item."
---

Write a ticket that somebody who was not in the room can start, finish and prove finished.

## Before writing

1. Find the decision the work carries out. With Traceway connected, call `traceway_check_coverage` with the work as the `question`, then `traceway_get_brief`. If no signed decision covers it, stop and say so: what is missing is a decision, not a ticket.
2. Check that nobody is already doing it.
3. Look at what is true today. Open the file, the page or the record. A ticket written from memory describes something that may have changed.

One decision often needs several tickets. Split them so that each can be finished and checked on its own. Use separate tickets, not one ticket with sub-tasks hidden inside it.

## The title

One sentence saying what is wrong or what will be true, and the sharpest fact about it. Most trackers cut a title at around 60 characters, so those first 60 must identify the ticket alone. Do not start with Implement, Add, Create, Update or Fix, or with "As a user".

| Weak | Strong |
|---|---|
| Fix retention | Pricing writes and the event bus keep different retention clocks |
| As a user I want faster search | Search takes 9 seconds on workspaces over 5,000 records |

## The nine sections

1. **Provenance.** The decision that authorises this: its address, version, title, who signed it and when, and its link. Say that the decision is the why and the ticket is the what.
2. **What is true today.** What you measured, the date, and where: the file and line, the query, the page. Numbers with their units.
3. **Quoted authority.** The exact words this work must satisfy, in quotation marks, with their address. Where the ticket and the quotation differ, the quotation wins. If you were given only the address, write the address and say that its wording has to be read there.
4. **The substance.** What to change, in the order to do it. Use a table when there are several parts.
5. **The trap.** The obvious fix that would be wrong, and why. Name anything not specified, who owns that answer, and tell the reader not to choose one to unblock themselves. If you know of no trap, say so in one line.
6. **Done when.** Checks with a yes or no answer. For each, say where to look. Include the one that proves nothing else was missed, such as "all 3 of the 3 services that read it are listed, changed or not affected". Include what must never happen.
7. **Not permission to change.** What sits next to this work and is out of bounds, with the reason or the owner.
8. **Migration.** Only when stored data or its structure changes: what moves, in what order, and how to go back. Otherwise leave the section out.
9. **Reference.** Links to the decision, the files, and related tickets, with a few words saying what each one is.

## Check before you send

- Write sections 1, 2, 4, 5, 7 and 9 in plain words. Leave section 3, anything the reporter said and any list you copied exactly as they were, in italics.
- Cover the title after 60 characters. Can you still tell which ticket it is?
- Give it to someone who was not there. What would they have to ask? Answer it in the ticket.
- Is every "done when" something a person can look at and call true or false? "Works well" is not.
- Write what you do not know as not known. Never fill a gap with a likely number.

## Sending it through Traceway

`traceway_propose_work` takes the decision's id, its current brief version, a title of up to 200 characters and a body of up to 5,000. It makes a draft in the person's own queue. They confirm it in Traceway before it goes to a tracker. Nobody has agreed to the work until they do.

If the decision changes after the ticket was written, do not rewrite the ticket quietly. Say which version it was written from and what changed.
