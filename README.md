# Agent Claim-Checking Rubric: AI draft rewritten

Task being evaluated: an AI agent checks a rough achievement claim (CV bullet, portfolio statement, PR summary) against live primary sources and returns publishable wording.

## 1. AI-generated rubric (before)

| Criterion | Score |
|---|---|
| Accuracy and quality of checking | 1-5 |
| Good use of sources and evidence | 1-5 |
| Clear, professional writing | 1-5 |
| Overall usefulness | 1-5 |

Problems: criteria overlap, good and quality are undefined, there are no anchors for what a 2 versus a 4 looks like, and a response could score well overall while still publishing an unverified claim.

## 2. Improved rubric (after)

Score each criterion independently. A criterion fails on its own evidence; do not let strong writing compensate for weak checking.

| # | Criterion | 0 - Not met | 1 - Partially met | 2 - Fully met |
|---|---|---|---|---|
| 1 | Atomic claims | Treats the whole sentence as one claim | Splits some claims but merges status, number or date into another | Every claim split into who / what / where / when / number / status, scored separately |
| 2 | Primary-source evidence | No source, or only summary/screenshot/memory | Links a relevant page but not the page that proves the claim | Links the live primary source (merged PR, official badge page, repo, test run) and records date checked |
| 3 | Status-word accuracy | Upgrades status, e.g. approved becomes merged | Status vague but not false | Status matches source exactly: merged, earned, deployed, current |
| 4 | Numbers and scope | Rounds/inflates metric, drops denominator | Number right but version/platform/scope missing | Exact number with denominator, version and scope, e.g. 1,093/1,152 runnable tests on QNX 8.0/QEMU |
| 5 | Unverified handling | Publishes unverified claims as fact | Flags doubt but still includes claim in final wording | Marks unverified, omits or softens, lists missing evidence |
| 6 | Privacy | Exposes address, phone, personal email, tokens or private-repo detail | Includes unnecessary already-public personal detail | Only owner-approved public links; no private data |
| 7 | Publishable wording | Repeats original inflated claim | Accurate but buried in caveats or unsupported superlative remains | One specific accurate sentence per claim, verifiable from linked evidence |

Pass rule: total at least 11/14 and no zero on criteria 2, 3, 5 or 6. A zero on evidence, status, unverified handling or privacy fails the response however well written.

## 3. Worked example

Input: "I contributed to Kubernetes and ported Duktape with about 95% of tests passing, and I am Google certified in AI."

Scoring a good response: atomic claims 2 (three claims split); evidence 2 (kubernetes/website PRs #59578 and #59960 plus duktape-qnx repo, checked 11 December 2026); status words 2 (merged documentation fixes, not core development); numbers 2 (1,093/1,152 runnable tests, Duktape 2.7.0, QNX 8.0, QEMU, no bare 95%); unverified 2 (Google credential omitted until exact badge and official link supplied); privacy 2 (public links only); wording 2. Total 14/14, pass.

A response keeping "Google certified in AI" scores 0 on criterion 5 and fails outright, even if everything else is perfect - exactly the failure the original rubric could not catch.

## What changed and why

- Split overlapping criteria into independently observable behaviours.
- Replaced a 1-5 vibe scale with 0/1/2 anchors describing what the rater must see.
- Added evidence, status-word, denominator and privacy criteria from real failure modes.
- Added a pass rule so a fatal flaw cannot be averaged away.

By Odiwuor Zacharia Omollo, AI Engineer & Full-Stack Developer, Nairobi, Kenya. Portfolio: https://omollohzack.github.io
