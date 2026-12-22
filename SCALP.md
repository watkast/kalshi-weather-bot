# Range-Scalp Bot

*Updated Tue Dec 22 07:18 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95647 | 83435 | 12212 (251) | 5 | $-25663.50 | -4.3% |
| **+10¢** | 70845 | 56558 | 14287 (307) | 7 | $-24283.26 | -5.5% |
| **+15¢** | 59290 | 43922 | 15368 (391) | 9 | $-21757.78 | -5.9% |
| **+20¢** | 52724 | 36562 | 16162 (481) | 9 | $-19593.94 | -5.9% |
| **+10¢ (15¢ stop)** | 115487 | 115150 | 337 (202) | 2 | $-41727.11 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 07:17 | +10 stop | BNB | UP | 0.53 | 0.63 | 0.65 |
| 12-22 07:17 | +20 | BNB | UP | 0.53 | open |  |
| 12-22 07:17 | +15 | BNB | UP | 0.53 | open |  |
| 12-22 07:17 | +10 | BNB | UP | 0.53 | 0.63 | 0.65 |
| 12-22 07:17 | +5 | BNB | UP | 0.53 | 0.59 | 0.25 |
| 12-22 07:17 | +10 stop | ETH | UP | 0.59 | 0.69 | 0.68 |
| 12-22 07:17 | +20 | ETH | UP | 0.59 | open |  |
| 12-22 07:17 | +15 | ETH | UP | 0.59 | open |  |
| 12-22 07:17 | +10 | ETH | UP | 0.59 | 0.69 | 0.68 |
| 12-22 07:17 | +5 | ETH | UP | 0.59 | 0.69 | 0.68 |
| 12-22 07:16 | +10 stop | DOGE | UP | 0.63 | open |  |
| 12-22 07:16 | +20 | DOGE | UP | 0.63 | open |  |
| 12-22 07:16 | +15 | DOGE | UP | 0.63 | open |  |
| 12-22 07:16 | +10 | DOGE | UP | 0.63 | open |  |
| 12-22 07:16 | +5 | DOGE | UP | 0.62 | 0.70 | 0.48 |
| 12-22 07:16 | +5 | XRP | DOWN | 0.59 | open |  |
| 12-22 07:15 | +10 stop | NEAR | DOWN | 0.69 | 0.49 | -2.33 |
| 12-22 07:15 | +20 | NEAR | DOWN | 0.69 | open |  |
| 12-22 07:15 | +15 | NEAR | DOWN | 0.69 | open |  |
| 12-22 07:15 | +10 | NEAR | DOWN | 0.69 | open |  |
| 12-22 07:15 | +5 | NEAR | DOWN | 0.69 | open |  |
| 12-22 07:15 | +10 stop | SOL | DOWN | 0.64 | 0.45 | -2.27 |
| 12-22 07:15 | +20 | SOL | DOWN | 0.64 | open |  |
| 12-22 07:15 | +15 | SOL | DOWN | 0.64 | open |  |
| 12-22 07:15 | +10 | SOL | DOWN | 0.64 | open |  |
| 12-22 07:15 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-22 07:15 | +10 stop | HYPE | DOWN | 0.62 | 0.46 | -1.95 |
| 12-22 07:15 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-22 07:15 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-22 07:15 | +10 | HYPE | DOWN | 0.63 | open |  |
| 12-22 07:15 | +5 | HYPE | DOWN | 0.63 | open |  |
| 12-22 07:15 | +10 stop | ZEC | DOWN | 0.63 | open |  |
| 12-22 07:15 | +20 | ZEC | DOWN | 0.63 | open |  |
| 12-22 07:15 | +15 | ZEC | DOWN | 0.63 | open |  |
| 12-22 07:15 | +10 | ZEC | DOWN | 0.63 | open |  |
| 12-22 07:15 | +5 | ZEC | DOWN | 0.63 | 0.71 | 0.48 |
| 12-22 07:15 | +10 stop | XRP | DOWN | 0.59 | 0.44 | -1.85 |
| 12-22 07:15 | +20 | XRP | DOWN | 0.59 | open |  |
| 12-22 07:15 | +15 | XRP | DOWN | 0.59 | open |  |
| 12-22 07:15 | +10 | XRP | DOWN | 0.58 | open |  |
