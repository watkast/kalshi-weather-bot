# Range-Scalp Bot

*Updated Tue Dec 29 17:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105873 | 92363 | 13510 (280) | 6 | $-28435.09 | -4.3% |
| **+10¢** | 78259 | 62422 | 15837 (348) | 6 | $-27144.30 | -5.5% |
| **+15¢** | 65443 | 48419 | 17024 (435) | 7 | $-24372.67 | -5.9% |
| **+20¢** | 58256 | 40351 | 17905 (536) | 7 | $-21899.80 | -6.0% |
| **+10¢ (15¢ stop)** | 127399 | 127020 | 379 (227) | 5 | $-45109.85 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 17:07 | +10 stop | BTC | DOWN | 0.55 | open |  |
| 12-29 17:07 | +10 stop | ETH | UP | 0.66 | open |  |
| 12-29 17:06 | +10 stop | BNB | UP | 0.71 | open |  |
| 12-29 17:06 | +10 stop | BTC | UP | 0.43 | 0.56 | 0.94 |
| 12-29 17:06 | +10 stop | XRP | DOWN | 0.71 | 0.81 | 0.74 |
| 12-29 17:06 | +5 | XRP | DOWN | 0.71 | 0.76 | 0.26 |
| 12-29 17:06 | +10 stop | HYPE | UP | 0.61 | open |  |
| 12-29 17:06 | +10 stop | SOL | UP | 0.64 | open |  |
| 12-29 17:04 | +10 stop | ETH | UP | 0.56 | 0.70 | 1.07 |
| 12-29 17:04 | +10 stop | HYPE | UP | 0.53 | 0.64 | 0.75 |
| 12-29 17:04 | +10 stop | NEAR | UP | 0.64 | 0.77 | 1.00 |
| 12-29 17:04 | +10 | NEAR | UP | 0.64 | 0.77 | 1.00 |
| 12-29 17:04 | +10 stop | SOL | UP | 0.55 | 0.65 | 0.66 |
| 12-29 17:04 | +10 stop | BNB | UP | 0.64 | 0.47 | -2.05 |
| 12-29 17:03 | +5 | NEAR | UP | 0.66 | 0.73 | 0.40 |
| 12-29 17:02 | +5 | SOL | DOWN | 0.61 | open |  |
| 12-29 17:02 | +10 stop | BNB | DOWN | 0.57 | 0.34 | -2.64 |
| 12-29 17:02 | +20 | BNB | DOWN | 0.57 | open |  |
| 12-29 17:02 | +15 | BNB | DOWN | 0.57 | open |  |
| 12-29 17:02 | +10 | BNB | DOWN | 0.57 | open |  |
| 12-29 17:02 | +5 | BNB | DOWN | 0.57 | open |  |
| 12-29 17:02 | +10 stop | ETH | DOWN | 0.57 | 0.42 | -1.86 |
| 12-29 17:02 | +20 | ETH | DOWN | 0.57 | open |  |
| 12-29 17:02 | +15 | ETH | DOWN | 0.57 | open |  |
| 12-29 17:02 | +10 | ETH | DOWN | 0.57 | open |  |
| 12-29 17:02 | +5 | ETH | DOWN | 0.57 | open |  |
| 12-29 17:02 | +10 stop | BTC | DOWN | 0.63 | 0.48 | -1.85 |
| 12-29 17:02 | +20 | BTC | DOWN | 0.63 | open |  |
| 12-29 17:02 | +15 | BTC | DOWN | 0.63 | open |  |
| 12-29 17:02 | +10 | BTC | DOWN | 0.63 | open |  |
| 12-29 17:02 | +5 | BTC | DOWN | 0.63 | open |  |
| 12-29 17:02 | +10 stop | HYPE | DOWN | 0.61 | 0.41 | -2.34 |
| 12-29 17:02 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-29 17:02 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-29 17:02 | +10 | HYPE | DOWN | 0.61 | open |  |
| 12-29 17:02 | +5 | HYPE | DOWN | 0.61 | open |  |
| 12-29 17:02 | +10 stop | SOL | DOWN | 0.60 | 0.44 | -1.95 |
| 12-29 17:02 | +20 | SOL | DOWN | 0.60 | open |  |
| 12-29 17:02 | +15 | SOL | DOWN | 0.60 | open |  |
| 12-29 17:02 | +10 | SOL | DOWN | 0.59 | open |  |
