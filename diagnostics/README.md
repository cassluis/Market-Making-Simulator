# Diagnostics

These are the tools and results used to find out why the original backtest looked profitable, and to test the fixed version.

The central tool is `backtest_replica.py`, an instrumented replica of the pre-fix `backtest.py`.
- **Exact match:** with every fix switched off, it reproduces the pre-fix `backtest.py` exactly on all 18 strategies.
- **Switchable fixes:** each fix can be turned on separately, so its effect can be measured.
- **PnL breakdown:** it splits each strategy's PnL exactly into four parts:
  - spread earned against the mid
  - inventory carry before 16:00
  - inventory carry after 16:00
  - the cost of exiting

## Scripts

| Script | What it does |
|---|---|
| `backtest_replica.py` | Replays one day through every variant in a single pass. `--cal`/`--date` pick the calibration and test days, `--original` runs `backtest.run_backtest` itself, and `--inv` adds the inventory-control variants |
| `pool_multiday_results.py` | Pools `backtest_replica.py`'s daily outputs over the 21 sessions of 2025: daily PnL t-stats, and per-fill markouts with day-clustered SEs |
| `pool_inventory_sweep.py` | Does the same for the `--inv` inventory-control sweep |
| `mirror_test.py` | Mirror test: reflects the tape (p → C − p, bid ↔ ask) and checks that the simulator's output flips exactly |
| `bid_ask_asymmetry.py` | Simulator-free check of how often the tape reaches the bid level versus the ask level |
| `microprice_forecast_horizons.py` | Out-of-sample forecasting study of mid vs weighted mid vs micro-price, using the corrected estimator |
| `backtest_stats.py` | Per-strategy statistics from `backtest.py`'s `backtest_daily_results.csv` |
| `plot_inventory.py` | Charts of price against each strategy's inventory through one day |

The `backtest_replica.py` variants:

| Config | Fix |
|---|---|
| `base` | `backtest.py` as written before the fixes |
| `a` | traded volume is removed from the queue once (on the cancel/modify), not twice |
| `b` | an order ahead that grows loses priority; the queue can't go negative |
| `c` | quotes stop and inventory is flattened at the last regular-hours sample |
| `d` | the micro-price uses a correctly shaped estimator |
| `e` | the micro-price is applied causally (calibration-day buckets, no future-move filter) |
| `f` | a quote that crosses the market fills as a taker |
| `all` | all of the above |

## Write-ups

| Note | Question |
|---|---|
| [`multiday-sweep-results.md`](notes/multiday-sweep-results.md) | Once the bugs are fixed, does any fair value have an edge over 21 sessions? |
| [`long-bias-diagnosis.md`](notes/long-bias-diagnosis.md) | Why does every strategy end the day long, and is it a simulator bug? |
| [`inventory-control-sweep.md`](notes/inventory-control-sweep.md) | Does working A-S inventory control rescue the strategy? |
| [`microprice-forecast-horizons.md`](notes/microprice-forecast-horizons.md) | Does a correctly estimated micro-price forecast better than the mid or the weighted mid? |

## Outputs

`output/` holds the per-day summaries (`summary_<date>.csv`, `inventory_summary_<date>.csv`) and the pooled tables and charts behind the write-ups.

The per-fill (`fills_*.parquet`) and per-sample (`paths_*.npz`) files aren't committed because they're large. Re-running the scripts regenerates them.

The scripts read the data from `ROOT = '/Volumes/T9/Market_making'`, so change this to match your setup. All PnL is in ES index points; multiply by $50 for dollars.
