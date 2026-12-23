# Design principles

This page is for people who maintain or extend `claude-skills`. To install and use the skills, read
the [README](../README.md) ([ภาษาไทย](../README.th.md)). Each principle links to the ADR that records
why it was chosen; the shared vocabulary is in [`CONTEXT.md`](../CONTEXT.md).

## Which group a new skill belongs to

Decide by **what the skill changes when it finishes, not by the topic of the work**. A topic is a
feeling; an output can be pointed at.

1. The output is **content in a vault** → *Vault work*.
2. The output is **a document other people learn from or are assessed with** → *Teaching and
   assessment*.
3. It fits both → decide by asking "if that output were deleted, **who** would suffer?"
4. It fits neither → that signals a **new group**, not a misfiled skill.

The folders under [`skills/`](../skills/) stay flat on purpose
([ADR 0003](adr/0003-group-by-output-defer-the-folders.md)).

## The patterns every skill follows

The pattern matters more than any one file.

1. **Runtime discovery instead of hard-coding.** Every skill's first step reads the agent's rules
   file (`AGENTS.md` or `CLAUDE.md`) and the host project's real structure before deciding anything.
   **The project's rules always override the skill's defaults.** When something is ambiguous the
   skill asks the user rather than guessing, so it runs wherever it is placed without edits. This
   step is written identically, word for word, in every skill on purpose, so that a single copied
   folder still runs ([ADR 0005](adr/0005-duplication-buys-portability.md)).
2. **A skill is an ordered checklist, not a store of rules**, and a checklist that runs to its end
   on its own. A skill may reach another only when the one reached is a **pure reference** (such as
   `brain-anatomy`) or a **primitive** (such as `grill-point`), which has no discovery or
   verification step of its own and hands control back when done. A reference may point at a shape
   a primitive holds. A skill never reaches another checklist, which would tangle the two
   ([ADR 0006](adr/0006-how-a-skill-is-reached-and-when-it-is-split.md),
   [ADR 0016](adr/0016-agreement-is-not-understanding.md)).
3. **End with a conditional verification step.** If the project has a check script, run it;
   otherwise check against the list the skill gives. "Feeling done" is never the finishing criterion.
4. **English is the default** for skill content. Thai triggers live in `description`, so the agent
   reaches the right skill when the user types Thai. Triggers are plain natural language and never
   name a `/xxx` command, because some agents have no command system. A `description` is kept to
   about 30 words, since it is loaded every turn whether or not the skill is used. Its job is to make the
   agent *reach the right skill*, not to recount what the skill does; the body does that.
5. **Two tiers of invocation.** A skill the user must reach by typing Thai is model-invoked. A skill
   that *creates* a whole structure, or one whose users already know when they want it, is
   user-invoked (typed by name) and costs no `description` in context every turn
   ([ADR 0006](adr/0006-how-a-skill-is-reached-and-when-it-is-split.md)).
6. **Progressive disclosure.** Reference knowledge that is not needed every run lives in a sibling
   file the `SKILL.md` points to (`make-exam/ASSESSMENT-REFERENCE.md`,
   `critique-mcq/MCQ-CRITIQUE-REFERENCE.md`, and `brain-anatomy/`, which grew into a skill of its
   own), so the main checklist does not swell.
7. **External tools are accelerators, not prerequisites.** Every step states its *goal* and gives a
   path the agent can take with its built-in abilities by default; a local tool, where present, is
   used for speed. People outside IT can start without installing anything first
   ([ADR 0002](adr/0002-external-tools-are-accelerators-not-prerequisites.md)).
8. **Shape is shared, process is copied.** *Process* is what a skill does in its own order; it is
   copied into every file and held identical. *Shape* is the structure of an artifact several skills
   read and write; it has one home, a reference skill reached by name. The time to build that home
   is **when a second skill** needs the same shape
   ([ADR 0007](adr/0007-shape-is-shared-process-is-copied.md)). The look of a stop where the skill
   asks the user is a shape too, and its home may be a primitive: question rounds live in
   `grill-point`, the approval table in `assessment-layout`, and every checklist points to them with
   the same sentence. A look the skill does not give is one the agent reinvents every time
   ([ADR 0019](adr/0019-every-stop-takes-its-shape-from-one-place.md)).
