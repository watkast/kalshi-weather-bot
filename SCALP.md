# Range-Scalp Bot

*Updated Sun Dec 06 02:19 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 80017 | 69783 | 10234 (183) | 5 | $-21781.38 | -4.3% |
| **+10¢** | 59505 | 47525 | 11980 (229) | 5 | $-20619.45 | -5.5% |
| **+15¢** | 49860 | 36969 | 12891 (290) | 5 | $-18523.82 | -5.9% |
| **+20¢** | 44386 | 30823 | 13563 (364) | 6 | $-16757.57 | -6.0% |
| **+10¢ (15¢ stop)** | 97291 | 97049 | 242 (145) | 5 | $-36065.89 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 02:19 | +10 stop | BTC | DOWN | 0.67 | open |  |
| 12-06 02:19 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-06 02:19 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-06 02:19 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-06 02:19 | +5 | BTC | DOWN | 0.68 | open |  |
| 12-06 02:19 | +10 stop | SOL | DOWN | 0.56 | open |  |
| 12-06 02:19 | +10 | SOL | DOWN | 0.56 | open |  |
| 12-06 02:19 | +5 | SOL | DOWN | 0.57 | open |  |
| 12-06 02:19 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-06 02:18 | +5 | DOGE | DOWN | 0.71 | open |  |
| 12-06 02:17 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 12-06 02:16 | +10 stop | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-06 02:16 | +20 | SOL | DOWN | 0.63 | open |  |
| 12-06 02:16 | +15 | SOL | DOWN | 0.63 | open |  |
| 12-06 02:16 | +10 | SOL | DOWN | 0.63 | 0.73 | 0.73 |
| 12-06 02:16 | +5 | SOL | DOWN | 0.63 | 0.69 | 0.31 |
| 12-06 02:16 | +10 stop | DOGE | DOWN | 0.67 | open |  |
| 12-06 02:16 | +20 | DOGE | DOWN | 0.67 | open |  |
| 12-06 02:16 | +15 | DOGE | DOWN | 0.67 | open |  |
| 12-06 02:16 | +10 | DOGE | DOWN | 0.67 | open |  |
| 12-06 02:16 | +5 | DOGE | DOWN | 0.67 | 0.72 | 0.19 |
| 12-06 02:16 | +10 stop | XRP | DOWN | 0.70 | open |  |
| 12-06 02:16 | +20 | XRP | DOWN | 0.70 | open |  |
| 12-06 02:16 | +15 | XRP | DOWN | 0.70 | open |  |
| 12-06 02:16 | +10 | XRP | DOWN | 0.70 | open |  |
| 12-06 02:16 | +5 | XRP | DOWN | 0.70 | open |  |
| 12-06 02:16 | +10 stop | HYPE | DOWN | 0.70 | 0.81 | 0.85 |
| 12-06 02:16 | +20 | HYPE | DOWN | 0.69 | open |  |
| 12-06 02:16 | +15 | HYPE | DOWN | 0.69 | 0.84 | 1.25 |
| 12-06 02:16 | +10 | HYPE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-06 02:16 | +5 | HYPE | DOWN | 0.69 | 0.74 | 0.21 |
| 12-06 02:16 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-06 02:16 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-06 02:16 | +15 | ETH | DOWN | 0.70 | open |  |
| 12-06 02:16 | +10 | ETH | DOWN | 0.71 | open |  |
| 12-06 02:16 | +5 | ETH | DOWN | 0.71 | 0.77 | 0.32 |
| 12-06 02:12 | +10 stop | DOGE | DOWN | 0.62 | 0.24 | -4.10 |
| 12-06 02:12 | +10 stop | HYPE | UP | 0.63 | 0.76 | 0.99 |
| 12-06 02:10 | +10 stop | XRP | DOWN | 0.67 | 0.51 | -1.94 |
| 12-06 02:10 | +10 stop | DOGE | UP | 0.56 | 0.38 | -2.15 |
