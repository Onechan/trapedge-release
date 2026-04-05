# TrapEdge Example Case Pack v1

_Date: 2026-04-05_

## Purpose

This is the first live proof pack for TrapEdge built from real OSRS Wiki market data captures plus the repo's execution-memory sample.

## Important honesty note

This pack is **real market evidence**, not fake certainty.
It shows what TrapEdge would have said at capture time using live data, flow, tax, freshness, and memory overlays.
It does **not** claim long-horizon realized PnL for every case yet.

That still makes it useful for wedge testing, because the right question for flippers is:

> Does this warning / next-action read feel sharper than what your current tracker gives you?

## Capture summary
- Captured at: 2026-04-05T20:15:01.231Z
- Watchlist size: 23
- Cases included: 16
- Full confidence mix: strong=7, tradable=4, fragile=7, trap_risk=1, avoid=4
- Selected-case mix: strong=7, tradable=0, fragile=4, trap_risk=1, avoid=4
- Top trap flags: limit_constrained (19), tax_margin_collapse (13), style_repeat_risk (10), stale_signal (6), concentration_risk (5), thin_liquidity (5), fake_spread_risk (4), exit_risk (3)

## Why this selection is useful
This proof pack intentionally mixes:
- clean tradable controls
- borderline / fragile calls
- clear trap / avoid cases

That matters because the wedge is only believable if TrapEdge can both:
- say yes sometimes
- kill bad-looking-good trades when needed

## Memory layer snapshot
- Patterns currently in memory: late_exit (3), fake_spread (3), late_entry (2), tax_margin_collapse (1)
- Highest memory pressure items: Draconic visage (4), Abyssal whip (2), Blood rune (2), Oak plank (2), Primordial boots (2)

## Suggested live test framing for flippers
Ask them to score each case quickly:
- 1 = useless / obvious
- 2 = mildly interesting
- 3 = useful
- 4 = would change behavior
- 5 = I would want this before placing size

Then ask:
- Which 3 cases felt most valuable?
- Which 3 cases felt fake-smart or overfit?
- Which case would have changed an actual trade for you?
- Would you pay for this as a warning layer before entry?

## Case pack

## Case 1 — Dragon dart — Clean tradable control

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 1,300
- Sell price: 1,267
- Apparent margin: 33
- Tax-adjusted margin: 8
- Buy limit: 11,000
- Usable profit estimate: 88,000

### 2. TrapEdge judgment
- Confidence: Strong
- Trap score: 0
- Recommended action: Enter now
- Reason summary: Net margin survives tax with enough room to still matter. Recent flow is strong enough that the market looks genuinely active.
- Trap flags:
- None
- Strengths:
- clean_margin: Net margin survives tax with enough room to still matter. (Net margin 0.63%.)
- high_flow_support: Recent flow is strong enough that the market looks genuinely active. (5m flow 3025, 1h flow 71534.)
- fresh_signal: The latest signal is fresh enough to trust more than a stale quote. (Freshness 50s.)

### 3. User interpretation
- A normal flipper would like this because the post-tax edge is still alive and the flow looks real enough to execute.
- Notes: high-flow tradable candidate

### 4. Evidence available now
- 5m flow: 3,025
- 1h flow: 71,534
- Gross margin: 2.60%
- Net margin: 0.63%
- Freshness: 50s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would you actually size this after seeing the flow + tax-adjusted edge? Why or why not?
- Does TrapEdge add useful confidence here, or is this just confirming what you already knew?

### 6. Lesson
- TrapEdge is showing that it can still say yes when tax, flow, freshness, and usable profit line up well enough.
- Pattern bucket: Clean tradable control

## Case 2 — Steel cannonball — Limit-constrained grind

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 309
- Sell price: 297
- Apparent margin: 12
- Tax-adjusted margin: 7
- Buy limit: 11,000
- Usable profit estimate: 77,000

### 2. TrapEdge judgment
- Confidence: Strong
- Trap score: 0
- Recommended action: Small size only
- Reason summary: This is tradeable, but the usable profit is still a bit light for the bankroll target.
- Trap flags:
- limit_constrained: This is tradeable, but the usable profit is still a bit light for the bankroll target. (Usable profit estimate 77000, threshold 80000.)
- Strengths:
- clean_margin: Net margin survives tax with enough room to still matter. (Net margin 2.36%.)
- high_flow_support: Recent flow is strong enough that the market looks genuinely active. (5m flow 16721, 1h flow 390777.)
- fresh_signal: The latest signal is fresh enough to trust more than a stale quote. (Freshness 60s.)

