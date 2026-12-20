# claude-skills

This file is the **glossary** of the terms every skill in `claude-skills` shares. It is not a spec,
and it is not where operating detail lives (see [`docs/design-principles.md`](docs/design-principles.md) for the patterns
and [`docs/adr/`](docs/adr/) for the reasons behind decisions).

> **The Thai word "คลัง" in any document of this repo means Vault and nothing else** — the thing a skill goes into to work.
> The repo itself is called by its real name, `claude-skills` (or "plugin" when it means the distributed form).
> A single part of it is just called a "skill", after the file name `SKILL.md`.

## Language

### What a skill works with

**Vault**:
One body of knowledge that a skill goes into to work — with its own rules and a clear boundary.
_Avoid_: repo, โปรเจกต์, second brain (the latter names a concept, not one body of files)

**Host project**:
The project a skill has been placed into. Use the term when you need to stress that it is "not the vault the skill came from".
_Avoid_: target repo, โปรเจกต์ผู้ใช้

**Constitution**:
The rules file an agent must read before acting, and the source of truth for that vault. The standard name `init-brain` creates is
`AGENTS.md` (the neutral name that agents from several vendors read), with a one-line `CLAUDE.md` beside it pointing to it.
A vault that already existed and uses `CLAUDE.md` alone counts as complete.
**A README does not count as a constitution** — it is written for people, not as rules an agent is bound by. With no rules file, ask the user.
_Avoid_: config, กติกาต้นทาง, rules file

**Staging**:
A holding folder for things that have been received but not yet filed (usually `temp/`). It separates "received" from "decided where to keep it".
_Avoid_: inbox, temp folder, ที่พักไฟล์

**Digest**:
A summary written from a source document, and the thing the vault actually keeps. The source may or may not be kept.
_Avoid_: summary, ย่อความ, บทคัดย่อ

**Roll-up document**:
A single document that summarises state scattered elsewhere. It goes stale the moment a source changes. Its value is that a reader can trust it without opening the sources.
_Avoid_: dashboard, สรุปรวม, ไฟล์ภาพรวม

**Gap marker**:
A symbol in an index or a document that separates "exists" from "intended but not yet written, or not yet decided by anyone". It makes the vault a work list, not only a store.
_Avoid_: TODO, สถานะ, placeholder

**Unchecked mark** (ป้ายยังไม่ตรวจ):
A mark on text that has been written but not yet checked against the source it cites. Unlike a gap marker, which says the text is not yet written.
The mark belongs to the vault (each vault names its own), and a mark left standing must say which sources were tried and what made the check impossible, not only that it is unchecked.
_Avoid_: ต้องยืนยัน (one vault's name for the mark), unconfirmed, TBD

**Decision record** (บันทึกการตัดสินใจ):
One file per decision that the user made during a grill. It holds the question, what was chosen, the reason,
and the options not chosen with their cost. It has two scopes: *vault-level* binds every course, *course-level* binds one course.
Decide by asking "if this course were deleted, would this decision still bind another course?". It differs from this repo's ADRs
in that an ADR records why a *skill* is the way it is, while a decision record records why the *work in the vault* is the way it is.
_Avoid_: ADR (when it means one in a vault), บันทึกการประชุม, log

**Item**:
One question as a *reusable thing*, not tied to any one paper. In Thai the word is "ข้อสอบ".
_Avoid_: คำถาม, ข้อ, question

**Item version**:
One set of wording and option order for one item. **Post-exam statistics attach to this, not to the Item**,
because a measured value is a value of the text the examinees actually answered, and a value carried across an edit is worse than none.
**The first version is born when the item is first used in an exam.** Before that there are no statistics to attach to,
so an item is edited in place, with no history, and no revised copy is appended at the end of the file.
_Avoid_: ฉบับแก้, revision, draft

**Stimulus** (ข้อมูลนำ):
Material attached to the paper for the examinee to work with — a table, code, a log, a diagram, a form — **not a narrative**,
because a narrative adds reading load without measuring anything more. A stimulus outlives every paper that uses it,
and is part of the item version of every item answered from it: editing a stimulus after it has been used = a new version of the whole set.
_Avoid_: testlet, สถานการณ์ร่วม, โจทย์สถานการณ์

**Stimulus set**:
One stimulus together with every item answered from it (at least two). The stimulus appears once;
each item asks from a different angle without retelling it, and **can be answered from the stimulus alone**, not from the answer to another item in the set.
"Independent" means the answers do not depend on each other, not that every item must narrate its own context.
_Avoid_: ชุดข้อสอบ (clashes with Paper), testlet, context-dependent item set

**Item sketch** (ร่างแนวคิดข้อสอบ):
One line per item that is meant to be written: the blueprint cell, the draft question, the correct answer *as a concept*,
why this deserves asking, and the teaching hours it was taught in. The user keeps, cuts or changes it *before* any option is written.
The answer is a concept, not option text, because a correct option written before the distractors comes out longer and more detailed, and so can be guessed.
_Avoid_: ร่างข้อสอบ, draft item, outline

**Style budget** (งบรูปแบบ):
What each item is written to stay within, read from the papers the user *has actually set* for that subject
(or the nearest one), not from the agent's preferences. The *rules* belong to the vault (options carry no explanations,
stimuli are real material and not narrative, the share of items that sit in stimulus sets); the *lengths* of question and options belong to the course,
because they differ with the real content.
_Avoid_: style guide, รูปแบบข้อสอบ, template

