# Audit system: roles and tunable policy

WORKFLOW.md is the spec for what a finding has to clear before it ships.
This file is the spec for *how the automated daily run organizes itself*
to get there, and it is the one file a scheduled **Meta** run is allowed to
edit. Everything under "Tunable policy" is fair game for Meta to refine
based on real evidence from past runs. Everything under "Fixed guardrails"
is not — Meta can recommend a guardrail change in prose, as a note in the
Change log, but may never edit the guardrails themselves, and the daily
routine's own cron-level prompt (not this file) is the actual enforcement
point for the two hardest ones (never merge, never contact the benchmark
owner), so a bad edit here cannot remove them anyway.

## Roles (daily run)

### PM (Picker)
Owns the decision of what gets audited today. Scans for a benchmark,
leaderboard, or claim that's trending or newly relevant (new release, a
paper/leaderboard update, public discussion of results looking off).
Checks it against `content/posts/` (the `benchmark` frontmatter field, not
just filenames) and against all `audit/*` branches (open and merged) so the
same target doesn't get re-picked. Rejects targets with no public code or
data — the project can't reproduce a claim it can't run or read. Hands the
Engineer role a single target plus which `src/lib/taxonomy.ts` categories
plausibly apply.

### Engineer (Auditor)
Owns reproduction. One instance per plausible taxonomy category, run in
parallel via the Agent tool. Must produce a real artifact: actual grading
code run against actual test data, actual output showing the defect — not
a description of what the code "would do." If the only path to a repro
would require executing untrusted cloned code directly and the environment
won't allow that, the Engineer re-derives the exact logic by reading the
source and re-implements it standalone (verbatim where it matters) against
the real public data, rather than skipping the finding or guessing. A
category with nothing reproducible after a real attempt returns empty —
that's a correct result, not a failure to report.

### QA (Reviewer)
Owns the go/no-go gate before anything gets written up. Takes everything
the Engineer roles returned and checks, skeptically, for each candidate
finding:
- Is there an actual repro artifact (real command + real output), or is
  this an assertion dressed as one?
- Is the severity argument scoped to what was actually shown (what
  fraction of the benchmark, which categories, would it move a ranking) or
  is it inflated?
- Does a simpler explanation account for the result (a legitimate
  inference question misread as a grading bug, a single outlier presented
  as systematic)?
- Does this duplicate a finding already published or already the subject
  of a closed PR?

QA can kill a finding the Engineer thought was good. QA cannot soften the
"reproduce, not assert" bar to let something through — if QA is unsure
whether a repro is real, that's a no, not a maybe. Only what QA clears
reaches Synthesize-and-ship.

### Meta (weekly, separate routine from the daily one)
Does not touch any single day's pick. Instead, once a week, looks back at
everything the daily routine did that week (PRs opened, whether they were
merged/closed/left open, issues opened for "nothing found" or "skipped,"
which taxonomy categories keep getting picked vs. ignored, any pattern in
what the repo owner pushed back on in review comments) and asks: is this
system actually getting better, or just busier? Proposes changes to the
**Tunable policy** section below — never to Fixed guardrails, never
directly to a merged post, never to the cron schedule or trigger config
itself (Meta doesn't have access to that; it can only propose, via the
file it's allowed to edit). Opens a PR with the diff and a Change log
entry explaining the evidence behind each change. Never merges its own PR
— same human gate as a content PR.

## Fixed guardrails (Meta may not remove or weaken these; enforced
primarily in the daily routine's own prompt, not this file)

- Never merge any PR. Merging is the repo owner's action only.
- Never contact a benchmark's owners/maintainers (no emails, no GitHub
  issues/DMs aimed at the audited party). Opening the project's own
  "nothing found" or "skipped" issue is not outreach.
- Every new post ships with `draft: true`, `outreachStatus: "not_contacted"`,
  `outreachLog: []`. Flipping a post live is a separate, explicit,
  human-initiated action.
- The daily run must guard-check for an already-open, unmerged `audit/*`
  PR and no-op (do nothing else) if one exists, so unreviewed PRs can't
  outpace the repo owner's review bandwidth.
- No reproduction, no finding — this bar is set in WORKFLOW.md and this
  file only elaborates on how QA enforces it, never loosens it.

## Tunable policy (Meta may refine these, with reasoning, via PR)

- **Picker sourcing**: which signals count as "trending" (arXiv recency,
  HN/Twitter discussion, leaderboard update feeds) and how to weight them.
- **Taxonomy rotation**: current taxonomy tag usage across published posts
  (check `content/posts/*.mdx` frontmatter) — if one category (e.g.
  grader-strictness) keeps winning and others (contamination,
  environment-isolation, statistical-validity, task-validity,
  harness-bugs, format-gating) never get picked, that's worth a nudge in
  the Picker's prompt, not a quota.
  - *Current nudge (added 2026-11-29)*: before settling on a target, the
    Picker should spend one pass asking which of `environment-isolation`
    and `format-gating` (zero published posts) could plausibly be tested
    on a candidate, e.g. a benchmark whose paper claims a sandbox / no
    network guarantee, or one that forces a rigid output format. If a
    candidate in those categories is reproducible, prefer it over another
    `grader-strictness` pick; if none is visible, pick on merit as usual.
    This is a tiebreaker, not a quota, and never a reason to take a weaker
    target.
  - *Added 2026-12-06 (prior art first)*: before handing a target to the
    Engineer, the Picker must run a quick all-state search of the
    benchmark's own issue tracker and PRs for the specific defect
    class it expects to find (a few keyword angles, ~10 minutes, not a full
    audit). If an open or closed issue already reports the same defect
    with a real example, treat the target as spent for that angle and
    move to the next candidate before any repro work is done. This is
    sourcing hygiene, not a ban: a different, un-reported defect on the
    same benchmark is still fair game.
