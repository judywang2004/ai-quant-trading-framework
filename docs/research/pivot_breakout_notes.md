# EUR/USD Pivot Breakout: research notes

Script: `pine/research/eurusd_m15_pivot_breakout.pine` (Forex Research Track,
separate from the MVP). Strategy Tester results are a sanity check only, not
evidence of profitability (D08/D11).

## 2026-11-13: v0.16 swing stop, v0.17 tooltip times

Chart: FX_IDC:EURUSD 15m, Dec 31 2025 to Nov 2026, user settings (EMA 20/50,
pivot 5, CHoCH exit, trend filter on).

### Problem: tight ATR stops in quiet sessions

The +31000 and +36000 longs (Mon 11/9 20:30 and Tue 11/10 00:00, New York
time) broke the 1.1225 high correctly; price later reached 1.1250. Both were
stopped within 30 minutes. In the quiet Asian session 1.5 x ATR was only 6-7
pips, so normal noise hit the stop. The large sizes were a symptom: fixed
0.25% risk divided by a tiny stop gives a big position.

### v0.16: stop beyond the swing (trading logic)

- Stop mode SWING (default): long stop below the lowest low of the last 10
  bars (signal bar included) minus 0.2 x ATR; short is the mirror.
- Stop mode ATR keeps the old 1.5 x ATR stop.
- New inputs added last, so saved chart inputs keep their positions.

| | v0.15 (ATR stop) | v0.16 (swing stop) |
|---|---|---|
| Net profit | -$1,556 | -$540 |
| Profit factor | 0.79 | 0.82 |
| Trades | 405 | 212 |
| Win rate | 19.8% | 29.7% |
| Max drawdown | n/a | $693 (6.9%) |

Fewer trades because wider stops keep positions open longer, and breakouts
during an open position are skipped (one position at a time).

The Mon 11/9 20:30 long became +21000 (stop about 11 pips, still about $24
risk). It reached +2.2R (1.1251 at Tue 03:45) and then fell back to its stop
(-1.1R at Tue 06:45): no confirmed swing low formed, so the CHoCH exit never
fired. The next weak spot is the exit.

### Open question: protecting open profit

Not decided; the user is thinking about it.

- **Breakeven** (already in the code, input "Move stop to breakeven at +R",
  default off): moves only the stop to entry + 1 pip once the trade reaches
  +X R. It does not cap profit; the CHoCH exit still runs. Cost: trades that
  dip back to entry and then continue are closed at about 0R. Gain: trades
  like the Mon 20:30 long end near 0R instead of -1.1R. The user's concern:
  in a long uptrend it could cut the trend profit. A later trigger (+2R or
  +3R) gives pullbacks more room. Testing it is a settings change only.
- **Swing trailing stop** (not built): move the stop under each new
  confirmed swing low (long) / above each swing high (short). The stop
  follows the structure, so a steady trend keeps running while a deep
  giveback is limited.
- **No change**: accept the giveback as the cost of catching the +5R to
  +10R CHoCH winners.

Judge any of these on the full history, not on one trade.

### Why the Tue 11/10 07:30 short was rejected

- The 07:30 bar closed at 1.12141, below the 1.12156 swing low (Mon 19:30):
  a short breakout.
- Trend filter: EMA20 1.12232 was still 0.1 pip above EMA50 1.12231, so the
  short was rejected. EMA20 crossed below on the next bar (07:45).
- No entry at 07:45, 08:00 or 08:15: each swing level can trigger only once,
  and the rejected break used it up. No new swing low could be confirmed
  (it needs 5 higher lows on each side) because every bar made a lower low.
  The next support (1.11454) was confirmed only at 12:45.
- Result: the 08:30 drop of about 34 pips was missed by one bar.
- Idea, not built: if a breakout is rejected only by trend, keep it eligible
  for 1-3 bars and enter if the trend turns while price is still beyond the
  level. Shadow stats say trend-rejected breakouts lose overall (-53R), so
  this needs a full-history test.

### The cross showed 18:30 (v0.17, display only)

The grey cross sat on the correct 07:30 bar, but its tooltip had no signal
time. Its only time was the shadow trade's exit, printed as that bar's CLOSE
time: the shadow exited on the 18:15 bar, which closes at 18:30. Entry
tooltips also showed the signal bar's close time (07:30 for the 07:15 bar).

v0.17 shows every tooltip time as the chart's bar time and labels it:
"signal bar 07:30" and "shadow exit bar 18:15". Trades unchanged (same
-$540, PF 0.82, 212 trades).

### Next candidates (one change per version)

1. Profit protection: breakeven at a later R, or a swing trailing stop.
2. Late entry after a trend-only rejection.
3. Session filter (London/New York hours).
4. Retest entry.
