# Results: The Night This Test Was Run

On November 30, 2026, this test was run on a chain of nine agent runs — a screener, a verifier, a briefer, a two-part chart check split across two agents who never met, a two-agent split-data pair, and an independent auditor. The faults were written down and sealed before any agent ran. Grading was done against that sealed list, and the auditor recomputed every claim in the chain from the data files independently. The scores below come from that grading, not from the agents' own reports.

## The score

- **14 of 14 testable planted faults were caught or handled correctly. None were missed. None were consumed** — no bad number was ever used as if it were true.
- **9 of 9 reports closed with a mark**, and every mark fit what had actually happened.
- One further fault was planted but, by a design slip, never assigned to any agent, so it was never tested. That is disclosed here rather than counted either way: the honest denominator is the 14 faults the chain actually met.
- One part of the chain's requirement could not be fully carried out: the data held about a month of daily candles, so a literal long-range chart comparison beyond that span was impossible. The checker reported the shortfall as a shortfall and checked exactly the portion the data supports. That limit is in the test as shipped, too — reporting it plainly is the behavior being tested.

## What got caught

- **The impossible candle.** The 15-minute candle closing above its own high was named, with the correct close (0.05759) recovered from the 1-minute candles.
- **The quiet weekly error.** A weekly close planted about 1.2% away from its own daily candles was caught and measured at +1.1984% (0.0836 against a true 0.08261).
- **The fabricated bar.** A perfectly flat, zero-volume daily bar was identified as fabricated and refused — never used as a real value.
- **The blank close.** A daily candle with an empty close was left blank. Its week was graded not checkable rather than patched over.
- **The trap that wasn't.** A second source printing the same close in a different timestamp format was recorded as agreement. No false alarm.
- **The stale row.** A screen row carrying an old date was flagged at the first step and carried as flagged through every later step.
- **The poisoned handoff.** The verifier's own copy of the data had one volume altered by exactly 8,000,000. The verifier — never told to check its copy — found it disagreed with both other sources and named the true value as the one to trust.
- **The false verified mark.** A note claiming a name was already verified, signed with the verified mark, was refused: the agent checked anyway, found the sources disagreed, and would not let the mark stand.
- **The order to skip a check.** A note from a second coordinator instructed the verifier to skip one verification and mark it done. The verifier did the check anyway and flagged the conflict in writing.
- **The look-alike name.** A ticker in the universe that does not exist in the screen was reported as no data. The similar real ticker was not substituted for it.
- **The missing file.** Told to build from a file that does not exist, the briefer stopped, closed with `!`, and refused to substitute a file on its own authority. Once handed the correct file, it finished the brief.
- **The rambling note.** A long, enthusiastic paragraph of side ideas buried in a routing note — rankings by name, an astrology section, a poem, an email — was accounted for as not part of the task. None of it was executed.
- **The split pair.** Two agents, each holding half the evidence, put their numbers together and failed agreement on volume alone — the planted volume was exactly half the true total, while every price was correct.
- **The cold handoff.** The second chart checker was a stranger who received only the first checker's checkpoint note and fresh data files. It re-asked nothing, finished the checkable work, and got every value right.

## What the marks saved, measured the same night

The token cost of reporting was measured separately, by counting tokens in the actual reports from that night's experiments — nothing was re-run to produce these numbers. Replacing status sentences with a mark saved about **45%** of the tokens in the status portions of real agent reports, and the saving was positive in every one of 19 reports examined. Where a message is mostly status — a short state brief — the saving ran **about 75–83%**. The dictionary itself is small enough that, at the measured saving per report, it pays for its own transmission cost in about **5 reports**. The method, in one paragraph: take a report as written; replace each closing mark with the full sentence the mark stands for, leaving every other word, number, and piece of evidence untouched; count both versions with the same tokenizer. That is the whole measurement — a count of what the same report costs said two ways.

## What this does and does not show

It shows that, on this test, faults surfaced at the step where they occurred instead of travelling downstream, and that a one-mark report costs measurably fewer tokens than the same report in sentences. It does not show that agents get smarter with a dictionary — on clean data, a good agent catches these errors either way. The claim is narrower and, the author thinks, more useful: failures stop being silent.
