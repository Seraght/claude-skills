# The manual is English first, and its Thai twin is checked

> Amended in part by [ADR 0033](0033-the-glossary-is-english-and-keeps-its-thai-words.md): `CONTEXT.md` is English too, one file with no Thai twin, keeping the Thai words that are its content.

The GitHub landing page was a Thai `README.md` doing two jobs at once. Its first half told a person how to install the skills and what each one does; its second half set out twelve design patterns, nearly every one citing an ADR, for whoever maintains the set. The skills, the ADRs and `check.py` were already English ([ADR 0001](0001-generalize-skills-for-portability.md)). A reader abroad met the one file they could not read first, and a reader of either language who only wanted to install had to get through the maintainers' half to find what travels with what.

We decided three things.

**The README is a user manual.** It holds what the set is, how to install it, the skills with a typical request for each, what travels with what (as a table, so an agent need not parse it out of prose), how a run behaves, and a short section for agents asked to install the set. The patterns and the grouping criterion move to `docs/design-principles.md`, in English only, beside the ADRs whose readers they share.

**English is canonical and Thai is its twin.** `README.md` is English because GitHub shows that file first. `README.th.md` carries the same content in Thai, and each opens with a link to the other. Where they disagree, the English one is right, and a change to one is made to the other in the same PR.

**`check.py` holds the twins together.** Both exist and link to each other in their first line; both link every skill in `skills/` and no other; their fenced code blocks are identical; they have the same number of headings at each level. It cannot tell whether a translated sentence means what its original does. It catches what drifts silently: a skill added to one file only, an install command changed in one file only, a section added to one file only.

## Considered Options

- **Translate the old README whole, as it was** — rejected: the twin would carry the maintainers' half too, doubling the text that must be kept in step, for readers who came to install.
- **One file, English and Thai interleaved** — rejected: twice as long for every reader, an agent reads both languages to get one, and a paragraph that falls out of step sits beside its twin unnoticed.
- **GitHub Wiki** — rejected: it bypasses PRs and `check.py`, and an agent that clones the repo does not receive it.
- **GitHub Pages** — rejected: a build to maintain for a handful of pages.
- **Thai canonical** — rejected: every other file but the glossary is English, and the reader the change is for reads English.
- **An `llms.txt`** — rejected: no agent that installs these skills reads one, so it would be one more copy to keep in step. The README's agents section and tables serve that reader.
- **No parity rule** — rejected: nothing would warn on the day a skill is added and only one README lists it ([ADR 0008](0008-a-check-that-leaves-no-evidence-did-not-run.md)).

## Consequences

- `README.md` (English) and `README.th.md` (Thai) replace the Thai `README.md`; the patterns keep their numbers in `docs/design-principles.md`, so "README pattern 2" in [ADR 0006](0006-how-a-skill-is-reached-and-when-it-is-split.md) now reads as pattern 2 there. The grouping criterion that [ADR 0003](0003-group-by-output-defer-the-folders.md) says is "written down in `README.md`" is there too.
- `CONTEXT.md` points to `docs/design-principles.md` for the patterns and the grouping criterion. Its own translation is left to a separate issue.
- Writing the travels-with table against the skill files found that `init-brain` reaches `assessment-layout` when it scaffolds an assessment tree; the old list omitted it.
- A README remains written for people, not a constitution ([ADR 0005](0005-duplication-buys-portability.md)); the agents section says so.
