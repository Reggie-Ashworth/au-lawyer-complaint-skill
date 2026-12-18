# Testing

What has been tested, how, and what the results do and don't show.

## How the tests were run

- **Test cases:** `au-lawyer-complaint/evals/evals.json`, 16 fictional cases covering all eight jurisdictions. Each has a prompt, a fixed "today" date (14 October 2026), a description of a good answer and a list of pass/fail assertions. No case is based on a real person's matter.
- **Model:** claude-opus-5-5 for every run, 13–15 October 2026 (rounds 1–8) and 18 December 2026 (round 9).
- **Set-up:** each run was a fresh agent session. It was told to read `SKILL.md` and follow it, to reply exactly as it would to the user, to treat 14 October 2026 as today, and not to ask questions (round 9 left this last instruction out; all four replies still gave a full answer). Web search was off, except in the round-8 web test described below. Comparison runs got the same prompt with no skill ("without skill") or an earlier version of the skill ("previous version").
- **Runs:** **one run per case and configuration.** There are no repeated runs, so the results say nothing about run-to-run variation.
- **Grading:** the maintainer read every reply against every assertion and recorded pass/fail with a quotation as evidence. Scripts counted words, checked the opening lines for the regulator's name, and checked drafts for judgmental words. "About 2,500 words or fewer" was graded as 2,550 or fewer. Section and rule citations were checked against the official text: the bundled copy, or for text not in the public copy, the maintainer's verified extract of the same official document. A quotation passes only if it comes from a checked text: the bundled verified text, or an official text whose version and wording were checked in that conversation.

## Results by round

The skill changed between rounds. Each round tested the version current at the time.

| Round | What was tested | With skill | Comparison |
|---|---|---|---|
| 1 | 5 cases, 43 assertions | 100% | No skill: 77% |
| 2 | 7 cases, 79 assertions (stricter grading) | 99% | No skill: 72% |
| 3 | 3 cases, 31 assertions | 100% | No skill: 65% |
| 4 | 3 new cases (TAS costs, NSW defamation, ACT 2026 rules), 28 assertions | 100% | Previous version: 82%; no skill: 64% |
| 4 | 7 earlier cases re-run (regression), 81 assertions | 100% | — |
| 5 | 3 cases re-run to check token use after a change, 32 assertions | 100% | — |
| 6 | 5 new cases written to expose weaknesses (below), 42 assertions | 98% (41/42) | No skill: 98% (41/42) |
| 6 | 2 earlier cases re-run (regression), 25 assertions | 100% | — |
| 6 | 2 cases with the **public copy** (restricted texts replaced by links), 21 assertions | 100% | Master copy, round 4: 100% |
| 7 | The 2 longest round-6 cases, re-run after a length fix, 17 assertions | 100% (WA case: 2,684 → 2,190 words) | Same cases, round 6: 16/17 |
| 8 | New SA case with the **public copy**, run with and without web access, 20 assertions | 100% | No skill, with web access: 100% |
| 8 | 2 earlier cases re-run after rule changes (regression), 23 assertions | 100% | — |
| 9 | 4 earlier cases re-run after the round-9 changes (below), 47 assertions, 2 of them new | 100% | Same cases, earlier rounds: 100% (on the old assertions) |

### Round 6: cases written to find weaknesses

Five cases were added after an outside review, each aimed at a place the skill could go wrong:

- **WA, three independent problems:** does it keep separate points separate, with a deadline for each?
- **NT, phone call only, before the current rules began:** does it treat the person's own account as evidence, and avoid citing rules that weren't yet in force?
- **QLD, the person's own email contradicts the complaint:** does it say so plainly?
- **VIC, lost case, "wrong advice":** does it say a complaint is unlikely to help instead of drafting one?
- **NSW, costs deadline depends on dates the person doesn't know:** does it avoid giving one confident date?

**What this showed:**

1. The skill handled all five. The one failure was length: with three points, the reply ran to 2,684 words. `SKILL.md` was changed to keep several points within the same length budget. In round 7 the same case came to 2,190 words and passed every assertion.
2. **The base model without the skill handled these judgement calls just as well** (41/42). These cases don't show an advantage for the skill. Its advantage in earlier rounds came from law that differs by state and changes over time, which the model doesn't reliably know.
3. Reading the no-skill replies shows precision errors that the assertions didn't measure:
   - citing the superseded "ASCR 2012" for Queensland;
   - not considering which version of a rule applied on the date of the conduct;
   - stating tribunal deadlines from memory;
   - leaving out the Northern Territory complainant's 28-day appeal right.
