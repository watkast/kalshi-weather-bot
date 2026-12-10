# Range-Scalp Bot

*Updated Thu Dec 10 12:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83866 | 73139 | 10727 (205) | 2 | $-22765.83 | -4.3% |
| **+10¢** | 62278 | 49721 | 12557 (257) | 3 | $-21552.85 | -5.5% |
| **+15¢** | 52145 | 38623 | 13522 (322) | 4 | $-19525.70 | -6.0% |
| **+20¢** | 46416 | 32195 | 14221 (398) | 6 | $-17639.58 | -6.1% |
| **+10¢ (15¢ stop)** | 101801 | 101525 | 276 (167) | 3 | $-37617.73 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 12:04 | +10 stop | NEAR | DOWN | 0.67 | open |  |
| 12-10 12:04 | +5 | ZEC | UP | 0.56 | open |  |
| 12-10 12:03 | +10 stop | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-10 12:03 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-10 12:03 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-10 12:03 | +10 | BTC | DOWN | 0.70 | 0.81 | 0.84 |
| 12-10 12:03 | +5 | BTC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-10 12:02 | +10 stop | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-10 12:02 | +20 | SOL | DOWN | 0.66 | open |  |
| 12-10 12:02 | +15 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-10 12:02 | +10 | SOL | DOWN | 0.66 | 0.81 | 1.23 |
| 12-10 12:02 | +5 | SOL | DOWN | 0.66 | 0.73 | 0.40 |
| 12-10 12:02 | +10 stop | HYPE | UP | 0.67 | 0.84 | 1.44 |
| 12-10 12:02 | +20 | HYPE | UP | 0.67 | open |  |
| 12-10 12:02 | +15 | HYPE | UP | 0.67 | 0.84 | 1.44 |
| 12-10 12:02 | +10 | HYPE | UP | 0.67 | 0.84 | 1.44 |
| 12-10 12:02 | +5 | HYPE | UP | 0.67 | 0.75 | 0.50 |
| 12-10 12:02 | +5 | DOGE | DOWN | 0.65 | 0.71 | 0.29 |
| 12-10 12:02 | +5 | NEAR | UP | 0.58 | open |  |
| 12-10 12:02 | +10 stop | ETH | DOWN | 0.65 | 0.79 | 1.12 |
| 12-10 12:02 | +10 | ETH | DOWN | 0.65 | 0.79 | 1.12 |
| 12-10 12:02 | +5 | ETH | DOWN | 0.65 | 0.72 | 0.39 |
| 12-10 12:01 | +10 stop | NEAR | UP | 0.52 | 0.37 | -1.85 |
| 12-10 12:01 | +20 | NEAR | UP | 0.52 | open |  |
| 12-10 12:01 | +15 | NEAR | UP | 0.52 | open |  |
| 12-10 12:01 | +10 | NEAR | UP | 0.52 | open |  |
| 12-10 12:01 | +5 | NEAR | UP | 0.52 | 0.61 | 0.55 |
| 12-10 12:01 | +10 stop | ETH | DOWN | 0.59 | 0.69 | 0.68 |
| 12-10 12:01 | +20 | ETH | DOWN | 0.59 | 0.79 | 1.71 |
| 12-10 12:01 | +15 | ETH | DOWN | 0.59 | 0.79 | 1.71 |
| 12-10 12:01 | +10 | ETH | DOWN | 0.59 | 0.69 | 0.68 |
| 12-10 12:01 | +5 | ETH | DOWN | 0.59 | 0.69 | 0.68 |
| 12-10 12:01 | +10 stop | ZEC | UP | 0.67 | open |  |
| 12-10 12:01 | +20 | ZEC | UP | 0.67 | open |  |
| 12-10 12:01 | +15 | ZEC | UP | 0.67 | open |  |
| 12-10 12:01 | +10 | ZEC | UP | 0.67 | open |  |
| 12-10 12:01 | +5 | ZEC | UP | 0.67 | 0.72 | 0.19 |
| 12-10 12:01 | +10 stop | DOGE | DOWN | 0.62 | open |  |
| 12-10 12:01 | +20 | DOGE | DOWN | 0.62 | open |  |
| 12-10 12:01 | +15 | DOGE | DOWN | 0.62 | open |  |
