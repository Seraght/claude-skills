# The steps that need no user run in sub-agents

The 2569 midterm of a database course, thirty selected-response items and two essays, was built with `make-exam` over several sessions in December 2026. The first ran a separate design interview and then steps 1 to 7, and went from 76K to 241K tokens of context. The second got through part of step 8, from 81K to 234K. The third finished step 8 and did steps 9 and 10, from 81K to 262K. Steps 11 to 13 were left to later work. The user found each step good and asked whether handing off between sessions was the right way to run it.

Two things in the logs answer that.

**The sessions did not end where the handoff was designed to end them.** [ADR 0020](0020-a-run-that-outlasts-a-session-leaves-a-handoff.md) writes a handoff at every stop the plan marks 🛑. The second session stopped in the middle of step 8, which had no stop, because the user's own working rule keeps a session under half its context window. Each resumed session then spent 28K to 36K tokens reading the run's files and re-running step 3 before it did anything new, and the user had to open it.

**The context grew where the user was hardly needed.** Writing an item means searching the course content, writing, measuring, and editing the file, and all of it stays in context for every later turn. In the second session that took the context from 118K to 232K. Steps 8 to 11 did raise questions, about key positions, about item 37, and about a rule in the vault's records, but they were a handful, not a conversation.

ADR 0020 considered sub-agents and rejected them: one for each cell would start cold, the style would drift between them, and the running longest-option share would have to be stitched together. It also expected steps 7 to 13 to fit in one session. Here steps 8 to 10 alone filled most of two. The objections were to one writer per cell, and they shape what follows.

We decided six things.

**One sub-agent for each stretch of work, in sequence.** Where the host has sub-agents, one writes every item of step 8, a second does step 9, and a third does steps 10 and 11. One writer for the whole step answers the drift and the stitching. The cold start is paid three times rather than once per cell. Step 9 gets a fresh context because it checks what step 8 wrote; [ADR 0008](0008-a-check-that-leaves-no-evidence-did-not-run.md) rejected that as a requirement, and it is not one here. The steps that settle something with the user, 1 to 7, 12 and 13, stay in the main session.

**They run on the session's own model.** The calibration batch is written in the main session, and a different model writing the rest is the drift the batch exists to stop. Whether a cheaper model writes Thai items as well has not been measured.

**A question is left open or stops the work, by what it touches.** A question about one item is written into that item's row and the rest goes on. A question about a rule the whole paper follows stops the sub-agent, since every later item would rest on a guess. Both are written into the measurement table, so neither is lost with a session. The main session asks the user, writes the answer into the file it governs, and sends it back. No step starts while a question is open, or a key could be written for an item whose answer then changes it.

**The user looks at the items after step 8.** Items written out of the user's sight would otherwise first be seen at step 12, after the whole set was measured and its key written. The stop asks for answers to open questions and for no approval, and it stands in a host without sub-agents too.

**Step 9 repairs wording and distractors, and shows what it changed.** The user has seen the items by then. A repair that would change what an item tests goes to the user, and step 12 shows the before and after text of every repaired item.

**The main session checks the files, not the report.** The sub-agent makes the grill log check, since it drafts on the grill ([ADR 0028](0028-a-settled-answer-is-written-down-before-the-next-draft.md)). The main session counts again, confirms the log's last-checked cells, and leaves a line saying so before the next step starts, so a resumed run can tell checked work from unchecked. A report that the work is done is a verdict ([ADR 0008](0008-a-check-that-leaves-no-evidence-did-not-run.md), [ADR 0012](0012-a-verdict-is-not-evidence.md)).

The handoff clauses do not change. The main session still stops for the user and can still end, and a host without sub-agents runs as before ([ADR 0002](0002-external-tools-are-accelerators-not-prerequisites.md)). A dispatched sub-agent is not a resumed run, so it does not re-run step 3 ([ADR 0030](0030-a-resumed-run-re-checks-the-outcomes-it-builds-on.md)).

## Considered Options

- **Keep the chain of sessions**: rejected. Every resume pays for the same files and the step 3 pass again, and the user has to open each session.
- **One sub-agent per cell**: rejected, for the reasons ADR 0020 gave.
- **One sub-agent for steps 8 to 11**: rejected. It would carry the writing through the measuring and the key, and the measuring would not get a fresh context.
- **Have the agent open the next session itself**: rejected. It saves the user a paste and leaves the cost of each resume.
- **Exempt `make-exam` from the half-window rule**: rejected. The rule is the user's and lives outside this set, and a longer context makes every later turn cost more.
- **Approve every step 9 repair before it is made**: rejected. It adds a stop for changes the user can judge at step 12 with both texts in front of them.
- **The same dispatch in `make-practical` and `adopt-pool`**: not done. Most of `make-practical` is settled with the user, and neither has been seen to outgrow a session in the steps that are not. The two exam skills now differ here, which ADR 0020 wanted to avoid for the handoff; the handoff clauses are still identical.

## Consequences

- `make-exam` gains a stop at the end of step 8 and a pointer to `SUB-AGENTS.md`, which holds the procedure so that a host without sub-agents does not read it. The brief there names the project's own assessment rules and the teaching content, which a sub-agent that skips step 1 would not otherwise see. Steps 9, 12 and 13 carry the repair limit, the before and after text, and the confirmation. `_scripts/check.py` holds each by its wording and keeps the pointer out of every other file.
- This amends ADR 0020 in the option it rejected.
- No exam has been built this way yet. The expectation is one or two sessions for a paper; the first run's number of sessions and tokens is what to compare with the figures above.
- A short quiz pays the same three cold starts as a final. The skill gives no size below which to skip them, because none has been measured ([ADR 0018](0018-a-threshold-the-skill-does-not-give-is-one-the-agent-invents.md)).
