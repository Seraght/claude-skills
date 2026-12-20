# The glossary is English, and keeps its Thai words

[ADR 0031](0031-the-manual-is-english-first-and-its-thai-twin-is-checked.md) made the README English first with a checked Thai twin, and left `CONTEXT.md` for a separate issue, #36. The glossary was then the last file in the repo written in Thai: 312 lines, about fifty terms, each with its name in English and its definition, notes, and `_Avoid_` list in Thai. A contributor who reads only English could not use the file every skill's vocabulary comes from, and the README's agents section had to say so.

The glossary cannot be translated the way the README was, because part of it is not prose about the terms. All 51 `_Avoid_` lines carry Thai words, and those words are the entry: `_Avoid_: ต้องยืนยัน` tells an agent writing in a Thai vault not to use that label, and **Item** says that in Thai the word is "ข้อสอบ". The skills' output is written in the vault's language, which is why [ADR 0012](0012-a-verdict-is-not-evidence.md) already put a Thai phrase on `check.py`'s banned list. Translate those words and the instruction is gone.

We decided three things.

**`CONTEXT.md` stays one file, with its definitions in English.** The headings, definitions, notes, and the English half of each `_Avoid_` list are written in English. There is no `CONTEXT.th.md`.

**A Thai word stays as it is when it is the content.** It stays when an agent producing Thai text would use it or avoid it: the Thai words in an `_Avoid_` list, the Thai name a term gives in parentheses, the Thai rendering an entry prescribes, the rule that "คลัง" means Vault, and Thai quoted as an example of a defect or a label. The prose around such a word is translated; the word is not.

**Nothing holds a twin, so `check.py` gains no twin rule.** With one file there is no second copy to drift. This ADR constrains no skill file, so [ADR 0007](0007-shape-is-shared-process-is-copied.md)'s expectation of a new `check.py` rule does not apply.

## Considered Options

- **Two files, `CONTEXT.md` and `CONTEXT.th.md`, as the README has** — rejected: every Thai `_Avoid_` word would sit in both files, fifty entries are more to keep in step than a README's sections, and `check.py` could hold the headings together but not the entries.
- **One file with an English and a Thai definition in every entry** — rejected for the reason ADR 0031 rejected interleaving the README: twice as long for every reader, and a definition that falls out of step sits beside its twin unnoticed.
- **Translate everything, Thai words included** — rejected: the `_Avoid_` lists and prescribed renderings would stop saying which Thai words to use.
- **Leave the glossary in Thai and explain why in the README** — rejected: the reader #36 is written for still cannot read it.
- **Grill every entry before translating** — rejected: the entries that need a language decision are the Thai words, and the rule above keeps them. An entry whose English wording is still unclear after that is listed in the pull request that translates it, for the user to settle there.

## Consequences

- This amends ADR 0031 where it says every file but the glossary is English: the glossary's definitions are English too, and the Thai words it keeps are content, not a twin.
- `README.md` and `README.th.md` stop saying the glossary is in Thai, in the same pull request as the translation.
- A reader who reads only Thai loses the glossary's definitions. Its readers are the people and agents who maintain this repo, who read its English ADRs already.
- The terms keep their names, so every ADR that says `CONTEXT.md` defines a term still holds.
