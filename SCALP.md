# Range-Scalp Bot

*Updated Fri Dec 25 03:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99593 | 86875 | 12718 (258) | 7 | $-26828.97 | -4.3% |
| **+10¢** | 73697 | 58809 | 14888 (315) | 6 | $-25494.49 | -5.5% |
| **+15¢** | 61672 | 45674 | 15998 (399) | 7 | $-22762.24 | -5.9% |
| **+20¢** | 54848 | 38015 | 16833 (495) | 8 | $-20544.17 | -6.0% |
| **+10¢ (15¢ stop)** | 120013 | 119661 | 352 (209) | 3 | $-43034.02 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 03:35 | +5 | BTC | UP | 0.70 | open |  |
| 12-25 03:34 | +10 stop | ETH | DOWN | 0.57 | open |  |
| 12-25 03:34 | +5 | BTC | UP | 0.56 | 0.62 | 0.25 |
| 12-25 03:34 | +5 | ZEC | DOWN | 0.60 | 0.73 | 0.99 |
| 12-25 03:33 | +5 | BTC | UP | 0.58 | 0.64 | 0.25 |
| 12-25 03:33 | +10 stop | DOGE | UP | 0.60 | 0.75 | 1.19 |
| 12-25 03:33 | +10 stop | ZEC | DOWN | 0.53 | 0.73 | 1.68 |
| 12-25 03:33 | +20 | ZEC | DOWN | 0.53 | 0.73 | 1.68 |
| 12-25 03:33 | +15 | ZEC | DOWN | 0.53 | 0.73 | 1.68 |
| 12-25 03:33 | +10 | ZEC | DOWN | 0.53 | 0.73 | 1.68 |
| 12-25 03:33 | +5 | ZEC | DOWN | 0.53 | 0.60 | 0.35 |
| 12-25 03:32 | +10 stop | NEAR | DOWN | 0.65 | 0.50 | -1.84 |
| 12-25 03:32 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-25 03:32 | +5 | NEAR | DOWN | 0.65 | open |  |
| 12-25 03:32 | +10 stop | DOGE | DOWN | 0.56 | 0.34 | -2.54 |
| 12-25 03:32 | +20 | DOGE | DOWN | 0.56 | open |  |
| 12-25 03:32 | +15 | DOGE | DOWN | 0.56 | open |  |
| 12-25 03:32 | +10 | DOGE | DOWN | 0.56 | open |  |
| 12-25 03:32 | +5 | DOGE | DOWN | 0.56 | open |  |
| 12-25 03:32 | +10 stop | HYPE | DOWN | 0.61 | 0.78 | 1.40 |
| 12-25 03:32 | +5 | SOL | DOWN | 0.60 | open |  |
| 12-25 03:32 | +10 stop | ETH | DOWN | 0.61 | 0.44 | -2.05 |
| 12-25 03:32 | +20 | ETH | DOWN | 0.61 | open |  |
| 12-25 03:32 | +15 | ETH | DOWN | 0.61 | open |  |
| 12-25 03:32 | +10 | ETH | DOWN | 0.61 | open |  |
| 12-25 03:32 | +5 | ETH | DOWN | 0.61 | open |  |
| 12-25 03:32 | +10 stop | XRP | DOWN | 0.57 | open |  |
| 12-25 03:32 | +20 | XRP | DOWN | 0.57 | open |  |
| 12-25 03:32 | +15 | XRP | DOWN | 0.57 | open |  |
| 12-25 03:32 | +10 | XRP | DOWN | 0.57 | open |  |
| 12-25 03:32 | +5 | XRP | DOWN | 0.57 | open |  |
| 12-25 03:31 | +10 stop | BNB | DOWN | 0.65 | 0.78 | 1.01 |
| 12-25 03:31 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-25 03:31 | +15 | BNB | DOWN | 0.65 | 0.82 | 1.43 |
| 12-25 03:31 | +10 | BNB | DOWN | 0.65 | 0.78 | 1.01 |
| 12-25 03:31 | +5 | BNB | DOWN | 0.64 | 0.73 | 0.59 |
| 12-25 03:31 | +10 stop | SOL | UP | 0.49 | 0.61 | 0.85 |
| 12-25 03:31 | +20 | SOL | UP | 0.49 | open |  |
| 12-25 03:31 | +15 | SOL | UP | 0.49 | open |  |
| 12-25 03:31 | +10 | SOL | UP | 0.49 | 0.61 | 0.85 |
