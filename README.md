**English** · [ภาษาไทย](README.th.md)

# claude-skills

Checklists an AI agent can follow for **recurring knowledge work**: work whose steps cannot be
reordered, that fails silently when a step is skipped, and that ends in documents which must land in
the right place. Every skill reads the rules of the project it runs in, so it works wherever you put
it, without editing its files.

Distributed as the Claude Code plugin **`knowledge-keeper`**. MIT licensed.

## Install

**Claude Code (plugin).** Installs the whole set and updates it with one command:

```
/plugin marketplace add seraght/claude-skills
/plugin install knowledge-keeper@seraght
```

**Another agent, or one skill at a time.** Copy the folder you want from [`skills/`](skills/) to
`<project>/.claude/skills/<name>/` (or wherever your agent reads skills). Copy every folder listed
beside it in [What travels together](#what-travels-together) too. No paths need editing.

## First run

1. If your project has no knowledge base yet, run `init-brain` once. In Claude Code, type:

   ```
   /knowledge-keeper:init-brain
   ```

   It interviews you, then writes `AGENTS.md`, indexes, templates and
   a check script, the files every other skill reads when it runs.
2. Already have one? Ask for a health check (*"health-check my vault"*); `audit-brain` scores it and
   fixes only what you decide.
3. After that, ask in plain words, in English or Thai. The agent picks the skill from its
   description; the request column below shows a typical phrasing.

You can skip step 1. A skill that finds no rules file asks for what it needs along the way; you just
answer the same questions on every run.

## What a run looks like

- **Discovery first.** The skill reads your project's `AGENTS.md` or `CLAUDE.md` and its folders.
  Your project's rules override the skill's defaults.
- **A plan, then a wait.** It shows the plan and waits for you to start it.
- **Grill points.** Where a step writes something other work builds on, it stops and asks you round
  by round until the decision is yours and understood, and records the answers that outlive the run.
- **Long runs resume.** At every 🛑 stop a long checklist writes `HANDOFF-<skill>.md` into its
  folder; start a new session and ask to resume.
- **A check with evidence.** It ends with a verification step that leaves counts and tables, not a
  feeling of being done.

## Skills

### Vault work

The output is *content in the vault*: structure, digests, indexes, roll-ups.

| Skill | What it does | Ask for it with |
|---|---|---|
| [`init-brain`](skills/init-brain/) | Creates a new vault: interviews you on what differs between vaults, then scaffolds all twelve components. | Type `/knowledge-keeper:init-brain` (by name only) |
| [`audit-brain`](skills/audit-brain/) | Scores an existing vault against the twelve components, asks you about each gap, fixes only what you decide. Also the way to update a vault after updating the skills. | "health-check my vault", "I updated the skills" |
| [`digest`](skills/digest/) | Imports a raw document from staging: reads it, passes privacy and copyright gates, writes a digest, registers it. | "import this document" |
| [`new-subject`](skills/new-subject/) | Opens a new subject: skeleton, digest of the defining document, overview, index row. | "open a new subject" |
| [`update-portfolio`](skills/update-portfolio/) | Syncs a roll-up document against its sources, topic by topic, and logs the decision. | Type `/knowledge-keeper:update-portfolio` (by name only) |

### Teaching and assessment

The output is *a document other people learn from or are assessed with*.

| Skill | What it does | Ask for it with |
|---|---|---|
| [`design-course`](skills/design-course/) | Designs a course backwards: checks what the programme needs, writes the CLOs, decides how each is assessed, then plans the teaching. | "design a course", "write the CLOs" |
| [`make-exam`](skills/make-exam/) | Builds a written exam in an order that cannot be swapped: outcomes, blueprint, item ideas you choose from, items, measured defects, answer key, rubric, then critique in a fresh context. | "build a midterm exam" |
| [`make-practical`](skills/make-practical/) | Builds a practical exam: alignment matrix, tasks and conditions, checklist or rating scale, pass standard, marker's manual. | "build a practical exam" |
| [`adopt-pool`](skills/adopt-pool/) | Adopts items another teacher wrote: keeps the original untouched, builds the blueprint first, places items, fills gaps, brings wording to house style without changing what is measured. | "adopt these items from another teacher" |
| [`critique-mcq`](skills/critique-mcq/) | Critiques multiple-choice items before use: measures the options, reports per item and per paper with a revised version, waits for approval. Also takes an outside reviewer's comments. | "critique these exam items" |
| [`critique-thesis`](skills/critique-thesis/) | Critiques a thesis or proposal before its exam, or its revision after: page by page, numbers recomputed, citations checked, delivered as Word. | "critique this thesis" |
| [`critique-ec`](skills/critique-ec/) | Reviews a research protocol as an ethics-committee (EC/IRB) reviewer: risk and review type first, every finding labelled by severity, delivered as Word. | "review this protocol for the EC" |
| [`analyze-results`](skills/analyze-results/) | Analyses a paper after it was sat: privacy gate, difficulty, discrimination, distractors, reliability, read against group size, then the item bank. | "analyse the exam results" |

### Reference skills and the primitive

These have no steps a user starts. The checklists above reach them by name, so each piece of
knowledge lives in one place.

| Skill | Kind | Holds | Read by |
|---|---|---|---|
| [`brain-anatomy`](skills/brain-anatomy/) | reference | The twelve components of a vault | `init-brain`, `audit-brain` |
| [`assessment-layout`](skills/assessment-layout/) | reference | Where exam sets live, file numbering, blueprint and approval-table shapes | `make-exam`, `make-practical`, `critique-mcq`, `adopt-pool`, `analyze-results`, `init-brain` |
| [`item-defects`](skills/item-defects/) | reference | Item defects by item format, each with its fix | `make-exam`, `make-practical`, `critique-mcq`, `analyze-results`, `adopt-pool` |
| [`learning-outcomes`](skills/learning-outcomes/) | reference | What makes an outcome assessable; two-way alignment checks | `design-course`, `make-exam`, `make-practical`, `adopt-pool`, `assessment-layout`, `grill-point` |
| [`thai-office-files`](skills/thai-office-files/) | reference | What a Thai Word, PowerPoint or Excel file needs, and the rendered check | `make-exam`, `make-practical`, `critique-thesis`, `critique-ec`, `assessment-layout`, any Thai Office file |
| [`grill-point`](skills/grill-point/) | primitive | The question-round format and the decision record | every checklist |

## What travels together

When you copy folders instead of installing the plugin, copy each skill with every folder in its row.

| Skill | Copy with it | Without them |
|---|---|---|
| `init-brain` | `brain-anatomy`, `grill-point`; `assessment-layout` if the vault will hold exams | does not run |
| `audit-brain` | `brain-anatomy`, `grill-point` | does not run |
| `design-course` | `learning-outcomes`, `grill-point` | does not run |
| `make-exam`, `make-practical` | `assessment-layout`, `item-defects`, `learning-outcomes`, `grill-point`, `thai-office-files` | does not run |
| `adopt-pool`, `analyze-results` | `assessment-layout`, `item-defects`, `learning-outcomes`, `grill-point` | does not run |
| `critique-mcq` | `assessment-layout`, `item-defects`, `grill-point` | does not run |
| `critique-thesis`, `critique-ec` | `grill-point`, `thai-office-files` | does not run |
| `digest`, `new-subject`, `update-portfolio` | `grill-point` | runs, but question rounds lose their set format ([ADR 0019](docs/adr/0019-every-stop-takes-its-shape-from-one-place.md)) |

## For AI agents

If you are an agent asked to install or use these skills:

1. Install with the two plugin commands under [Install](#install). Without a plugin system, copy each
   requested skill folder together with every folder in its row of
   [What travels together](#what-travels-together). Do not edit paths inside the folders.
2. This README is for people. It is not a rules file, and no skill treats it as one. At run time each
   skill reads the host project's `AGENTS.md` or `CLAUDE.md` and asks the user for anything missing
   ([ADR 0005](docs/adr/0005-duplication-buys-portability.md)).
3. Model-invoked skills are matched on the `description` in each `SKILL.md`, which carries Thai
   trigger phrases. `init-brain` and `update-portfolio` run only when the user types their names.
4. Shared vocabulary (vault, host project, grill point, and the rest) is defined in
   [`CONTEXT.md`](CONTEXT.md), currently in Thai.

## For contributors

- [`docs/design-principles.md`](docs/design-principles.md): the patterns every skill follows, and
  which group a new skill belongs to
- [`docs/adr/`](docs/adr/): why each decision was made
- [`CONTEXT.md`](CONTEXT.md): the glossary
- [Issues](https://github.com/Seraght/claude-skills/issues): bugs and proposals

This repo's checks; every PR into `main` must pass them:

```
python _scripts/check.py
```

This README and [`README.th.md`](README.th.md) change together in one PR. English is canonical
([ADR 0031](docs/adr/0031-the-manual-is-english-first-and-its-thai-twin-is-checked.md)).
