# A resumed run re-checks the outcomes it builds on

The second field test of `make-exam`, a GE25301 midterm in August 2026, started on an exam set whose blueprint and items were already in git. There was no handoff, so the resume clause of [ADR 0020](0020-a-run-that-outlasts-a-session-leaves-a-handoff.md) inferred the step from the files, resumed at step 7, and marked steps 1–6 ✓. Steps 3–6 never ran. CLO2 is compound ("วิเคราะห์…และระบุความเสี่ยง") and went unremarked. A partly finished exam set is the normal case in real work, so this was not an edge case.

Two mechanisms produced it.

**The resume clause trusts a file for a check that wrote no file.** ADR 0020 marks a step finished because its output exists. That is sound for a step whose output is the work: an items file is the items. Step 3 of `make-exam` and `make-practical` is different. Its work is a check of the outcomes, and it wrote nothing when an outcome passed, only an open item when one failed. A blueprint on disk shows that step 4 ran; it says nothing about whether step 3 did.

**The check table had no home in an exam set.** [ADR 0015](0015-an-outcome-is-one-assessed-action.md) made the outcome check a table, one row per outcome, "written into the design wherever its outcomes are recorded". `design-course` writes it into the outcomes file. Step 3 of the two exam skills says only "check each outcome against the `learning-outcomes` skill", so the table was nobody's output there. The verify step then confirmed that "every learning outcome passed the step 3 checks": on a resumed run, a tick with nothing behind it, which is the case [ADR 0012](0012-a-verdict-is-not-evidence.md) exists to stop.

We decided four things.

**Step 3 writes the check table into the exam set.** `make-exam` writes it into the blueprint, and `make-practical` into the alignment matrix. It is `learning-outcomes`' table, unchanged: no second table and no new term, since two tables checking one thing with different columns drift apart. Ownership and acknowledgement already fit its result column: a **fail** names the open item it is recorded as. It does not point to the grill log entry where the user acknowledged it, because the last step deletes the grill log ([ADR 0028](0028-a-settled-answer-is-written-down-before-the-next-draft.md)) and the row would outlive its evidence; the log serves the re-check only while the run lasts.

**A resumed run re-runs step 3 every time, before the step it resumes at.** Where it resumes at a step later than step 3, the plan it shows lists step 3 as run again rather than ✓, so the user approves the run that will happen; the shared resume clause marks finished steps ✓, and the re-check sentence corrects that one mark. The run checks the outcomes again against the documents on disk and compares the result with the table already there. It re-runs every time, not only when the table is missing, because a syllabus revised between sessions is exactly what a table taken on trust hides. Outcomes number five to ten, so the pass is cheap beside the files a resumed run already re-reads. The table already in the exam set is not taken over from a course's outcomes file either, even one `design-course` wrote: a check reads for itself (ADR 0012).

**An acknowledged outcome is reported, not re-asked.** An outcome that still fails, and that the grill log records the user as having acknowledged, gets its row and its open item and no new question. Only an outcome that newly fails, or whose wording has changed since the log, is put to the user.

**A user's own outcome that fails reopens the chain.** Where the user owns an outcome that fails on resume and chooses to fix it, the steps from 4 on lose their ✓ and the cells and items serving that outcome are revised. A run that expected to resume at step 7 may go back to step 4. Step 3 already accepts that cost: a paper built on a broken outcome cannot be repaired later. Where the user keeps the outcome as it stands, it is recorded as an open item, as on a first run.

## Widened to `adopt-pool`, and what the audit of the other resumable skills found

Issue #30 audited the three other resumable skills, `adopt-pool`, `design-course`, and `critique-mcq`, one step at a time. The question for each step was the one above: which file shows its check ran, and can inference land past the step while that file is absent?

**`adopt-pool` has the same gap, at the same step.** Its step 3 checks the outcomes and wrote nothing on a pass, and its step 4 writes the blueprint, so a blueprint on disk said nothing about step 3. It takes the same three changes: step 3 writes the check table into `01-blueprint.md`, step 1 carries the re-check clause after the resume clause, and the verify step confirms a row per outcome. It reuses `RECHECK_CLAUSE` and `VERIFY_OUTCOMES` word for word, and `check.py` adds it to `RECHECKERS`. Two clauses for one rule drift apart, the failure [ADR 0007](0007-shape-is-shared-process-is-copied.md) holds copies identical against. A second clause was also not needed: the clause names "step 3" and "the steps from 4 on", and `adopt-pool` has its outcome check at step 3 and its blueprint at step 4, so the numbers fit as they stand. `RESUME_CLAUSE` is unchanged.

