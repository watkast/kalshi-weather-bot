# Range-Scalp Bot

*Updated Tue Dec 22 12:04 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95992 | 83730 | 12262 (251) | 6 | $-25828.35 | -4.3% |
| **+10¢** | 71071 | 56724 | 14347 (307) | 7 | $-24490.36 | -5.5% |
| **+15¢** | 59489 | 44055 | 15434 (391) | 7 | $-21964.79 | -5.9% |
| **+20¢** | 52898 | 36667 | 16231 (481) | 7 | $-19809.59 | -6.0% |
| **+10¢ (15¢ stop)** | 115892 | 115555 | 337 (202) | 7 | $-41871.03 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 12:04 | +5 | XRP | UP | 0.66 | open |  |
| 12-22 12:04 | +10 stop | SOL | UP | 0.57 | open |  |
| 12-22 12:04 | +5 | BTC | UP | 0.67 | open |  |
| 12-22 12:04 | +10 stop | BNB | UP | 0.68 | open |  |
| 12-22 12:04 | +20 | BNB | UP | 0.68 | open |  |
| 12-22 12:04 | +15 | BNB | UP | 0.68 | open |  |
| 12-22 12:04 | +10 | BNB | UP | 0.67 | open |  |
| 12-22 12:04 | +5 | BNB | UP | 0.67 | open |  |
| 12-22 12:03 | +10 stop | NEAR | DOWN | 0.57 | open |  |
| 12-22 12:03 | +10 stop | HYPE | UP | 0.70 | open |  |
| 12-22 12:03 | +20 | HYPE | UP | 0.70 | open |  |
| 12-22 12:03 | +15 | HYPE | UP | 0.70 | open |  |
| 12-22 12:03 | +10 | HYPE | UP | 0.71 | open |  |
| 12-22 12:03 | +5 | HYPE | UP | 0.71 | 0.76 | 0.23 |
| 12-22 12:03 | +10 stop | XRP | UP | 0.62 | open |  |
| 12-22 12:03 | +20 | XRP | UP | 0.62 | open |  |
| 12-22 12:03 | +15 | XRP | UP | 0.63 | open |  |
| 12-22 12:03 | +10 | XRP | UP | 0.63 | open |  |
| 12-22 12:03 | +5 | XRP | UP | 0.63 | 0.68 | 0.17 |
| 12-22 12:01 | +10 stop | SOL | UP | 0.68 | 0.49 | -2.24 |
| 12-22 12:01 | +20 | SOL | UP | 0.68 | open |  |
| 12-22 12:01 | +15 | SOL | UP | 0.68 | open |  |
| 12-22 12:01 | +10 | SOL | UP | 0.68 | open |  |
| 12-22 12:01 | +5 | SOL | UP | 0.68 | open |  |
| 12-22 12:01 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-22 12:01 | +20 | BTC | UP | 0.70 | open |  |
| 12-22 12:01 | +15 | BTC | UP | 0.70 | open |  |
| 12-22 12:01 | +10 | BTC | UP | 0.70 | open |  |
| 12-22 12:01 | +5 | BTC | UP | 0.70 | 0.75 | 0.21 |
| 12-22 12:01 | +10 stop | NEAR | UP | 0.62 | 0.47 | -1.85 |
| 12-22 12:01 | +20 | NEAR | UP | 0.62 | open |  |
| 12-22 12:01 | +15 | NEAR | UP | 0.61 | open |  |
| 12-22 12:01 | +10 | NEAR | UP | 0.61 | open |  |
| 12-22 12:01 | +5 | NEAR | UP | 0.61 | open |  |
| 12-22 12:01 | +10 stop | DOGE | UP | 0.63 | open |  |
| 12-22 12:01 | +20 | DOGE | UP | 0.63 | open |  |
| 12-22 12:01 | +15 | DOGE | UP | 0.65 | open |  |
| 12-22 12:01 | +10 | DOGE | UP | 0.65 | open |  |
| 12-22 12:01 | +5 | DOGE | UP | 0.65 | open |  |
| 12-22 11:54 | +10 stop | ZEC | DOWN | 0.62 | 0.73 | 0.80 |
