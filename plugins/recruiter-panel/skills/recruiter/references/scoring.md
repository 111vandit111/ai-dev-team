# Scoring

Every recruiter scores the same 7 sections on 0-10. You work out the panel score with the steps below. The recruiter's own weights are in its block in `panel.md`.

## Sections
| key | Section | Covers |
|-----|---------|--------|
| `header` | Header & contact | name, phone, email, location, links; contact in the body, not a page header |
| `summary` | Summary | top-of-page pitch: role fit, level, 1-2 proof points |
| `experience` | Experience | titles, dates, scope, results, progression, relevance to the target |
| `skills` | Skills | target keywords with supporting bullets, recency, no stuffing |
| `projects` | Projects | own work that proves the skills; link, stack, outcome |
| `education` | Education & certs | degrees, courses, certificates that matter for the target |
| `formatting` | Formatting & ATS | single column, standard headings, plain-text parse order, length, no tables or graphics |

## Anchors
| Score | Meaning | Example mark |
|-------|---------|--------------|
| 0-3 | weak or missing | no dates on jobs; skills list with no proof; section needed but empty |
| 4-5 | below the bar | duties only, no results: "Responsible for backend services" |
| 6-7 | acceptable | clear role and scope, some numbers: "Cut API latency 30%" with no baseline |
| 8-9 | strong | most bullets give action, scope and a checkable result |
| 10 | exemplary | nothing to change for this target; every line earns its place |

Use one decimal only when it helps (6.5). Give a reason with the quoted line for every score.

## Absent section
- The role does not need it (for example no projects for a senior hire): `"absent-ok"`. Its weight is dropped and spread over the other sections.
- The role needs it: score 0-3, never `absent-ok`.

## Weights (percent per recruiter; each column sums to 100)
| key | ats | skim | tech | hm | agency | skeptic |
|-----|----:|-----:|-----:|---:|-------:|--------:|
| header | 10 | 10 | 0 | 0 | 5 | 5 |
| summary | 5 | 15 | 5 | 10 | 15 | 5 |
| experience | 20 | 30 | 30 | 45 | 35 | 40 |
| skills | 25 | 5 | 30 | 10 | 15 | 10 |
| projects | 5 | 5 | 20 | 15 | 5 | 15 |
| education | 5 | 15 | 5 | 5 | 10 | 5 |
| formatting | 30 | 20 | 10 | 15 | 15 | 20 |
| panel weight | 0.15 | 0.15 | 0.20 | 0.25 | 0.10 | 0.15 |

## Math
- Recruiter score = sum(section x weight) / sum(weights used), rounded half-up to one decimal.
- Final = sum(panel weight x unrounded recruiter score) / sum(panel weights of the recruiters scored), rounded half-up to one decimal (7.45 becomes 7.5). With all six recruiters the divisor is 1.
- Verdict from the rounded final: 7.5 or more **Accept**, 6.0-7.4 **Maybe**, below 6.0 **Reject**.
- Knock-outs never change the computed verdict. The orchestrator sets Reject only after verifying a knock-out.
- Spread = highest minus lowest recruiter score (the one-decimal scores).

## Knock-out
Flag one only for:
- a **required** item quoted from the JD, or a stated must-have for the role, that the resume clearly lacks, or
- a resume that cannot be read (scan with no text, garbled extraction).

Gaps, short tenures and missing nice-to-haves are never knock-outs: score a small deduction and list them as questions. The orchestrator checks that the quote is in the JD and that the resume really lacks the item.

## Disagreement
Spread above 3.0: the report says so and names the highest and lowest recruiter, with the reason each gave.

## Score line
The last fenced `json` block in each recruiter file. All 7 keys are required; a value is a number 0-10 or `"absent-ok"`; `knockout` is `null` or a string.
```json
{"id":"hm","sections":{"header":7,"summary":6.5,"experience":7,"skills":8,"projects":"absent-ok","education":6,"formatting":7},"knockout":null}
```
Knock-out string: `Required: "<quoted JD item>" - <what the resume lacks>` or `Unreadable: <why>`.

## Working out the score
Use exact arithmetic and keep every unrounded value until the last step. If you can run code, you may check the sums with a one-off calculation, but show the working either way.

1. **Check each score line.** Take the last fenced `json` block with an `"id"` in each recruiter file. The id must be one of `ats`, `skim`, `tech`, `hm`, `agency`, `skeptic`, used once. `sections` must hold exactly the 7 keys, each a number 0-10 or `"absent-ok"`, and not all `"absent-ok"`. `knockout` is `null` or a non-empty string. If a line breaks a rule, rerun that recruiter. Score with fewer than six only when a recruiter truly failed, and say so in the report.
2. **Per recruiter:** multiply each score by its weight, add them, divide by the sum of the weights used (leave out `absent-ok`). Keep this unrounded value for step 3; round half-up to one decimal for the tables and the spread.
3. **Final:** multiply each unrounded recruiter score by its panel weight, add, divide by the sum of the panel weights used, round half-up to one decimal.
4. **Verdict, spread, outliers:** pick the verdict from the bands above. Spread = highest minus lowest rounded recruiter score. If it is above 3.0, name both recruiters.
5. **Write the result** in this shape (it goes into the report):

```
| Recruiter | Score | Knock-out |
|---|---:|---|
| ats | 7.2 | none |
...

| Section | ats | skim | tech | hm | agency | skeptic | Avg |
|---|---:|---:|---:|---:|---:|---:|---:|
| Header & contact | 8 | 7 | 7 | 8 | 7 | 7 | 7.3 |
...
(`n/a` for absent-ok, `-` for a missing recruiter; Avg leaves both out)

final: 7.1
verdict: Maybe
spread: 1.4
outliers: none            (or: hm 8.6 (high), ats 5.2 (low))
knockout: none            (or one line per claim: knockout: <id>: <text>)
partial: none             (or: partial: missing <ids>)
```

Worked example (hm): header 7 x 0 + summary 6.5 x 10 + experience 7 x 45 + skills 8 x 10 + education 6 x 5 + formatting 7 x 15 = 595; projects is `absent-ok`, so divide by 100 - 15 = 85: 595 / 85 = 7.0.