**Paper**:
The list of item versions that was actually sat, once. It is a one-off event. It differs from an *exam set*,
the folder holding all the documents of that sitting, and from the item bank, which outlives every paper.
_Avoid_: ชุดข้อสอบ, แบบทดสอบ, test

**Blueprint**:
A table that fixes a paper's proportions *before* the first item is chosen or written. Each cell is tied to one learning outcome
and gives the item count, the marks, and the **item format**, because a format left to be decided at writing time
will always be decided by how easy it is to write. Its full shape is in `assessment-layout`.
**Even when items already exist, the blueprint is still built from the weights of the learning outcomes, not from the items** —
a table made backwards from existing items certifies that set's proportions instead of checking them.
A cell with no items in it is the part that is missing.
_Avoid_: ตารางวิเคราะห์ข้อสอบ, ผังข้อสอบ, table of specifications, coverage map

**Contributed pool** (ข้อสอบที่ได้รับมา):
A set of items written by someone outside the vault and sent over for use. It has not yet met the vault's criteria and has not yet been chosen into a paper.
An item from this set carries no usable earlier check, whether or not its wording was adjusted, until it has passed critique on the assembled paper.
It differs from a *paper*, which is a sitting that has already happened, and from the item bank, which belongs to the vault and outlives every paper.
_Avoid_: source paper, ข้อสอบต้นทาง, ข้อสอบอาจารย์ภายนอก

**Self-containment**:
The property that an item can be answered from what is on the paper alone. An item that cites phrases such as "จากที่เรียน" ("from what was taught")
or "ตามที่อาจารย์สอน" ("as the teacher taught") measures attendance, not the learning outcome. **Unlike a Stimulus set**, which is a legitimate format
because it attaches its context to the page.
_Avoid_: context-dependent, ข้อสอบอิสระ, ข้อสอบครบในตัว

**Item defect**:
One flaw of an item that has a *name*, a *way to measure it* and a *fix*. Something with none of the three is a feeling,
not a defect, and cannot be reported. The whole set is in `item-defects`, one file per item format.
_Avoid_: ข้อผิดพลาด, flaw, จุดอ่อน

**Learning outcome (CLO / PLO)**:
A statement of what the learner must be able to *do* at the end. At course level it is called a CLO, at programme level a PLO.
It is an **input that must be checked, not something to be accepted and believed**, because everything built on top of it fails with it.
_Avoid_: วัตถุประสงค์, objective, เป้าหมายการเรียนรู้

