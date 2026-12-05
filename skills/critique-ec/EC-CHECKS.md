# EC Checks

This file holds the checks a protocol review runs, the label each finding carries, and the shape of the reviewer's written assessment. The checks are the union of the approval criteria in CIOMS (2016), WHO's *Standards and Operational Guidance for Ethics Review* (2011), the WHO/TDR operational guidelines that SIDCER-FERCAP recognition is built on (2000), and 45 CFR 46.111, with each item listed once. Full locators and quotations are in `docs/research/ec-review-standards.md` in this skill's repository.

The host's own EC guideline, national guideline and forms take precedence where they exist, and this file fills whatever they leave out. When the host committee publishes a reviewer form, its order governs the report. The checks below still all run, and each one is filed under the form's heading that fits it.

## Proportion

The depth of review scales with risk. A required change has to add protection for participants: an EC adds a requirement only where it "would meaningfully add to the protection of the rights and welfare of subjects" (45 CFR 46.109(b)). A design flaw counts against a protocol only through its effect on participants: participants in research that cannot answer its question bear risk for no benefit (WHO-S 7.1). Short of that, it is advice. The default labels below are set for a **minimal-risk survey or interview study under expedited review**, the commonest protocol a college committee sees. The escalation column, together with the general escalations after the table, raises a label when the protocol carries more than that.

## Labels

Every finding carries one label. Strengths are listed in the report but are not findings.

| Label | Meaning | Effect |
|---|---|---|
| **Required** | A gap in participant protection. It cites the criterion it rests on. | Approval waits until it is fixed. |
| **Clarification** | The documents do not let the reviewer decide. | Approval waits until it is answered. |
| **Advice** | It would improve the protocol, and is marked non-binding (TDR00 7.7; WHO-S Annex 3 §V(b)). | Approval does not wait. |
| **Strength** | Something done well that should be kept. | Listed only. |

How a label is chosen:

- When the documents are **silent** on an item, it is a Clarification. A defect the documents **show** is Required or Advice, as the table below says. The national guideline lets a committee ask the researcher either to add missing consent information or to justify leaving it out, and that provision is what makes silence a question rather than a fault.
- An item that does not apply is recorded as N/A, never as a finding.
- **A missing document**, meaning one the submission names or the completeness checklist requires but the reviewer did not receive, is a Clarification sent to the office. Pages missing from a document that is present count the same way. Every check that needs the missing document is recorded as *cannot check*, naming the document, and is not judged on pages the reviewer never received. When the office confirms the researcher never submitted it, the Clarification becomes Required: submit it.

The host gives each label its display text and its colour. The rendered label always carries its text, so it survives a black-and-white print.

## The checks

Each check gives its default label for a minimal-risk survey under expedited review, and the condition that raises it. "Required if …" means the check is Required when the stated condition holds, and otherwise takes the label that follows.

### A. Scientific validity, as it bears on ethics

| # | Check | Default | Raised to Required when |
|---|---|---|---|
| A1 | The objectives are clear and the design can answer them | Advice | The design cannot answer the question at all, so participants' time is wasted; or the risk is more than minimal |
| A2 | The sample size is justified, with the formula and its inputs, and is no larger than needed | Advice; Clarification if no basis is given | The sample is grossly larger than needed for a sensitive or higher-risk topic, or the study involves a vulnerable group |
| A3 | A prior scientific review exists (for a student, the proposal-exam result) | Clarification if missing | Never on its own. Without that review, the reviewer judges A1–A2 themselves |
| A4 | The investigators are qualified, and every investigator, including the advisor, holds an ethics-training certificate | Clarification | Full board or more-than-minimal risk |
| A5 | The analysis plan matches the objectives and the data collected | Advice | Never |

### B. Risk and benefit

