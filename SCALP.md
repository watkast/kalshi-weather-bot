# Range-Scalp Bot

*Updated Fri Dec 04 02:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 78418 | 68400 | 10018 (176) | 1 | $-21271.51 | -4.3% |
| **+10¢** | 58331 | 46613 | 11718 (223) | 1 | $-20032.28 | -5.5% |
| **+15¢** | 48859 | 36242 | 12617 (284) | 1 | $-18015.49 | -5.9% |
| **+20¢** | 43480 | 30198 | 13282 (355) | 1 | $-16365.24 | -6.0% |
| **+10¢ (15¢ stop)** | 95443 | 95210 | 233 (138) | 0 | $-35487.88 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-04 02:37 | +10 stop | ZEC | DOWN | 0.65 | 0.86 | 1.85 |
| 12-04 02:36 | +10 stop | ZEC | UP | 0.64 | 0.43 | -2.45 |
| 12-04 02:36 | +20 | ZEC | UP | 0.64 | open |  |
| 12-04 02:36 | +15 | ZEC | UP | 0.65 | open |  |
| 12-04 02:36 | +10 | ZEC | UP | 0.65 | open |  |
| 12-04 02:36 | +5 | ZEC | UP | 0.65 | open |  |
| 12-04 02:35 | +10 stop | ETH | DOWN | 0.64 | 0.80 | 1.31 |
| 12-04 02:35 | +10 | ETH | DOWN | 0.64 | 0.80 | 1.31 |
| 12-04 02:35 | +5 | ETH | DOWN | 0.64 | 0.80 | 1.31 |
| 12-04 02:35 | +10 stop | HYPE | DOWN | 0.61 | 0.43 | -2.15 |
| 12-04 02:33 | +10 stop | HYPE | UP | 0.62 | 0.42 | -2.35 |
| 12-04 02:33 | +5 | BNB | DOWN | 0.65 | 0.72 | 0.39 |
| 12-04 02:33 | +5 | NEAR | DOWN | 0.64 | 0.72 | 0.48 |
| 12-04 02:32 | +10 stop | BNB | DOWN | 0.60 | 0.72 | 0.88 |
| 12-04 02:32 | +10 | BNB | DOWN | 0.60 | 0.72 | 0.88 |
| 12-04 02:32 | +5 | BTC | DOWN | 0.57 | 0.70 | 0.97 |
| 12-04 02:32 | +5 | BNB | DOWN | 0.59 | 0.64 | 0.16 |
| 12-04 02:32 | +5 | NEAR | DOWN | 0.62 | 0.68 | 0.27 |
| 12-04 02:32 | +10 | ZEC | UP | 0.57 | 0.76 | 1.59 |
| 12-04 02:32 | +5 | ZEC | UP | 0.57 | 0.62 | 0.15 |
| 12-04 02:32 | +10 stop | SOL | DOWN | 0.67 | 0.80 | 1.02 |
| 12-04 02:32 | +20 | SOL | DOWN | 0.67 | 0.92 | 2.24 |
| 12-04 02:32 | +15 | SOL | DOWN | 0.68 | 0.86 | 1.55 |
| 12-04 02:32 | +10 | SOL | DOWN | 0.68 | 0.80 | 0.92 |
| 12-04 02:32 | +5 | SOL | DOWN | 0.67 | 0.72 | 0.19 |
| 12-04 02:31 | +10 stop | BNB | DOWN | 0.53 | 0.64 | 0.75 |
| 12-04 02:31 | +20 | BNB | DOWN | 0.53 | 0.80 | 2.40 |
| 12-04 02:31 | +15 | BNB | DOWN | 0.54 | 0.72 | 1.47 |
| 12-04 02:31 | +10 | BNB | DOWN | 0.54 | 0.64 | 0.65 |
| 12-04 02:31 | +5 | BNB | DOWN | 0.55 | 0.62 | 0.35 |
| 12-04 02:31 | +10 stop | NEAR | DOWN | 0.59 | 0.72 | 0.98 |
| 12-04 02:31 | +20 | NEAR | DOWN | 0.59 | 0.79 | 1.71 |
| 12-04 02:31 | +15 | NEAR | DOWN | 0.59 | 0.77 | 1.50 |
| 12-04 02:31 | +10 | NEAR | DOWN | 0.59 | 0.72 | 0.98 |
| 12-04 02:31 | +5 | NEAR | DOWN | 0.59 | 0.65 | 0.27 |
| 12-04 02:31 | +10 stop | BTC | DOWN | 0.57 | 0.70 | 0.97 |
| 12-04 02:31 | +20 | BTC | DOWN | 0.57 | 0.77 | 1.69 |
| 12-04 02:31 | +15 | BTC | DOWN | 0.57 | 0.76 | 1.59 |
| 12-04 02:31 | +10 | BTC | DOWN | 0.57 | 0.70 | 0.97 |
| 12-04 02:31 | +5 | BTC | DOWN | 0.58 | 0.66 | 0.46 |