**Alignment**:
The property that learning outcomes, teaching and assessment use the same verb at the same level.
Checked in two directions: *up* means every CLO serves a PLO and every PLO the course is responsible for is touched;
*across* means every CLO has teaching hours, has an assessment method that can elicit that verb, and has marks.
_Avoid_: สอดคล้อง, mapping, ความเชื่อมโยง

**Assessed action** (การกระทำที่ถูกประเมิน):
Something the learner does in a learning outcome that **has its own criterion or marks** — one outcome may have one.
Decided by the *deletion test*: delete the phrase, and if a rubric row or marks must go with it, it is an assessed action.
If only the task setup changes (what is supplied, the channel, the constraints), it is a **condition**.
_Avoid_: กริยาหลัก, compound verb (when it means counting by word form)

**Intentional exception** (ข้อยกเว้นโดยตั้งใจ):
A learning outcome that knowingly keeps a verb higher than the level the curriculum map assigns. It passes only with a record of
evidence that it is taught and assessed to that level, its cost, the lower verb it would fall back to, and who confirmed it and when.
With no record it is an inflated outcome.
_Avoid_: ผ่านแบบมีเงื่อนไข, ข้อยกเว้น (on its own)

**Backward design**:
A design sequence that runs from outcomes to assessment methods to the teaching schedule, instead of working from the topics to be taught —
because what is decided later gets decided by convenience, not by what was announced.
_Avoid_: ออกแบบย้อนกลับ, UbD, วางแผนจากปลาย

**Task (ภารกิจ)**:
The unit of a practical exam — what the examinee *does* and is scored on while doing it. It differs from an Item in that it carries
**conditions** (equipment, time, what is allowed, safety), and different conditions make the same task measure different things.
_Avoid_: สถานี, station, ข้อสอบปฏิบัติ

**Scoring instrument**:
What is used to score a task — a checklist when the steps are fixed, a rating scale when judgement is involved,
and both may be used in one task. **Chosen task by task, not once for the whole paper.**
_Avoid_: เกณฑ์ให้คะแนน, marking scheme

**Item statistics**:
Values computed *after* the exam from the real answers — difficulty, discrimination, the spread of the distractors, reliability,
and the standard error of measurement. **A signal to go back and read the item, not a verdict**,
and they attach to the *item version*, not the *Item*. All the thresholds were developed on cohorts in the hundreds;
used with a class of 30–60, they must always be reported with their margin of error.
_Avoid_: ผลวิเคราะห์ข้อสอบ, ค่าสถิติ, item analysis

**Pass standard**:
The passing score, set **before** the exam by a stated method, from what someone who has only just met the criterion should be able to do.
Setting it after the scores are known makes that cohort's scores the basis of the criterion, not competence.
_Avoid_: เกณฑ์ตัดสิน, cut score, คะแนนขั้นต่ำ

### How skills are designed

**Runtime discovery**:
A skill reading the constitution and the real structure of the host project at run time, instead of having a structure built into itself.
_Avoid_: auto-detect, ตรวจโครงสร้าง

**Skill default**:
The starting value a skill uses when the host project has not set one — **the host project's rule always wins when both exist**.
_Avoid_: fallback, ค่าเริ่มต้น

**Conditional verify**:
A closing check that adapts to what the host project has — if there is a check script, run it; if not, check against the checklist the skill gives.
_Avoid_: validation step, ขั้นตรวจสอบ

**Gate**:
A condition that must pass before work may continue, and that **stops the work when it fails**. It covers both the gates before something enters the vault
(privacy, copyright) and the gates that check the *quality of what was received*, such as a malformed learning outcome —
an exam built on top of it cannot be repaired afterwards. **Unlike a Grill point**, which stops even when everything passes.
_Avoid_: check, ด่านตรวจ, filter