| # | Check | Default | Raised to Required when |
|---|---|---|---|
| B1 | The risk is classified correctly as minimal or more than minimal, and the review track fits it | Clarification if unclear | The study is in fact higher risk, or involves a full-board group. Recommend a change of track |
| B2 | Foreseeable risks are identified: physical, psychological, social, legal, economic, privacy | Required if a plainly foreseeable risk is missing (such as distress from sensitive items); Advice if only the wording is thin | Always, at more-than-minimal risk |
| B3 | Each identified risk has a matching minimisation measure | Required if a risk has no measure; Advice if the measure is weak | Same |
| B4 | Sensitive questions come with the right to skip, a stop rule, and a referral | Required if sensitive items have none of these; N/A without sensitive items | Same |
| B5 | Benefits are stated honestly. Direct benefit is claimed only where it exists, and benefit to society is kept separate | Advice | A stated benefit could itself induce participation |
| B6 | The risks are reasonable in relation to the benefits or the knowledge expected | No label; summarises B2–B5 | At more-than-minimal risk with no direct benefit, the reviewer states the judgement explicitly |

### C. Selection and vulnerability

| # | Check | Default | Raised to Required when |
|---|---|---|---|
| C1 | The inclusion and exclusion criteria are fair and follow from the question, not from convenience | Advice | A group is chosen for easy access in a way that shifts the burden onto it |
| C2 | Vulnerability is identified by its kind (cognitive, institutional, deferential, medical, economic, social), not by labelling whole classes of people | Clarification if a possible vulnerability goes unaddressed | Once a vulnerability is confirmed, C3–C4 apply |
| C3 | Including a vulnerable group is justified: the aims cannot be met without it, and without direct benefit the risk stays minimal or a minor increase over it | N/A for adults in no dependent relationship | A vulnerable group is included without justification |
| C4 | Where someone on the research team holds authority over participants' grades, assessment, standing or employment (a **dependent relationship**), safeguards exist: a neutral recruiter, responses the person with authority cannot trace, no link to grades or standing, timing free of pressure, and refusal stated to carry no penalty. Peers recruiting peers is deference, not dependence, unless the activity is tied to a course or the recruiting peer holds a role over the others | **Required** if there are no safeguards, or if the person with authority can trace responses; Clarification if the safeguards are partial and whether responses can be traced is not stated; Advice if the safeguards could be stronger | Stays Required at every risk level. This is the protection issue a minimal-risk student survey really carries (CIOMS 9, 15) |
| C5 | Minors have parental permission and age-appropriate assent | Required if either is missing | Minors usually move a study to full board |

### D. Recruitment

| # | Check | Default | Raised to Required when |
|---|---|---|---|
| D1 | Recruitment is described: who approaches participants, where, when, through what media | Clarification if not described | — |
| D2 | Recruitment is free of coercion and of undue influence by people with authority | Required if pressure is visible (the course teacher recruits in class; completion is tied to attendance) | — |
| D3 | Recruitment materials are submitted, promise no benefit, and do not headline payment | Clarification if materials are used but not submitted; Advice on wording | The material promises benefit or headlines payment to a vulnerable group |
| D4 | Site or gatekeeper permission is in hand where it is needed, and individual consent is still sought | Clarification | — |
| D5 | First contact respects privacy: no approach using data held for another purpose | Required if contact data were obtained without authority | — |

### E. Consent

