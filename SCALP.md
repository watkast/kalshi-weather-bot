# Range-Scalp Bot

*Updated Wed Dec 23 00:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96647 | 84310 | 12337 (251) | 2 | $-25971.08 | -4.3% |
| **+10¢** | 71561 | 57123 | 14438 (307) | 2 | $-24602.28 | -5.5% |
| **+15¢** | 59905 | 44371 | 15534 (391) | 2 | $-22080.81 | -5.9% |
| **+20¢** | 53261 | 36920 | 16341 (481) | 2 | $-19956.09 | -6.0% |
| **+10¢ (15¢ stop)** | 116643 | 116301 | 342 (203) | 2 | $-42087.34 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 00:45 | +10 stop | SOL | DOWN | 0.57 | open |  |
| 12-23 00:45 | +20 | SOL | DOWN | 0.57 | open |  |
| 12-23 00:45 | +15 | SOL | DOWN | 0.57 | open |  |
| 12-23 00:45 | +10 | SOL | DOWN | 0.57 | open |  |
| 12-23 00:45 | +5 | SOL | DOWN | 0.57 | open |  |
| 12-23 00:45 | +10 stop | BNB | UP | 0.55 | open |  |
| 12-23 00:45 | +20 | BNB | UP | 0.55 | open |  |
| 12-23 00:45 | +15 | BNB | UP | 0.55 | open |  |
| 12-23 00:45 | +10 | BNB | UP | 0.55 | open |  |
| 12-23 00:45 | +5 | BNB | UP | 0.55 | open |  |
| 12-23 00:42 | +10 stop | HYPE | UP | 0.66 | 0.82 | 1.33 |
| 12-23 00:42 | +20 | HYPE | UP | 0.66 | 0.96 | 2.82 |
| 12-23 00:42 | +15 | HYPE | UP | 0.67 | 0.82 | 1.23 |
| 12-23 00:42 | +10 | HYPE | UP | 0.67 | 0.82 | 1.23 |
| 12-23 00:42 | +5 | HYPE | UP | 0.67 | 0.75 | 0.50 |
| 12-23 00:41 | +10 stop | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-23 00:41 | +20 | BTC | DOWN | 0.64 | 0.86 | 1.94 |
| 12-23 00:41 | +15 | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-23 00:41 | +10 | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-23 00:41 | +5 | BTC | DOWN | 0.63 | 0.81 | 1.52 |
| 12-23 00:41 | +10 stop | BNB | UP | 0.57 | 0.81 | 2.11 |
| 12-23 00:41 | +20 | BNB | UP | 0.57 | 0.81 | 2.11 |
| 12-23 00:41 | +15 | BNB | UP | 0.58 | 0.81 | 2.01 |
| 12-23 00:41 | +10 | BNB | UP | 0.58 | 0.81 | 2.01 |
| 12-23 00:41 | +5 | BNB | UP | 0.58 | 0.81 | 2.01 |
| 12-23 00:41 | +10 stop | ETH | DOWN | 0.69 | 0.54 | -1.83 |
| 12-23 00:41 | +20 | ETH | DOWN | 0.69 | 0.92 | 2.07 |
| 12-23 00:41 | +15 | ETH | DOWN | 0.69 | 0.88 | 1.67 |
| 12-23 00:41 | +10 | ETH | DOWN | 0.69 | 0.88 | 1.67 |
| 12-23 00:41 | +5 | ETH | DOWN | 0.69 | 0.88 | 1.67 |
| 12-23 00:39 | +10 stop | ZEC | UP | 0.53 | 0.65 | 0.86 |
| 12-23 00:37 | +10 stop | ZEC | DOWN | 0.57 | 0.40 | -2.05 |
| 12-23 00:35 | +5 | NEAR | DOWN | 0.65 | 0.71 | 0.29 |
| 12-23 00:34 | +10 stop | ETH | DOWN | 0.60 | 0.74 | 1.09 |
| 12-23 00:34 | +20 | ETH | DOWN | 0.60 | 0.80 | 1.71 |
| 12-23 00:34 | +15 | ETH | DOWN | 0.60 | 0.80 | 1.71 |
| 12-23 00:34 | +10 | ETH | DOWN | 0.60 | 0.74 | 1.09 |
| 12-23 00:34 | +5 | ETH | DOWN | 0.60 | 0.67 | 0.37 |
| 12-23 00:34 | +5 | ZEC | UP | 0.66 | 0.73 | 0.41 |
| 12-23 00:33 | +5 | BTC | DOWN | 0.67 | 0.80 | 1.02 |
