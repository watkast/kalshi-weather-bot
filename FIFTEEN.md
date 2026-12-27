# 15-Minute 1¢ Study

*Updated Sun Dec 27, 4:31 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6642 finished bets | 1% | $149.20 | +21% | +2.25¢ | $104.60 / $44.60 |

*Expect about **73 buys a day** (~$10.99/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6276 | $79.15 | +12% |
| Volatility model ≥ 2%, hold to the close | 12484 | -$93.75 | -6% |
| Momentum model ≥ 2%, hold to the close | 10298 | -$126.50 | -11% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 93184 | 93095 | 348 (0%) | 1.07% | -$6,328.80 (-57%) | Hold to the close: -$6,328.80 (-57%) |

*In play or awaiting result: 6. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 54831 | 4.5% | 0.4% (222) | -644% | ❌ Worse |
| Momentum model | 54831 | 4.4% | 0.4% (222) | -668% | ❌ Worse |
| Mean-reversion model | 54831 | 7.9% | 0.4% (222) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 54831 | 222 | -47% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12484 | 99 | -6% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6642 | 62 | +21% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3843 | 39 | +51% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10298 | 74 | -11% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6276 | 53 | +12% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4083 | 35 | +25% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22665 | 145 | -29% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15820 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10453 | 85 | -7% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55089 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21752 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16254 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93095 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 348 | 0% | -$6,328.80 | -57% | — |
| Sell at 2¢ | 3998 | 4% | -$9,713.32 | -87% | 47 sec |
| Sell at 3¢ | 2680 | 3% | -$9,707.60 | -87% | 49 sec |
| Sell at 5¢ | 1775 | 2% | -$9,571.05 | -85% | 63 sec |
| Sell at 10¢ | 1052 | 1% | -$9,220.68 | -82% | 65 sec |
| Sell at 25¢ | 571 | 1% | -$8,498.79 | -76% | 80 sec |
| Sell at 50¢ | 363 | 0% | -$7,672.55 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5380 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30503 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22597 | 83 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34600 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6152 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6150 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6140 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6131 | 27 | 5% | 2% | -42% | -86% | -86% |
| DOGE | 6126 | 19 | 5% | 2% | -60% | -86% | -86% |
| SOL | 6126 | 24 | 5% | 2% | -48% | -87% | -87% |
| XRP | 6094 | 22 | 4% | 2% | -54% | -88% | -88% |
| BTC | 6087 | 33 | 5% | 2% | -24% | -86% | -87% |
| NEAR | 6083 | 23 | 5% | 2% | -49% | -86% | -87% |
| WTI | 3184 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3050 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2779 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2735 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2702 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2641 | 12 | 3% | 1% | -58% | -77% | -77% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2628 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2536 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2250 | 10 | 3% | 1% | -59% | -91% | -90% |
| USDCAD | 2115 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1807 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47021 | 191 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46074 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7389 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8316 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13382 | 47 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 17936 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8005 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23265 | 66 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22636 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25324 | 73 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,661 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/27 4:29:53 PM | PALLADIUM | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:29:53 PM | SILVER | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:29:37 PM | AUDUSD | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:28:58 PM | BTC | UP | 61 sec | -0.199% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:28:58 PM | WTI | DOWN | 61 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:28:42 PM | GBPUSD | UP | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:28:26 PM | PLATINUM | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:27:54 PM | EURUSD | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:26:45 PM | ZEC | UP | 3.2 min | -0.586% | 13¢ | ❌ Lost | -$0.15 |
| 12/27 4:26:29 PM | BNB | UP | 3.5 min | -0.485% | 16¢ | ❌ Lost | -$0.15 |
| 12/27 4:26:29 PM | DOGE | UP | 3.5 min | -0.701% | 15¢ | ❌ Lost | -$0.15 |
| 12/27 4:26:29 PM | NEAR | UP | 3.5 min | -1.022% | 9¢ | ❌ Lost | -$0.15 |
| 12/27 4:26:13 PM | ETH | UP | 3.8 min | -0.441% | 29¢ | ❌ Lost | -$0.15 |
| 12/27 4:26:13 PM | SOL | UP | 3.8 min | -0.505% | 9¢ | ❌ Lost | -$0.15 |
| 12/27 4:25:08 PM | HYPE | UP | 4.8 min | -0.681% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:25:08 PM | XRP | UP | 4.8 min | -0.581% | 5¢ | ❌ Lost | -$0.15 |
| 12/27 4:14:12 PM | HYPE | UP | 48 sec | -0.172% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:13:56 PM | EURUSD | DOWN | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:13:56 PM | USDJPY | DOWN | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:12:19 PM | USDCAD | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:12:00 PM | DOGE | UP | 3.0 min | -0.623% | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:12:00 PM | NEAR | UP | 3.0 min | -0.780% | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:11:28 PM | GBPUSD | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:11:28 PM | ZEC | UP | 3.5 min | -0.573% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:11:13 PM | BNB | UP | 3.8 min | -0.487% | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:11:13 PM | SOL | UP | 3.8 min | -0.462% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:11:13 PM | XRP | UP | 3.8 min | -0.515% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:10:12 PM | BTC | UP | 4.8 min | -0.500% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:09:03 PM | ETH | UP | 5.9 min | -0.662% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:59:18 PM | EURUSD | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