| # | Check | Default | Raised to Required when |
|---|---|---|---|
| E1 | The information sheet carries the essential elements: purpose, procedures, duration, number of participants, risks, benefits, voluntariness, withdrawal without penalty, confidentiality, costs and payment, researcher and EC contacts | Required for a missing voluntariness or withdrawal statement, risk statement or contact; Advice for other elements that do not bear on the decision to take part | Every element, at more-than-minimal risk |
| E2 | The language suits the participants: lay terms and a logical order | Advice | The readers could not understand the text (children, low literacy, another language) |
| E3 | The consent form states voluntariness, withdrawal at any time without reason or loss, and that questions were answered | Required | — |
| E4 | The consent process is described: who obtains consent, when, where, the time given to decide, and whether consent is kept apart from recruitment by a person with authority | Clarification if not described | Where C4 applies and the person with authority takes consent |
| E5 | Consent is documented by signature, or under a justified waiver of written documentation | Advice or Clarification. An anonymous minimal-risk survey qualifies for that waiver (45 CFR 46.117(c)(1)), so demanding signatures there adds no protection | Signatures would be the only record linking participants to a sensitive study, or the risk is more than minimal |
| E6 | Electronic consent is described: what the participant sees, and how consent is recorded | Clarification | — |
| E7 | A waiver of consent meets every condition: impracticable without the waiver, minimal risk, no harm to rights or welfare, social value | Required if a condition is not met | — |
| E8 | Consent covers the collection and use of personal data on the research basis of the host country's data-protection law | Required if identifiable data are collected with no data-use statement; N/A for a truly anonymous survey | — |
| E9 | Deception or withheld information is justified, minimal risk, and followed by a debrief | Required if justification or debrief is missing | Deception is not acceptable above minimal risk |
| E10 | Pilot and try-out respondents are treated as participants and give consent | Advice | — |

### F. Privacy and data

| # | Check | Default | Raised to Required when |
|---|---|---|---|
| F1 | Only the data the objectives need are collected, with no identifiers unless justified | Advice for unneeded demographics; Required for direct identifiers collected with no need | — |
| F2 | Data are anonymous or coded, the people with access are named, and any key is held apart | Required if identifiable or sensitive data have no protection; Clarification if protection is unstated | Always, for sensitive data |
| F3 | Storage security, retention period and destruction are stated | Clarification | For identifiable or sensitive data |
| F4 | The limits of confidentiality are disclosed (focus groups, small identifiable subgroups) | Advice | Focus groups on sensitive topics |
| F5 | The online tool is set up for the privacy promised, for example an "anonymous" form that captures no email address | Required if the settings contradict the promise; Clarification if they are unknown | — |
| F6 | Audio, video or photos are recorded only if they will be analysed, and are protected | Clarification | — |
| F7 | Existing records or secondary data are used with the custodian's permission | Required if the records are used without permission; Clarification if permission is planned but not yet in hand | — |

### G. Compensation

| # | Check | Default | Raised to Required when |
|---|---|---|---|
| G1 | Payment is stated (amount, method, timing, proration on withdrawal) and is not large enough to induce | Advice. In a minimal-risk study, payment alone raises no inducement concern | Economically vulnerable groups, or large payments |
| G2 | Any costs participants bear are stated | Advice | — |
| G3 | Treatment and compensation for research-related injury are described | N/A | More-than-minimal risk |

### H. Researchers' conflicts of interest

| # | Check | Default | Raised to Required when |
|---|---|---|---|
| H1 | Financial and non-financial conflicts are disclosed and managed. The teacher-researcher dual role is judged under C4 | Clarification if the disclosure form is missing | A serious financial conflict in higher-risk research |
| H2 | The funder and sponsor are named in the information sheet | Advice | — |

### I. Instruments

| # | Check | Default | Raised to Required when |
|---|---|---|---|
| I1 | The final version of each instrument is attached | A missing instrument follows the missing-document rule. Without it, B2, F1 and I2 cannot be checked | — |
| I2 | Every item serves an objective, and sensitive items are necessary | Advice; Required for a sensitive item with no stated purpose | — |
| I3 | Validity and reliability are planned | Advice | — |
| I4 | Permission is held for a copyrighted or adapted instrument | Clarification | — |
| I5 | The time and burden match what the information sheet promises | Advice | The burden is materially understated |

### J. Completeness and consistency

| # | Check | Default | Raised to Required when |
|---|---|---|---|
| J1 | Every document the host's completeness checklist requires is present | Clarification, routed to the office | — |
| J2 | The documents agree on numbers, procedures, duration, payment and population | Advice; Required where the disagreement would mislead participants | — |
| J3 | Each document carries a version and a date | Advice | — |
| J4 | For a student: the advisor has signed, and the proposal-exam result is attached | Clarification | — |
| J5 | Data collection has not started (an EC does not approve retrospectively) | Clarification when the documents suggest it has started, such as a background survey already run or a timeline that begins before submission. Required when the protocol reports data already collected as results of this study | — |