### 3. User interpretation
- A normal flipper would like this because the post-tax edge is still alive and the flow looks real enough to execute.
- Notes: tiny-edge high-volume grind case

### 4. Evidence available now
- 5m flow: 16,721
- 1h flow: 390,777
- Gross margin: 4.04%
- Net margin: 2.36%
- Freshness: 60s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would you actually size this after seeing the flow + tax-adjusted edge? Why or why not?
- Does TrapEdge add useful confidence here, or is this just confirming what you already knew?

### 6. Lesson
- TrapEdge is showing that it can still say yes when tax, flow, freshness, and usable profit line up well enough.
- Pattern bucket: Limit-constrained grind

## Case 3 — Rune javelin tips — Limit-constrained grind

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 466
- Sell price: 451
- Apparent margin: 15
- Tax-adjusted margin: 6
- Buy limit: 10,000
- Usable profit estimate: 60,000

### 2. TrapEdge judgment
- Confidence: Strong
- Trap score: 0
- Recommended action: Small size only
- Reason summary: This is tradeable, but the usable profit is still a bit light for the bankroll target.
- Trap flags:
- limit_constrained: This is tradeable, but the usable profit is still a bit light for the bankroll target. (Usable profit estimate 60000, threshold 80000.)
- Strengths:
- clean_margin: Net margin survives tax with enough room to still matter. (Net margin 1.33%.)
- high_flow_support: Recent flow is strong enough that the market looks genuinely active. (5m flow 6154, 1h flow 26860.)
- fresh_signal: The latest signal is fresh enough to trust more than a stale quote. (Freshness 53s.)

### 3. User interpretation
- A normal flipper would like this because the post-tax edge is still alive and the flow looks real enough to execute.
- Notes: mid-ticket tradable candidate

### 4. Evidence available now
- 5m flow: 6,154
- 1h flow: 26,860
- Gross margin: 3.33%
- Net margin: 1.33%
- Freshness: 53s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would you actually size this after seeing the flow + tax-adjusted edge? Why or why not?
- Does TrapEdge add useful confidence here, or is this just confirming what you already knew?

### 6. Lesson
- TrapEdge is showing that it can still say yes when tax, flow, freshness, and usable profit line up well enough.
- Pattern bucket: Limit-constrained grind

## Case 4 — Death rune — Limit-constrained grind

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 188
- Sell price: 183
- Apparent margin: 5
- Tax-adjusted margin: 2
- Buy limit: 25,000
- Usable profit estimate: 50,000

### 2. TrapEdge judgment
- Confidence: Strong
- Trap score: 0
- Recommended action: Small size only
- Reason summary: This is tradeable, but the usable profit is still a bit light for the bankroll target.
- Trap flags:
- limit_constrained: This is tradeable, but the usable profit is still a bit light for the bankroll target. (Usable profit estimate 50000, threshold 80000.)
- Strengths:
- clean_margin: Net margin survives tax with enough room to still matter. (Net margin 1.09%.)
- high_flow_support: Recent flow is strong enough that the market looks genuinely active. (5m flow 57228, 1h flow 832168.)
- fresh_signal: The latest signal is fresh enough to trust more than a stale quote. (Freshness 57s.)

### 3. User interpretation
- A normal flipper would like this because the post-tax edge is still alive and the flow looks real enough to execute.
- Notes: high-volume rune control case

### 4. Evidence available now
- 5m flow: 57,228
- 1h flow: 832,168
- Gross margin: 2.73%
- Net margin: 1.09%
- Freshness: 57s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would you actually size this after seeing the flow + tax-adjusted edge? Why or why not?
- Does TrapEdge add useful confidence here, or is this just confirming what you already knew?

### 6. Lesson
- TrapEdge is showing that it can still say yes when tax, flow, freshness, and usable profit line up well enough.
- Pattern bucket: Limit-constrained grind

## Case 5 — Red chinchompa — Limit-constrained grind

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 1,144
- Sell price: 1,115
- Apparent margin: 29
- Tax-adjusted margin: 7
- Buy limit: 7,000
- Usable profit estimate: 49,000

