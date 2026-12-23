# Range-Scalp Bot

*Updated Wed Dec 23 12:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97261 | 84839 | 12422 (251) | 6 | $-26217.53 | -4.3% |
| **+10¢** | 71989 | 57452 | 14537 (307) | 5 | $-24879.16 | -5.5% |
| **+15¢** | 60262 | 44625 | 15637 (391) | 6 | $-22311.90 | -5.9% |
| **+20¢** | 53586 | 37139 | 16447 (483) | 7 | $-20129.76 | -6.0% |
| **+10¢ (15¢ stop)** | 117347 | 117005 | 342 (203) | 2 | $-42317.94 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 12:06 | +5 | SOL | UP | 0.69 | open |  |
| 12-23 12:06 | +5 | DOGE | UP | 0.65 | open |  |
| 12-23 12:06 | +10 stop | HYPE | UP | 0.68 | open |  |
| 12-23 12:05 | +5 | DOGE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-23 12:05 | +10 stop | HYPE | DOWN | 0.40 | 0.55 | 1.15 |
| 12-23 12:05 | +10 stop | ETH | UP | 0.53 | 0.71 | 1.47 |
| 12-23 12:05 | +10 stop | ZEC | UP | 0.49 | open |  |
| 12-23 12:03 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-23 12:03 | +5 | DOGE | DOWN | 0.55 | 0.66 | 0.76 |
| 12-23 12:03 | +5 | BNB | UP | 0.64 | 0.73 | 0.59 |
| 12-23 12:03 | +10 stop | BNB | UP | 0.64 | 0.76 | 0.90 |
| 12-23 12:03 | +10 | BNB | UP | 0.64 | 0.76 | 0.90 |
| 12-23 12:03 | +5 | BNB | UP | 0.61 | 0.67 | 0.27 |
| 12-23 12:03 | +5 | BTC | DOWN | 0.70 | open |  |
| 12-23 12:03 | +10 stop | ZEC | DOWN | 0.60 | 0.40 | -2.34 |
| 12-23 12:03 | +10 stop | DOGE | UP | 0.47 | 0.59 | 0.85 |
| 12-23 12:03 | +20 | DOGE | UP | 0.47 | open |  |
| 12-23 12:03 | +15 | DOGE | UP | 0.47 | 0.62 | 1.15 |
| 12-23 12:03 | +10 | DOGE | UP | 0.47 | 0.59 | 0.85 |
| 12-23 12:03 | +5 | DOGE | UP | 0.47 | 0.54 | 0.34 |
| 12-23 12:02 | +10 stop | HYPE | DOWN | 0.68 | 0.53 | -1.84 |
| 12-23 12:02 | +20 | HYPE | DOWN | 0.68 | open |  |
| 12-23 12:02 | +15 | HYPE | DOWN | 0.68 | open |  |
| 12-23 12:02 | +10 | HYPE | DOWN | 0.68 | open |  |
| 12-23 12:02 | +5 | HYPE | DOWN | 0.68 | 0.73 | 0.20 |
| 12-23 12:02 | +10 stop | SOL | UP | 0.56 | 0.68 | 0.86 |
| 12-23 12:02 | +20 | SOL | UP | 0.58 | open |  |
| 12-23 12:02 | +15 | SOL | UP | 0.58 | open |  |
| 12-23 12:02 | +10 | SOL | UP | 0.58 | 0.68 | 0.66 |
| 12-23 12:02 | +5 | SOL | UP | 0.58 | 0.65 | 0.36 |
| 12-23 12:01 | +10 stop | XRP | UP | 0.60 | 0.43 | -2.05 |
| 12-23 12:01 | +20 | XRP | UP | 0.60 | open |  |
| 12-23 12:01 | +15 | XRP | UP | 0.60 | open |  |
| 12-23 12:01 | +10 | XRP | UP | 0.60 | open |  |
| 12-23 12:01 | +5 | XRP | UP | 0.60 | 0.65 | 0.17 |
| 12-23 12:01 | +10 stop | NEAR | UP | 0.61 | 0.72 | 0.78 |
| 12-23 12:01 | +20 | NEAR | UP | 0.61 | 0.82 | 1.82 |
| 12-23 12:01 | +15 | NEAR | UP | 0.61 | 0.76 | 1.20 |
| 12-23 12:01 | +10 | NEAR | UP | 0.62 | 0.72 | 0.68 |
| 12-23 12:01 | +5 | NEAR | UP | 0.61 | 0.67 | 0.29 |
