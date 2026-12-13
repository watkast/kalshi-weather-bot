# Range-Scalp Bot

*Updated Sun Dec 13 10:27 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85670 | 74710 | 10960 (214) | 7 | $-23234.04 | -4.3% |
| **+10¢** | 63606 | 50784 | 12822 (267) | 7 | $-21929.60 | -5.5% |
| **+15¢** | 53233 | 39427 | 13806 (336) | 7 | $-19861.16 | -5.9% |
| **+20¢** | 47364 | 32842 | 14522 (411) | 7 | $-18001.01 | -6.1% |
| **+10¢ (15¢ stop)** | 103926 | 103640 | 286 (174) | 0 | $-38228.44 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 10:22 | +10 stop | DOGE | DOWN | 0.65 | 0.77 | 0.91 |
| 12-13 10:20 | +10 stop | XRP | DOWN | 0.71 | 0.84 | 1.05 |
| 12-13 10:19 | +10 stop | SOL | UP | 0.59 | 0.38 | -2.49 |
| 12-13 10:18 | +10 stop | HYPE | DOWN | 0.67 | 0.86 | 1.65 |
| 12-13 10:18 | +10 stop | BNB | UP | 0.55 | 0.34 | -2.42 |
| 12-13 10:18 | +5 | DOGE | UP | 0.65 | open |  |
| 12-13 10:18 | +5 | ETH | UP | 0.69 | open |  |
| 12-13 10:17 | +5 | BTC | UP | 0.64 | open |  |
| 12-13 10:16 | +10 stop | ZEC | DOWN | 0.58 | 0.72 | 1.09 |
| 12-13 10:16 | +20 | ZEC | DOWN | 0.58 | 0.78 | 1.71 |
| 12-13 10:16 | +15 | ZEC | DOWN | 0.58 | 0.78 | 1.71 |
| 12-13 10:16 | +10 | ZEC | DOWN | 0.58 | 0.72 | 1.09 |
| 12-13 10:16 | +5 | ZEC | DOWN | 0.58 | 0.67 | 0.58 |
| 12-13 10:16 | +10 stop | HYPE | UP | 0.56 | 0.40 | -1.95 |
| 12-13 10:16 | +20 | HYPE | UP | 0.56 | open |  |
| 12-13 10:16 | +15 | HYPE | UP | 0.56 | open |  |
| 12-13 10:16 | +10 | HYPE | UP | 0.56 | open |  |
| 12-13 10:16 | +5 | HYPE | UP | 0.56 | open |  |
| 12-13 10:16 | +10 stop | BTC | UP | 0.58 | 0.40 | -2.15 |
| 12-13 10:16 | +20 | BTC | UP | 0.58 | open |  |
| 12-13 10:16 | +15 | BTC | UP | 0.58 | open |  |
| 12-13 10:16 | +10 | BTC | UP | 0.58 | open |  |
| 12-13 10:16 | +5 | BTC | UP | 0.58 | 0.67 | 0.56 |
| 12-13 10:16 | +10 stop | XRP | UP | 0.67 | 0.52 | -1.84 |
| 12-13 10:16 | +20 | XRP | UP | 0.67 | open |  |
| 12-13 10:16 | +15 | XRP | UP | 0.67 | open |  |
| 12-13 10:16 | +10 | XRP | UP | 0.67 | open |  |
| 12-13 10:16 | +5 | XRP | UP | 0.66 | open |  |
| 12-13 10:16 | +10 stop | DOGE | UP | 0.71 | 0.50 | -2.43 |
| 12-13 10:16 | +20 | DOGE | UP | 0.71 | open |  |
| 12-13 10:16 | +15 | DOGE | UP | 0.71 | open |  |
| 12-13 10:16 | +10 | DOGE | UP | 0.71 | open |  |
| 12-13 10:16 | +5 | DOGE | UP | 0.71 | 0.78 | 0.42 |
| 12-13 10:16 | +10 stop | BNB | UP | 0.70 | 0.55 | -1.83 |
| 12-13 10:16 | +20 | BNB | UP | 0.69 | open |  |
| 12-13 10:16 | +15 | BNB | UP | 0.68 | open |  |
| 12-13 10:16 | +10 | BNB | UP | 0.68 | open |  |
| 12-13 10:16 | +5 | BNB | UP | 0.68 | open |  |
| 12-13 10:16 | +10 stop | SOL | UP | 0.71 | 0.56 | -1.83 |
| 12-13 10:16 | +20 | SOL | UP | 0.71 | open |  |
