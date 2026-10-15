# Contributing

Thank you for helping keep this skill accurate. People may rely on it when deadlines are short, so accuracy comes before everything else.

## The core rule: official text only

- **Legal text must be copied verbatim from an official source.** That means the government legislation website for an Act, regulation or rule, or the rule-maker's own publication (for example a law society) when the legislation site does not publish it. Never write a section or rule from memory, from a textbook, from a law firm's website or from an AI answer.
- **Record where it came from.** For every new or replaced text, add a row to `au-lawyer-complaint/references/SOURCES.md`: source file name, version printed on the document, retrieval date and time (UTC), the full sha256 of the downloaded file, the URL, and which skill files use it.
- **Record who owns it and whether it may be republished.** Add a row to `references/THIRD_PARTY_NOTICES.md`: rights holder, the licence or terms page and what it allows, the attribution wording it requires, and whether the text can go into the public copy. Add the attribution line to the law file's header. If reuse can't be confirmed, publish only the provision numbers and a "Versions and where to read them" list: the official link for each version, the period of conduct it applies to, and any known problem with the official file (for example, a text layer that drops words).
- **Keep the provenance header.** Each file in `references/law/` starts with its source file, sha256, extraction method and a cross-check (for example, the PDF text compared against the DOCX of the same instrument). New files should do the same.
- **Say what you corrected.** If the official file is damaged (a broken text layer, OCR errors), list every correction under the rule it affects, and say how you checked it (page image, second source).
- **Versions by date.** Conduct rules and Acts change. Keep the date ranges in the state files accurate, because the version in force *when the conduct happened* is the one that applies.

## Practical details (fees, phone numbers, processing times)

Take these only from the regulator's own website, and say on which date the page was saved. If you cannot confirm a detail, remove it rather than guess. For bodies whose details are not in the reference files, the skill tells the user to check the body's website.

## No personal information

Do not add real people's names, case numbers or identifying details, whether in examples, templates or tests. Use fictional names and facts. This also protects contributors from defamation risk.

## Style

- Skill files are in English, plain and concise. `SKILL.md` should stay short: put detail in the state files or `references/`.
- State files summarise; the exact wording lives in `references/law/` and is quoted from there.
- Explain the reason behind an instruction rather than adding rigid "MUST" rules.

## Tests

If your change affects behaviour (a new deadline, a new route, a changed rule), add or update a case in `au-lawyer-complaint/evals/evals.json` with a fixed `today` date and objective assertions. Prefer cases that can expose weaknesses (conflicting evidence, missing dates, a complaint that shouldn't be made), not only cases the skill is written for. Run the affected cases with and without the skill, and report in your pull request the model, the number of runs and how assertions were graded.

## Pull request checklist

- [ ] Every new or changed legal quotation comes from an official source listed in `references/SOURCES.md`, with its version and full sha256.
- [ ] Rights holder, reuse terms and attribution recorded in `references/THIRD_PARTY_NOTICES.md`; text omitted (link only) where reuse isn't confirmed.
- [ ] State files and templates agree with the law files (section numbers, time limits, dates).
- [ ] No personal information; examples are fictional.
- [ ] Contact details and fees come from the regulator's website, with the date saved.
- [ ] Tests added or updated where behaviour changed, and results described.

## Reporting a problem

Open an issue using one of the forms (wrong law or deadline, unhelpful answer, suggestion). Give the jurisdiction, what is wrong, and a link to the official source that shows the correct position. Reports of a wrong time limit are treated as urgent.

Issues are public: never include names, case or file numbers, or details of anyone's matter, and don't paste a real conversation that contains them.