### 2. TrapEdge judgment
- Confidence: Strong
- Trap score: 0
- Recommended action: Small size only
- Reason summary: This is tradeable, but the usable profit is still a bit light for the bankroll target.
- Trap flags:
- limit_constrained: This is tradeable, but the usable profit is still a bit light for the bankroll target. (Usable profit estimate 49000, threshold 80000.)
- Strengths:
- clean_margin: Net margin survives tax with enough room to still matter. (Net margin 0.63%.)
- high_flow_support: Recent flow is strong enough that the market looks genuinely active. (5m flow 600, 1h flow 31507.)
- fresh_signal: The latest signal is fresh enough to trust more than a stale quote. (Freshness 50s.)

### 3. User interpretation
- A normal flipper would like this because the post-tax edge is still alive and the flow looks real enough to execute.
- Notes: higher-margin but still liquid control case

### 4. Evidence available now
- 5m flow: 600
- 1h flow: 31,507
- Gross margin: 2.60%
- Net margin: 0.63%
- Freshness: 50s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would you actually size this after seeing the flow + tax-adjusted edge? Why or why not?
- Does TrapEdge add useful confidence here, or is this just confirming what you already knew?

### 6. Lesson
- TrapEdge is showing that it can still say yes when tax, flow, freshness, and usable profit line up well enough.
- Pattern bucket: Limit-constrained grind

## Case 6 — Law rune — Limit-constrained grind

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 127
- Sell price: 123
- Apparent margin: 4
- Tax-adjusted margin: 2
- Buy limit: 18,000
- Usable profit estimate: 36,000

### 2. TrapEdge judgment
- Confidence: Strong
- Trap score: 0
- Recommended action: Small size only
- Reason summary: This is tradeable, but the usable profit is still a bit light for the bankroll target.
- Trap flags:
- limit_constrained: This is tradeable, but the usable profit is still a bit light for the bankroll target. (Usable profit estimate 36000, threshold 80000.)
- Strengths:
- clean_margin: Net margin survives tax with enough room to still matter. (Net margin 1.63%.)
- high_flow_support: Recent flow is strong enough that the market looks genuinely active. (5m flow 3148, 1h flow 215632.)
- fresh_signal: The latest signal is fresh enough to trust more than a stale quote. (Freshness 50s.)

### 3. User interpretation
- A normal flipper would like this because the post-tax edge is still alive and the flow looks real enough to execute.
- Notes: high-volume rune control case

### 4. Evidence available now
- 5m flow: 3,148
- 1h flow: 215,632
- Gross margin: 3.25%
- Net margin: 1.63%
- Freshness: 50s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would you actually size this after seeing the flow + tax-adjusted edge? Why or why not?
- Does TrapEdge add useful confidence here, or is this just confirming what you already knew?

### 6. Lesson
- TrapEdge is showing that it can still say yes when tax, flow, freshness, and usable profit line up well enough.
- Pattern bucket: Limit-constrained grind

## Case 7 — Ranger boots — Fake spread trap

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 28,362,315
- Sell price: 27,675,025
- Apparent margin: 687,290
- Tax-adjusted margin: 133,790
- Buy limit: 8
- Usable profit estimate: 1,070,320

### 2. TrapEdge judgment
- Confidence: Trap-risk
- Trap score: 55
- Recommended action: Wait
- Reason summary: The trade survives tax, but most of the edge is still too thin to trust heavily. The headline spread looks exciting, but short-term execution support is too weak to trust it blindly.
- Trap flags:
- tax_margin_collapse: The trade survives tax, but most of the edge is still too thin to trust heavily. (Apparent margin 687290, tax-adjusted 133790.)
- fake_spread_risk: The headline spread looks exciting, but short-term execution support is too weak to trust it blindly. (Gross margin 2.48%, 5m flow 0, 1h flow 7.)
- concentration_risk: This is a high-ticket item with weak hourly turnover. You may be reading a highly concentrated market, not a clean opportunity. (Sell price 27675025, 1h flow 7.)
- Strengths:
- clean_margin: Net margin survives tax with enough room to still matter. (Net margin 0.48%.)
- bankroll_fit: Usable profit clears the bankroll target for this profile. (Usable profit estimate 1070320, threshold 80000.)

### 3. User interpretation
- A normal flipper may still jump in because the visible spread looks exciting before you notice how weak the real fill support is.
- Notes: low-flow premium gear trap candidate