### General escalations

These apply on top of the table:

1. **More than minimal risk.** Every B item, E1, E2, E4, F2–F4 and G3 move up one step, so Advice becomes Required. The study also leaves expedited review.
2. **A vulnerable group, or a confirmed dependent relationship.** C3, C4, D2, E2 and E4 become Required wherever they show a gap.
3. **Full board.** The labels stay as they are. The reviewer recommends and the meeting decides.

## From labels to a recommendation

The host names its decision categories. Most committees use these four:

| Findings | Recommended decision |
|---|---|
| None, or Advice only | **Approve**, with the advice attached and marked non-binding |
| Required or Clarification findings that are specific, leave design, population and risk level unchanged, and can be checked against the reviewer's wording | **Approve after minor revision** |
| The information sheet, consent form or an instrument was never read (*cannot check*), whatever the other labels | **Major revision, then return for review**: a minor revision is checked against the reviewer's wording, and an unread document has none. If the office supplies the document before the review is sent, run the checks it feeds and choose again |
| Required findings that change design, population, consent approach or risk level; a Clarification whose answer could change the risk level; or so many Required findings that the original reviewers must judge the revision | **Major revision, then return for review** |
| Risks unreasonable for any benefit, or a protocol no revision can make acceptable | **Disapprove**, with written reasons |

**An expedited reviewer cannot disapprove.** "The reviewers may exercise all of the authorities of the IRB except that the reviewers may not disapprove the research" (45 CFR 46.110(b)(2)). The Thai national guideline gives the same rule. When the track is expedited, recommend **referral to the full board**, with reasons, in place of disapproval. The host may record its own committee's reading of this rule.

## The report

The reviewer's assessment holds these elements, in this order unless the host's reviewer form gives another. Elements 1–9 are the comments the office forwards to the researcher. Element 10 is the reviewer's own block, which the office keeps.

1. **Identification**: the protocol code, the title, and every document reviewed with its version and date. Researchers appear by role only: "the principal investigator", "the advisor".
2. **Review track and why it fits**: the host's expedited or exempt category relied on, and the reviewer's role (scientific or lay).
3. **Summary of the protocol** in the reviewer's own words, in three to five sentences.
4. **Risk determination**: minimal or more than minimal, with the risk-benefit judgement (B6).
5. **Recommended decision**, with its reasons when it is negative or a referral.
6. **Findings that block approval**: Required and Clarification findings, each with its label, its document and page, what is wrong, the criterion it rests on, and what would resolve it.
7. **Advice**, under a heading that marks it non-binding.
8. **Strengths.**
9. **Criterion-by-criterion table**: every check A1–J5, each marked meets / finding (with its label) / N/A / cannot check. Like-for-like protocols are then judged alike (WHO-S 7).
10. **The reviewer's block**, sent separately: name, role, a declaration of no conflict of interest in this protocol, a statement that every element was reviewed, signature and date.

The forwarded part, 1–9, is written so that it reads correctly without the reviewer's name. Many committees forward comments blinded, so nothing in 1–9 points to who wrote them.

**Citing pages.** The office and the researcher hold the submitted documents, so the forwarded part cites pages as they can find them: the document's code from its running header, then the page number printed on that document, as in "(AP 04-03-1 p. 16)" or "(AP 04-04.3-1 p. 3, item 14)". A document with no code is cited by its title; a document with no printed page number, by its title or item number alone. The packet's own page sequence, from the reviewer's scan or the file the reviewer received, stays in the transcript and the evidence table, where it locates text in the packet.

## The evidence table

The evidence table has one row per check: the check, the document and page, what the documents show, and the verdict, which is *meets*, *finding* with its label, *N/A* with the reason, or *cannot check* with the missing document. It sits beside the review, so a check that did not run shows up as a missing row. A finding cites the packet page it is on. A finding of absence cites the documents and packet page range searched. The table names no person.