**`design-course` and `critique-mcq` need no re-check.** `design-course` writes the check table into the outcomes file at step 4 and its verify step confirms a row per outcome, so the check leaves its own evidence. It also owns the outcomes it checks, where the exam skills take them from a syllabus another person may have revised between sessions. `critique-mcq` has no check that outlives a step: every pass from step 3 to step 9 lands in the report that step 10 writes, with its count, including the empty ones, and the measurement table. Before that report exists, inference lands on or before step 3 and the passes run again, which is the safe direction.

**Three smaller gaps were closed in the same change**, each a result that lived only in the conversation:

- `adopt-pool` steps 6 and 7: the items file carries the outcome, level, and cell the user approved at step 5, beside the contributed number. [ADR 0022](0022-a-contributed-pool-is-adopted-then-critiqued.md) says the review checks each item against tags the user approved, and no file held them, so a resumed run would have made them again.
- `design-course` step 9: the verify step also confirms that every block of marks has an outcome that owns it and that no high-level outcome carries trivial weight. Step 7 applies those two rules and its table was the only place they were seen; the verify step already re-confirmed the third, the verb along each row.
- `critique-mcq` step 11: the re-measured row of each rewritten item is written into the report beneath the measurement table, so the verify step's "every rewritten item was re-measured" has a table to read.

**The remaining steps are safe to mark ✓ from the files**, for one of three reasons. A step that gathers inputs (`design-course` 2 and 3, `critique-mcq` 2) checks nothing, and the step that reads its result re-reads the documents. A pre-screen against the item defects (`adopt-pool` 6 and 7) is not the gate: the binding review measures every item again, and records the set as adopted, not cleared ([ADR 0022](0022-a-contributed-pool-is-adopted-then-critiqued.md)). A grill point (`design-course` 4 to 6, `adopt-pool` 4) leaves its line in the artifact and its answers in the grill log ([ADR 0028](0028-a-settled-answer-is-written-down-before-the-next-draft.md)).

## Considered Options

- **Change the shared `RESUME_CLAUSE` for all five resumable skills** to "re-run the checks the finished steps carried": rejected for this issue. It would reach `adopt-pool`, `design-course`, and `critique-mcq` without a run seen to fail there, and it would need every step of each audited and resumed. Whether those skills have a check that leaves no file was audited in issue #30; the audit is above.
- **Re-run step 3 only when the table is missing**: rejected. It is cheaper, but the table becomes a verdict carried forward unchecked, and a changed syllabus goes unseen.
- **A numbered file of its own for the check**: rejected. The leading number claims a lifecycle stage ([ADR 0004](0004-stage-the-assessment-set-and-version-its-items.md)), and the check belongs to the blueprint's stage.
- **Record the check in the grill log**: rejected. The grill log holds the user's answers ([ADR 0028](0028-a-settled-answer-is-written-down-before-the-next-draft.md)), and an outcome that passes has no answer to record.
- **Point to the check table in the course's outcomes file**: rejected. It takes over another run's check, which ADR 0012 rejected in so many words.
- **A second re-check clause worded for `adopt-pool`**: rejected. Two clauses for one rule drift apart, and the first fits.
- **Record in a file that each approval table was shown, as `make-exam` step 7 does** (`adopt-pool` 6 and 7, `critique-mcq` 11): not done. Each is a stop rather than a check, its answer is applied to the files, and a stop writes a handoff before it ends; the case left open is a session that ends after showing the table and before writing the handoff, and no run has been seen to lose one.

## Consequences

- `make-exam`, `make-practical`, and `adopt-pool` step 3 name where the check table goes. Step 1 carries a re-check sentence after the shared resume clause, and the verify step confirms that "every learning outcome has a row in the check table, written or re-checked by this run". `_scripts/check.py` holds the new wording identical in the three skills and absent from every other.
- `assessment-layout` says that the blueprint, of an adopted set as of a written one, and the alignment matrix hold the check table.
- `RESUME_CLAUSE` stays identical across the five resumable skills. The re-check is a separate clause, so the shared one keeps its meaning.
- Every resumed run spends one more pass over the outcomes, and may stop on an outcome that an earlier run let through. That stop is the point of the change.
- This amends ADR 0020, whose resume marked finished steps ✓ from their files alone, and ADR 0015, whose consequences named only `design-course` as writing the table. It amends ADR 0022 where that ADR has `adopt-pool` place the pool against tags the user approves: the items file now carries them, and step 3 writes a check table.
