# Range-Scalp Bot

*Updated Thu Dec 31 11:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108093 | 94300 | 13793 (284) | 2 | $-29070.39 | -4.3% |
| **+10¢** | 79907 | 63738 | 16169 (354) | 2 | $-27709.46 | -5.5% |
| **+15¢** | 66821 | 49439 | 17382 (446) | 2 | $-24865.46 | -5.9% |
| **+20¢** | 59461 | 41179 | 18282 (548) | 2 | $-22371.26 | -6.0% |
| **+10¢ (15¢ stop)** | 129945 | 129555 | 390 (235) | 2 | $-45911.51 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 11:40 | +10 stop | HYPE | UP | 0.70 | open |  |
| 12-31 11:40 | +20 | HYPE | UP | 0.68 | open |  |
| 12-31 11:40 | +15 | HYPE | UP | 0.68 | open |  |
| 12-31 11:40 | +5 | HYPE | UP | 0.68 | open |  |
| 12-31 11:38 | +10 | HYPE | UP | 0.70 | open |  |
| 12-31 11:38 | +5 | HYPE | UP | 0.70 | 0.76 | 0.32 |
| 12-31 11:38 | +10 stop | NEAR | DOWN | 0.60 | open |  |
| 12-31 11:37 | +5 | HYPE | UP | 0.58 | 0.64 | 0.25 |
| 12-31 11:37 | +10 stop | HYPE | UP | 0.65 | 0.76 | 0.81 |
| 12-31 11:37 | +10 stop | ZEC | UP | 0.60 | 0.19 | -4.38 |
| 12-31 11:35 | +10 stop | ZEC | DOWN | 0.66 | 0.48 | -2.14 |
| 12-31 11:35 | +15 | ZEC | DOWN | 0.66 | 0.85 | 1.65 |
| 12-31 11:35 | +10 | ZEC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-31 11:35 | +5 | ZEC | DOWN | 0.66 | 0.80 | 1.12 |
| 12-31 11:35 | +10 stop | NEAR | DOWN | 0.69 | 0.54 | -1.83 |
| 12-31 11:35 | +15 | NEAR | DOWN | 0.69 | open |  |
| 12-31 11:35 | +10 | NEAR | DOWN | 0.69 | open |  |
| 12-31 11:34 | +5 | ZEC | DOWN | 0.67 | 0.73 | 0.30 |
| 12-31 11:33 | +10 stop | HYPE | DOWN | 0.67 | 0.47 | -2.34 |
| 12-31 11:33 | +5 | NEAR | DOWN | 0.71 | open |  |
| 12-31 11:32 | +10 stop | BNB | UP | 0.70 | 0.88 | 1.57 |
| 12-31 11:32 | +20 | BNB | UP | 0.70 | 0.92 | 1.94 |
| 12-31 11:32 | +15 | BNB | UP | 0.70 | 0.88 | 1.57 |
| 12-31 11:32 | +10 | BNB | UP | 0.70 | 0.88 | 1.57 |
| 12-31 11:32 | +5 | BNB | UP | 0.70 | 0.76 | 0.32 |
| 12-31 11:32 | +10 stop | ETH | UP | 0.61 | 0.71 | 0.68 |
| 12-31 11:32 | +20 | ETH | UP | 0.62 | 0.82 | 1.72 |
| 12-31 11:32 | +15 | ETH | UP | 0.62 | 0.81 | 1.62 |
| 12-31 11:32 | +10 | ETH | UP | 0.63 | 0.81 | 1.52 |
| 12-31 11:32 | +5 | ETH | UP | 0.63 | 0.71 | 0.48 |
| 12-31 11:31 | +10 stop | HYPE | UP | 0.55 | 0.39 | -1.94 |
| 12-31 11:31 | +20 | HYPE | UP | 0.55 | 0.76 | 1.79 |
| 12-31 11:31 | +15 | HYPE | UP | 0.57 | 0.76 | 1.59 |
| 12-31 11:31 | +10 | HYPE | UP | 0.57 | 0.68 | 0.76 |
| 12-31 11:31 | +5 | HYPE | UP | 0.57 | 0.62 | 0.15 |
| 12-31 11:31 | +10 stop | BTC | UP | 0.67 | 0.77 | 0.71 |
| 12-31 11:31 | +20 | BTC | UP | 0.67 | 0.87 | 1.76 |
| 12-31 11:31 | +15 | BTC | UP | 0.68 | 0.87 | 1.66 |
| 12-31 11:31 | +10 | BTC | UP | 0.68 | 0.81 | 1.03 |
| 12-31 11:31 | +5 | BTC | UP | 0.68 | 0.74 | 0.30 |
