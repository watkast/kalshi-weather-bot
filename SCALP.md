# Range-Scalp Bot

*Updated Thu Dec 31 14:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108298 | 94488 | 13810 (284) | 4 | $-29055.31 | -4.3% |
| **+10¢** | 80052 | 63861 | 16191 (354) | 7 | $-27706.01 | -5.5% |
| **+15¢** | 66942 | 49538 | 17404 (446) | 7 | $-24847.68 | -5.9% |
| **+20¢** | 59561 | 41257 | 18304 (548) | 6 | $-22341.97 | -6.0% |
| **+10¢ (15¢ stop)** | 130178 | 129788 | 390 (235) | 1 | $-45981.81 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 14:13 | +5 | BNB | UP | 0.56 | 0.67 | 0.76 |
| 12-31 14:13 | +10 stop | BNB | UP | 0.67 | open |  |
| 12-31 14:13 | +5 | BNB | UP | 0.59 | 0.67 | 0.47 |
| 12-31 14:11 | +10 stop | BNB | DOWN | 0.56 | 0.69 | 0.97 |
| 12-31 14:11 | +5 | ZEC | UP | 0.68 | 0.78 | 0.71 |
| 12-31 14:10 | +10 stop | BTC | UP | 0.70 | 0.82 | 0.94 |
| 12-31 14:10 | +20 | BTC | UP | 0.70 | 0.91 | 1.91 |
| 12-31 14:10 | +15 | BTC | UP | 0.70 | 0.85 | 1.26 |
| 12-31 14:10 | +10 | BTC | UP | 0.70 | 0.82 | 0.94 |
| 12-31 14:10 | +5 | BTC | UP | 0.70 | 0.82 | 0.94 |
| 12-31 14:10 | +10 stop | ZEC | UP | 0.56 | 0.67 | 0.76 |
| 12-31 14:10 | +10 | ZEC | UP | 0.58 | 0.78 | 1.68 |
| 12-31 14:10 | +5 | ZEC | UP | 0.58 | 0.65 | 0.35 |
| 12-31 14:09 | +10 stop | HYPE | DOWN | 0.55 | 0.30 | -2.83 |
| 12-31 14:09 | +10 | HYPE | DOWN | 0.55 | open |  |
| 12-31 14:09 | +5 | HYPE | DOWN | 0.55 | open |  |
| 12-31 14:09 | +10 stop | ZEC | UP | 0.69 | 0.80 | 0.83 |
| 12-31 14:09 | +10 stop | SOL | DOWN | 0.54 | 0.34 | -2.34 |
| 12-31 14:09 | +10 | SOL | DOWN | 0.54 | open |  |
| 12-31 14:09 | +5 | SOL | DOWN | 0.54 | 0.59 | 0.15 |
| 12-31 14:08 | +10 stop | ETH | UP | 0.66 | 0.79 | 1.02 |
| 12-31 14:07 | +10 stop | HYPE | DOWN | 0.64 | 0.77 | 1.00 |
| 12-31 14:07 | +10 | HYPE | DOWN | 0.64 | 0.77 | 1.00 |
| 12-31 14:07 | +5 | HYPE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-31 14:07 | +10 stop | ZEC | UP | 0.67 | 0.51 | -1.94 |
| 12-31 14:06 | +10 stop | SOL | DOWN | 0.62 | 0.72 | 0.68 |
| 12-31 14:06 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-31 14:06 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-31 14:06 | +10 | SOL | DOWN | 0.62 | 0.72 | 0.68 |
| 12-31 14:06 | +5 | SOL | DOWN | 0.62 | 0.69 | 0.38 |
| 12-31 14:06 | +10 stop | ETH | UP | 0.54 | 0.65 | 0.76 |
| 12-31 14:06 | +10 stop | BTC | DOWN | 0.67 | 0.32 | -3.82 |
| 12-31 14:04 | +10 stop | ZEC | DOWN | 0.65 | 0.46 | -2.24 |
| 12-31 14:04 | +10 stop | ETH | DOWN | 0.60 | 0.45 | -1.85 |
| 12-31 14:04 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-31 14:04 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-31 14:04 | +5 | ETH | DOWN | 0.60 | open |  |
| 12-31 14:04 | +10 stop | HYPE | DOWN | 0.66 | 0.77 | 0.82 |
| 12-31 14:04 | +20 | HYPE | DOWN | 0.66 | open |  |
| 12-31 14:04 | +15 | HYPE | DOWN | 0.66 | open |  |
