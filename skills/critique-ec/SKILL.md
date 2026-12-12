---
name: critique-ec
description: Review a research protocol as an ethics-committee (EC/IRB) reviewer. Every finding is labelled by severity and cites its page and criterion, delivered as a Word file. Use when assigned a protocol to review (ตรวจ EC, พิจารณาจริยธรรมการวิจัย).
---

# critique-ec: review a protocol for an ethics committee

This skill is an ordered checklist: each step opens when the step before it has produced its result. The checks, the labels, the recommendation table and the report's shape are all in [EC-CHECKS.md](./EC-CHECKS.md). Read that file before step 3, whose inventory applies its rule for missing documents. The review is **proportionate**: a finding blocks approval only when it protects participants, so the label of each finding follows the protocol's risk, not how thorough the reviewer can be. A submission carries researchers' names and unapproved protocol text, so neither enters the vault and neither is kept after the run, except where the host names a place for them outside the vault.

Whenever a step puts more than one decision to the user, it asks them in the round shape the `grill-point` skill gives in its step 3.

The review's text lives in a Markdown file beside the Word file, and the Word file is rendered from it. A later change is made in the Markdown and rendered again, never in a script that carries the review's text and is lost with the session.

## Steps

1. **Discover the project's conventions.** Read the host project's agent instructions file (`AGENTS.md` or `CLAUDE.md`) and the files it names for EC reviews. Find these:
   - where a review is written, and where the transcript may be kept;
   - how files are named;
   - the renderer and an example review;
   - the display text and colour of each label;
   - the committee's guideline, its review tracks and decision categories, and its reviewer form if one is published;
   - the committee's readings of rules its guideline leaves open;
   - the run log, if one is kept;
   - the language reviews are written in.

   Where the project names none of these, ask. Then show the user the plan for this run, labelled in the user's language: the steps by number with a 🛑 on each step that stops for the user, then one line of what this step found and one line of what it could not find. Wait for the user's go-ahead. When this run was dispatched as a sub-agent to work without the user, take the dispatch as the go-ahead. Name each later step by its number as it starts.
2. **Locate the submission and decide which run this is.** The submission is usually in staging. From the user or the covering letter, record the track the office assigned, the reviewer's role (scientific or lay), and the due date. Then look in the reviews folder for an earlier review of the same protocol, by protocol code and title. If one exists, this is a **resubmission run**: find the earlier review as it was sent, and the researcher's response to it.
3. **Get the text, page by page, and take inventory.** Extract the text layer with a marker for each page.
   - **A scanned submission has no text layer.** Transcribe it in a sub-agent, one page image at a time, into a transcript in the session's scratch space. Mark checkboxes `☑`/`☐` exactly as ticked, because track, risk and consent decisions hinge on them. Write `[illegible]` rather than guess, and mark signatures `[signature]`. The ticks and the text are the evidence. The names are not, since no finding cites a person.
   - **Then list every document in the packet** against every document the submission form claims is attached and every document the host's completeness checklist requires. A claimed but missing document is a finding under J1, and it becomes a question for the user in step 7. A protocol is not judged on pages that were never received. The list maps each packet page to its document's code from the running header (or its title, where it has no code) and the page number printed on it, because the forwarded part cites those.
4. **Settle risk and track first.** Before any other check, decide B1: is the risk minimal or more than minimal; does the study involve a vulnerable group or a dependent relationship (C2, C4); does the assigned track fit. Every label in step 6 depends on this answer, so it is written at the top of the evidence table with its pages.
5. **Run every check.** Work through every check in groups A–J of [EC-CHECKS.md](./EC-CHECKS.md) against the whole packet. As you go, write the evidence table to its file beside where the review will be saved. Every check gets a row, the ones that found nothing included. On a resubmission run, first build a status table of the earlier findings (resolved, partly resolved, unresolved, with the page of the change), then run every check on the revised packet, because a revision can break things outside what it changed.
6. **Label and triage.** Give each finding its default label from the table and apply the escalations that step 4's answer triggers. Silence in the documents is a Clarification. Merge findings that one change resolves. Drop any finding that has no page, or, for an absence, no searched range. Then choose the recommended decision from the recommendation table, and on the expedited track put referral to the full board in place of disapproval.
7. **Summarise in the chat and wait.** Give the risk determination and the recommended decision first. Then give a table with one row per finding: label, check number, document and page, the evidence in a phrase, and the change requested. After the table, list the checks that could not run and what stopped them, and list the documents missing from the packet. The user answers row by row or for the whole table. A question that concerns no single finding, such as whether to ask the office for a missing document before deciding, follows as a round. The user is the reviewer and decides what goes to the researcher, so apply their answers before going on. A run dispatched without the user ends here: it returns this summary as its final message, since the dispatcher carries it to the user, and goes no further.
8. **Write the review** in Markdown, in the order that *The report* in [EC-CHECKS.md](./EC-CHECKS.md) gives (or the host's reviewer form, if it has one), and in the layout of the project's example. Save it where step 1 found, named as the project names reviews. Write the forwarded part so that it reads correctly without the reviewer's name, with researchers named by role, and put the reviewer's block apart.
9. **Render the Word file** with the project's renderer, from the Markdown. Each label renders as its text in the host's colour. Where the project has no renderer, build the file under the rules of the `thai-office-files` skill. Either way, the file is finished only when the rendered check in the `thai-office-files` skill has passed.
10. **Verify.** Run the project's check script where one exists, then confirm:
    - every quotation behind a Required finding matches its page image, where the text came from a transcript;
    - every finding cites its page or its searched range, and carries its label and its criterion; in the forwarded part, every page is cited as *Citing pages* in [EC-CHECKS.md](./EC-CHECKS.md) gives;
    - the evidence table has a row for every check A1–J5;
    - the recommended decision follows the recommendation table from the labels actually given;
    - the forwarded part names no researcher and does not identify the reviewer;
    - the Word file was rendered from the Markdown beside it, and the evidence table of the rendered check exists;
    - nothing from the submission was written into the vault;
    - the transcript and any copy of the submission in scratch space are deleted, or moved to the place step 1 found for them.

    Where the host keeps a run log, append one row. It holds counts only: findings per label, rows the user kept, changed or dropped in step 7, findings the user added that the checks missed, and the checks those additions fall under.
