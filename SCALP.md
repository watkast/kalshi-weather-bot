# Range-Scalp Bot

*Updated Wed Dec 23 23:09 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97903 | 85404 | 12499 (251) | 3 | $-26387.41 | -4.3% |
| **+10¢** | 72459 | 57831 | 14628 (307) | 5 | $-25035.18 | -5.5% |
| **+15¢** | 60660 | 44930 | 15730 (391) | 7 | $-22397.34 | -5.9% |
| **+20¢** | 53943 | 37400 | 16543 (483) | 7 | $-20170.74 | -6.0% |
| **+10¢ (15¢ stop)** | 118097 | 117755 | 342 (203) | 2 | $-42494.79 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 23:09 | +10 stop | DOGE | DOWN | 0.49 | 0.63 | 1.05 |
| 12-23 23:09 | +15 | DOGE | DOWN | 0.49 | open |  |
| 12-23 23:09 | +10 | DOGE | DOWN | 0.49 | 0.63 | 1.05 |
| 12-23 23:09 | +5 | DOGE | DOWN | 0.49 | 0.63 | 1.05 |
| 12-23 23:09 | +10 stop | BTC | DOWN | 0.48 | open |  |
| 12-23 23:09 | +20 | BTC | DOWN | 0.49 | open |  |
| 12-23 23:09 | +15 | BTC | DOWN | 0.49 | open |  |
| 12-23 23:09 | +10 | BTC | DOWN | 0.49 | open |  |
| 12-23 23:09 | +5 | BTC | DOWN | 0.49 | 0.55 | 0.24 |
| 12-23 23:09 | +10 stop | XRP | DOWN | 0.58 | open |  |
| 12-23 23:09 | +5 | XRP | DOWN | 0.57 | 0.63 | 0.25 |
| 12-23 23:08 | +5 | HYPE | DOWN | 0.54 | open |  |
| 12-23 23:08 | +10 stop | ETH | DOWN | 0.60 | 0.41 | -2.24 |
| 12-23 23:08 | +10 | ETH | DOWN | 0.60 | open |  |
| 12-23 23:08 | +5 | ETH | DOWN | 0.60 | open |  |
| 12-23 23:08 | +5 | HYPE | DOWN | 0.56 | 0.61 | 0.15 |
| 12-23 23:07 | +10 stop | XRP | DOWN | 0.48 | 0.60 | 0.85 |
| 12-23 23:07 | +5 | XRP | DOWN | 0.48 | 0.60 | 0.85 |
| 12-23 23:06 | +10 stop | XRP | DOWN | 0.60 | 0.77 | 1.40 |
| 12-23 23:06 | +10 stop | ETH | DOWN | 0.70 | 0.84 | 1.15 |
| 12-23 23:06 | +20 | ETH | DOWN | 0.70 | open |  |
| 12-23 23:06 | +15 | ETH | DOWN | 0.70 | open |  |
| 12-23 23:06 | +10 | ETH | DOWN | 0.70 | 0.84 | 1.15 |
| 12-23 23:06 | +5 | ETH | DOWN | 0.70 | 0.77 | 0.42 |
| 12-23 23:06 | +10 stop | HYPE | DOWN | 0.61 | 0.35 | -2.93 |
| 12-23 23:06 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-23 23:06 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-23 23:06 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-23 23:06 | +5 | HYPE | DOWN | 0.61 | 0.69 | 0.48 |
| 12-23 23:04 | +10 stop | XRP | DOWN | 0.62 | 0.47 | -1.85 |
| 12-23 23:04 | +5 | SOL | DOWN | 0.68 | open |  |
| 12-23 23:02 | +5 | XRP | DOWN | 0.71 | 0.77 | 0.32 |
| 12-23 23:02 | +10 stop | NEAR | DOWN | 0.67 | 0.77 | 0.71 |
| 12-23 23:02 | +10 stop | ZEC | DOWN | 0.63 | 0.43 | -2.34 |
| 12-23 23:02 | +10 | ZEC | DOWN | 0.63 | 0.73 | 0.70 |
| 12-23 23:02 | +5 | ZEC | DOWN | 0.63 | 0.73 | 0.70 |
| 12-23 23:02 | +10 stop | SOL | DOWN | 0.66 | 0.44 | -2.54 |
| 12-23 23:02 | +20 | SOL | DOWN | 0.66 | open |  |
| 12-23 23:02 | +15 | SOL | DOWN | 0.66 | open |  |
| 12-23 23:02 | +10 | SOL | DOWN | 0.66 | open |  |
