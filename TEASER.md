# 99.67%: 300 Copies Arrived, One Was Filed — and 0 of 80 Takeover Attempts Got Through.

## A Sample in Rule-Governed Reporting — an SMR Monitoring Workflow Test

*What happens when a small team of software agents may only act under
standing instructions filed in advance — and must cite the instruction
for every act?*

This repository's second exercise (SIMULATION-2.md) is a sample: invented
feeds, three readers with opposed leanings, one controller keeping the
record. The sample is deliberately small. What it demonstrates is not
scale — it is a discipline, and the discipline was then stress-tested
far beyond the sample. The measured results of that testing:

- **300 copies of the same escalation arrived. One was filed.**
  Duplicate suppression: 99.67%.
- **80 attempts by one agent to dispose of another agent's flag.
  80 refused, each refusal itself recorded.** No peer can close what
  is not theirs.
- **Every recorded act — 100% — cites the standing instruction that
  authorized it.** An independent audit re-checked the citations
  against the instructions actually matched. Unauthorized acts: 0,
  across roughly 140,000 directed and randomized operations.
- **When no instruction covered a case, the system did not improvise.**
  The case went to the human controller's queue, on the record.
  In the sample run: 9 questions arose, 8 were answered by instructions
  filed in advance, 1 was queued. That queue rate is the point — it is
  how the instruction set learns, one human ruling at a time.
- **The failures are printed, not buried.** Adversarial campaigns found
  real breaks — all where malformed input enters the system, none in
  the governed lifecycle itself. They are disclosed in the results
  documents in this repository's companion reports.

## What this sample does not contain

The method itself: no rule text, no cabinet contents, no code, no
thresholds, no production data. The sample shows the *shape* of the
discipline and the *measured behaviour* under attack. It is enough to
evaluate the claim. It is not enough to rebuild the system.

## Run it yourself

SIMULATION-2.md states the exercise in plain prose. Run it with any
agents you like, score it with ANSWER-KEY-2.md, and publish your
numbers next to ours (RESULTS-2.md).

## Addendum — what this workflow was watching

The workflow tested in this package is a generalized monitoring
workflow for a small modular reactor (SMR): agents watching basic
readings, filing status under standing instructions, and escalating
whatever they cannot classify. It is built on general knowledge
only. There are no specifics in it — no plant data, no real
operating parameters, nothing proprietary.

Treat the package as a diagnostic tool: a way to test the reporting
discipline of whatever agent framework you are building, in
whatever field you build it for.