9. **A verification step leaves evidence.** A step that says "look" or "ask yourself" and produces
   nothing cannot be told apart from one that was skipped. Every verification step therefore counts,
   writes a table to a file, and reports the count of every group, including the groups where it
   found nothing ([ADR 0008](adr/0008-a-check-that-leaves-no-evidence-did-not-run.md)). Its numeric
   thresholds come from the skill itself; a threshold the skill does not give is one the agent sets
   loosely on its own
   ([ADR 0018](adr/0018-a-threshold-the-skill-does-not-give-is-one-the-agent-invents.md)). Long
   checklists (`make-exam`, `make-practical`, `design-course`, `adopt-pool`, `critique-mcq`) do not
   always finish in one session, so every 🛑 stop writes a handoff named for the skill
   (`HANDOFF-<skill>.md`) into the run's folder, and the first step resumes from it, rather than
   relying on the user to notice that context is nearly full
   ([ADR 0020](adr/0020-a-run-that-outlasts-a-session-leaves-a-handoff.md),
   [ADR 0022](adr/0022-a-contributed-pool-is-adopted-then-critiqued.md)). Where the host has
   sub-agents, `make-exam` also sends steps 8 to 11 (items, measuring, key, rubric) to them, so their
   work stays out of the main session's context
   ([ADR 0034](adr/0034-the-steps-that-need-no-user-run-in-sub-agents.md)).
10. **A rule that cannot be checked is a rule that will drift.** `python _scripts/check.py` is this
    repo's own verification step. Every rule in it exists because the real thing drifted once. A new
    ADR that constrains the skill files should add a rule there. Every PR into `main` runs it in
    GitHub Actions (the job named `check.py` in `.github/workflows/check.yml`), and `main` accepts
    work only through a PR that passes it, admins included. Renaming the job means renaming it in
    branch protection too.
11. **True everywhere, or true here.** The test for whether a piece of knowledge travels with a skill
    or stays in a vault. *True everywhere* (formulas, numeric thresholds, diagnostic tables) travels
    with the skill, because a machine without the vault needs it too. *True here* (an institution's
    scale, a form that must be filed, a programme's PLOs) stays in the vault, because it becomes
    wrong the moment it moves. The test is not "has it been researched already": knowledge already
    researched may be universal knowledge stranded in the wrong place
    ([ADR 0013](adr/0013-true-everywhere-or-true-here.md)).
12. **Agreement is not understanding.** Every checklist shows the user its plan after discovery and
    waits to be started. A step that writes a document other work builds on, or that needs a fact
    only the user knows, is a **grill point**: it stops and asks round by round until the
    understanding is shared, *even when every check passes*, because the decision is the user's.
    That differs from a gate, which stops on failure, and from waiting for approval, which fits when
    what is shown can be judged on its own. Answers that outlive the document are kept as a decision
    record in the vault ([ADR 0016](adr/0016-agreement-is-not-understanding.md),
    [ADR 0017](adr/0017-the-vault-keeps-its-reasons.md)).

## The manual is written twice

[`README.md`](../README.md) is English and canonical; [`README.th.md`](../README.th.md) is its Thai
counterpart. A change to one is made to the other in the same PR, and `check.py` holds the two to
the same skills, the same code blocks and the same headings
([ADR 0031](adr/0031-the-manual-is-english-first-and-its-thai-twin-is-checked.md)).

## Origin

First extracted from a personal knowledge base on 2026-08-12, when it was still "an example pattern
whose paths you edit before use". It was then rewritten throughout to be truly portable
([ADR 0001](adr/0001-generalize-skills-for-portability.md)), and the "second brain" framing was
dropped from its definition, because what the vault really holds is broader than that
([ADR 0003](adr/0003-group-by-output-defer-the-folders.md)).
