# Range-Scalp Bot

*Updated Sun Dec 13 07:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85488 | 74555 | 10933 (214) | 2 | $-23152.56 | -4.3% |
| **+10¢** | 63484 | 50693 | 12791 (267) | 3 | $-21843.09 | -5.5% |
| **+15¢** | 53125 | 39353 | 13772 (336) | 5 | $-19764.05 | -5.9% |
| **+20¢** | 47265 | 32778 | 14487 (411) | 6 | $-17917.02 | -6.0% |
| **+10¢ (15¢ stop)** | 103671 | 103385 | 286 (174) | 3 | $-38077.75 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 07:31 | +10 stop | ETH | UP | 0.69 | open |  |
| 12-13 07:31 | +20 | ETH | UP | 0.69 | open |  |
| 12-13 07:31 | +15 | ETH | UP | 0.70 | open |  |
| 12-13 07:31 | +10 | ETH | UP | 0.70 | open |  |
| 12-13 07:31 | +5 | ETH | UP | 0.70 | 0.77 | 0.42 |
| 12-13 07:31 | +10 | BNB | UP | 0.71 | open |  |
| 12-13 07:31 | +5 | BNB | UP | 0.71 | open |  |
| 12-13 07:31 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-13 07:31 | +10 | BTC | UP | 0.70 | open |  |
| 12-13 07:31 | +5 | BTC | UP | 0.71 | open |  |
| 12-13 07:31 | +10 stop | BNB | UP | 0.71 | open |  |
| 12-13 07:31 | +20 | BNB | UP | 0.71 | open |  |
| 12-13 07:31 | +15 | BNB | UP | 0.71 | open |  |
| 12-13 07:31 | +10 stop | ZEC | UP | 0.63 | 0.78 | 1.20 |
| 12-13 07:31 | +20 | ZEC | UP | 0.64 | open |  |
| 12-13 07:31 | +15 | ZEC | UP | 0.64 | 0.82 | 1.55 |
| 12-13 07:31 | +10 | ZEC | UP | 0.63 | 0.78 | 1.20 |
| 12-13 07:31 | +5 | ZEC | UP | 0.63 | 0.78 | 1.20 |
| 12-13 07:31 | +10 stop | DOGE | UP | 0.68 | 0.80 | 0.92 |
| 12-13 07:31 | +20 | DOGE | UP | 0.68 | open |  |
| 12-13 07:31 | +15 | DOGE | UP | 0.68 | open |  |
| 12-13 07:31 | +10 | DOGE | UP | 0.68 | 0.80 | 0.92 |
| 12-13 07:31 | +5 | DOGE | UP | 0.68 | 0.76 | 0.51 |
| 12-13 07:31 | +10 stop | SOL | UP | 0.70 | 0.81 | 0.84 |
| 12-13 07:31 | +20 | SOL | UP | 0.70 | open |  |
| 12-13 07:31 | +15 | SOL | UP | 0.70 | open |  |
| 12-13 07:31 | +10 | SOL | UP | 0.69 | 0.79 | 0.73 |
| 12-13 07:31 | +5 | SOL | UP | 0.69 | 0.76 | 0.42 |
| 12-13 07:31 | +10 stop | BTC | DOWN | 0.45 | 0.55 | 0.64 |
| 12-13 07:31 | +20 | BTC | DOWN | 0.46 | open |  |
| 12-13 07:31 | +15 | BTC | DOWN | 0.45 | open |  |
| 12-13 07:31 | +10 | BTC | DOWN | 0.45 | 0.55 | 0.64 |
| 12-13 07:31 | +5 | BTC | DOWN | 0.45 | 0.55 | 0.64 |
| 12-13 07:26 | +5 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-13 07:26 | +10 stop | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-13 07:26 | +20 | DOGE | UP | 0.71 | 0.91 | 1.79 |
| 12-13 07:26 | +15 | DOGE | UP | 0.71 | 0.91 | 1.79 |
| 12-13 07:26 | +10 | DOGE | UP | 0.71 | 0.81 | 0.74 |
| 12-13 07:25 | +5 | ZEC | UP | 0.55 | 0.76 | 1.79 |
| 12-13 07:25 | +10 stop | SOL | UP | 0.66 | 0.49 | -2.04 |
