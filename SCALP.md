# Range-Scalp Bot

*Updated Fri Jan 01 08:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109305 | 95345 | 13960 (291) | 8 | $-29421.23 | -4.3% |
| **+10¢** | 80796 | 64433 | 16363 (362) | 7 | $-28070.43 | -5.5% |
| **+15¢** | 67541 | 49945 | 17596 (457) | 8 | $-25277.62 | -6.0% |
| **+20¢** | 60097 | 41602 | 18495 (560) | 8 | $-22676.33 | -6.0% |
| **+10¢ (15¢ stop)** | 131409 | 131013 | 396 (239) | 6 | $-46445.68 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 08:35 | +10 stop | DOGE | DOWN | 0.60 | 0.45 | -1.85 |
| 01-01 08:35 | +15 | DOGE | DOWN | 0.60 | open |  |
| 01-01 08:35 | +10 | DOGE | DOWN | 0.60 | open |  |
| 01-01 08:35 | +5 | DOGE | DOWN | 0.60 | open |  |
| 01-01 08:35 | +15 | BNB | DOWN | 0.69 | open |  |
| 01-01 08:35 | +5 | BNB | DOWN | 0.69 | open |  |
| 01-01 08:35 | +10 stop | XRP | DOWN | 0.69 | open |  |
| 01-01 08:35 | +15 | XRP | DOWN | 0.69 | open |  |
| 01-01 08:35 | +10 | XRP | DOWN | 0.69 | open |  |
| 01-01 08:35 | +5 | XRP | DOWN | 0.69 | open |  |
| 01-01 08:35 | +10 stop | HYPE | UP | 0.59 | open |  |
| 01-01 08:35 | +5 | HYPE | UP | 0.59 | open |  |
| 01-01 08:34 | +10 stop | BTC | DOWN | 0.64 | open |  |
| 01-01 08:34 | +10 | BTC | DOWN | 0.64 | open |  |
| 01-01 08:34 | +5 | BTC | DOWN | 0.64 | open |  |
| 01-01 08:34 | +10 stop | SOL | UP | 0.61 | open |  |
| 01-01 08:33 | +10 stop | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 01-01 08:33 | +5 | ZEC | UP | 0.64 | open |  |
| 01-01 08:32 | +10 stop | DOGE | DOWN | 0.58 | 0.72 | 1.07 |
| 01-01 08:32 | +20 | DOGE | DOWN | 0.57 | open |  |
| 01-01 08:32 | +15 | DOGE | DOWN | 0.57 | 0.72 | 1.17 |
| 01-01 08:32 | +10 | DOGE | DOWN | 0.57 | 0.72 | 1.17 |
| 01-01 08:32 | +5 | DOGE | DOWN | 0.57 | 0.65 | 0.46 |
| 01-01 08:32 | +10 stop | XRP | DOWN | 0.57 | 0.67 | 0.66 |
| 01-01 08:32 | +20 | XRP | DOWN | 0.57 | open |  |
| 01-01 08:32 | +15 | XRP | DOWN | 0.57 | 0.72 | 1.17 |
| 01-01 08:32 | +10 | XRP | DOWN | 0.57 | 0.67 | 0.66 |
| 01-01 08:32 | +5 | XRP | DOWN | 0.57 | 0.63 | 0.25 |
| 01-01 08:32 | +5 | BTC | DOWN | 0.67 | 0.73 | 0.30 |
| 01-01 08:32 | +10 stop | ETH | DOWN | 0.68 | open |  |
| 01-01 08:32 | +20 | ETH | DOWN | 0.68 | open |  |
| 01-01 08:32 | +15 | ETH | DOWN | 0.68 | open |  |
| 01-01 08:32 | +10 | ETH | DOWN | 0.68 | open |  |
| 01-01 08:32 | +10 stop | HYPE | DOWN | 0.65 | 0.40 | -2.83 |
| 01-01 08:31 | +5 | NEAR | UP | 0.68 | 0.76 | 0.51 |
| 01-01 08:31 | +10 stop | BNB | DOWN | 0.67 | 0.49 | -2.14 |
| 01-01 08:31 | +10 | BNB | DOWN | 0.67 | open |  |
| 01-01 08:31 | +5 | BNB | DOWN | 0.67 | 0.72 | 0.19 |
| 01-01 08:31 | +5 | ETH | DOWN | 0.71 | open |  |
| 01-01 08:31 | +10 stop | SOL | DOWN | 0.71 | 0.55 | -1.93 |
