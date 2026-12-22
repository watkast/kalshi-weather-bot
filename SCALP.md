# Range-Scalp Bot

*Updated Tue Dec 22 02:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95450 | 83267 | 12183 (250) | 6 | $-25584.52 | -4.3% |
| **+10¢** | 70696 | 56448 | 14248 (306) | 7 | $-24168.47 | -5.4% |
| **+15¢** | 59158 | 43831 | 15327 (390) | 7 | $-21647.57 | -5.8% |
| **+20¢** | 52609 | 36492 | 16117 (480) | 7 | $-19473.32 | -5.9% |
| **+10¢ (15¢ stop)** | 115239 | 114908 | 331 (199) | 6 | $-41626.66 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 02:03 | +10 stop | BTC | UP | 0.66 | open |  |
| 12-22 02:03 | +20 | BTC | UP | 0.66 | open |  |
| 12-22 02:03 | +15 | BTC | UP | 0.66 | open |  |
| 12-22 02:03 | +10 | BTC | UP | 0.66 | open |  |
| 12-22 02:03 | +5 | BTC | UP | 0.66 | open |  |
| 12-22 02:03 | +5 | XRP | UP | 0.64 | open |  |
| 12-22 02:03 | +5 | ETH | UP | 0.61 | open |  |
| 12-22 02:03 | +5 | SOL | UP | 0.65 | open |  |
| 12-22 02:02 | +10 stop | ZEC | DOWN | 0.56 | 0.41 | -1.85 |
| 12-22 02:02 | +20 | ZEC | DOWN | 0.56 | open |  |
| 12-22 02:02 | +15 | ZEC | DOWN | 0.56 | open |  |
| 12-22 02:02 | +10 | ZEC | DOWN | 0.56 | open |  |
| 12-22 02:02 | +5 | ZEC | DOWN | 0.58 | open |  |
| 12-22 02:02 | +10 stop | BNB | UP | 0.70 | open |  |
| 12-22 02:02 | +20 | BNB | UP | 0.70 | open |  |
| 12-22 02:02 | +15 | BNB | UP | 0.70 | open |  |
| 12-22 02:02 | +10 | BNB | UP | 0.70 | open |  |
| 12-22 02:02 | +5 | BNB | UP | 0.70 | 0.75 | 0.21 |
| 12-22 02:01 | +10 stop | NEAR | DOWN | 0.59 | open |  |
| 12-22 02:01 | +20 | NEAR | DOWN | 0.58 | open |  |
| 12-22 02:01 | +15 | NEAR | DOWN | 0.59 | open |  |
| 12-22 02:01 | +10 | NEAR | DOWN | 0.59 | open |  |
| 12-22 02:01 | +5 | NEAR | DOWN | 0.59 | open |  |
| 12-22 02:01 | +10 stop | XRP | UP | 0.68 | open |  |
| 12-22 02:01 | +20 | XRP | UP | 0.68 | open |  |
| 12-22 02:01 | +15 | XRP | UP | 0.68 | open |  |
| 12-22 02:01 | +10 | XRP | UP | 0.68 | open |  |
| 12-22 02:01 | +5 | XRP | UP | 0.68 | 0.74 | 0.30 |
| 12-22 02:01 | +10 stop | ETH | UP | 0.69 | open |  |
| 12-22 02:01 | +20 | ETH | UP | 0.69 | open |  |
| 12-22 02:01 | +15 | ETH | UP | 0.69 | open |  |
| 12-22 02:01 | +10 | ETH | UP | 0.69 | open |  |
| 12-22 02:01 | +5 | ETH | UP | 0.69 | 0.76 | 0.44 |
| 12-22 02:01 | +10 stop | SOL | UP | 0.65 | open |  |
| 12-22 02:01 | +20 | SOL | UP | 0.65 | open |  |
| 12-22 02:01 | +15 | SOL | UP | 0.65 | open |  |
| 12-22 02:01 | +10 | SOL | UP | 0.65 | open |  |
| 12-22 02:01 | +5 | SOL | UP | 0.65 | 0.74 | 0.60 |
| 12-22 01:48 | +5 | NEAR | UP | 0.67 | 0.74 | 0.40 |
| 12-22 01:47 | +10 stop | DOGE | UP | 0.69 | 0.79 | 0.73 |
