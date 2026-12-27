# Range-Scalp Bot

*Updated Sun Dec 27 00:54 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102278 | 89255 | 13023 (268) | 8 | $-27263.60 | -4.2% |
| **+10¢** | 75636 | 60375 | 15261 (327) | 7 | $-25979.69 | -5.5% |
| **+15¢** | 63265 | 46872 | 16393 (410) | 8 | $-23178.69 | -5.8% |
| **+20¢** | 56283 | 39025 | 17258 (509) | 8 | $-20901.25 | -5.9% |
| **+10¢ (15¢ stop)** | 123132 | 122766 | 366 (219) | 1 | $-43801.28 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 00:52 | +10 stop | XRP | DOWN | 0.67 | open |  |
| 12-27 00:51 | +10 stop | NEAR | DOWN | 0.60 | 0.76 | 1.30 |
| 12-27 00:51 | +10 stop | ZEC | DOWN | 0.57 | 0.75 | 1.48 |
| 12-27 00:50 | +10 stop | HYPE | UP | 0.59 | 0.76 | 1.44 |
| 12-27 00:50 | +10 stop | SOL | DOWN | 0.69 | 0.84 | 1.25 |
| 12-27 00:50 | +10 stop | BTC | DOWN | 0.71 | 0.81 | 0.74 |
| 12-27 00:50 | +10 stop | XRP | DOWN | 0.64 | 0.82 | 1.52 |
| 12-27 00:49 | +10 | BNB | DOWN | 0.70 | 0.81 | 0.84 |
| 12-27 00:49 | +5 | BNB | DOWN | 0.70 | 0.76 | 0.32 |
| 12-27 00:49 | +10 stop | NEAR | UP | 0.47 | 0.25 | -2.52 |
| 12-27 00:49 | +10 stop | BNB | DOWN | 0.70 | 0.81 | 0.84 |
| 12-27 00:49 | +10 stop | ETH | DOWN | 0.61 | 0.76 | 1.20 |
| 12-27 00:49 | +10 stop | BTC | DOWN | 0.55 | 0.68 | 0.96 |
| 12-27 00:49 | +10 stop | ZEC | UP | 0.61 | 0.43 | -2.15 |
| 12-27 00:49 | +20 | ZEC | UP | 0.61 | open |  |
| 12-27 00:49 | +15 | ZEC | UP | 0.61 | open |  |
| 12-27 00:49 | +10 | ZEC | UP | 0.61 | open |  |
| 12-27 00:49 | +5 | ZEC | UP | 0.61 | open |  |
| 12-27 00:48 | +5 | SOL | UP | 0.59 | open |  |
| 12-27 00:47 | +5 | DOGE | UP | 0.69 | open |  |
| 12-27 00:47 | +5 | ETH | UP | 0.63 | open |  |
| 12-27 00:47 | +5 | XRP | UP | 0.65 | open |  |
| 12-27 00:47 | +10 stop | BNB | UP | 0.60 | 0.44 | -1.95 |
| 12-27 00:47 | +10 stop | HYPE | UP | 0.63 | 0.76 | 1.00 |
| 12-27 00:47 | +10 stop | BTC | UP | 0.62 | 0.47 | -1.85 |
| 12-27 00:47 | +20 | BTC | UP | 0.62 | open |  |
| 12-27 00:47 | +15 | BTC | UP | 0.62 | open |  |
| 12-27 00:47 | +10 | BTC | UP | 0.62 | open |  |
| 12-27 00:47 | +5 | BTC | UP | 0.62 | open |  |
| 12-27 00:47 | +10 stop | ETH | UP | 0.60 | 0.44 | -1.95 |
| 12-27 00:47 | +20 | ETH | UP | 0.60 | open |  |
| 12-27 00:47 | +15 | ETH | UP | 0.60 | open |  |
| 12-27 00:47 | +10 | ETH | UP | 0.60 | open |  |
| 12-27 00:47 | +5 | ETH | UP | 0.60 | 0.68 | 0.47 |
| 12-27 00:47 | +10 stop | SOL | UP | 0.53 | 0.37 | -1.95 |
| 12-27 00:47 | +20 | SOL | UP | 0.53 | open |  |
| 12-27 00:47 | +15 | SOL | UP | 0.53 | open |  |
| 12-27 00:47 | +10 | SOL | UP | 0.53 | open |  |
| 12-27 00:47 | +5 | SOL | UP | 0.53 | 0.58 | 0.14 |
| 12-27 00:47 | +10 stop | XRP | UP | 0.62 | 0.42 | -2.35 |
