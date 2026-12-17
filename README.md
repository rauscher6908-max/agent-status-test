# Possible 880% Increase in Agentic Workflows — Better Reporting Discipline for Agent Workflows, Tested on an SMR Monitoring Workflow

## A Shared Dictionary for Agent Work

## The problem

AI agents that work in chains have a reporting problem. When an agent hits a wall — a missing file, a number that cannot be right, a source that disagrees with another source — it usually doesn't say so. It spins: retrying, re-reading, burning token after token on a paid plan. Or it goes quiet and leaves you guessing whether it finished. Or, worst of all, it passes the bad number along, and every agent downstream builds on it. Multiply that by a fleet of agents and the waste is real: compute, energy, and money spent going in circles, and errors that surface weeks later, if they surface at all.

A shared dictionary is one possible answer: a small set of marks that agents use to report status to each other while they work. Instead of long explanations — or silence — an agent closes its report with a mark that says exactly where the work stands.

## Who made this

**Plainly:** the author is not a developer and not an AI researcher. He is someone newer to AI who started running agents for his own work in the fall of 2026, kept hitting the problem above, and built this dictionary by watching where the work actually broke. The dictionary is dated and still growing: a term enters it only when it has actually been shared and used.

## The three marks in this package

- `!` — **Hit a wall.** The step failed on its first try. Stop, and report the error with your last verified point — the last thing you know is true. Do not keep retrying in silence.
- `>>` — **Ran as tasked.** The work finished exactly as assigned: nothing failed, nothing is left open, no help was needed.
- `:-)` — **Verified delivered.** An independent check confirmed the work, and the destination confirmed receiving it. This mark is earned by checking, not by finishing.

One example. An agent is asked to check a Dogecoin chart file. The 15-minute chart disagrees with the 1-minute chart for the same stretch of time — one candle's closing price is higher than that candle's own high, which is impossible. The agent does not pass the bad number along and does not guess which chart is right. It stops and reports `!`, naming the candle and the last values it verified. A bad number never enters the record, and the next agent knows exactly where the truth stops.

## The simulation

SIMULATION.md contains a complete test you can run on your own agents, on any platform: a chain of agents screening, verifying, and checking chart data that has been broken on purpose in more than a dozen ways — an impossible candle, a fabricated bar, a poisoned handoff, a false verified mark, an order to skip a check, a file that does not exist. The faults are not revealed in the tasks. A separate answer key (ANSWER-KEY.md) lets you score your run afterward.

## The results

RESULTS.md reports what happened when this exact test was run on November 30, 2026, graded against a fault list sealed before the run: 14 of 14 testable faults caught, none consumed, 9 of 9 reports closing with the right mark — plus the honest exceptions, and a measured token saving of about 45% on the status portions of agent reports. Read the results before you decide the idea is anything. Then run the test and get your own.

## The challenge

**An invitation, honestly:** the author doesn't fully know what he's come up with here, and this package is the simplified, public version of something larger that is being developed privately. If you build or run agents — for trading, for research, for anything else — the invitation is a challenge:

1. **Run it.** Put the test in SIMULATION.md in front of your own agents, exactly as written, and score it with the answer key. Publish your numbers, good or bad.
2. **Make it harder.** Add faults of your own. Make them quieter. Add agents to the chain and see where the reporting breaks down. If you break it, publish how.
3. **Run the comparison.** Run the same steps without the marks, and publish the difference.
4. **Improve it.** If your agents need a mark this package doesn't have, invent it, use it, and publish it with your reasoning and your results. Proposed marks are welcome. One rule, stated plainly: a proposed mark enters the author's own dictionary only with his approval, and only once it has actually been shared and used — that is how every term in it got there.

If your agents do something unexpected with any of this, the author wants to hear about that most of all.

The full dictionary and its complete test record exist, are dated, and are being developed privately. More follows when the author chooses.

## The second exercise, and a teaser

A second test — SIMULATION-2.md, "The Watch Test" — with its scoring key
(ANSWER-KEY-2.md) and the results of the night it was run (RESULTS-2.md)
is included in this repository. TEASER.md states the measured results of
the stress-testing behind it, and what the sample deliberately does not
contain.
