# crypto-momentum-reversion

Project dates: August to December 2026 (the forward test is still running). It was first published here on 9 October 2026 as a single snapshot, so the commit history does not show the working period.

A research project that tests one trading idea from start to finish: thinly traded
crypto perpetuals that rise very fast tend to fall back, so short them after the rise and
close the position in stages as the price drops. The project takes the idea from a
hypothesis, to a backtest with realistic slippage, to three paper traders that test it
(and a filtered variant) on live exchange data.

The result is inconclusive, and the [Results](#results) section says so. What the project
is meant to show is the method: how to decide whether a pattern can be traded or only
looks good in hindsight.

I built it because I kept seeing low-float perpetuals give back their gains, and I wanted
to know whether that could be traded. I also wanted practice at testing an idea properly:
with realistic costs, on live data, and with the limitations written down before any money
is at risk.

> Not financial advice. Paper trading only. Every fill in this repo is
> simulated against live public market data. No real orders are placed and no
> API keys are required.

## The thesis

Low-float perpetuals that rise very fast, usually when a crowd piles into a story, often
give the move back once the buying runs out. The trade:

- Entry (short): a coin whose price rose ≥ 30% within the last 4 hours. The rise has to
  be fast; a slow climb does not qualify. (In the backtest the 4h window beat a 6h window
  on return, slippage cushion and breadth. That choice was made in-sample; see
  [limitations](#limitations).)
- Exit (in thirds): close ⅓ once price falls 10%, another ⅓ at 25%, and trail
  the final ⅓ with a 5% stop off the low. Hard stop at +30% against the position,
  and a 12h maximum hold.
- Sizing: 5% of equity per position, up to 5 at once, with a 2h cooldown per symbol.

This is a short-volatility trade: it wins often and occasionally loses a lot. The exit
rules matter more than the entry.

## What's in here

| File | Role |
|------|------|
| `paper_short.py` | The strategy. A live paper trader on the Hyperliquid perpetuals. It also holds all the parameters, the volume-scaled slippage model and the exit logic. |
| `paper_short_mv.py` | The same strategy on thinly traded Binance and Bybit perpetuals, to test whether the result holds on other exchanges. |
| `paper_short_vn.py` | The same strategy with an entry filter normalised by volatility: it only takes rises of at least 4σ of the coin's own trailing 4h-return volatility. |
| `paper_trade.py` | Shared Hyperliquid helpers (`_post` / `_market` / `_atr_pct`) and the original long-only paper-trader these were factored out of. |
| `tick_once*.py` | One-shot runners for each trader, to be called by a scheduler (cron or Task Scheduler) about every 2 minutes. |
| `hl_scan.py` | A Hyperliquid scanner for new listings, funding extremes and surges in volume or open interest. This is how candidates are found. |
| `hl_backtest.py` / `hl_backtest_short.py` | The backtest across the listed Hyperliquid perpetuals, with realistic slippage and the staged exit. |
| `results/` | Committed snapshots of the three live ledgers (closed trades + equity). The numbers in [Results](#results) come from these. |

Everything uses the Python standard library only (`urllib`, `json`, `statistics`). There is
nothing to install and no exchange keys are needed.

## How the idea was tested

The backtest covers the whole universe, with no hand-picked coins. It replays every
currently listed Hyperliquid perpetual that would have triggered the signal (179 of 232
had enough history). It does not include coins delisted before the run, so it is not free
of survivorship bias; see [limitations](#limitations).

Slippage depends on size. Fills use a slippage curve scaled by volume (0.05% on liquid
names, up to a 5% cap on the thinnest), plus taker fees and an extra 1.5% on stop-outs,
because the reversal on a small coin is often a single candle with no liquidity to exit
into.

The parameters (the 4h window and the exit rules) were chosen by grid search on the same
~90 days of history, so the backtest is in-sample. The real check is the live forward
test: three variants run on live prices and log every trade to an append-only ledger.

One of the three is a filtered variant. `paper_short_vn` adds an entry filter normalised
by volatility on top of the same Hyperliquid strategy, to see whether the filter is worth
its complexity. It is not a clean comparison: on the 8 signals both traders saw together
the filter skipped none, and the unfiltered trader stopped on 30 Sep, so the two never
overlap after that.

## Results

Forward test, three accounts, $10,000 start each, up to 1 December 2026.
Equity = $10,000 + cumulative realized P&L; every figure below is reproducible from
the committed ledgers in `results/`. The HL plain trader ran 31 Aug to 30 Sep; the
other two are still running.

![Forward-test equity by closed trade](results/equity_curve.png)

| Account | Universe | Return | Trades | Win rate | Realized P&L | Mean / SD per trade | t-stat | Worst trade |
|---------|----------|--------|--------|----------|--------------|---------------------|--------|-------------|
| HL plain | Hyperliquid | −0.47% | 30 | 63% | −$46.81 | −$1.56 / $86.59 | −0.10 | SAGA −43% |
| MV | Binance + Bybit | +1.05% | 23 | 57% | +$105.02 | +$4.57 / $97.37 | +0.22 | RARE −36% |
| VN (z ≥ 4σ) | Hyperliquid | +3.79% | 29 | 72% | +$378.58 | +$13.05 / $90.16 | +0.78 | SAGA −44% |

What this shows:

1. No account's mean can be distinguished from zero. With 23 to 30 trades and a standard
   deviation of about $90 per trade, every t-statistic is below 1. A win rate of 57 to 72%
   with a mean near zero is what a negatively skewed trade looks like: many small wins,
   paid for by occasional stop-outs of −36% to −44%.
2. The filtered variant's lead is not evidence for the filter. VN is ahead, but while
   both ran it took every trade HL took, and its later gains came after HL had stopped.
   Nothing here isolates the filter's effect.
3. The losses decide the outcome. In each account the worst trade is far larger than
   a typical win. A real deployment would depend on managing those losses, not on entry
   timing.

The forward test is inconclusive.

## Run it

It needs no keys and no setup beyond Python 3.10+.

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

## Limitations

- Paper only. Simulated fills cannot capture exchange latency, partial fills, funding
  payments or liquidation on a price spike. Live results would be worse than these.
- Small sample. Tens of trades per account show the shape of the risk but cannot
  establish that the mean return differs from zero.
- Survivorship and look-ahead in the backtest. The universe is today's listed
  perpetuals (delisted coins are missing), and the liquidity tiers and slippage use
  *current* 24h volume for all history. Stops and targets are checked on hourly closes.
- No held-out test. Thresholds and exits were picked by grid search on the same ~90
  days they were scored on. Only the live forward test is out-of-sample.
- Shorting has costs of its own. Funding payments, squeeze risk and the lack of exit
  liquidity all work against a short. The strategy is only as good as its stops.
- This is a study, not a product. It shows how I evaluate a trading idea: hypothesis,
  backtest with realistic costs, live forward test, then a decision to keep or drop it.

## Author

Danny Lin, [github.com/dannylin314](https://github.com/dannylin314) · dannylin314@hotmail.com

## License

MIT; see [LICENSE](LICENSE).
