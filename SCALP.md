# Range-Scalp Bot

*Updated Tue Dec 22 09:41 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95802 | 83574 | 12228 (251) | 2 | $-25692.53 | -4.3% |
| **+10¢** | 70942 | 56635 | 14307 (307) | 4 | $-24326.28 | -5.5% |
| **+15¢** | 59387 | 43997 | 15390 (391) | 4 | $-21779.01 | -5.8% |
| **+20¢** | 52806 | 36621 | 16185 (481) | 4 | $-19614.13 | -5.9% |
| **+10¢ (15¢ stop)** | 115659 | 115322 | 337 (202) | 0 | $-41770.92 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 09:39 | +5 | HYPE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-22 09:38 | +10 stop | HYPE | DOWN | 0.65 | 0.80 | 1.22 |
| 12-22 09:38 | +5 | HYPE | DOWN | 0.65 | 0.71 | 0.29 |
| 12-22 09:37 | +10 stop | NEAR | UP | 0.50 | 0.34 | -1.94 |
| 12-22 09:37 | +15 | NEAR | UP | 0.50 | open |  |
| 12-22 09:37 | +10 | NEAR | UP | 0.50 | open |  |
| 12-22 09:37 | +5 | NEAR | UP | 0.50 | 0.57 | 0.34 |
| 12-22 09:36 | +10 stop | HYPE | DOWN | 0.65 | 0.75 | 0.73 |
| 12-22 09:36 | +5 | HYPE | DOWN | 0.64 | 0.75 | 0.81 |
| 12-22 09:34 | +10 stop | HYPE | DOWN | 0.53 | 0.69 | 1.27 |
| 12-22 09:34 | +5 | HYPE | DOWN | 0.53 | 0.69 | 1.27 |
| 12-22 09:34 | +10 stop | NEAR | DOWN | 0.49 | 0.32 | -2.04 |
| 12-22 09:33 | +5 | HYPE | UP | 0.51 | 0.58 | 0.34 |
| 12-22 09:32 | +10 stop | ETH | DOWN | 0.61 | 0.71 | 0.68 |
| 12-22 09:32 | +10 stop | BTC | DOWN | 0.65 | 0.80 | 1.22 |
| 12-22 09:32 | +10 stop | XRP | DOWN | 0.65 | 0.83 | 1.54 |
| 12-22 09:32 | +20 | XRP | DOWN | 0.65 | 0.93 | 2.55 |
| 12-22 09:32 | +15 | XRP | DOWN | 0.65 | 0.83 | 1.54 |
| 12-22 09:32 | +10 | XRP | DOWN | 0.65 | 0.83 | 1.54 |
| 12-22 09:32 | +5 | XRP | DOWN | 0.65 | 0.73 | 0.50 |
| 12-22 09:32 | +10 stop | SOL | DOWN | 0.65 | 0.83 | 1.54 |
| 12-22 09:32 | +20 | SOL | DOWN | 0.65 | 0.95 | 2.82 |
| 12-22 09:32 | +15 | SOL | DOWN | 0.65 | 0.83 | 1.54 |
| 12-22 09:32 | +10 | SOL | DOWN | 0.65 | 0.83 | 1.54 |
| 12-22 09:32 | +5 | SOL | DOWN | 0.65 | 0.83 | 1.54 |
| 12-22 09:32 | +10 stop | DOGE | DOWN | 0.68 | 0.80 | 0.92 |
| 12-22 09:32 | +20 | DOGE | DOWN | 0.68 | 0.88 | 1.76 |
| 12-22 09:32 | +15 | DOGE | DOWN | 0.68 | 0.88 | 1.76 |
| 12-22 09:32 | +10 | DOGE | DOWN | 0.68 | 0.80 | 0.92 |
| 12-22 09:32 | +5 | DOGE | DOWN | 0.68 | 0.76 | 0.51 |
| 12-22 09:32 | +10 stop | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-22 09:32 | +20 | BNB | DOWN | 0.68 | 0.93 | 2.32 |
| 12-22 09:32 | +15 | BNB | DOWN | 0.68 | 0.93 | 2.32 |
| 12-22 09:32 | +10 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-22 09:32 | +5 | BNB | DOWN | 0.68 | 0.79 | 0.82 |
| 12-22 09:31 | +15 | ZEC | DOWN | 0.71 | 0.92 | 1.91 |
| 12-22 09:31 | +10 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-22 09:31 | +5 | ZEC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-22 09:31 | +5 | NEAR | UP | 0.65 | 0.80 | 1.22 |
| 12-22 09:30 | +10 stop | ETH | UP | 0.69 | 0.50 | -2.23 |
