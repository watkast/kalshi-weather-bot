# Range-Scalp Bot

*Updated Wed Dec 23 12:47 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97317 | 84889 | 12428 (251) | 4 | $-26228.29 | -4.3% |
| **+10¢** | 72039 | 57496 | 14543 (307) | 2 | $-24871.58 | -5.5% |
| **+15¢** | 60304 | 44662 | 15642 (391) | 5 | $-22286.06 | -5.9% |
| **+20¢** | 53621 | 37169 | 16452 (483) | 7 | $-20101.85 | -6.0% |
| **+10¢ (15¢ stop)** | 117410 | 117068 | 342 (203) | 2 | $-42308.20 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 12:47 | +5 | ETH | DOWN | 0.67 | open |  |
| 12-23 12:47 | +10 stop | BNB | DOWN | 0.70 | open |  |
| 12-23 12:47 | +20 | BNB | DOWN | 0.70 | open |  |
| 12-23 12:47 | +15 | BNB | DOWN | 0.70 | open |  |
| 12-23 12:47 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-23 12:47 | +5 | BNB | DOWN | 0.70 | open |  |
| 12-23 12:47 | +10 stop | BTC | DOWN | 0.66 | open |  |
| 12-23 12:47 | +20 | BTC | DOWN | 0.66 | open |  |
| 12-23 12:47 | +15 | BTC | DOWN | 0.66 | open |  |
| 12-23 12:47 | +10 | BTC | DOWN | 0.66 | open |  |
| 12-23 12:47 | +5 | BTC | DOWN | 0.66 | open |  |
| 12-23 12:47 | +5 | NEAR | DOWN | 0.70 | open |  |
| 12-23 12:47 | +10 stop | ZEC | UP | 0.43 | 0.58 | 1.14 |
| 12-23 12:47 | +20 | ZEC | UP | 0.43 | open |  |
| 12-23 12:47 | +15 | ZEC | UP | 0.43 | 0.58 | 1.14 |
| 12-23 12:47 | +10 | ZEC | UP | 0.43 | 0.58 | 1.14 |
| 12-23 12:47 | +5 | ZEC | UP | 0.43 | 0.58 | 1.14 |
| 12-23 12:46 | +10 stop | NEAR | DOWN | 0.52 | 0.72 | 1.67 |
| 12-23 12:46 | +20 | NEAR | DOWN | 0.52 | 0.72 | 1.67 |
| 12-23 12:46 | +15 | NEAR | DOWN | 0.52 | 0.72 | 1.67 |
| 12-23 12:46 | +10 | NEAR | DOWN | 0.52 | 0.72 | 1.67 |
| 12-23 12:46 | +5 | NEAR | DOWN | 0.52 | 0.59 | 0.35 |
| 12-23 12:46 | +10 stop | SOL | DOWN | 0.62 | 0.76 | 1.12 |
| 12-23 12:46 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-23 12:46 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-23 12:46 | +10 | SOL | DOWN | 0.62 | 0.76 | 1.12 |
| 12-23 12:46 | +5 | SOL | DOWN | 0.62 | 0.68 | 0.29 |
| 12-23 12:46 | +10 stop | ETH | DOWN | 0.53 | 0.68 | 1.16 |
| 12-23 12:46 | +20 | ETH | DOWN | 0.53 | open |  |
| 12-23 12:46 | +15 | ETH | DOWN | 0.53 | 0.68 | 1.16 |
| 12-23 12:46 | +10 | ETH | DOWN | 0.53 | 0.68 | 1.16 |
| 12-23 12:46 | +5 | ETH | DOWN | 0.53 | 0.61 | 0.45 |
| 12-23 12:46 | +10 stop | HYPE | DOWN | 0.57 | 0.69 | 0.87 |
| 12-23 12:46 | +20 | HYPE | DOWN | 0.57 | open |  |
| 12-23 12:46 | +15 | HYPE | DOWN | 0.57 | open |  |
| 12-23 12:46 | +10 | HYPE | DOWN | 0.57 | 0.69 | 0.87 |
| 12-23 12:46 | +5 | HYPE | DOWN | 0.57 | 0.63 | 0.25 |
| 12-23 12:46 | +10 stop | XRP | DOWN | 0.52 | 0.65 | 0.96 |
| 12-23 12:46 | +20 | XRP | DOWN | 0.52 | 0.73 | 1.78 |
| 12-23 12:46 | +15 | XRP | DOWN | 0.52 | 0.73 | 1.78 |
