# Range-Scalp Bot

*Updated Wed Dec 30 13:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106845 | 93217 | 13628 (282) | 5 | $-28656.42 | -4.3% |
| **+10¢** | 78992 | 63015 | 15977 (351) | 6 | $-27318.05 | -5.5% |
| **+15¢** | 66060 | 48886 | 17174 (441) | 7 | $-24500.09 | -5.9% |
| **+20¢** | 58785 | 40722 | 18063 (543) | 7 | $-22049.61 | -6.0% |
| **+10¢ (15¢ stop)** | 128502 | 128115 | 387 (232) | 3 | $-45396.70 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 13:05 | +10 stop | ZEC | UP | 0.51 | 0.61 | 0.65 |
| 12-30 13:04 | +10 stop | BNB | DOWN | 0.61 | open |  |
| 12-30 13:04 | +10 | BNB | DOWN | 0.61 | open |  |
| 12-30 13:04 | +5 | BNB | DOWN | 0.61 | open |  |
| 12-30 13:04 | +10 stop | DOGE | UP | 0.70 | open |  |
| 12-30 13:04 | +10 stop | ETH | DOWN | 0.59 | open |  |
| 12-30 13:04 | +20 | ETH | DOWN | 0.59 | open |  |
| 12-30 13:04 | +15 | ETH | DOWN | 0.59 | open |  |
| 12-30 13:04 | +10 | ETH | DOWN | 0.61 | open |  |
| 12-30 13:04 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-30 13:04 | +10 stop | SOL | DOWN | 0.55 | 0.66 | 0.76 |
| 12-30 13:04 | +20 | SOL | DOWN | 0.55 | open |  |
| 12-30 13:04 | +15 | SOL | DOWN | 0.55 | open |  |
| 12-30 13:04 | +10 | SOL | DOWN | 0.55 | 0.66 | 0.76 |
| 12-30 13:04 | +5 | SOL | DOWN | 0.55 | 0.60 | 0.15 |
| 12-30 13:03 | +10 stop | XRP | UP | 0.57 | 0.67 | 0.66 |
| 12-30 13:03 | +5 | DOGE | DOWN | 0.58 | open |  |
| 12-30 13:03 | +10 stop | ZEC | DOWN | 0.60 | 0.45 | -1.85 |
| 12-30 13:03 | +20 | ZEC | DOWN | 0.60 | open |  |
| 12-30 13:03 | +15 | ZEC | DOWN | 0.60 | open |  |
| 12-30 13:03 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-30 13:03 | +5 | ZEC | DOWN | 0.62 | open |  |
| 12-30 13:02 | +5 | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-30 13:01 | +10 stop | XRP | DOWN | 0.66 | 0.41 | -2.83 |
| 12-30 13:01 | +20 | XRP | DOWN | 0.66 | open |  |
| 12-30 13:01 | +15 | XRP | DOWN | 0.66 | open |  |
| 12-30 13:01 | +10 | XRP | DOWN | 0.66 | open |  |
| 12-30 13:01 | +5 | XRP | DOWN | 0.66 | open |  |
| 12-30 13:01 | +10 stop | NEAR | UP | 0.62 | 0.75 | 0.99 |
| 12-30 13:01 | +20 | NEAR | UP | 0.62 | 0.83 | 1.83 |
| 12-30 13:01 | +15 | NEAR | UP | 0.62 | 0.80 | 1.51 |
| 12-30 13:01 | +10 | NEAR | UP | 0.62 | 0.75 | 0.99 |
| 12-30 13:01 | +5 | NEAR | UP | 0.62 | 0.67 | 0.17 |
| 12-30 13:01 | +10 stop | DOGE | DOWN | 0.69 | 0.49 | -2.33 |
| 12-30 13:01 | +20 | DOGE | DOWN | 0.69 | open |  |
| 12-30 13:01 | +15 | DOGE | DOWN | 0.69 | open |  |
| 12-30 13:01 | +10 | DOGE | DOWN | 0.69 | open |  |
| 12-30 13:01 | +5 | DOGE | DOWN | 0.69 | 0.76 | 0.42 |
| 12-30 13:01 | +5 | HYPE | UP | 0.63 | 0.74 | 0.79 |
| 12-30 13:00 | +10 stop | BNB | DOWN | 0.70 | 0.82 | 0.94 |
