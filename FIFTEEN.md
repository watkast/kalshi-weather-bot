# 15-Minute 1¢ Study

*Updated Tue Dec 22, 12:56 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6210 finished bets | 1% | $183.65 | +27% | +2.96¢ | $85.85 / $97.80 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5902 | $104.45 | +17% |
| Volatility model ≥ 2%, hold to the close | 11659 | -$35.85 | -3% |
| Momentum model ≥ 2%, hold to the close | 9686 | -$69.85 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88011 | 87915 | 331 (0%) | 1.07% | -$5,968.60 (-56%) | Hold to the close: -$5,968.60 (-56%) |

*In play or awaiting result: 13. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 51221 | 4.5% | 0.4% (211) | -640% | ❌ Worse |
| Momentum model | 51221 | 4.4% | 0.4% (211) | -665% | ❌ Worse |
| Mean-reversion model | 51221 | 7.9% | 0.4% (211) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51221 | 211 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11659 | 96 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6210 | 61 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3595 | 38 | +58% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9686 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5902 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3838 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21134 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14720 | 112 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9722 | 82 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51478 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20852 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15585 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87915 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 331 | 0% | -$5,968.60 | -56% | — |
| Sell at 2¢ | 3727 | 4% | -$9,255.58 | -87% | 47 sec |
| Sell at 3¢ | 2496 | 3% | -$9,251.16 | -87% | 49 sec |
| Sell at 5¢ | 1664 | 2% | -$9,115.00 | -86% | 63 sec |
| Sell at 10¢ | 996 | 1% | -$8,779.84 | -83% | 65 sec |
| Sell at 25¢ | 543 | 1% | -$8,091.27 | -76% | 80 sec |
| Sell at 50¢ | 345 | 0% | -$7,293.85 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4998 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28756 | 147 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 21414 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32733 | 87 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5754 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5745 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5734 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5731 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5730 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5726 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5692 | 20 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5686 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5680 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3024 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3020 | 10 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2949 | 12 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2690 | 5 | 3% | 1% | -83% | -95% | -94% |
| EURUSD | 2641 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2607 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2545 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2538 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2516 | 11 | 3% | 1% | -59% | -81% | -80% |
| PALLADIUM | 2453 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2149 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2028 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1655 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 759 | 2 | 2% | 1% | -75% | -96% | -94% |
| 10YRRATE | 747 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 723 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 421 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 306 | 1 | 3% | 1% | -69% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44479 | 181 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43436 | 150 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6931 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7789 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12447 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16715 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7536 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21069 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,345 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 12:54:16 PM | SOL | DOWN | 5.7 min | +0.672% | — | In play | — |
| 12/22 12:54:00 PM | ETH | DOWN | 6.0 min | +0.590% | — | In play | — |
| 12/22 12:54:00 PM | DOGE | DOWN | 6.0 min | +0.949% | — | In play | — |
| 12/22 12:54:00 PM | BNB | DOWN | 6.0 min | +0.449% | — | In play | — |
| 12/22 12:54:00 PM | HYPE | DOWN | 6.0 min | +0.911% | — | In play | — |
| 12/22 12:53:44 PM | XRP | DOWN | 6.3 min | +0.608% | — | In play | — |
| 12/22 12:53:12 PM | ZEC | DOWN | 6.8 min | +1.607% | — | In play | — |
| 12/22 12:44:53 PM | BRENT | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:44:53 PM | SOL | DOWN | 6 sec | +0.004% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:44:53 PM | USDJPY | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:44:53 PM | 30YRRATE | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:44:53 PM | BTC | DOWN | 6 sec | +0.043% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:44:33 PM | WTI | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:44:33 PM | AUDUSD | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:44:19 PM | ZEC | DOWN | 40 sec | +0.086% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:44:19 PM | HYPE | UP | 40 sec | -0.222% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:44:03 PM | EURUSD | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:43:47 PM | BNB | DOWN | 73 sec | +0.043% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:43:32 PM | USDCAD | UP | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:42:52 PM | 10YRRATE | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:42:37 PM | GOLD | DOWN | 2.4 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:42:37 PM | NATGAS | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:42:37 PM | PALLADIUM | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:42:37 PM | INX | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:41:42 PM | 5YRRATE | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 12:41:26 PM | NEAR | DOWN | 3.6 min | +0.440% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:41:07 PM | ETH | DOWN | 3.9 min | +0.262% | 0¢ | ❌ Lost | $0.00 |
| 12/22 12:41:07 PM | DOGE | DOWN | 3.9 min | +0.379% | 2¢ | ❌ Lost | -$0.15 |
| 12/22 12:40:19 PM | COPPER | DOWN | 4.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 12:39:56 PM | SILVER | DOWN | 5.1 min | — | 4¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
