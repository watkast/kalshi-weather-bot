# Range-Scalp Bot

*Updated Tue Dec 08 06:32 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82222 | 71694 | 10528 (195) | 4 | $-22431.02 | -4.3% |
| **+10¢** | 61110 | 48791 | 12319 (243) | 4 | $-21224.93 | -5.5% |
| **+15¢** | 51178 | 37924 | 13254 (307) | 4 | $-19123.77 | -6.0% |
| **+20¢** | 45549 | 31603 | 13946 (382) | 4 | $-17337.23 | -6.1% |
| **+10¢ (15¢ stop)** | 99860 | 99598 | 262 (156) | 4 | $-36881.96 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 06:32 | +5 | SOL | DOWN | 0.71 | open |  |
| 12-08 06:31 | +10 stop | DOGE | DOWN | 0.69 | open |  |
| 12-08 06:31 | +20 | DOGE | DOWN | 0.69 | open |  |
| 12-08 06:31 | +10 stop | BNB | DOWN | 0.62 | open |  |
| 12-08 06:31 | +20 | BNB | DOWN | 0.62 | open |  |
| 12-08 06:31 | +15 | BNB | DOWN | 0.62 | open |  |
| 12-08 06:31 | +10 | BNB | DOWN | 0.62 | open |  |
| 12-08 06:31 | +5 | BNB | DOWN | 0.62 | open |  |
| 12-08 06:31 | +15 | DOGE | DOWN | 0.68 | open |  |
| 12-08 06:31 | +10 | DOGE | DOWN | 0.68 | open |  |
| 12-08 06:31 | +5 | DOGE | DOWN | 0.66 | open |  |
| 12-08 06:31 | +10 stop | SOL | DOWN | 0.63 | open |  |
| 12-08 06:31 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-08 06:31 | +15 | SOL | DOWN | 0.64 | open |  |
| 12-08 06:31 | +10 | SOL | DOWN | 0.64 | open |  |
| 12-08 06:31 | +5 | SOL | DOWN | 0.63 | 0.69 | 0.24 |
| 12-08 06:31 | +10 stop | HYPE | DOWN | 0.61 | open |  |
| 12-08 06:31 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-08 06:31 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-08 06:31 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-08 06:31 | +5 | HYPE | DOWN | 0.61 | open |  |
| 12-08 06:25 | +5 | DOGE | DOWN | 0.52 | yes | -5.38 |
| 12-08 06:25 | +5 | SOL | UP | 0.59 | 0.73 | 1.09 |
| 12-08 06:24 | +5 | DOGE | DOWN | 0.53 | 0.62 | 0.55 |
| 12-08 06:24 | +5 | SOL | UP | 0.54 | 0.61 | 0.35 |
| 12-08 06:24 | +10 stop | DOGE | DOWN | 0.63 | 0.39 | -2.74 |
| 12-08 06:23 | +10 stop | SOL | UP | 0.60 | 0.73 | 0.99 |
| 12-08 06:23 | +10 | SOL | UP | 0.60 | 0.73 | 0.99 |
| 12-08 06:23 | +5 | SOL | UP | 0.60 | 0.67 | 0.37 |
| 12-08 06:23 | +10 stop | ETH | UP | 0.62 | 0.76 | 1.10 |
| 12-08 06:22 | +10 stop | DOGE | UP | 0.60 | 0.35 | -2.83 |
| 12-08 06:20 | +10 stop | DOGE | UP | 0.68 | 0.50 | -2.14 |
| 12-08 06:20 | +10 stop | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-08 06:20 | +20 | SOL | UP | 0.69 | 0.93 | 2.23 |
| 12-08 06:20 | +15 | SOL | UP | 0.69 | 0.93 | 2.23 |
| 12-08 06:20 | +10 | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-08 06:20 | +5 | SOL | UP | 0.69 | 0.75 | 0.31 |
| 12-08 06:20 | +10 stop | BTC | UP | 0.60 | 0.83 | 2.03 |
| 12-08 06:18 | +10 stop | BNB | UP | 0.63 | 0.73 | 0.69 |
| 12-08 06:18 | +10 stop | DOGE | UP | 0.69 | 0.53 | -1.93 |
