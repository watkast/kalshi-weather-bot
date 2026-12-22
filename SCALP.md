# Range-Scalp Bot

*Updated Tue Dec 22 20:31 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96373 | 84062 | 12311 (251) | 2 | $-25939.79 | -4.3% |
| **+10¢** | 71354 | 56953 | 14401 (307) | 2 | $-24565.15 | -5.5% |
| **+15¢** | 59725 | 44230 | 15495 (391) | 2 | $-22066.63 | -5.9% |
| **+20¢** | 53098 | 36800 | 16298 (481) | 2 | $-19947.75 | -6.0% |
| **+10¢ (15¢ stop)** | 116333 | 115991 | 342 (203) | 2 | $-42023.34 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 20:31 | +10 stop | ZEC | DOWN | 0.65 | open |  |
| 12-22 20:31 | +20 | ZEC | DOWN | 0.65 | open |  |
| 12-22 20:31 | +15 | ZEC | DOWN | 0.65 | open |  |
| 12-22 20:31 | +10 | ZEC | DOWN | 0.65 | open |  |
| 12-22 20:31 | +5 | ZEC | DOWN | 0.65 | open |  |
| 12-22 20:31 | +10 stop | SOL | DOWN | 0.55 | open |  |
| 12-22 20:31 | +20 | SOL | DOWN | 0.55 | open |  |
| 12-22 20:31 | +15 | SOL | DOWN | 0.55 | open |  |
| 12-22 20:31 | +10 | SOL | DOWN | 0.55 | open |  |
| 12-22 20:31 | +5 | SOL | DOWN | 0.55 | open |  |
| 12-22 20:27 | +10 stop | ZEC | DOWN | 0.65 | 0.41 | -2.70 |
| 12-22 20:27 | +20 | ZEC | DOWN | 0.65 | yes | -6.63 |
| 12-22 20:27 | +15 | ZEC | DOWN | 0.63 | yes | -6.47 |
| 12-22 20:27 | +10 | ZEC | DOWN | 0.62 | 0.73 | 0.79 |
| 12-22 20:27 | +5 | ZEC | DOWN | 0.62 | 0.68 | 0.27 |
| 12-22 20:24 | +10 stop | BNB | DOWN | 0.45 | 0.60 | 1.15 |
| 12-22 20:23 | +10 stop | BNB | UP | 0.57 | 0.37 | -2.35 |
| 12-22 20:23 | +10 stop | XRP | DOWN | 0.68 | 0.81 | 1.03 |
| 12-22 20:23 | +10 stop | DOGE | DOWN | 0.53 | 0.70 | 1.37 |
| 12-22 20:22 | +10 stop | HYPE | DOWN | 0.65 | 0.83 | 1.55 |
| 12-22 20:22 | +10 stop | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-22 20:22 | +10 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-22 20:22 | +5 | SOL | DOWN | 0.68 | 0.75 | 0.40 |
| 12-22 20:22 | +10 stop | ETH | UP | 0.69 | 0.51 | -2.13 |
| 12-22 20:22 | +10 stop | XRP | UP | 0.61 | 0.45 | -1.95 |
| 12-22 20:22 | +10 stop | DOGE | UP | 0.64 | 0.44 | -2.35 |
| 12-22 20:22 | +10 stop | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-22 20:22 | +10 | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-22 20:22 | +5 | SOL | DOWN | 0.55 | 0.65 | 0.66 |
| 12-22 20:21 | +10 stop | HYPE | DOWN | 0.68 | 0.49 | -2.24 |
| 12-22 20:21 | +10 stop | DOGE | DOWN | 0.61 | 0.41 | -2.34 |
| 12-22 20:21 | +10 | DOGE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-22 20:21 | +5 | DOGE | DOWN | 0.62 | 0.70 | 0.49 |
| 12-22 20:21 | +10 stop | ETH | DOWN | 0.61 | 0.46 | -1.85 |
| 12-22 20:21 | +10 stop | XRP | DOWN | 0.71 | 0.48 | -2.63 |
| 12-22 20:20 | +10 stop | BNB | UP | 0.57 | 0.68 | 0.76 |
| 12-22 20:20 | +10 stop | SOL | DOWN | 0.64 | 0.76 | 0.92 |
| 12-22 20:20 | +10 | SOL | DOWN | 0.64 | 0.76 | 0.92 |
| 12-22 20:20 | +5 | SOL | DOWN | 0.64 | 0.76 | 0.92 |
| 12-22 20:19 | +5 | BNB | DOWN | 0.67 | yes | -6.86 |
