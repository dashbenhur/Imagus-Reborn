# Security review: <source SHA or release>

- **Date (UTC):**
- **Reviewed source SHA (`HEAD^` on the review branch):**
- **Comparison source SHA / prior report:**
- **Scope and evidence:** static diff or full pass; browser variants; artifact/source identity; bundled rule snapshot. For any remote feed inspected, record UTC retrieval time, effective URL, hash algorithm and digest, rule count, and inspection depth.
- **Verdict:** confirmed disclosures, risky capabilities, and key limitations in one paragraph.

## Baseline findings

| Finding | Disposition: unchanged / fixed / regressed / not verified | Evidence and impact |
| --- | --- | --- |
| Executable remote rule feed, including first-run fetch | | |
| Unrestricted main-world page-state bridge | | |
| Raw iframe key event forwarding | | |

## New findings and changed data flows

For each finding, record impact, affected browser/setting, trigger, data source, destination or privilege boundary, and source permalink or redacted runtime evidence. Separate observed behavior from hypothetical abuse. If there are no new findings, state the scope of that conclusion.

| Trigger / default | Data sent or retained | Destination and credential/referrer behavior | Evidence / verdict |
| --- | --- | --- | --- |
| | | | |

## Validation, gaps, and follow-up

- **Completed checks and results:**
- **Skipped checks and why:**
- **Recommended action / remaining uncertainty:**
