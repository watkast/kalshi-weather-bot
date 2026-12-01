# 15-Minute 1¢ Study

*Updated Tue Dec 1, 5:01 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5276 finished bets | 1% | $212.20 | +37% | +4.02¢ | $93.05 / $119.15 |

*Expect about **82 buys a day** (~$12.33/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4991 | $101.25 | +19% |
| Volatility model ≥ 2%, hold to the close | 9815 | $10.50 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5276 | -$46.55 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72079 | 72042 | 264 (0%) | 1.07% | -$5,013.15 (-58%) | Hold to the close: -$5,013.15 (-58%) |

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
| Volatility model | 42609 | 4.6% | 0.4% (172) | -665% | ❌ Worse |
| Momentum model | 42609 | 4.5% | 0.4% (172) | -688% | ❌ Worse |
| Mean-reversion model | 42609 | 7.9% | 0.4% (172) | -807% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42609 | 172 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9815 | 84 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5276 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3061 | 34 | +66% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8164 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4991 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3262 | 30 | +34% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17474 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12185 | 96 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8084 | 69 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42821 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17125 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12096 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72042 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 264 | 0% | -$5,013.15 | -58% | — |
| Sell at 2¢ | 2963 | 4% | -$7,616.77 | -87% | 47 sec |
| Sell at 3¢ | 1997 | 3% | -$7,608.32 | -87% | 49 sec |
| Sell at 5¢ | 1347 | 2% | -$7,483.60 | -86% | 63 sec |
| Sell at 10¢ | 823 | 1% | -$7,197.02 | -83% | 65 sec |
| Sell at 25¢ | 445 | 1% | -$6,648.20 | -76% | 80 sec |
| Sell at 50¢ | 284 | 0% | -$6,022.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3788 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23343 | 117 | 7% | 3% | -51% | -86% | -86% |
| 1–2 min | 17875 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27023 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4795 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4779 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4773 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4764 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4764 | 22 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4757 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4734 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4729 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4726 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2522 | 8 | 5% | 2% | -61% | -83% | -85% |
| WTI | 2510 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2466 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2233 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2193 | 7 | 3% | 1% | -70% | -91% | -91% |
| GBPUSD | 2134 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2117 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2092 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2070 | 10 | 3% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2022 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1672 | 7 | 2% | 1% | -61% | -90% | -90% |
| USDCAD | 1561 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1185 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 576 | 2 | 3% | 1% | -68% | -78% | -77% |
| 30YRRATE | 541 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 533 | 4 | 4% | 2% | -30% | -58% | -58% |
| 5YRRATE | 526 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 107 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36627 | 137 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35415 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6192 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6803 | 28 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 10621 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13502 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5688 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17421 | 53 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 19914 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,160 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/1 4:59:51 AM | NATGAS | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:59:51 AM | 5YRRATE | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:59:35 AM | PALLADIUM | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:59:35 AM | EURUSD | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:59:16 AM | DOGE | UP | 43 sec | -0.111% | 0¢ | ❌ Lost | $0.00 |
| 12/1 4:59:16 AM | ZEC | UP | 43 sec | -0.186% | 0¢ | ❌ Lost | $0.00 |
| 12/1 4:59:00 AM | BNB | UP | 59 sec | -0.078% | 0¢ | ❌ Lost | $0.00 |
| 12/1 4:59:00 AM | ETH | UP | 59 sec | -0.078% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:58:44 AM | SOL | UP | 75 sec | -0.138% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:58:44 AM | BTC | UP | 75 sec | -0.092% | 0¢ | ❌ Lost | $0.00 |
| 12/1 4:58:28 AM | PLATINUM | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:58:28 AM | USDJPY | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:58:09 AM | BRENT | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:57:37 AM | USDCAD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:56:31 AM | AUDUSD | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:56:31 AM | WTI | DOWN | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:55:40 AM | COPPER | UP | 4.3 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/1 4:55:24 AM | XRP | UP | 4.6 min | -0.292% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:54:50 AM | NEAR | UP | 5.2 min | -0.518% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:54:18 AM | SILVER | UP | 5.7 min | — | 8¢ | ❌ Lost | -$0.15 |
| 12/1 4:53:41 AM | HYPE | UP | 6.3 min | -0.622% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:52:37 AM | GOLD | UP | 7.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:44:50 AM | USDCAD | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:44:50 AM | DOGE | DOWN | 9 sec | -0.029% | 0¢ | ❌ Lost | $0.00 |
| 12/1 4:44:34 AM | ETH | UP | 26 sec | -0.013% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:44:34 AM | NEAR | DOWN | 26 sec | -0.040% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:44:34 AM | 2YRRATE | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:44:34 AM | BNB | UP | 26 sec | -0.005% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 4:44:34 AM | SOL | DOWN | 26 sec | +0.063% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 4:44:34 AM | WTI | DOWN | 26 sec | — | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
