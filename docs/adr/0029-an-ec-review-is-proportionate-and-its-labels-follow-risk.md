# An EC review is proportionate, and its labels follow risk

A user was appointed to a college research-ethics committee and handed two protocols to review under expedited review, with a week to return comments. The committee is new. Its guideline is published, but it has not published a reviewer form, and its SOP is still a draft. It is working toward SIDCER-FERCAP recognition. The user was worried that a review strict enough to satisfy that standard would fail students' protocols without protecting anyone. Both submissions arrived as scanned images with no text layer. Neither contained the information sheet or consent form that its submission form said was attached, and one was missing nineteen pages of its protocol.

Research against primary sources (`docs/research/ec-review-standards.md`) found that SIDCER-FERCAP's five standards concern the committee and its process. The protocol criteria it applies are the same ones found in CIOMS, WHO and the national guideline. Recognition therefore asks more of the reviewer's written assessment and nothing more of the researcher.

We decided five things.

**EC review is a checklist of its own, `critique-ec`.** [ADR 0006](0006-how-a-skill-is-reached-and-when-it-is-split.md) splits by how a skill is reached, and this one is reached when a protocol is assigned. It shares `critique-thesis`'s skeleton: page-cited findings, an evidence table, a chat approval stop, and Markdown rendered to Word ([ADR 0025](0025-a-thesis-critique-is-a-checklist-and-its-text-is-markdown.md)). Its checks, its audience and its outcome differ. The checks are about protecting participants, not about the numbers a book reports. The audience is a committee that decides. The outcome is one of a committee's decision categories, not a verdict on whether the book is ready.

**A finding's label follows the protocol's risk, not the reviewer's thoroughness.** Every finding is Required, Clarification or Advice. The defaults are set for a minimal-risk survey under expedited review, and they escalate for higher risk, vulnerable groups or dependent relationships. A requirement must add protection (45 CFR 46.109(b)). Science counts only through its effect on participants (WHO-S 7.1). Documents that are silent on an item draw a Clarification, because the national guideline lets the researcher add the missing information or justify leaving it out. This is how a review can be complete without being harsh: every check runs, and only gaps in protection block approval. The one check that stays Required at any risk level is the teacher who recruits their own students without safeguards, because that is where a minimal-risk student survey carries a real protection issue (CIOMS 9, 15).

**A scanned packet is transcribed from its images in a sub-agent.** [ADR 0025](0025-a-thesis-critique-is-a-checklist-and-its-text-is-markdown.md) rejected reading thesis pages as images: a thesis has a text layer, and the scanned pages are certificates the user can check faster. An EC packet is different. The whole packet can be scanned, and the ticked boxes on the submission form (track, risk, vulnerable groups, consent) are the evidence. Images are read in a sub-agent so they stay out of the main context. Checkboxes are recorded as ticked, and illegible text is marked rather than guessed. Every quotation behind a Required finding is checked against its page image before the review is sent. The misread that ADR 0025 reports was a surname, and no EC finding cites a person.

**An expedited reviewer recommends referral, never disapproval.** 45 CFR 46.110(b)(2) and the Thai national guideline both withhold disapproval from expedited reviewers. A committee's own guideline may leave the point open, as this one does, so the skill applies the general rule and the host records any reading of its own.

**The review is written to be forwarded blinded.** The comments read correctly without the reviewer's name, and researchers appear by role. The reviewer's conflict-of-interest declaration, certificate and signature go in a separate block that the office keeps. This is the written assessment that a SIDCER survey examines, so meeting it is how the reviewer's side of recognition is carried.

## Considered Options

- **Fold EC review into `critique-thesis`**: rejected. The checks share nothing, and a branch would put a participant-protection checklist in front of every thesis run.
- **One fixed severity per check, without regard to risk**: rejected. This is exactly the strictness the user feared. It would make an anonymous survey demand signatures, which 45 CFR 46.117(c)(1) waives, and it adds no protection.
- **Check the protocol against SIDCER-FERCAP itself**: rejected. Its standards judge the committee, so applied to a protocol they would invent requirements the sources do not make. The published SIDCER checklist could not be read either, because both of its domains have lapsed.
- **Tesseract or Windows OCR for scanned packets**: rejected as the default. On Thai scans they drop tone marks and cannot read a checkbox, and the checkboxes carry the track and risk decisions. They remain usable as accelerators where a host has them ([ADR 0002](0002-external-tools-are-accelerators-not-prerequisites.md)).
- **Wait for the committee's reviewer form and SOP before writing the skill**: rejected. Both are still drafts with no date. The skill puts a published reviewer form's order ahead of its own, so a form that arrives later changes the host's conventions, not the skill.

## Consequences

- `critique-ec` needs `grill-point` and `thai-office-files` beside it when it is copied alone.
- The label colours belong to the host. The skill requires only that each rendered label carries its text, so a black-and-white print keeps it.
- A run log of counts per label, of rows kept or dropped at the approval stop, and of findings the user added is the evidence for retuning the defaults. It holds no protocol text.
- The defaults are tuned to one committee's commonest protocol. A host that mostly reviews clinical trials will see many more escalations, and that is the signal to give it a second default column rather than to raise the first.
