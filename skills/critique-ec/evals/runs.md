# critique-ec run log

One row per run, counts only: no protocol text, no names. Appended by step 10 when the host names this file as its run log.

- **Proposed**: findings per label at step 7 (R = Required, C = Clarification, A = Advice).
- **Kept / changed / dropped**: what the user did with each row at step 7.
- **Added**: findings the user raised that the checks missed, with the check each falls under.
- **Arm**: `skill` or `baseline` (the same transcript reviewed without the skill, for comparison).

| Date | Packet | Track | Arm | Proposed R/C/A | Kept | Changed label | Dropped | Added (check) | Missing docs | Tokens / time |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-03 | B (full protocol, no PIS/ICF) | Expedited | skill (v1, before fix 5b37f88) | 0/6/8 | not adjudicated | — | — | — | 10 (PIS, ICF + 8 forms) | ~194k tok / 5 min |
| 2026-12-03 | B | Expedited | baseline | 11 must-fix / 9 suggestion | not adjudicated | — | — | 3 (reference URLs, ICD-10 licence, student degree): academic, outside A–J by design | same | ~184k tok / 5 min |
| 2026-12-03 | A (protocol pp. 11–29 missing, no PIS/ICF) | Expedited | skill (v1) | 0/7/5 | not adjudicated | — | — | — | 9 + 19 protocol pages | ~181k tok / 6 min |
| 2026-12-04 | B, full packet (68 pp, PIS/ICF read; fuller scan, same submission) | Expedited | skill (v0.21.0, host reviewer form) | 2/7/10 | all 19 | — | — | — | 0 (2 unsigned or empty forms filed as C) | not measured |
| 2026-12-04 | A, full packet (68 pp, protocol complete, PIS/ICF read) | Expedited | skill (v0.21.0, host reviewer form) | 1/5/7 | all 13 | — | — | — | 0 (4 promised documents filed as C) | not measured |

Notes on run 1 (B, skill against baseline): same coverage; every baseline issue appears among the skill's findings, plus two more (G2 participant cost, E10 try-out consent). The baseline's 11 must-fix became 6 Clarification + 5 Advice under the silence rule. Both arms floored at major revision because the consent documents were never read; fix 5b37f88 makes that floor explicit. The user received both reviews with the skill's labels unchanged, so kept/changed/dropped stay open until the user marks rows.

Notes on the 4 Dec runs: the office's full packets replaced the partial scans, so both runs revised the 3 Dec reviews instead of starting over. Reading the PIS/ICF lifted the major-revision floor on both; each moved to minor modification. The new Required findings all came from the consent documents themselves: a PIS written for one group though four take part, a PIS/ICF contradiction on injury care, and a name field on an online consent page that promises anonymity. The host's reviewer form (AO 04-03.1-1) was filled from the review Markdown by the host's own script; the user approved every row unchanged.