**Grill point**:
A step where the skill stops and questions the user round by round until they understand each other, *before* writing a document that other work is built on,
or that needs facts only the user holds. It stops **every time**, even when the work passes every check, because the decision is the user's.
What it produces is *understanding*, not *approval*: a whole draft handed to someone who does not yet know what they want
becomes the answer by itself, and the "ok" that comes back is a verdict, not evidence of understanding.
If nobody answers, stop at that point; do not carry on with the agent's recommendation.
**Unlike waiting for approval**: approval is used when what is put in front of the user can be judged on its own (one newly written item with its measured numbers),
while a grill is used when the user cannot judge a draft until they know what they want.
_Avoid_: checkpoint, approval, ยืนยัน, อนุมัติ

**Round** (รอบคำถาม):
All the questions that are ready to ask, sent to the user at once. Each has a recommendation, and is worded so that "yes" accepts that question's recommendation.
Its shape is in `grill-point` and nowhere else, and every step that asks the user about more than one thing uses this shape, whether or not the step is a grill point —
except exam approval, which uses the Approval table instead.
**Unlike the Approval table**, a "yes" in a Round answers one question at a time, not the whole Round.
_Avoid_: แบบสอบถาม, questionnaire, ชุดคำถาม

**Approval table** (ตารางอนุมัติ):
A table that lays out items for the user to approve, one row per item: what is proposed, the measured numbers, and an answer cell.
It may be answered as a whole, because every row carries its own evidence to judge by — unlike a **Round**, which is used when the user must first learn what they want.
A question that is not about one particular item is not a row of the table, but is asked after it as a Round.
_Avoid_: รายการตรวจ, review list

**Handoff** (บันทึกส่งต่องาน):
A note in the work folder that lets a new session carry on from where work stopped without starting over.
It holds only what cannot be read from other files: the next step, the questions waiting on the user, what was learned during the run, and the order of files to read first.
A decision that is already in a file is not copied in but pointed to where it lives, because two copies of one answer drift apart.
Answers agreed in a grill are already in the Grill log, so it points there.
A decision made outside a grill that has not been written anywhere must be kept here, or it is lost with the session.
It is named after the skill that writes it (`HANDOFF-<skill>.md`), because one work folder may hold unfinished work of two skills at once.
It lives only while the work is unfinished — unlike the work folder's closing checklist, which records what has not yet happened once the work is done.
_Avoid_: สรุปงาน, status, progress, บันทึกความคืบหน้า

**Grill log** (บันทึกการ grill):
A file in the work folder that records every answer agreed during a grill, as soon as each Round closes — including answers that apply to this one document only,
and what the user cut ("no X") as clearly as what they added. Every draft is checked against it before it reaches the user.
It lives only within one run: **unlike a Decision record**, which spans runs and holds only the answers that later work is bound by.
The Handoff points to this file instead of copying the answers a second time.
Only one step writes this file outside a grill: step 3 of `make-exam`, `make-practical` and `adopt-pool` records the user's acknowledgement of a failing learning outcome,
together with the outcome's full wording at the time of acknowledgement, so that a resumed run reports it instead of asking again, and asks anew when the wording has changed.
_Avoid_: decision log, บันทึกการตัดสินใจ (that name belongs to Decision record)

**Teaching constraint** (ข้อจำกัดการสอน):
A fact that decides whether the teacher can really *teach and assess* what was designed — equipment, rooms, aptitudes, assistants,
and **the learners** (their field of study, their background, what can realistically be expected of that cohort) —
which is in no curriculum document, so the user is asked, and once answered it is kept with the course it constrains.
It is a *fact*, not a *decision*, so it is not a decision record.
_Avoid_: ทรัพยากร, บริบทการสอน, resources

**Evidence-producing check**:
A check step that must leave something behind as an object (a table of numbers written to a file), not a deliberation in the head —
because a step that leaves no evidence cannot be told apart as done in one round and skipped in another.
_Avoid_: ตรวจสอบ, review step, self-check

**Severity label** (ป้ายระดับ):
The level a finding gets in a review of a research protocol — Required (must be fixed before approval), Clarification (the document is not enough to decide),
Advice (a recommendation that does not block approval). It is set by the risk of the project, not by the thoroughness of the reviewer: the same finding may be Advice
in a low-risk questionnaire and Required in high-risk work. A document that is *silent* on a matter gets Clarification, not Required.
_Avoid_: ความรุนแรง, priority, ระดับความสำคัญ

