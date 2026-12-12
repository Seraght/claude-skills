---
name: grill-point
description: Interview the user round by round at a skill's grill point until the decision is theirs and understood, then record what outlives the run. Use when another skill reaches a grill point.
---

# grill-point — interview before writing

A grill point is where a skill stops before writing an artifact that later work is built on, or one that needs facts only the user holds. It stops every time, even when every check has passed, because the decision belongs to the user. What the grill produces is **understanding**, not approval: a whole draft handed to someone who does not yet know what they want becomes the answer by default, and the "ok" that comes back is a verdict rather than evidence that anyone understood it.

This skill is a primitive. It runs from inside a step of another skill, it carries no discovery or closing check of its own, and when it ends, control returns to the calling step, which writes its artifact from what the grill settled. What the grill writes itself is only its own by-products: the grill log, decision records, answers written back to the teaching constraints, the line that shows it ran, and the questions file of a grill nobody was there to answer. The shape of a decision record, where records live, and when one is written are in [DECISION-RECORD.md](./DECISION-RECORD.md) — read it before step 1.

**Facts are the agent's job; decisions are the user's.** Whatever the vault's documents answer — the syllabus, the programme outcomes, the teaching plan, the records below — is looked up and cited. What remains is put to the user, and the grill waits for the answer.

## Steps

1. **Read what is already decided** — the decision records at every scope the step reaches, and, where the step belongs to a subject, the teaching constraints in its overview: equipment, expertise, staff, and the learners — their programme, their background, what can realistically be expected of that cohort. Open the first round by listing the records that bind this step, one line each ("0003 still applies: CLO3 is assessed by a project"), so the user sees which past decisions are shaping this run. These are settled, so they are listed rather than asked; the user may reopen one, and a reopened decision becomes a new record that supersedes the old.
2. **Map the open decisions** — what this step must settle before its artifact can be written, less what step 1 settled and what the documents answer. A decision whose answer depends on another still open waits for a later round.
3. **Ask the frontier, one round at a time** — every ready decision in one round, numbered, each with a recommended answer, in the shape below. The first round opens with the records step 1 lists; after them, a round holds questions and nothing else. An assumption the agent would otherwise make goes in as a question whose "yes" accepts it, and a fact the agent checked that no question rests on goes into the artifact rather than the round, because every line set in front of the questions is one the user reads before reaching what they are asked. Each question:

   ```
   ❓ **Q1** - **<the decision, as a title>**: <the question, worded so "yes" takes the recommendation, the other options named where there are several>

   ➡️ <the recommended answer, in one line>
      Rests on: <the fit>
      Reason: <the reason>
      Alternatives: <option> — <what it would cost>, one line per option it beat
      Feasible?: <the feasibility question>

   ---
   ```

   The labels are written in the user's language. Word each question, its feasibility line included, so that "yes" accepts the recommendation and says it can be carried out: one word then answers both, and anything else the user writes is their own answer. A "yes" answers the question it is given to, never the round: where a round holds more than one question, a reply that does not say which it accepts is put back as the same round, asking for an answer against each number, because a go-ahead to the whole round says only that nobody objected. Ask the round as text in the conversation, never through a multiple-choice question tool: such a tool holds only a few questions a round and gives each option a single line, so the parts below run together into one sentence nobody can take apart. Every recommendation carries three things, the alternatives of its reason on a line of their own:
   - **Fit** — what it rests on, quoted or cited: the syllabus line or programme outcome for a course artifact, the anatomy component for a vault's layout, the statistics and the blueprint for an item decision.
   - **Reason** — the mechanism that makes it the better choice, and the options it beat with what each would cost.
   - **Feasibility** — a question to the user: can the people who will carry this out actually do it? For anything taught or assessed, that is this course's equipment, expertise, staff, and learners. Where the teaching constraints bear on it, cite them and ask whether they still hold and whether they settle it; write new answers back to them.

   Fit and feasibility are separate questions, even where one "yes" answers both: the feasibility line is always put to the user, never concluded. An outcome's level justifies a recommendation; whether these learners can reach it is something only the user can say. Wait for the answers, then append every answer the round settled to the grill log below, before anything else is drafted or edited, and recompute the frontier: settled decisions unblock the ones that depended on them.