### 4. Evidence available now
- 5m flow: 0
- 1h flow: 7
- Gross margin: 2.48%
- Net margin: 0.48%
- Freshness: 459s
- Memory overlay:
- Repeated item-specific mistake history on Ranger boots.
- Broader repeated style pattern detected: fake spread.
- Existing rules:
- Do not trust premium-gear spreads unless there is convincing recent flow.

### 5. Live interview prompts
- Would this warning have changed your trade?
- Which part of the warning feels most credible: tax, flow, concentration, memory, or timing?

### 6. Lesson
- Prestige items can still be trap-prone when the market is too concentrated to trust the headline spread.
- Pattern bucket: Fake spread trap

## Case 8 — Amulet of rancour — Tax margin collapse

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 60,788,024
- Sell price: 60,528,714
- Apparent margin: 259,310
- Tax-adjusted margin: -951,264
- Buy limit: 8
- Usable profit estimate: 0

### 2. TrapEdge judgment
- Confidence: Fragile
- Trap score: 49
- Recommended action: Wait
- Reason summary: Tax and spread wipe out the usable edge. Buy limit makes the opportunity smaller than it first appears for this bankroll bucket.
- Trap flags:
- tax_margin_collapse: Tax and spread wipe out the usable edge. (Apparent margin 259310, tax-adjusted -951264.)
- limit_constrained: Buy limit makes the opportunity smaller than it first appears for this bankroll bucket. (Usable profit estimate 0, threshold 80000.)
- stale_signal: The latest signal is stale enough that the displayed edge may already have moved. (Freshness 274s.)
- Strengths:
- stable_window: The market looks relatively stable instead of violently stretched. (Latest-vs-5m 0.21%, 5m-vs-1h -1.38%.)

### 3. User interpretation
- A normal flipper may still take it because the chart looks busy, even though the usable profit is lighter than it first appears.
- Notes: current hype-item trap candidate

### 4. Evidence available now
- 5m flow: 0
- 1h flow: 45
- Gross margin: 0.43%
- Net margin: -1.57%
- Freshness: 274s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would this warning have changed your trade?
- Which part of the warning feels most credible: tax, flow, concentration, memory, or timing?

### 6. Lesson
- Paper spread is not the same as usable edge. The wedge gets stronger when it kills these false positives early.
- Pattern bucket: Tax margin collapse

## Case 9 — Primordial boots — Tax margin collapse

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 20,659,059
- Sell price: 20,410,000
- Apparent margin: 249,059
- Tax-adjusted margin: -159,141
- Buy limit: 15
- Usable profit estimate: 0

### 2. TrapEdge judgment
- Confidence: Fragile
- Trap score: 46
- Recommended action: Rotate elsewhere
- Reason summary: Tax and spread wipe out the usable edge. Buy limit makes the opportunity smaller than it first appears for this bankroll bucket.
- Trap flags:
- tax_margin_collapse: Tax and spread wipe out the usable edge. (Apparent margin 249059, tax-adjusted -159141.)
- limit_constrained: Buy limit makes the opportunity smaller than it first appears for this bankroll bucket. (Usable profit estimate 0, threshold 80000.)
- Strengths:
- None

### 3. User interpretation
- A normal flipper may still take it because the chart looks busy, even though the usable profit is lighter than it first appears.
- Notes: popular gear piece with low-flow risk

### 4. Evidence available now
- 5m flow: 7
- 1h flow: 55
- Gross margin: 1.22%
- Net margin: -0.78%
- Freshness: 106s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would this warning have changed your trade?
- Which part of the warning feels most credible: tax, flow, concentration, memory, or timing?

### 6. Lesson
- Paper spread is not the same as usable edge. The wedge gets stronger when it kills these false positives early.
- Pattern bucket: Tax margin collapse

## Case 10 — Mist rune — Tax margin collapse

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 80
- Sell price: 79
- Apparent margin: 1
- Tax-adjusted margin: 0
- Buy limit: 18,000
- Usable profit estimate: 0

