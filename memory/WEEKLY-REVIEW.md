# Weekly Review

Friday reviews appended here.
Template for each entry:

## Week ending YYYY-MM-DD

### Stats
| Metric | Value |
|--------|-------|
| Starting portfolio | $X |
| Ending portfolio | $X |
| Week return | ±$X (±X%) |
| S&P 500 week | ±X% |
| Bot vs S&P | ±X% |
| Trades | N (W:X / L:Y / open:Z) |
| Win rate | X% |
| Best trade | SYM +X% |
| Worst trade | SYM -X% |
| Profit factor | X.XX |

### Closed Trades
| Ticker | Entry | Exit | P&L | Notes |

### Open Positions at Week End
| Ticker | Entry | Close | Unrealized | Stop |

### What Worked
- ...

### What Didn't Work
- ...

### Key Lessons
- ...

### Adjustments for Next Week
- ...

### Proposed Strategy Changes
(Optional — see TRADING-STRATEGY.md "Enforcement note". Propose changes
here for human review; do not edit TRADING-STRATEGY.md directly.)

### Overall Grade: X

> **[Imported (week ending 2026-10-30) from the parallel Grantham-framed `claude/memory` branch to close the gap left when this repo's logs stopped at 10-27. These entries were authored under the superseded **Grantham-universe** rulebook — remarks such as "non-compliant universe / human review pending" and the "10% trail" rule reflect that OLD framing, not the free-form $80k strategy. The account activity (trades, stop-out fills, EOD snapshots, prices) is the real live-account record.]**

## Week ending 2027-01-01

### Stats
| Metric | Value |
|--------|-------|
| Starting portfolio | $53,663.04 (Dec 24/25 close; Dec 28 open) |
| Ending portfolio | $53,348.76 (live acct; Jan 1 market closed, holiday) |
| Week return | -$314.28 (-0.59%); phase -$1,659.26 (-3.02% vs $55,008.02) |
| S&P 500 week | -2.22% (close 7,265.61 on Dec 31; 4 straight down days, oil/Iran tensions) |
| Bot vs S&P | +1.6% (outperformed on cash) |
| Trades | 0 buys, 0 exits (W:0 / L:0 / open:7 lines) |
| Win rate | n/a (no closed trades) |
| Best trade | BRK.B +0.8% open |
| Worst trade | VOO -1.2% open (XLV -1.1%, VTV -0.9%) |
| Profit factor | n/a (no closed trades) |

### Closed Trades
| Ticker | Entry | Exit | P&L | Notes |
|---|---|---|---|---|
| none | | | | No exits; no stops hit |

### Open Positions at Week End
| Ticker | Entry | Close | Unrealized | Stop |
|---|---|---|---|---|
| XLV 56 | $181.73 | $179.66 | -$115.80 (-1.1%) | $173.48 x4 / $170.18 |
| BRK.B 15 | $582.10 | $587.01 | +$73.58 (+0.8%) | $551.42 (7% trail) |
| VTV 31 | $221.50 | $219.47 | -$62.81 (-0.9%) | $211.04 x3 |
| VOO 5 | $673.06 | $665.01 | -$40.24 (-1.2%) | $633.17 |
| REZ 1 | $94.98 | $95.17 | +$0.19 (+0.2%) | $94.15 (~1% away) |
| SGOV 20 | $100.49 | $100.46 | -$0.60 | $95.68 |
| COWZ 0.03 | $69.69 | $67.38 | -$0.07 | none (remnant) |
Cash $22,247.64 (41.7%); ~58% deployed vs 75-90% target.

### What Worked
- Zero stop-outs; all whole-share positions carry live 7% trail GTCs.
- Cash buffer + defensive tilt cushioned a -2.22% S&P week (+1.6 pt relative).
- No churn: 0/8 weekly buys used; no bad entries into the selloff.
- BRK.B (kept by human) held up best of book.

### What Didn't Work
- Absolute return still negative; phase -3.02%, far from +10% goal.
- 8th straight week under target deployment (~58%); only "wins" relative by being underinvested.
- Tranche-2 (VOO/QUAL) Dec 28 plan not executed; no research entries logged this week.
- Defensive sleeve (XLV 19%, VTV) drifted down with the tape, offered little protection.
- COWZ remnant still open; REZ ~1% above its stop.

### Key Lessons
- Cash drag cost in up weeks, helped in this down week; it's not a strategy.
- Planned entries need dated execution, not open-ended conditions.
- Illiquid 1-share positions make stops nearly meaningless (REZ).

### Adjustments for Next Week
- Mon Jan 4: pre-market research must log thesis; decide tranche-2 only if VIX gate and tape allow.
- Close COWZ remnant via wrapper `close`.
- Review REZ: let stop work or close; do not lower stop.
- Keep no re-buys of XLU/XLP/SCHD (sector rule).
- Look for momentum leaders (energy led this week) per sector-momentum rule.

### Proposed Strategy Changes
- Carry-over (7th week): dated deployment floor (e.g., <60% deployed by Wed and VIX<25 -> add 1/3 of cash in broad-quality ETFs). Human decision.
- Carry-over: close sub-1-share remnants within 1 session.
- Carry-over: verify every order originates from wrapper.

### Overall Grade: C
(-0.59% vs S&P -2.22%: beat benchmark, no stops, but negative, 42% cash, no research/trades executed.)
