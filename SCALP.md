# Range-Scalp Bot

*Updated Tue Dec 22 10:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95899 | 83660 | 12239 (251) | 5 | $-25717.32 | -4.3% |
| **+10¢** | 71003 | 56683 | 14320 (307) | 5 | $-24359.01 | -5.5% |
| **+15¢** | 59436 | 44033 | 15403 (391) | 5 | $-21803.62 | -5.8% |
| **+20¢** | 52848 | 36649 | 16199 (481) | 5 | $-19644.65 | -5.9% |
| **+10¢ (15¢ stop)** | 115761 | 115424 | 337 (202) | 0 | $-41799.57 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 10:35 | +10 stop | ETH | UP | 0.68 | 0.86 | 1.55 |
| 12-22 10:35 | +10 stop | ZEC | UP | 0.54 | 0.72 | 1.47 |
| 12-22 10:34 | +10 stop | NEAR | UP | 0.66 | 0.77 | 0.83 |
| 12-22 10:34 | +5 | ETH | DOWN | 0.56 | open |  |
| 12-22 10:33 | +10 stop | BNB | UP | 0.64 | 0.75 | 0.79 |
| 12-22 10:33 | +10 | BNB | UP | 0.63 | 0.75 | 0.89 |
| 12-22 10:33 | +5 | DOGE | UP | 0.67 | 0.81 | 1.14 |
| 12-22 10:33 | +5 | BNB | UP | 0.64 | 0.69 | 0.18 |
| 12-22 10:33 | +10 stop | BTC | UP | 0.55 | 0.74 | 1.58 |
| 12-22 10:33 | +20 | BTC | UP | 0.54 | 0.74 | 1.68 |
| 12-22 10:33 | +15 | BTC | UP | 0.54 | 0.74 | 1.68 |
| 12-22 10:33 | +10 | BTC | UP | 0.54 | 0.64 | 0.65 |
| 12-22 10:33 | +5 | BTC | UP | 0.54 | 0.64 | 0.65 |
| 12-22 10:33 | +10 stop | ETH | DOWN | 0.51 | 0.35 | -1.94 |
| 12-22 10:33 | +10 | ETH | DOWN | 0.51 | open |  |
| 12-22 10:33 | +5 | ETH | DOWN | 0.51 | 0.56 | 0.14 |
| 12-22 10:33 | +10 stop | HYPE | DOWN | 0.55 | 0.32 | -2.64 |
| 12-22 10:33 | +20 | HYPE | DOWN | 0.55 | open |  |
| 12-22 10:33 | +15 | HYPE | DOWN | 0.55 | open |  |
| 12-22 10:33 | +10 | HYPE | DOWN | 0.55 | open |  |
| 12-22 10:33 | +5 | HYPE | DOWN | 0.55 | open |  |
| 12-22 10:33 | +10 stop | ZEC | DOWN | 0.64 | 0.41 | -2.64 |
| 12-22 10:33 | +20 | ZEC | DOWN | 0.64 | open |  |
| 12-22 10:33 | +15 | ZEC | DOWN | 0.63 | open |  |
| 12-22 10:33 | +10 | ZEC | DOWN | 0.63 | open |  |
| 12-22 10:33 | +5 | ZEC | DOWN | 0.63 | open |  |
| 12-22 10:33 | +10 stop | NEAR | DOWN | 0.53 | 0.36 | -2.05 |
| 12-22 10:33 | +20 | NEAR | DOWN | 0.53 | open |  |
| 12-22 10:33 | +15 | NEAR | DOWN | 0.53 | open |  |
| 12-22 10:33 | +10 | NEAR | DOWN | 0.53 | open |  |
| 12-22 10:33 | +5 | NEAR | DOWN | 0.53 | open |  |
| 12-22 10:32 | +5 | XRP | DOWN | 0.55 | open |  |
| 12-22 10:31 | +10 stop | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-22 10:31 | +20 | ETH | DOWN | 0.54 | open |  |
| 12-22 10:31 | +15 | ETH | DOWN | 0.54 | open |  |
| 12-22 10:31 | +10 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-22 10:31 | +5 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-22 10:31 | +10 stop | XRP | DOWN | 0.50 | 0.62 | 0.85 |
| 12-22 10:31 | +20 | XRP | DOWN | 0.50 | open |  |
| 12-22 10:31 | +15 | XRP | DOWN | 0.53 | open |  |
