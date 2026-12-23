# Running steps 8 to 11 in sub-agents

For the main session of a `make-exam` run on a host that has sub-agents. Read it before step 8, and again when a run resumes at any step from 8 to 11.

## Who does what

Three sub-agents, one after another, on the main session's own model:

1. Step 8, every remaining item. One writer keeps the style and the running longest-option share in one pair of hands.
2. Step 9. A fresh context measures what another one wrote.
3. Steps 10 and 11.

## What each is told

- Read the `make-exam` skill and do only the steps named. Step 1, the stops, and the handoff stay with the main session.
- The run's folder, and the files to read first: the blueprint, the sketches, the items, the measurement table with what the user changed in the calibration batch, `00-research.md` where it exists, and the grill log where there is one.
- What step 1 found: the project's instructions file, its own assessment rules, which override this skill's, its scripts and templates, and where the teaching content is.
- Check the work against the grill log before handing it back, as the `grill-point` skill sets out, and fill the log's last-checked cells.
- How to raise a question, below.

## Questions

- **About one item**: write it into that item's row of the measurement table as open, and go on with the rest.
- **About a rule the whole paper follows**: write it above the measurement table as open, and stop. Every item written after it would rest on a guess.

The main session writes the open questions into the handoff, puts them to the user, writes each answer into the file it governs, and clears the open mark. The answer goes back to the same sub-agent, or to a new one where the host cannot continue the first, which makes the change and measures the item again.

## Taking the work back

A sub-agent's report is a verdict, not evidence. When each one hands back, and before step 8's stop, the main session opens the files and confirms that:

- every item the step owed is there, or has an open question;
- the measurements match the text, counted again by script where there is one;
- the grill log's last-checked cells name this work, where the run has a log.

It then writes one line under the measurement table with the date, the step, and the number of items checked, and rewrites the handoff to resume at the next step. The next step starts when this line is written and no question is open.