4. **Turn "I don't know" into a choice** — offer two or three concrete options, each with what choosing it leads to ("a project → four studio sessions and a five-criterion rubric"). Where the user still cannot choose, take the recommendation as a provisional value and write it into the artifact as an open item carrying the vault's gap marker, where it stays visible until someone decides it. Its log line says it is provisional.
5. **End when nothing is left open** — every decision the step needs is answered by the user, settled by a record, or written down as an open item — which later work may build on, since it is a decision made visible rather than one left unmade. Say back what was settled in a few lines, read from the grill log rather than recalled, and wait for the user to confirm it is what they meant. Then write one line into the artifact the calling step produces — the date, who was grilled, how many decisions, and the numbers of any records written — so a grill that ran can be told apart from one that was skipped. With nobody there to answer — a sub-agent, a scheduled run — write the round's questions into the work folder and stop there, so that nothing downstream is built on an artifact nobody decided.
6. **Record what outlives the run** — write a decision record for each answer that meets the tests in DECISION-RECORD.md. Every other answer shapes the artifact itself and is recorded there.

## The grill log

Between the round that settles an answer and the step that writes it into the artifact, the conversation is the only copy, and a long run with several rounds, edits, and rebuilds loses it: a rubric row the user struck out survived into a rebuilt form, because the build edited an existing script and nothing compared the result with what was agreed. The grill log is the copy that holds it for the rest of the run.

It is `GRILL-LOG-<skill>.md`, named for the calling skill, in the run's folder — the folder the calling skill writes its artifacts into, where a handoff and an unanswered grill's questions file also go: for an exam set its set folder, for a course design the course's folder, for an audit the folder its scorecard goes in. One log serves every grill point of the run, so a later grill appends to the log an earlier one started, even where its step writes nothing until later. As each round closes, append one row per settled answer:

```
| Ref | Decision | The user's words | Last checked |
|---|---|---|---|
| step 5, R2 Q3 | Not: GenAI use as a scored criterion | "ยกเว้นหัวข้อ ใช้ Generative AI" | 2026-10-20, 05-rubric.md, fixed |
```

- **Ref** — the calling step, the round, and the question number.
- **Decision** — what the draft must do, in one line. An exclusion opens with **Not:** and names what must be absent, logged as explicitly as an addition, because a removal leaves nothing in the draft to remind anyone of it; an answer that changes an existing value names both, old and new.
- **The user's words** — quoted, in their language, so a later check reads what was said rather than a paraphrase of it, leaving out anything the calling skill keeps out of the vault, such as a person's name or score. A "yes" to a recommendation quotes the "yes" and the Decision carries the recommendation.

Every answer the round settled goes in: those that shape only this artifact, those that will also become decision records, and the provisional values of step 4. A decision from a record step 1 listed needs no row unless the user reopened it. A skill that only borrows the round shape of step 3 for its own questions runs no grill and keeps no log.

One writer appends to the log outside a grill: step 3 of `make-exam`, `make-practical` and `adopt-pool`, where the user acknowledges a failing outcome they do not own and the run proceeds on it as it stands. Its row is `step 3` in the Ref, the outcome's full wording as acknowledged and the open item it is recorded as in the Decision (`Proceed on CLO2 "<full wording>" as it stands; open item: <its name>`), and the acknowledgement in the user's words. The check of such a row reads the blueprint, or for a practical the alignment matrix, whichever draft it is checking: there the outcome is a fail in the check table naming that open item, and the open item is carried. The row serves the resume rule of those skills, which reports an acknowledged outcome and puts a changed wording to the user again; acknowledging the new wording appends a row whose Decision names the old wording too, and a resume compares against the newest row for that outcome.

**The check is owed by the calling step, and by every later step that drafts on the grill.** Before presenting any draft built on what a grill settled — the artifact itself, a file written from it later in the run, a form or script that renders it — and again after every rebuild or edit of an existing file, go through the log row by row against the draft: each exclusion absent and each inclusion present, found by searching the draft's own text, not recalled. A file edited rather than written fresh is checked as closely as a new one, since what it carried before the grill is still in it unless something took it out. A row the draft fails is fixed in the draft before the user sees it. Each check rewrites the **Last checked** cell of every row it covered — the date, the file, and `holds` or `fixed` — and the message that presents the draft carries one line: "checked N logged decisions, fixed M". A check that leaves no evidence did not run. This check is written here and nowhere else: every caller reaches this skill by name, so the rule is in context wherever a grill ran.

The log lives until the run ends, and the calling skill's last step deletes it. Kept past the run, it would be a second copy of answers that drifts from the artifact, and the next run on the same folder would check its drafts against answers given for another one.