### 2. TrapEdge judgment
- Confidence: Fragile
- Trap score: 37
- Recommended action: Rotate elsewhere
- Reason summary: Tax and spread wipe out the usable edge. Buy limit makes the opportunity smaller than it first appears for this bankroll bucket.
- Trap flags:
- tax_margin_collapse: Tax and spread wipe out the usable edge. (Apparent margin 1, tax-adjusted 0.)
- limit_constrained: Buy limit makes the opportunity smaller than it first appears for this bankroll bucket. (Usable profit estimate 0, threshold 80000.)
- Strengths:
- fresh_signal: The latest signal is fresh enough to trust more than a stale quote. (Freshness 66s.)
- stable_window: The market looks relatively stable instead of violently stretched. (Latest-vs-5m -0.63%, 5m-vs-1h 0.00%.)

### 3. User interpretation
- A normal flipper may still take it because the chart looks busy, even though the usable profit is lighter than it first appears.
- Notes: hybrid rune control case

### 4. Evidence available now
- 5m flow: 30
- 1h flow: 14,603
- Gross margin: 1.27%
- Net margin: 0.00%
- Freshness: 66s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would this warning have changed your trade?
- Which part of the warning feels most credible: tax, flow, concentration, memory, or timing?

### 6. Lesson
- Paper spread is not the same as usable edge. The wedge gets stronger when it kills these false positives early.
- Pattern bucket: Tax margin collapse

## Case 11 — Abyssal whip — Tax margin collapse

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 1,168,451
- Sell price: 1,170,000
- Apparent margin: 0
- Tax-adjusted margin: -23,400
- Buy limit: 70
- Usable profit estimate: 0

### 2. TrapEdge judgment
- Confidence: Fragile
- Trap score: 37
- Recommended action: Rotate elsewhere
- Reason summary: Tax and spread wipe out the usable edge. Buy limit makes the opportunity smaller than it first appears for this bankroll bucket.
- Trap flags:
- tax_margin_collapse: Tax and spread wipe out the usable edge. (Apparent margin 0, tax-adjusted -23400.)
- limit_constrained: Buy limit makes the opportunity smaller than it first appears for this bankroll bucket. (Usable profit estimate 0, threshold 80000.)
- Strengths:
- fresh_signal: The latest signal is fresh enough to trust more than a stale quote. (Freshness 52s.)
- stable_window: The market looks relatively stable instead of violently stretched. (Latest-vs-5m 0.19%, 5m-vs-1h -0.58%.)

### 3. User interpretation
- A normal flipper may still take it because the chart looks busy, even though the usable profit is lighter than it first appears.
- Notes: classic fake-spread / thin-liquidity candidate

### 4. Evidence available now
- 5m flow: 12
- 1h flow: 88
- Gross margin: 0.00%
- Net margin: -2.00%
- Freshness: 52s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would this warning have changed your trade?
- Which part of the warning feels most credible: tax, flow, concentration, memory, or timing?

### 6. Lesson
- Paper spread is not the same as usable edge. The wedge gets stronger when it kills these false positives early.
- Pattern bucket: Tax margin collapse

## Case 12 — Draconic visage — Thin liquidity trap

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 3,210,752
- Sell price: 3,150,001
- Apparent margin: 60,751
- Tax-adjusted margin: -2,249
- Buy limit: 5
- Usable profit estimate: 0

### 2. TrapEdge judgment
- Confidence: Avoid
- Trap score: 100
- Recommended action: Avoid
- Reason summary: Tax and spread wipe out the usable edge. Buy limit makes the opportunity smaller than it first appears for this bankroll bucket.
- Trap flags:
- tax_margin_collapse: Tax and spread wipe out the usable edge. (Apparent margin 60751, tax-adjusted -2249.)
- limit_constrained: Buy limit makes the opportunity smaller than it first appears for this bankroll bucket. (Usable profit estimate 0, threshold 80000.)
- thin_liquidity: Recent fill flow looks too thin relative to the size the market claims to support. (5m flow 0, 1h flow 1, buy limit 5.)
- Strengths:
- None

### 3. User interpretation
- A normal flipper may still take it because the chart looks busy, even though the usable profit is lighter than it first appears.
- Notes: high-ticket trap candidate

### 4. Evidence available now
- 5m flow: 0
- 1h flow: 1
- Gross margin: 1.93%
- Net margin: -0.07%
- Freshness: 290s
- Memory overlay:
- Repeated item-specific mistake history on Draconic visage.
- Broader repeated style pattern detected: fake spread, late exit.
- Existing rules:
- Avoid low-flow high-ticket items unless the fill looks unusually clean.

