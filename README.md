# au-lawyer-complaint — a Claude skill for complaints about Australian lawyers

A skill that helps a member of the public prepare, lodge and follow up a complaint about a lawyer (solicitor or barrister) to the right Australian legal regulator, in all eight jurisdictions:

| | Regulator |
|---|---|
| NSW | Legal Services Commissioner (OLSC) |
| VIC | Victorian Legal Services Board + Commissioner |
| WA | Legal Practice Board of Western Australia |
| QLD | Legal Services Commission |
| SA | Legal Profession Conduct Commissioner |
| TAS | Legal Profession Board of Tasmania |
| ACT | Law Society of the ACT (solicitors) / ACT Bar Association (barristers) |
| NT | Law Society Northern Territory |

**This is not legal advice.** The skill helps people organise facts, choose complaint points a regulator can act on, work out time limits and draft in a measured, documented way. It does not decide who is right in the underlying dispute. It will also say so when a complaint is unlikely to help. Laws, rules, fees and contact details change: check the official sources before relying on anything here.

## What the skill does

- Works out the right regulator, including when the person is not a lawyer at all (licensed conveyancers, migration agents).
- Works out time limits item by item: complaint deadlines, costs deadlines (which differ a lot by state) and review or appeal windows. When a date depends on a fact the person hasn't given, it says which fact.
- Helps choose the strongest, provable complaint points, separating facts, first-hand accounts, inferences and open questions.
- Drafts the complaint in English and explains it in the person's language.
- Flags practical risks: defamation (protection differs by state), running court cases, family-law documents, "without prejudice" letters, scams, and suing the lawyer.

## Install

The skill is the self-contained `au-lawyer-complaint/` folder: `SKILL.md`, `references/` (including `SOURCES.md` and `THIRD_PARTY_NOTICES.md`) and `LICENSE.txt`. Copying only that folder keeps everything it needs; this was tested by copying it elsewhere and checking every internal reference.

- **Claude Code:** copy the folder into `~/.claude/skills/` (all projects) or into `.claude/skills/` inside a project.
- **Claude apps:** zip the folder and upload it wherever your Claude app lets you add a skill.

Then ask naturally, for example: "My solicitor in Brisbane ignored my written instructions — who do I complain to?" or "律师收费太高，在悉尼怎么投诉？"

## What the law files contain, and how current they are

`au-lawyer-complaint/references/law/` holds extracts of the complaint provisions, the costs provisions, selected solicitors' conduct rules and the provisions on whether complainants are protected from defamation claims. Each file states its source, the version printed on the document and how the extract was checked. `references/SOURCES.md` gives every source's URL, download time and full sha256.

**In this public copy, some texts are replaced by provision numbers and official links**, because permission to republish them was not confirmed: the Queensland, South Australian and Northern Territory conduct rules (published by the law societies), the ACT texts (reuse terms unclear) and the Victorian Application Act (personal use only). Each of these files lists the official link for each version and the period of conduct it covers. With web access, the skill opens the right version and quotes only wording it can confirm. Without web access, it tells the user where to read the provision. See `references/THIRD_PARTY_NOTICES.md`.

| | Downloaded | Versions used | Check status | Not yet covered |
|---|---|---|---|---|
| NSW, VIC, WA (Uniform Law) | 13 Oct 2026 (ASCR 25 Sep 2026) | Uniform Law (NSW) current from 1 Jul 2022; Uniform Law ASCR 2015 version from 1 Jul 2026 | Uniform Law text compared word for word with the Victorian authorised version 018: identical | WA Application Act summarised only |
| QLD | 13–14 Oct 2026 | Legal Profession Act 2007 reprint at 1 Jul 2025; ASCR 2023 (QLS version 2, 25 Sep 2026) | Two extraction engines agree | Rules text: link only in this copy |
| SA | 13–14 Oct 2026 | Legal Practitioners Act 1981 version 1.9.2026; Conduct Rules as amended 1 Jun 2026 | Rules rebuilt from the 2022 text and checked against the 2026 PDF and OCR; two changes applied | Rules text: link only in this copy |
| TAS | 13–14 Oct 2026 | Legal Profession Act 2007 authorised at 13 Dec 2024; Solicitors' Conduct Rules 2020 authorised at 20 May 2026 | Two extraction engines agree | — |
| ACT | 13–14 Oct 2026 | Legal Profession Act 2006 R45 (16 May 2026); Solicitors Conduct Rules 2026 (from 1 Jul 2026) | PDF checked against the official DOCX | ACT texts: links only in this copy; rules for Jan–Jun 2026 (SL2025-28) and the 2015 rules not extracted |
| NT | 13–14 Oct 2026 | Legal Profession Act 2006 at 1 Aug 2025; ASCR (NT) in force 1 Sep 2025 | OCR text layer, word spacing corrected against the national model | Rules as amended from 1 Jul 2026 not found; rules text: link only in this copy |
| All | — | — | — | Barristers' conduct rules |