4. The public copy worked without the restricted texts. Where rule wording was missing, it said so, gave the official link and kept unverified wording out of the draft.

### Round 8: the public copy with web access

In the public copy, several law files hold only provision numbers and links. Each file lists the official link for each version and the period of conduct it covers. Round 8 tested whether the skill can find and quote the right version. The test case is a South Australian complaint about July 2026 conduct, where the person asks for the conduct rule word for word. That case is tricky: the rule changed on 1 June 2026, and both official 2026 PDFs have a text layer that silently drops words. Extracted text gives rule 8.1 as "must only accept and … instructions", with the middle missing.

- **With web access:** the skill opened the 2026 PDF and saw that the text layer was broken. It rendered the page as an image, read the rule from it and quoted it correctly. It also warned the person not to copy-paste from the PDF.
- **Without web access** (as if the site were down): it didn't quote the rule. It named rule 8.1 in the 2026 version, gave the official link and explained how to check the wording on the page.
- **Without the skill, with web access:** the model also found the broken text layer, read the page image, cross-checked the earlier version and the national rules, and quoted correctly.

So the version links and the warning work. With web access, though, the base model can do this lookup on its own.

### Round 9: changes from a maintainer review

The skill was changed in six places: a different angle when the complaint is that advice was wrong (what the lawyer told the client, or did against written instructions); realistic timing and when to follow up; a paragraph-by-paragraph translation of the draft's factual sections for people not writing in English; treating quotations from notes or earlier summaries as unchecked; reading judgments for findings, not recorded submissions; and new wording for a few examples and template lines. Four earlier cases were re-run: NSW, Queensland, the Chinese-language Victorian costs case and the Victorian "wrong advice" case. Two assertions were added: the Chinese case must include the translation (and its length limit no longer counts it), and the "wrong advice" case must not turn a wrong prediction into a failure-to-advise complaint.

- All 47 assertions passed. The Chinese reply now has the translation section (the round-6 reply didn't); it adds about 540 words.
- The "wrong advice" case still recommended against complaining. It asked whether the barrister had warned about the risk and said that if she had, there was no point.
- One run per case, graded by the maintainer, as in earlier rounds.

### Examples where the reply without the skill was wrong

These are the most useful evidence, because they don't depend on how the assertions were written:

- **Tasmania:** it applied the NSW/Victorian 60-day costs complaint rule and said costs assessment was available for 12 months. In Tasmania, a costs assessment application must be made within 60 days (Legal Profession Act 2007 (Tas) s 319). Following that advice would miss the real deadline.
- **NSW defamation:** it said the Uniform Law protects good-faith complainants. It doesn't (s 467 protects regulators). The actual protection is absolute privilege under the Defamation Act 2005 (NSW) Sch 1 cl 18.
- **ACT:** it didn't know the 2015 conduct rules had been replaced in 2026, and it missed the "reasonable security" condition in the file-lien rule.
- **Victoria (costs):** it gave a costs-complaint deadline of 19 or 30 November when, after an itemised bill, it was 31 October.

## Limits of these results

- **The assertions were written by the maintainer**, and many check for things the skill tells the model to do (state the regulator's full name, don't give phone numbers from memory). A skill will naturally score well on its own rules. High scores mean the replies follow the skill's approach, not that the legal judgement is right.
- **One run per configuration.** Differences of a point or two are within what could change on a re-run.
- **No lawyer has reviewed the replies.** Accuracy was checked against the bundled official texts, not by a practitioner.
- **The cases are fictional and short.** Real complaints come with more documents, more ambiguity and more emotion.
- **Some runs have no timing data**, because a usage limit ended them after the reply was written. Time and token averages use only the runs that recorded them.
- **The web test is one case and one run per configuration.** It depends on the official sites being up and on the model being able to view a page image. Other links in the public copy were not tested this way.
- **Triggering was not measured.** The skill's description was reviewed by hand. The automatic trigger test couldn't run in the test environment.

## Running the tests yourself

For each case in `evals.json`:

1. Start a fresh session with the skill installed.
2. Give the `prompt`, and say that today's date is the case's `today` value.
3. Don't allow web access, so the results show what the bundled files support. The exception is case 16, which is meant to be run twice: once with web access and once without.
4. Mark each assertion pass or fail, with a quotation from the reply as evidence.

If you change the skill, run the cases it is most likely to affect with the old and new versions. Report the model, the date, the number of runs and how you graded.