**Rendered check** (ตรวจจากหน้าที่แสดงผล):
An evidence-producing check that reads the document in the form people will actually see (a page laid out by the program, or a PDF exported from that program),
not from the source file — because reading the file checks only causes already known, while a fault may come from what is *missing*, which can be seen only when the rule is already known.
Its result is what is seen on the page (for example, the word at the end of a line), not a conclusion that it "passed".
_Avoid_: ตรวจไฟล์, ตรวจ XML, preview

**Greenfield / Audit**:
Two different jobs on a vault — greenfield is building a new vault from scratch (`init-brain`),
audit is scoring a vault that already exists and then proposing fixes (`audit-brain`). They were once two modes of one skill,
but they need to be invoked differently, so they were split. The shape of an audit (measure → report → user decides → fix only what was decided)
is shared with `critique-mcq`, so it is a *working pattern*, not a mode peculiar to one skill —
the two differ only in the decision step: audit is a grill point, because organising a vault requires first knowing how its owner works,
while critique is an approval, because a newly written item can be judged on its own.
_Avoid_: init/check, สร้าง/ตรวจ

**Shape / Process**:
A criterion for deciding whether a piece of knowledge should be duplicated or live in one place — *process* is what a skill *does*,
in its own order (copied, held identical), while *shape* is the structure of an artifact that several skills
read and write together (one home, referred to by name). The full criterion is in [ADR 0007](docs/adr/0007-shape-is-shared-process-is-copied.md).
_Avoid_: shared/local, ของกลาง, โครงสร้าง

**True everywhere / True here**:
A criterion for deciding whether a piece of knowledge lives in a skill or in the vault — *true everywhere* applies to every institution
(formulas, numeric thresholds, diagnostic tables), so it travels with the skill, because a machine with no vault still needs it;
*true here* is true only in one place (an institution's scale, the forms that must be submitted), so it lives in the vault, because it is wrong the moment it moves.
Unlike **Shape / Process**, which asks *duplicated or in one place*, this asks *travels or does not travel*.
_Avoid_: generic/specific, ทั่วไป/เฉพาะ, portable

**Reference skill**:
A skill whose content is pure reference knowledge, with no sequence of its own, there for other skills to call on in common —
the only way a piece of knowledge can live in one place without being tied to a file location (`brain-anatomy`).
_Avoid_: shared skill, ไฟล์กลาง, helper

**Primitive**:
A skill that has a sequence of its own, but no survey step, no closing check, and does not produce the main artifact of the work
— it writes only the by-products of its own job (for `grill-point`: the Grill log, decision records, answers written back, and the line saying a grill has run).
It is called from *the middle* of a checklist's step, runs to completion, and returns control to that step.
It differs from a **Reference skill** in that it *does* something rather than only being *read*, and from a checklist in that it cannot run on its own.
_Avoid_: sub-skill, helper, checklist ย่อย

**Progressive disclosure**:
Moving reference knowledge that is not needed every time out into a side file, which `SKILL.md` points to.
_Avoid_: แยกไฟล์, modularize

### Groups of skills

**Vault work** (งานกับคลังความรู้):
The group of skills whose result, once the work is done, is *content in the vault* — structure, digests, the index, roll-ups.
_Avoid_: กลุ่ม vault, งาน second brain

**Teaching and assessment** (งานสอนและวัดผล):
The group of skills whose result, once the work is done, is *a document that others take to learn from or to assess with* — exams, answer keys, rubrics.
_Avoid_: กลุ่มการศึกษา, งานอาจารย์

**Grouping criterion** (เกณฑ์การจัดกลุ่ม):
Deciding which group a skill belongs to by *what it changes once the work is done*, not by the topic of the work.
The full criterion is in [`docs/design-principles.md`](docs/design-principles.md); this file holds only the group names.
_Avoid_: หมวดหมู่, taxonomy