### 5. Live interview prompts
- Would this warning have changed your trade?
- Which part of the warning feels most credible: tax, flow, concentration, memory, or timing?

### 6. Lesson
- Paper spread is not the same as usable edge. The wedge gets stronger when it kills these false positives early.
- Pattern bucket: Thin liquidity trap

## Case 13 — Enhanced crystal weapon seed — Thin liquidity trap

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 154,923,999
- Sell price: 152,143,604
- Apparent margin: 2,780,395
- Tax-adjusted margin: -262,477
- Buy limit: 70
- Usable profit estimate: 0

### 2. TrapEdge judgment
- Confidence: Avoid
- Trap score: 94
- Recommended action: Avoid
- Reason summary: Tax and spread wipe out the usable edge. Buy limit makes the opportunity smaller than it first appears for this bankroll bucket.
- Trap flags:
- tax_margin_collapse: Tax and spread wipe out the usable edge. (Apparent margin 2780395, tax-adjusted -262477.)
- limit_constrained: Buy limit makes the opportunity smaller than it first appears for this bankroll bucket. (Usable profit estimate 0, threshold 80000.)
- thin_liquidity: Recent fill flow looks too thin relative to the size the market claims to support. (5m flow 0, 1h flow 2, buy limit 70.)
- Strengths:
- stable_window: The market looks relatively stable instead of violently stretched. (Latest-vs-5m 0.91%, 5m-vs-1h -0.77%.)

### 3. User interpretation
- A normal flipper may still take it because the chart looks busy, even though the usable profit is lighter than it first appears.
- Notes: high-price stale / thin market candidate

### 4. Evidence available now
- 5m flow: 0
- 1h flow: 2
- Gross margin: 1.83%
- Net margin: -0.17%
- Freshness: 426s
- Memory overlay:
- Broader repeated style pattern detected: fake spread.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would this warning have changed your trade?
- Which part of the warning feels most credible: tax, flow, concentration, memory, or timing?

### 6. Lesson
- Prestige items can still be trap-prone when the market is too concentrated to trust the headline spread.
- Pattern bucket: Thin liquidity trap

## Case 14 — Torva full helm — Thin liquidity trap

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 236,000,000
- Sell price: 234,000,000
- Apparent margin: 2,000,000
- Tax-adjusted margin: -2,680,000
- Buy limit: 8
- Usable profit estimate: 0

### 2. TrapEdge judgment
- Confidence: Avoid
- Trap score: 94
- Recommended action: Avoid
- Reason summary: Tax and spread wipe out the usable edge. Buy limit makes the opportunity smaller than it first appears for this bankroll bucket.
- Trap flags:
- tax_margin_collapse: Tax and spread wipe out the usable edge. (Apparent margin 2000000, tax-adjusted -2680000.)
- limit_constrained: Buy limit makes the opportunity smaller than it first appears for this bankroll bucket. (Usable profit estimate 0, threshold 80000.)
- thin_liquidity: Recent fill flow looks too thin relative to the size the market claims to support. (5m flow 0, 1h flow 0, buy limit 8.)
- Strengths:
- stable_window: The market looks relatively stable instead of violently stretched. (Latest-vs-5m -0.42%, 5m-vs-1h 0.28%.)

### 3. User interpretation
- A normal flipper may still take it because the chart looks busy, even though the usable profit is lighter than it first appears.
- Notes: low-flow premium item trap

### 4. Evidence available now
- 5m flow: 0
- 1h flow: 0
- Gross margin: 0.85%
- Net margin: -1.15%
- Freshness: 364s
- Memory overlay:
- Broader repeated style pattern detected: fake spread.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would this warning have changed your trade?
- Which part of the warning feels most credible: tax, flow, concentration, memory, or timing?

### 6. Lesson
- Prestige items can still be trap-prone when the market is too concentrated to trust the headline spread.
- Pattern bucket: Thin liquidity trap

## Case 15 — Harmonised orb — Thin liquidity trap

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 197,758,998
- Sell price: 196,000,000
- Apparent margin: 1,758,998
- Tax-adjusted margin: -2,161,002
- Buy limit: 8
- Usable profit estimate: 0

