# crypto-momentum-reversion

**Project dates:** August to December 2026 (the forward test is still running). First published here on 9 October 2026 as a single snapshot, so the commit history does not show the working period.

A research project that tests one specific market-microstructure edge end to end:
**thin-liquidity crypto perpetuals that pump violently tend to mean-revert, so
short the exhaustion and scale out of the drop.** It goes from a hypothesis, to a
backtest with realistic slippage, to **three parallel live paper-traders** that
forward-test the edge (and a filtered variant of it) against real-time exchange
data.

The headline result is deliberately an honest one, not a cherry-picked equity
curve — see [Results](#results). The point of the project is the *method*:
how you decide whether a pattern is a tradeable edge or a hindsight artifact.

*Why I built this: I kept noticing low-float perps round-tripping their pumps and
wanted to know whether that was a real, tradeable edge or just hindsight — and to
practice evaluating it the way a desk would: slippage-honest, forward-tested on
live data, and with its limitations written down before a dollar is at risk.*

> **Not financial advice. Paper trading only.** Every fill in this repo is
> simulated against live public market data. No real orders are placed and no
> API keys are required.

---

## The thesis

Low-float perps that go parabolic (a crowd piling into a narrative) routinely
round-trip the move once the marginal buyer is exhausted. The trade:

- **Entry (short):** a coin whose price rose **≥ 30% within the last 4 hours** — a
  *fast* parabolic move, not a slow grind. (In the backtest the 4h window beat a
  6h window on return, slippage cushion and breadth — chosen in-sample; see
  [limitations](#honest-limitations).)
- **Exit (scale-out in thirds):** bank ⅓ once price falls **10%**, another ⅓ at
  **25%**, and trail the final ⅓ with a **5% stop off the low**. Hard stop at
  **+30%** adverse (the short going against you), and a **12h** max hold.
- **Sizing:** 5% of equity per position, up to 5 concurrent, 2h per-symbol
  cooldown.

This is explicitly a **greater-fool / short-volatility** trade: a high win-rate
with a fat left tail. The exit ladder matters more than the entry.

---

## What's in here

| File | Role |
|------|------|
| `paper_short.py` | **The strategy.** Live paper-trader on the Hyperliquid perp universe + single source of truth for all parameters, the volume-scaled slippage model, and the scale-out exit logic. |
| `paper_short_mv.py` | Same strategy, **multi-venue** (Binance + Bybit thin-tail universe) — tests whether the edge ports off Hyperliquid. |
| `paper_short_vn.py` | Same strategy, **vol-normalized entry filter** (only take pumps ≥ 4σ of the coin's own trailing 4h-return volatility) — a **filtered variant** to see if a "smarter" entry gate helps. |
| `paper_trade.py` | Shared Hyperliquid helpers (`_post` / `_market` / `_atr_pct`) and the original long-only paper-trader these were factored out of. |
| `tick_once*.py` | Thin one-shot runners for each trader, meant to be driven by a scheduler (cron / Task Scheduler) every ~2 min. |
| `hl_scan.py` | Standalone Hyperliquid scanner: new listings, funding extremes, volume/OI surges. How candidates are found. |
| `hl_backtest.py` / `hl_backtest_short.py` | The backtest of the short edge across the listed HL universe, with realistic slippage and scale-out replay. |
| `results/` | Committed snapshots of the three live ledgers (closed trades + equity). The numbers in [Results](#results) come straight from these. |

Everything is **pure Python standard library** (`urllib`, `json`, `statistics`) —
no `pip install`, no third-party dependencies, no exchange keys.

---

## How the edge was pressure-tested

The design choices here are the actual content of the project:

- **Whole universe, not hand-picked coins.** The backtest replays every currently
  listed Hyperliquid perp that would have triggered the signal (179 of 232 had
  enough history), not the handful that happened to work. It does *not* include
  coins delisted before the run, so it is not survivorship-free — see
  [limitations](#honest-limitations).
- **Realistic, size-aware slippage.** Fills model a volume-scaled slippage curve
  (0.05% on liquid names up to a **5% cap** on the thinnest), plus taker fees and
  an **extra 1.5% adverse slip on stop-outs** — because the "burst" on a low-cap
  short is often a single candle with no exit liquidity. Honest slippage is what
  separates a backtest edge from a real one.
- **Forward test, live.** The parameters (the 4h window, the exit ladder) were
  chosen by grid search on the same ~90 days of history, so the backtest is
  in-sample. The real check is out-of-time: three variants run against live marks
  and log every trade to an append-only ledger.
- **A filtered variant.** `paper_short_vn` adds a volatility-normalized entry gate
  on top of the identical HL strategy, to see whether the extra filter earns its
  complexity. It is not a clean A/B: on the 8 signals both traders saw together
  the filter skipped none, and the unfiltered HL trader stopped on 30 Sep, so
  the two never overlap after that.

---

## Results

Forward test, three accounts, $10,000 start each, up to **1 December 2026**.
Equity = $10,000 + cumulative realized P&L; every figure below is reproducible from
the committed ledgers in `results/`. The HL plain trader ran 31 Aug – 30 Sep; the
other two are still running.

![Forward-test equity by closed trade](results/equity_curve.png)

| Account | Universe | Return | Trades | Win rate | Realized P&L | Mean / SD per trade | t-stat | Worst trade |
|---------|----------|--------|--------|----------|--------------|---------------------|--------|-------------|
| **HL plain** | Hyperliquid | **−0.47%** | 30 | 63% | −$46.81 | −$1.56 / $86.59 | −0.10 | SAGA −43% |
| **MV** | Binance + Bybit | **+1.05%** | 23 | 57% | +$105.02 | +$4.57 / $97.37 | +0.22 | RARE −36% |
| **VN** (z ≥ 4σ) | Hyperliquid | **+3.79%** | 29 | 72% | +$378.58 | +$13.05 / $90.16 | +0.78 | SAGA −44% |

**What this says — honestly:**

1. **No account's mean is distinguishable from zero.** With 23–30 trades and a
   per-trade standard deviation of ~$90, every t-stat is below 1. A win rate of
   57–72% alongside a near-zero mean is the signature of a negatively skewed
   trade: many small wins, paid for by occasional **−36% to −44%** stop-outs.
2. **The filtered variant's lead is not evidence for the filter.** VN is ahead,
   but over the period both ran it took every trade HL took, and its later gains
   came after HL had stopped. Nothing here isolates the filter's effect.
3. **The tail is the whole game.** In each account the worst trade dwarfs the
   typical winner. Any real deployment would live or die on tail-risk management,
   not entry timing.

A forward test that comes back honest and inconclusive is a *feature* of this
repo. The deliverable is a disciplined research loop, not a get-rich curve.

---

## Run it

No keys, no setup beyond Python 3.10+.

```bash
# scan the Hyperliquid universe for candidates right now
python hl_scan.py

# run one paper-trading tick for each variant (fetches live marks, logs fills)
python tick_once.py        # HL plain
python tick_once_mv.py     # Binance + Bybit
python tick_once_vn.py     # vol-normalized variant

# replay the backtest over the HL perp universe (fetches candles on first run,
# then caches locally; append 'cachedonly' to skip the network)
python hl_backtest_short.py
```

To forward-test continuously, schedule the `tick_once*.py` runners every ~2
minutes (cron on Linux/macOS, Task Scheduler on Windows). Each writes its own
append-only `*_state.json` ledger next to the script.

---

## Honest limitations

- **Paper only.** Simulated fills can't capture real exchange latency, partial
  fills, funding payments, or getting liquidated into a wick. Live P&L would be
  worse than paper P&L, not better.
- **Small sample.** Tens of trades per account is enough to see the risk *shape*
  but not to claim statistical significance on the mean return.
- **Survivorship and look-ahead in the backtest.** The universe is today's listed
  perps (delisted coins are missing), and the liquidity tiers and volume-scaled
  slippage use *current* 24h volume for all history. Stops and targets are checked
  on hourly closes.
- **No held-out test.** Thresholds and exits were picked by grid search on the
  same ~90 days they were scored on; only the live forward test is out-of-sample.
- **Short side is structurally hostile.** Borrow/funding, squeeze risk, and the
  "no exit liquidity" burst all cut against a short. The strategy is only as good
  as its stop discipline.
- **This is a study, not a product.** It exists to demonstrate how I evaluate a
  trading idea end to end — hypothesis → backtest with honest costs → live
  forward test → kill-or-keep decision.

## Author

**Danny Lin** — [github.com/dannylin314](https://github.com/dannylin314) · dannylin314@hotmail.com

## License

MIT — see [LICENSE](LICENSE).
