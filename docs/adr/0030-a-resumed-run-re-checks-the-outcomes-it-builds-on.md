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

## Considered Options

- **Change the shared `RESUME_CLAUSE` for all five resumable skills** to "re-run the checks the finished steps carried": rejected for this issue. It would reach `adopt-pool`, `design-course`, and `critique-mcq` without a run seen to fail there, and it would need every step of each audited and resumed. Whether those skills have a check that leaves no file is filed separately.
- **Re-run step 3 only when the table is missing**: rejected. It is cheaper, but the table becomes a verdict carried forward unchecked, and a changed syllabus goes unseen.
- **A numbered file of its own for the check**: rejected. The leading number claims a lifecycle stage ([ADR 0004](0004-stage-the-assessment-set-and-version-its-items.md)), and the check belongs to the blueprint's stage.
- **Record the check in the grill log**: rejected. The grill log holds the user's answers ([ADR 0028](0028-a-settled-answer-is-written-down-before-the-next-draft.md)), and an outcome that passes has no answer to record.
- **Point to the check table in the course's outcomes file**: rejected. It takes over another run's check, which ADR 0012 rejected in so many words.

## Consequences

- `make-exam` and `make-practical` step 3 name where the check table goes. Step 1 carries a re-check sentence after the shared resume clause, and the verify step confirms that "every learning outcome has a row in the check table, written or re-checked by this run". `_scripts/check.py` holds the new wording identical in both skills and absent from every other.
- `assessment-layout` says that the blueprint, and the alignment matrix, hold the check table.
- `RESUME_CLAUSE` stays identical across the five resumable skills. The re-check is a separate clause, so the shared one keeps its meaning.
- Every resumed run spends one more pass over the outcomes, and may stop on an outcome that an earlier run let through. That stop is the point of the change.
- This amends ADR 0020, whose resume marked finished steps ✓ from their files alone, and ADR 0015, whose consequences named only `design-course` as writing the table.