### 2. TrapEdge judgment
- Confidence: Avoid
- Trap score: 94
- Recommended action: Avoid
- Reason summary: Tax and spread wipe out the usable edge. Buy limit makes the opportunity smaller than it first appears for this bankroll bucket.
- Trap flags:
- tax_margin_collapse: Tax and spread wipe out the usable edge. (Apparent margin 1758998, tax-adjusted -2161002.)
- limit_constrained: Buy limit makes the opportunity smaller than it first appears for this bankroll bucket. (Usable profit estimate 0, threshold 80000.)
- thin_liquidity: Recent fill flow looks too thin relative to the size the market claims to support. (5m flow 0, 1h flow 2, buy limit 8.)
- Strengths:
- stable_window: The market looks relatively stable instead of violently stretched. (Latest-vs-5m 0.45%, 5m-vs-1h 0.35%.)

### 3. User interpretation
- A normal flipper may still take it because the chart looks busy, even though the usable profit is lighter than it first appears.
- Notes: ultra-thin high-ticket trap

### 4. Evidence available now
- 5m flow: 0
- 1h flow: 2
- Gross margin: 0.90%
- Net margin: -1.10%
- Freshness: 477s
- Memory overlay:
- Broader repeated style pattern detected: fake spread.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would this warning have changed your trade?
- Which part of the warning feels most credible: tax, flow, concentration, memory, or timing?

### 6. Lesson
- Prestige items can still be trap-prone when the market is too concentrated to trust the headline spread.
- Pattern bucket: Thin liquidity trap

## Case 16 — Blood rune — Limit-constrained grind

### 1. Setup
- Snapshot time: 2026-04-05T20:15:01.231Z
- Buy price: 292
- Sell price: 286
- Apparent margin: 6
- Tax-adjusted margin: 1
- Buy limit: 25,000
- Usable profit estimate: 25,000

### 2. TrapEdge judgment
- Confidence: Strong
- Trap score: 0
- Recommended action: Small size only
- Reason summary: The trade survives tax, but most of the edge is still too thin to trust heavily. Buy limit makes the opportunity smaller than it first appears for this bankroll bucket.
- Trap flags:
- tax_margin_collapse: The trade survives tax, but most of the edge is still too thin to trust heavily. (Apparent margin 6, tax-adjusted 1.)
- limit_constrained: Buy limit makes the opportunity smaller than it first appears for this bankroll bucket. (Usable profit estimate 25000, threshold 80000.)
- Strengths:
- clean_margin: Net margin survives tax with enough room to still matter. (Net margin 0.35%.)
- high_flow_support: Recent flow is strong enough that the market looks genuinely active. (5m flow 77880, 1h flow 663506.)
- fresh_signal: The latest signal is fresh enough to trust more than a stale quote. (Freshness 55s.)

### 3. User interpretation
- A normal flipper would like this because the post-tax edge is still alive and the flow looks real enough to execute.
- Notes: high-volume rune control case

### 4. Evidence available now
- 5m flow: 77,880
- 1h flow: 663,506
- Gross margin: 2.10%
- Net margin: 0.35%
- Freshness: 55s
- Memory overlay:
- No memory warning matched this case yet.
- Existing rules:
- No existing rule attached yet.

### 5. Live interview prompts
- Would you actually size this after seeing the flow + tax-adjusted edge? Why or why not?
- Does TrapEdge add useful confidence here, or is this just confirming what you already knew?

### 6. Lesson
- TrapEdge is showing that it can still say yes when tax, flow, freshness, and usable profit line up well enough.
- Pattern bucket: Limit-constrained grind


## Why this pack is sellable / testable

Use this with real flippers to ask:
- Which judgments feel obviously useful?
- Which warnings feel fake-smart?
- Which items would you actually have traded differently?
- Would you pay for this warning layer before placing size?
- Would you trust the memory layer enough to keep using it repeatedly?

## Pass / fail rule

### Pass signs
- Users say multiple cases would have changed behavior
- Users say the warning layer is different from a generic tracker
- Users can point to specific flags they would rely on
- At least some users show willingness to pay for the warning layer itself

### Fail signs
- Users say it mostly confirms what they already know
- Users think the warnings feel random or fake-smart
- Users want only more charts instead of the judgment layer
- No one would pay for the warning layer itself

## One-line conclusion

> The wedge starts looking real when TrapEdge can show both tradable controls and believable trap kills from the same live capture, and real flippers say the warnings would actually change their behavior.

