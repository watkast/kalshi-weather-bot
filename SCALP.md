# Range-Scalp Bot

*Updated Fri Dec 25 12:00 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100055 | 87287 | 12768 (262) | 1 | $-26856.70 | -4.3% |
| **+10¢** | 74028 | 59078 | 14950 (319) | 1 | $-25541.77 | -5.5% |
| **+15¢** | 61945 | 45880 | 16065 (402) | 1 | $-22818.35 | -5.9% |
| **+20¢** | 55097 | 38194 | 16903 (498) | 1 | $-20564.84 | -6.0% |
| **+10¢ (15¢ stop)** | 120517 | 120162 | 355 (212) | 1 | $-43157.15 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 12:00 | +10 stop | DOGE | UP | 0.62 | open |  |
| 12-25 12:00 | +20 | DOGE | UP | 0.63 | open |  |
| 12-25 12:00 | +15 | DOGE | UP | 0.63 | open |  |
| 12-25 12:00 | +10 | DOGE | UP | 0.63 | open |  |
| 12-25 12:00 | +5 | DOGE | UP | 0.64 | open |  |
| 12-25 11:57 | +10 stop | HYPE | UP | 0.36 | 0.67 | 2.79 |
| 12-25 11:57 | +20 | HYPE | UP | 0.36 | 0.67 | 2.79 |
| 12-25 11:57 | +15 | HYPE | UP | 0.35 | 0.67 | 2.89 |
| 12-25 11:57 | +10 | HYPE | UP | 0.35 | 0.67 | 2.89 |
| 12-25 11:57 | +5 | HYPE | UP | 0.35 | 0.67 | 2.88 |
| 12-25 11:55 | +5 | ETH | DOWN | 0.60 | yes | -6.17 |
| 12-25 11:55 | +10 stop | ETH | DOWN | 0.58 | 0.41 | -2.05 |
| 12-25 11:54 | +10 stop | ETH | DOWN | 0.60 | 0.45 | -1.85 |
| 12-25 11:54 | +10 | ETH | DOWN | 0.60 | yes | -6.17 |
| 12-25 11:54 | +5 | ETH | DOWN | 0.60 | 0.66 | 0.27 |
| 12-25 11:53 | +5 | HYPE | DOWN | 0.57 | 0.75 | 1.48 |
| 12-25 11:53 | +10 stop | ETH | UP | 0.47 | 0.58 | 0.74 |
| 12-25 11:53 | +20 | ETH | UP | 0.47 | 0.76 | 2.59 |
| 12-25 11:53 | +15 | ETH | UP | 0.47 | 0.76 | 2.59 |
| 12-25 11:53 | +10 | ETH | UP | 0.47 | 0.58 | 0.74 |
| 12-25 11:53 | +5 | ETH | UP | 0.47 | 0.58 | 0.74 |
| 12-25 11:53 | +10 stop | SOL | UP | 0.64 | 0.49 | -1.85 |
| 12-25 11:53 | +10 stop | BTC | UP | 0.63 | 0.80 | 1.41 |
| 12-25 11:53 | +10 stop | HYPE | DOWN | 0.58 | 0.75 | 1.38 |
| 12-25 11:53 | +10 | HYPE | DOWN | 0.58 | 0.75 | 1.38 |
| 12-25 11:53 | +5 | HYPE | DOWN | 0.58 | 0.66 | 0.46 |
| 12-25 11:52 | +10 stop | SOL | UP | 0.48 | 0.65 | 1.36 |
| 12-25 11:52 | +10 | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-25 11:52 | +5 | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-25 11:52 | +10 stop | DOGE | DOWN | 0.68 | 0.31 | -4.01 |
| 12-25 11:52 | +20 | DOGE | DOWN | 0.68 | yes | -6.96 |
| 12-25 11:52 | +15 | DOGE | DOWN | 0.68 | yes | -6.96 |
| 12-25 11:52 | +10 | DOGE | DOWN | 0.68 | yes | -6.96 |
| 12-25 11:52 | +5 | DOGE | DOWN | 0.68 | 0.75 | 0.40 |
| 12-25 11:51 | +5 | BTC | DOWN | 0.54 | yes | -5.58 |
| 12-25 11:51 | +10 stop | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-25 11:51 | +5 | ZEC | UP | 0.65 | 0.71 | 0.29 |
| 12-25 11:51 | +5 | BTC | DOWN | 0.59 | 0.64 | 0.16 |
| 12-25 11:50 | +10 stop | BTC | DOWN | 0.63 | 0.45 | -2.15 |
| 12-25 11:50 | +20 | BTC | DOWN | 0.63 | yes | -6.47 |