## Repository layout

```
au-lawyer-complaint/            the skill (self-contained)
  SKILL.md                      workflow, accuracy rules, reply format
  LICENSE.txt
  references/states/            one file per jurisdiction (+ uniform-law.md for NSW/VIC/WA)
  references/law/               official extracts (or links, where not cleared)
  references/rules.md           choosing points, writing, evidence; checklists
  references/templates.md       draft templates; per-state section numbers
  references/scope-and-routing.md   non-lawyers, out-of-scope matters, practical cautions
  references/SOURCES.md         sources: URL, version, sha256, where used
  references/THIRD_PARTY_NOTICES.md rights holders and reuse terms
  evals/evals.json              test cases with pass/fail assertions
TESTING.md                      what has been tested, how, and the limits of the results
CONTRIBUTING.md
LICENSE
```

## Tests

`au-lawyer-complaint/evals/evals.json` has realistic test prompts across all eight jurisdictions. They include cases where the right answer is "this complaint is unlikely to help", "your own evidence contradicts this", or "I can't give a date until you check X". Each case has a fixed "today" date and objective assertions. [`TESTING.md`](TESTING.md) says what was run, how many times, with which model, and what the results do and don't show.

## Licence

The original material (skill instructions, state summaries, rules, templates, tests) is under the MIT licence: [`LICENSE`](LICENSE), also included as `au-lawyer-complaint/LICENSE.txt`.

**Third-party texts are not covered by that licence.** The legislation extracts are reproduced under the terms each government publishes; those terms and the required attribution lines are listed in `references/THIRD_PARTY_NOTICES.md`, and each law file carries its attribution line. Texts whose reuse could not be confirmed are not included in this copy.

## Feedback

Found a wrong time limit or section, or got an unhelpful answer? Please [open an issue](https://github.com/Reggie-Ashworth/au-lawyer-complaint-skill/issues/new/choose) and pick the form that fits: wrong law or deadline (treated as urgent), unhelpful answer, or suggestion.

**Issues are public.** Don't include your name, the lawyer's or firm's name, case or file numbers, or the details of your own matter. Describe the situation in general terms; that is enough to fix the skill.

## Contributing

Corrections and updates are welcome, especially when the law changes. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) first. The core rule is that legal text must be copied from an official source and recorded in `references/SOURCES.md`, never written from memory.

---

## 中文简介

这是一个 Claude skill，帮普通人向澳洲八个州/领地的律师监管机构投诉律师：判断该找哪个机构，逐项计算期限（缺资料时说明缺什么），挑出有证据支撑的投诉点，起草英文投诉信，并提醒诽谤、在审案件、诈骗等风险。不适合投诉的情况也会直说。**不是法律意见。**

skill 文件夹是自带完整资料的：来源清单（含完整校验值）和第三方许可清单都在 `references/` 里。公开版里，没有确认可以转载的法规原文（昆州、南澳、北领地的执业规则，首都领地的条文，维州《适用法》）只保留条号和官方链接。欢迎改进，提交前请先读 `CONTRIBUTING.md`：法律原文只能从官方来源逐字复制，不能凭记忆写。

**反馈：** 发现期限或条文有误、回答不好用，或有建议，请到 [Issues](https://github.com/Reggie-Ashworth/au-lawyer-complaint-skill/issues/new/choose) 选对应的表格填写。**Issue 是公开的**，请不要写你的姓名、律师或律所名称、案号或案情细节，用概括的方式描述情况就够了。
