# Range-Scalp Bot

*Updated Thu Dec 10 13:47 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83975 | 73241 | 10734 (206) | 3 | $-22741.71 | -4.3% |
| **+10¢** | 62356 | 49786 | 12570 (258) | 3 | $-21555.42 | -5.5% |
| **+15¢** | 52208 | 38673 | 13535 (323) | 3 | $-19517.43 | -6.0% |
| **+20¢** | 46470 | 32238 | 14232 (399) | 3 | $-17602.70 | -6.0% |
| **+10¢ (15¢ stop)** | 101902 | 101626 | 276 (167) | 3 | $-37612.50 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 13:46 | +10 stop | BNB | UP | 0.54 | open |  |
| 12-10 13:46 | +20 | BNB | UP | 0.54 | open |  |
| 12-10 13:46 | +15 | BNB | UP | 0.54 | open |  |
| 12-10 13:46 | +10 | BNB | UP | 0.54 | open |  |
| 12-10 13:46 | +5 | BNB | UP | 0.55 | open |  |
| 12-10 13:46 | +10 stop | BTC | UP | 0.55 | open |  |
| 12-10 13:46 | +20 | BTC | UP | 0.55 | open |  |
| 12-10 13:46 | +15 | BTC | UP | 0.54 | open |  |
| 12-10 13:46 | +10 | BTC | UP | 0.54 | open |  |
| 12-10 13:46 | +5 | BTC | UP | 0.54 | open |  |
| 12-10 13:46 | +10 stop | SOL | DOWN | 0.53 | open |  |
| 12-10 13:46 | +20 | SOL | DOWN | 0.53 | open |  |
| 12-10 13:46 | +15 | SOL | DOWN | 0.53 | open |  |
| 12-10 13:46 | +10 | SOL | DOWN | 0.54 | open |  |
| 12-10 13:46 | +5 | SOL | DOWN | 0.54 | open |  |
| 12-10 13:28 | +10 stop | ETH | UP | 0.60 | 0.77 | 1.40 |
| 12-10 13:28 | +20 | ETH | UP | 0.58 | 0.85 | 2.43 |
| 12-10 13:28 | +15 | ETH | UP | 0.62 | 0.77 | 1.20 |
| 12-10 13:28 | +10 | ETH | UP | 0.64 | 0.77 | 1.00 |
| 12-10 13:28 | +5 | ETH | UP | 0.65 | 0.77 | 0.91 |
| 12-10 13:27 | +10 stop | XRP | DOWN | 0.65 | 0.37 | -3.13 |
| 12-10 13:26 | +10 stop | XRP | UP | 0.66 | 0.44 | -2.54 |
| 12-10 13:26 | +20 | XRP | UP | 0.66 | 0.92 | 2.33 |
| 12-10 13:26 | +15 | XRP | UP | 0.66 | 0.92 | 2.33 |
| 12-10 13:24 | +5 | XRP | DOWN | 0.58 | 0.73 | 1.18 |
| 12-10 13:24 | +5 | BTC | UP | 0.70 | 0.75 | 0.21 |
| 12-10 13:23 | +5 | BNB | UP | 0.70 | 0.77 | 0.43 |
| 12-10 13:23 | +5 | BTC | UP | 0.57 | 0.64 | 0.35 |
| 12-10 13:22 | +10 stop | HYPE | UP | 0.61 | 0.71 | 0.68 |
| 12-10 13:21 | +10 stop | BNB | UP | 0.68 | 0.83 | 1.24 |
| 12-10 13:21 | +15 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 12-10 13:21 | +10 | BNB | UP | 0.68 | 0.83 | 1.24 |
| 12-10 13:21 | +5 | BNB | UP | 0.68 | 0.76 | 0.51 |
| 12-10 13:21 | +10 stop | SOL | UP | 0.67 | 0.84 | 1.44 |
| 12-10 13:21 | +15 | SOL | UP | 0.67 | 0.84 | 1.44 |
| 12-10 13:21 | +10 | SOL | UP | 0.67 | 0.84 | 1.44 |
| 12-10 13:21 | +5 | SOL | UP | 0.67 | 0.72 | 0.19 |
| 12-10 13:21 | +10 stop | ETH | UP | 0.62 | 0.85 | 2.04 |
| 12-10 13:21 | +15 | ETH | UP | 0.62 | 0.85 | 2.04 |
| 12-10 13:21 | +10 | ETH | UP | 0.63 | 0.85 | 1.94 |