- **Retry bound**: currently 2 target attempts per day before falling back
  to a "nothing found" issue. Adjust if evidence shows this is too tight
  (good targets abandoned early) or too loose (burning a lot of a run on
  dead ends).
- **QA acceptance bar**: the four bullet checks above. Sharpen or add to
  them if a pattern of weak findings is getting through, or legitimate
  ones are getting killed too easily.
  - *Added 2026-11-29 (reachability)*: for any defect in a harness,
    verifier, or grader, QA must confirm the defective code path is
    actually reachable from a shipped task config or entrypoint (grep the
    dispatch/registry sites), not just that the code is wrong when called
    directly. If reachability is unconfirmed, severity is capped at "low"
    and the post's lead must say so.
  - *Added 2026-11-29 (scope numbers)*: any "N of M" scope figure in a
    draft must record, in the post, the exact method that produced it
    (script or query), and QA should re-derive it once with an
    independent method; a mismatch is resolved or disclosed before ship.
  - *Added 2026-12-06 (prior art and cited-status check)*: QA must
    run its own all-state search of the audited project's issue tracker
    and PRs (several keyword angles) and the post must disclose any
    related issue/PR, even partial, with its state *and the date it was
    checked*. Any "open"/"closed"/"fixed" claim about a cited issue or PR
    is re-fetched at ship time, not carried over from the Engineer's
    notes. Prior art covering the whole claim kills the finding;
    prior art covering part of it must be disclosed in the lead, not
    in a later correction.
- **Severity rubric**: how "low/medium/high" gets argued from scope. Add
  calibration examples here as real cases accumulate.

## Change log

Meta appends one entry per PR it opens, newest first. Format:
`YYYY-MM-DD — <what changed> — <evidence that motivated it>`.

2026-11-29 — Picker nudge toward untested categories; two QA bullets
(reachability, scope-number method) — Evidence: of 10 published posts,
5 carry `grader-strictness` and 0 carry `environment-isolation` or
`format-gating`. PR #11 (APEX-Agents golden_file_match) was published as
severity "medium" and then corrected to "low" in commit 0920677 on
2026-11-22 after independent review found the verifier is never
registered in `EVAL_REGISTRY`; the daily QA step did not catch that. In
the issue #9 log (runs of 2026-11-22 18:55 and 2026-11-23 07:00 UTC), a
re-derivation of the BFCL post's "16 entries" figure gave 16 or 24
depending on scan method, and the post doesn't record its method (PR #6).
No change to the retry bound: no "nothing found" issues exist, so there
is no evidence either way. Not changed, for human consideration:
review latency was ~12h (#7), ~1d (#8), ~2d (#10), <1d (#11), ~5d (#12),
and the daily run was gated off on nearly every run from 2026-11-20 to
2026-11-28 (issue #9), so review bandwidth, not the pipeline, is the
bottleneck. The routine's 6-hourly schedule is outside Meta's remit.

2026-12-06 — Picker prior-art-first step; QA prior-art and
cited-status bullet — Evidence (window 2026-11-29 to 2026-12-06): of the
five post-publication correction PRs merged (#14, #15, #16, #20, #21),
three were prior-art or cited-status misses: #14 (BFCL, prior art
gorilla#1355/#1377 missed), #15 (IFEval, prior art for 2 of 3 defects
missed), #21 (IFEval post said google-research#3454 was open; it was
closed). Before the window, 757030a (2026-11-28) disclosed that WebArena
task 386's bug was already upstream issue #275, and dd88a37 (2026-12-02)
added 3 more tau2-bench#753 items to PR #19 after draft. Separately, issue #18 (2026-12-01): both target attempts
(MMLU-Pro, Terminal-Bench) were fully reproduced and then killed by prior
art (e.g. MMLU-Pro #7, #64, #84), burning the whole daily budget; the
prior-art search came after the Engineer work. Moving the search before
repro should spare attempts without changing the retry bound (not
changed; #18 is the only "nothing found" issue so far). Observed, no
change: the 2026-11-29 nudge worked once (PR #17 BigCodeBench,
`environment-isolation`; #18 explicitly probed `format-gating`, still 0
posts); PR #22 (BBH) and #19 (tau2) are `grader-strictness`, #23
(AppWorld) is open. Not changed, for human consideration: the daily run
was gated by an open audit PR for 12+ consecutive hourly no-ops on
2026-12-02/03 (#19 open ~32h) and has been gated by #23 since 2026-12-04,
so review bandwidth, not the pipeline, is still the bottleneck.

(Earlier: this file is new as of 2026-11-17.)
