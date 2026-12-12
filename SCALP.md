# Range-Scalp Bot

*Updated Sat Dec 12 02:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84766 | 73930 | 10836 (212) | 2 | $-22938.18 | -4.3% |
| **+10¢** | 62943 | 50262 | 12681 (265) | 4 | $-21651.23 | -5.5% |
| **+15¢** | 52687 | 39030 | 13657 (331) | 6 | $-19623.62 | -5.9% |
| **+20¢** | 46887 | 32526 | 14361 (408) | 7 | $-17699.99 | -6.0% |
| **+10¢ (15¢ stop)** | 102810 | 102527 | 283 (172) | 4 | $-37796.75 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 02:33 | +10 stop | BTC | UP | 0.60 | open |  |
| 12-12 02:33 | +5 | BTC | UP | 0.60 | open |  |
| 12-12 02:32 | +10 stop | ZEC | UP | 0.70 | open |  |
| 12-12 02:32 | +20 | ZEC | UP | 0.70 | open |  |
| 12-12 02:32 | +15 | ZEC | UP | 0.70 | open |  |
| 12-12 02:32 | +10 | ZEC | UP | 0.70 | open |  |
| 12-12 02:32 | +5 | ZEC | UP | 0.70 | open |  |
| 12-12 02:32 | +5 | XRP | UP | 0.63 | 0.70 | 0.38 |
| 12-12 02:31 | +10 stop | ETH | UP | 0.56 | 0.72 | 1.27 |
| 12-12 02:31 | +20 | ETH | UP | 0.55 | open |  |
| 12-12 02:31 | +15 | ETH | UP | 0.55 | 0.72 | 1.37 |
| 12-12 02:31 | +10 | ETH | UP | 0.55 | 0.65 | 0.66 |
| 12-12 02:31 | +5 | ETH | UP | 0.55 | 0.60 | 0.15 |
| 12-12 02:31 | +10 stop | SOL | UP | 0.58 | open |  |
| 12-12 02:31 | +20 | SOL | UP | 0.58 | open |  |
| 12-12 02:31 | +15 | SOL | UP | 0.58 | open |  |
| 12-12 02:31 | +10 | SOL | UP | 0.58 | open |  |
| 12-12 02:31 | +5 | SOL | UP | 0.58 | 0.64 | 0.25 |
| 12-12 02:31 | +10 stop | BNB | UP | 0.52 | 0.62 | 0.65 |
| 12-12 02:31 | +20 | BNB | UP | 0.52 | 0.74 | 1.88 |
| 12-12 02:31 | +15 | BNB | UP | 0.52 | 0.74 | 1.88 |
| 12-12 02:31 | +10 | BNB | UP | 0.52 | 0.62 | 0.65 |
| 12-12 02:31 | +5 | BNB | UP | 0.52 | 0.62 | 0.65 |
| 12-12 02:31 | +10 stop | BTC | DOWN | 0.43 | 0.55 | 0.84 |
| 12-12 02:31 | +20 | BTC | DOWN | 0.44 | open |  |
| 12-12 02:31 | +15 | BTC | DOWN | 0.47 | open |  |
| 12-12 02:31 | +10 | BTC | DOWN | 0.47 | open |  |
| 12-12 02:31 | +5 | BTC | DOWN | 0.47 | 0.55 | 0.44 |
| 12-12 02:30 | +10 stop | XRP | UP | 0.57 | 0.70 | 0.97 |
| 12-12 02:30 | +20 | XRP | UP | 0.57 | 0.81 | 2.11 |
| 12-12 02:30 | +15 | XRP | UP | 0.57 | 0.72 | 1.17 |
| 12-12 02:30 | +10 | XRP | UP | 0.57 | 0.70 | 0.97 |
| 12-12 02:30 | +5 | XRP | UP | 0.57 | 0.65 | 0.46 |
| 12-12 02:30 | +10 stop | NEAR | UP | 0.67 | 0.77 | 0.71 |
| 12-12 02:30 | +20 | NEAR | UP | 0.67 | open |  |
| 12-12 02:30 | +15 | NEAR | UP | 0.67 | open |  |
| 12-12 02:30 | +10 | NEAR | UP | 0.66 | 0.77 | 0.82 |
| 12-12 02:30 | +5 | NEAR | UP | 0.66 | 0.77 | 0.82 |
| 12-12 02:30 | +10 stop | DOGE | UP | 0.60 | 0.73 | 0.99 |
| 12-12 02:30 | +20 | DOGE | UP | 0.60 | open |  |
