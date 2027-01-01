# Range-Scalp Bot

*Updated Fri Jan 01 18:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109666 | 95665 | 14001 (291) | 5 | $-29498.07 | -4.3% |
| **+10¢** | 81079 | 64670 | 16409 (362) | 6 | $-28103.91 | -5.5% |
| **+15¢** | 67779 | 50138 | 17641 (457) | 6 | $-25256.37 | -5.9% |
| **+20¢** | 60315 | 41775 | 18540 (560) | 6 | $-22601.24 | -6.0% |
| **+10¢ (15¢ stop)** | 131825 | 131429 | 396 (239) | 6 | $-46433.87 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 18:03 | +5 | SOL | DOWN | 0.62 | open |  |
| 01-01 18:02 | +5 | DOGE | DOWN | 0.58 | open |  |
| 01-01 18:02 | +5 | HYPE | UP | 0.57 | open |  |
| 01-01 18:02 | +10 stop | BNB | UP | 0.54 | open |  |
| 01-01 18:02 | +10 stop | HYPE | UP | 0.59 | open |  |
| 01-01 18:02 | +20 | HYPE | UP | 0.59 | open |  |
| 01-01 18:02 | +15 | HYPE | UP | 0.59 | open |  |
| 01-01 18:02 | +10 | HYPE | UP | 0.59 | open |  |
| 01-01 18:02 | +5 | HYPE | UP | 0.59 | 0.66 | 0.37 |
| 01-01 18:01 | +10 stop | DOGE | DOWN | 0.51 | open |  |
| 01-01 18:01 | +20 | DOGE | DOWN | 0.51 | open |  |
| 01-01 18:01 | +15 | DOGE | DOWN | 0.51 | open |  |
| 01-01 18:01 | +10 | DOGE | DOWN | 0.50 | open |  |
| 01-01 18:01 | +5 | DOGE | DOWN | 0.51 | 0.57 | 0.24 |
| 01-01 18:01 | +10 stop | SOL | DOWN | 0.52 | open |  |
| 01-01 18:01 | +20 | SOL | DOWN | 0.52 | open |  |
| 01-01 18:01 | +15 | SOL | DOWN | 0.52 | open |  |
| 01-01 18:01 | +10 | SOL | DOWN | 0.52 | open |  |
| 01-01 18:01 | +5 | SOL | DOWN | 0.52 | 0.60 | 0.45 |
| 01-01 18:01 | +10 stop | BTC | DOWN | 0.53 | open |  |
| 01-01 18:01 | +20 | BTC | DOWN | 0.53 | open |  |
| 01-01 18:01 | +15 | BTC | DOWN | 0.53 | open |  |
| 01-01 18:01 | +10 | BTC | DOWN | 0.53 | open |  |
| 01-01 18:01 | +5 | BTC | DOWN | 0.53 | 0.60 | 0.35 |
| 01-01 18:00 | +10 stop | BNB | DOWN | 0.62 | 0.45 | -2.05 |
| 01-01 18:00 | +20 | BNB | DOWN | 0.62 | open |  |
| 01-01 18:00 | +15 | BNB | DOWN | 0.63 | open |  |
| 01-01 18:00 | +10 | BNB | DOWN | 0.63 | open |  |
| 01-01 18:00 | +5 | BNB | DOWN | 0.63 | open |  |
| 01-01 18:00 | +10 stop | ETH | DOWN | 0.66 | open |  |
| 01-01 18:00 | +20 | ETH | DOWN | 0.66 | open |  |
| 01-01 18:00 | +15 | ETH | DOWN | 0.66 | open |  |
| 01-01 18:00 | +10 | ETH | DOWN | 0.66 | open |  |
| 01-01 18:00 | +5 | ETH | DOWN | 0.66 | open |  |
| 01-01 17:53 | +10 stop | HYPE | DOWN | 0.70 | 0.83 | 1.05 |
| 01-01 17:53 | +15 | ETH | UP | 0.58 | no | -5.98 |
| 01-01 17:53 | +10 stop | ETH | UP | 0.71 | 0.53 | -2.13 |
| 01-01 17:53 | +10 | ETH | UP | 0.71 | no | -7.25 |
| 01-01 17:52 | +10 stop | ETH | UP | 0.54 | 0.65 | 0.76 |
| 01-01 17:52 | +10 | ETH | UP | 0.54 | 0.65 | 0.76 |
