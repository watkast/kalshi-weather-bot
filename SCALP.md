# Range-Scalp Bot

*Updated Tue Dec 22 10:32 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95892 | 83653 | 12239 (251) | 3 | $-25719.91 | -4.3% |
| **+10¢** | 70998 | 56678 | 14320 (307) | 4 | $-24362.98 | -5.5% |
| **+15¢** | 59432 | 44029 | 15403 (391) | 5 | $-21809.69 | -5.9% |
| **+20¢** | 52844 | 36645 | 16199 (481) | 5 | $-19651.85 | -5.9% |
| **+10¢ (15¢ stop)** | 115749 | 115412 | 337 (202) | 3 | $-41798.94 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 10:31 | +10 stop | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-22 10:31 | +20 | ETH | DOWN | 0.54 | open |  |
| 12-22 10:31 | +15 | ETH | DOWN | 0.54 | open |  |
| 12-22 10:31 | +10 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-22 10:31 | +5 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-22 10:31 | +10 stop | XRP | DOWN | 0.50 | 0.62 | 0.85 |
| 12-22 10:31 | +20 | XRP | DOWN | 0.50 | open |  |
| 12-22 10:31 | +15 | XRP | DOWN | 0.53 | open |  |
| 12-22 10:31 | +10 | XRP | DOWN | 0.53 | open |  |
| 12-22 10:31 | +5 | XRP | DOWN | 0.53 | 0.58 | 0.14 |
| 12-22 10:31 | +10 stop | SOL | UP | 0.60 | open |  |
| 12-22 10:31 | +20 | SOL | UP | 0.61 | open |  |
| 12-22 10:31 | +15 | SOL | UP | 0.61 | open |  |
| 12-22 10:31 | +10 | SOL | UP | 0.61 | open |  |
| 12-22 10:31 | +5 | SOL | UP | 0.62 | open |  |
| 12-22 10:31 | +10 stop | BNB | UP | 0.52 | open |  |
| 12-22 10:31 | +20 | BNB | UP | 0.52 | open |  |
| 12-22 10:31 | +15 | BNB | UP | 0.53 | open |  |
| 12-22 10:31 | +10 | BNB | UP | 0.53 | open |  |
| 12-22 10:31 | +5 | BNB | UP | 0.53 | open |  |
| 12-22 10:31 | +10 stop | DOGE | UP | 0.60 | open |  |
| 12-22 10:31 | +20 | DOGE | UP | 0.60 | open |  |
| 12-22 10:31 | +15 | DOGE | UP | 0.61 | open |  |
| 12-22 10:31 | +10 | DOGE | UP | 0.61 | open |  |
| 12-22 10:31 | +5 | DOGE | UP | 0.61 | open |  |
| 12-22 10:27 | +10 stop | XRP | DOWN | 0.40 | 0.55 | 1.15 |
| 12-22 10:27 | +20 | XRP | DOWN | 0.40 | 0.73 | 2.99 |
| 12-22 10:27 | +15 | XRP | DOWN | 0.40 | 0.55 | 1.15 |
| 12-22 10:27 | +10 | XRP | DOWN | 0.40 | 0.55 | 1.15 |
| 12-22 10:27 | +5 | XRP | DOWN | 0.40 | 0.55 | 1.15 |
| 12-22 10:26 | +10 stop | DOGE | DOWN | 0.62 | 0.29 | -3.61 |
| 12-22 10:26 | +20 | DOGE | DOWN | 0.62 | yes | -6.36 |
| 12-22 10:26 | +15 | DOGE | DOWN | 0.62 | yes | -6.36 |
| 12-22 10:26 | +10 | DOGE | DOWN | 0.62 | yes | -6.36 |
| 12-22 10:26 | +5 | DOGE | DOWN | 0.62 | yes | -6.36 |
| 12-22 10:26 | +10 stop | SOL | UP | 0.67 | 0.85 | 1.55 |
| 12-22 10:26 | +10 stop | ETH | DOWN | 0.65 | 0.49 | -1.94 |
| 12-22 10:26 | +20 | ETH | DOWN | 0.65 | yes | -6.66 |
| 12-22 10:26 | +15 | ETH | DOWN | 0.65 | yes | -6.66 |
| 12-22 10:26 | +10 | ETH | DOWN | 0.65 | yes | -6.66 |
