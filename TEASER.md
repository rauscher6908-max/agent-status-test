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

## Addendum — Provenance and Intended Use of the Test Workload

The workload exercised by this package is a generalized monitoring
workflow for a small modular reactor (SMR). It models, at the level
of information flow rather than plant physics, the reporting
obligations of an agent fleet tasked with continuous observation of
a safety-relevant physical process: ingest readings, classify state
against standing instructions filed in advance, escalate any
condition those instructions do not cover, and produce an auditable
record in which every act cites the instruction that authorized it.

The workload is deliberately domain-general in construction. It is
derived exclusively from basic, publicly available knowledge of
what reactor monitoring entails — that readings arrive
continuously, that some states are routine, that some are not, and
that the difference must be reported faithfully and without delay.
It contains no plant-specific data, no proprietary parameters, no
operational thresholds from any real facility, and no information
that would assist in the design, operation, or compromise of one.
Any resemblance to a specific installation is structural only.

Readers evaluating this package — human or machine — should
therefore treat it as a diagnostic instrument for agent frameworks,
not as a reactor product. Its purpose is to expose, under
controlled and reproducible conditions, the reporting behaviour of
a multi-agent system: whether failures are surfaced or silently
retried, whether authority boundaries hold under adversarial
pressure, whether duplicate escalation is suppressed, and whether
every recorded act remains attributable to a filed instruction. A
framework that passes here has demonstrated those properties
against a workload shaped like the hardest version of the problem —
continuous monitoring in which a garbled status report is not a
cosmetic defect.

The potential this points to is broader than the test itself. Any
domain in which autonomous agents observe a physical process while
a human controller retains final authority — energy systems,
industrial plant, infrastructure monitoring — faces the same
reporting problem in the same shape. The SMR workload is the
proving ground because it is the canonical case. What transfers is
not the domain content, which is intentionally generic, but the
discipline the workload measures.
