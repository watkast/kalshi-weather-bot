# Range-Scalp Bot

*Updated Sun Dec 27 02:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102390 | 89351 | 13039 (268) | 0 | $-27313.58 | -4.2% |
| **+10¢** | 75709 | 60429 | 15280 (327) | 0 | $-26041.09 | -5.5% |
| **+15¢** | 63326 | 46909 | 16417 (410) | 0 | $-23261.70 | -5.9% |
| **+20¢** | 56338 | 39056 | 17282 (509) | 0 | $-20978.73 | -5.9% |
| **+10¢ (15¢ stop)** | 123240 | 122874 | 366 (219) | 0 | $-43829.07 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 02:10 | +10 stop | BNB | DOWN | 0.55 | 0.85 | 2.73 |
| 12-27 02:10 | +20 | BNB | DOWN | 0.54 | 0.85 | 2.83 |
| 12-27 02:10 | +15 | BNB | DOWN | 0.54 | 0.85 | 2.83 |
| 12-27 02:10 | +10 | BNB | DOWN | 0.54 | 0.85 | 2.83 |
| 12-27 02:10 | +5 | BNB | DOWN | 0.54 | 0.85 | 2.83 |
| 12-27 02:09 | +5 | SOL | DOWN | 0.70 | 0.78 | 0.52 |
| 12-27 02:09 | +10 stop | BTC | UP | 0.51 | 0.62 | 0.75 |
| 12-27 02:09 | +20 | BTC | UP | 0.51 | no | -5.28 |
| 12-27 02:09 | +15 | BTC | UP | 0.51 | no | -5.28 |
| 12-27 02:09 | +10 | BTC | UP | 0.51 | 0.62 | 0.75 |
| 12-27 02:09 | +5 | BTC | UP | 0.51 | 0.62 | 0.75 |
| 12-27 02:09 | +10 stop | SOL | UP | 0.49 | 0.21 | -3.10 |
| 12-27 02:09 | +20 | SOL | UP | 0.49 | no | -5.08 |
| 12-27 02:09 | +15 | SOL | UP | 0.48 | no | -4.98 |
| 12-27 02:09 | +10 | SOL | UP | 0.48 | no | -4.98 |
| 12-27 02:09 | +5 | SOL | UP | 0.48 | 0.56 | 0.44 |
| 12-27 02:09 | +10 stop | ZEC | UP | 0.64 | 0.46 | -2.15 |
| 12-27 02:09 | +20 | ZEC | UP | 0.64 | no | -6.57 |
| 12-27 02:09 | +15 | ZEC | UP | 0.64 | no | -6.57 |
| 12-27 02:09 | +10 | ZEC | UP | 0.64 | no | -6.57 |
| 12-27 02:09 | +5 | ZEC | UP | 0.64 | no | -6.57 |
| 12-27 02:09 | +10 stop | DOGE | DOWN | 0.66 | 0.81 | 1.23 |
| 12-27 02:08 | +10 stop | HYPE | UP | 0.45 | 0.55 | 0.64 |
| 12-27 02:08 | +15 | HYPE | UP | 0.45 | no | -4.68 |
| 12-27 02:08 | +10 | HYPE | UP | 0.45 | 0.55 | 0.64 |
| 12-27 02:08 | +5 | HYPE | UP | 0.45 | 0.55 | 0.64 |
| 12-27 02:08 | +10 stop | XRP | UP | 0.59 | 0.34 | -2.83 |
| 12-27 02:08 | +20 | XRP | UP | 0.57 | no | -5.88 |
| 12-27 02:08 | +15 | XRP | UP | 0.57 | no | -5.88 |
| 12-27 02:08 | +10 | XRP | UP | 0.57 | no | -5.88 |
| 12-27 02:08 | +5 | XRP | UP | 0.57 | no | -5.88 |
| 12-27 02:07 | +10 stop | DOGE | UP | 0.59 | 0.44 | -1.85 |
| 12-27 02:07 | +20 | DOGE | UP | 0.59 | no | -6.07 |
| 12-27 02:07 | +15 | DOGE | UP | 0.59 | no | -6.07 |
| 12-27 02:07 | +10 | DOGE | UP | 0.62 | no | -6.37 |
| 12-27 02:07 | +5 | DOGE | UP | 0.62 | no | -6.37 |
| 12-27 02:06 | +10 stop | NEAR | UP | 0.61 | 0.44 | -2.05 |
| 12-27 02:06 | +20 | NEAR | UP | 0.61 | no | -6.27 |
| 12-27 02:06 | +15 | NEAR | UP | 0.64 | no | -6.57 |
| 12-27 02:06 | +10 | NEAR | UP | 0.65 | no | -6.66 |
