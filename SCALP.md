# Range-Scalp Bot

*Updated Sat Nov 28 18:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 74828 | 65299 | 9529 (171) | 5 | $-19996.15 | -4.2% |
| **+10¢** | 55734 | 44604 | 11130 (217) | 7 | $-18620.18 | -5.3% |
| **+15¢** | 46660 | 34674 | 11986 (275) | 8 | $-16675.92 | -5.7% |
| **+20¢** | 41518 | 28898 | 12620 (343) | 9 | $-15071.73 | -5.8% |
| **+10¢ (15¢ stop)** | 91051 | 90831 | 220 (136) | 6 | $-33640.91 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 18:05 | +5 | DOGE | DOWN | 0.59 | open |  |
| 11-28 18:04 | +5 | SOL | UP | 0.48 | 0.58 | 0.64 |
| 11-28 18:04 | +10 stop | XRP | UP | 0.47 | 0.59 | 0.85 |
| 11-28 18:04 | +5 | XRP | UP | 0.47 | 0.59 | 0.85 |
| 11-28 18:04 | +10 stop | ETH | UP | 0.48 | 0.58 | 0.64 |
| 11-28 18:04 | +20 | ETH | UP | 0.48 | open |  |
| 11-28 18:04 | +15 | ETH | UP | 0.48 | open |  |
| 11-28 18:04 | +10 | ETH | UP | 0.48 | 0.58 | 0.64 |
| 11-28 18:04 | +5 | ETH | UP | 0.48 | 0.58 | 0.64 |
| 11-28 18:04 | +5 | NEAR | UP | 0.66 | open |  |
| 11-28 18:04 | +10 stop | BTC | UP | 0.62 | open |  |
| 11-28 18:04 | +20 | BTC | UP | 0.61 | open |  |
| 11-28 18:04 | +15 | BTC | UP | 0.61 | open |  |
| 11-28 18:04 | +10 | BTC | UP | 0.61 | open |  |
| 11-28 18:04 | +5 | BTC | UP | 0.61 | open |  |
| 11-28 18:03 | +5 | XRP | UP | 0.59 | 0.67 | 0.47 |
| 11-28 18:03 | +10 | BNB | DOWN | 0.61 | open |  |
| 11-28 18:03 | +5 | BNB | DOWN | 0.61 | open |  |
| 11-28 18:03 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.27 |
| 11-28 18:03 | +5 | DOGE | DOWN | 0.54 | 0.62 | 0.45 |
| 11-28 18:03 | +5 | ZEC | DOWN | 0.59 | open |  |
| 11-28 18:02 | +10 stop | HYPE | DOWN | 0.56 | 0.67 | 0.76 |
| 11-28 18:02 | +10 | HYPE | DOWN | 0.56 | 0.67 | 0.76 |
| 11-28 18:02 | +5 | HYPE | DOWN | 0.56 | 0.65 | 0.56 |
| 11-28 18:02 | +10 stop | NEAR | DOWN | 0.51 | open |  |
| 11-28 18:02 | +10 | NEAR | DOWN | 0.51 | open |  |
| 11-28 18:02 | +5 | NEAR | DOWN | 0.51 | 0.60 | 0.55 |
| 11-28 18:01 | +10 stop | SOL | UP | 0.54 | open |  |
| 11-28 18:01 | +20 | SOL | UP | 0.55 | open |  |
| 11-28 18:01 | +15 | SOL | UP | 0.55 | open |  |
| 11-28 18:01 | +10 | SOL | UP | 0.55 | open |  |
| 11-28 18:01 | +5 | SOL | UP | 0.55 | 0.61 | 0.25 |
| 11-28 18:01 | +10 stop | BNB | DOWN | 0.61 | open |  |
| 11-28 18:01 | +20 | BNB | DOWN | 0.62 | open |  |
| 11-28 18:01 | +15 | BNB | DOWN | 0.63 | open |  |
| 11-28 18:01 | +10 | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 11-28 18:01 | +5 | BNB | DOWN | 0.58 | 0.68 | 0.66 |
| 11-28 18:01 | +10 stop | HYPE | DOWN | 0.52 | 0.62 | 0.65 |
| 11-28 18:01 | +20 | HYPE | DOWN | 0.52 | open |  |
| 11-28 18:01 | +15 | HYPE | DOWN | 0.52 | 0.67 | 1.16 |
