# 15-Minute 1¢ Study

*Updated Tue Dec 1, 2:04 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5259 finished bets | 1% | $213.70 | +37% | +4.06¢ | $94.25 / $119.45 |

*Expect about **82 buys a day** (~$12.31/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4973 | $102.75 | +19% |
| Volatility model ≥ 2%, hold to the close | 9787 | $13.65 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5259 | -$45.05 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 71834 | 71797 | 264 (0%) | 1.07% | -$4,983.00 (-57%) | Hold to the close: -$4,983.00 (-57%) |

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
| Volatility model | 42509 | 4.6% | 0.4% (172) | -663% | ❌ Worse |
| Momentum model | 42509 | 4.5% | 0.4% (172) | -685% | ❌ Worse |
| Mean-reversion model | 42509 | 7.9% | 0.4% (172) | -804% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42509 | 172 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9787 | 84 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5259 | 56 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3048 | 34 | +66% | -61% | -60% | -56% |
| Momentum model ≥ 2% | 8141 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4973 | 45 | +19% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3247 | 30 | +34% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17431 | 117 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12149 | 96 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8059 | 69 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42721 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17044 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12032 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71797 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 264 | 0% | -$4,983.00 | -57% | — |
| Sell at 2¢ | 2945 | 4% | -$7,591.30 | -87% | 47 sec |
| Sell at 3¢ | 1985 | 3% | -$7,582.85 | -87% | 49 sec |
| Sell at 5¢ | 1339 | 2% | -$7,458.65 | -86% | 63 sec |
| Sell at 10¢ | 820 | 1% | -$7,170.80 | -83% | 65 sec |
| Sell at 25¢ | 444 | 1% | -$6,621.36 | -76% | 80 sec |
| Sell at 50¢ | 283 | 0% | -$5,998.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3766 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23272 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17821 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26925 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4784 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4767 | 16 | 5% | 2% | -56% | -89% | -88% |
| SOL | 4762 | 20 | 5% | 2% | -45% | -86% | -86% |
| BNB | 4753 | 22 | 5% | 2% | -41% | -86% | -86% |
| DOGE | 4752 | 14 | 5% | 2% | -62% | -86% | -86% |
| ETH | 4747 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4725 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4717 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4714 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2511 | 8 | 5% | 2% | -61% | -83% | -84% |
| WTI | 2499 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2456 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2221 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2184 | 7 | 3% | 1% | -70% | -91% | -90% |
| GBPUSD | 2127 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2107 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2083 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2063 | 10 | 2% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2012 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1662 | 7 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1553 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1175 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 572 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 536 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 531 | 4 | 4% | 2% | -30% | -58% | -58% |
| 5YRRATE | 521 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 102 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36531 | 137 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35266 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6175 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6785 | 28 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 10602 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13473 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5671 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17176 | 53 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 19914 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,170 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/1 1:59:49 AM | EURUSD | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:59:33 AM | NATGAS | UP | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:59:33 AM | AUDUSD | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:59:33 AM | DOGE | UP | 27 sec | -0.097% | 0¢ | ❌ Lost | $0.00 |
| 12/1 1:59:33 AM | GBPUSD | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:59:33 AM | 30YRRATE | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:59:33 AM | HYPE | UP | 27 sec | -0.177% | 0¢ | ❌ Lost | $0.00 |
| 12/1 1:59:13 AM | NEAR | UP | 47 sec | -0.139% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 1:59:13 AM | PLATINUM | DOWN | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:58:57 AM | ETH | DOWN | 63 sec | +0.096% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 1:58:26 AM | XRP | DOWN | 1.6 min | +0.168% | 0¢ | ❌ Lost | $0.00 |
| 12/1 1:58:26 AM | BNB | DOWN | 1.6 min | +0.114% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:58:26 AM | BTC | DOWN | 1.6 min | +0.234% | 0¢ | ❌ Lost | $0.00 |
| 12/1 1:58:08 AM | USDJPY | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:57:20 AM | USDCAD | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:57:05 AM | ZEC | DOWN | 2.9 min | +0.474% | 2¢ | ❌ Lost | -$0.15 |
| 12/1 1:55:31 AM | SILVER | DOWN | 4.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 1:44:55 AM | NEAR | DOWN | 4 sec | +0.062% | 0¢ | ❌ Lost | $0.00 |
| 12/1 1:44:55 AM | PLATINUM | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:44:38 AM | USDMXN | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:44:22 AM | USDJPY | DOWN | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:44:06 AM | ZEC | UP | 53 sec | -0.314% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:44:06 AM | PALLADIUM | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:43:42 AM | COPPER | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:43:22 AM | GOLD | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 1:43:06 AM | XRP | DOWN | 1.9 min | +0.116% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 1:42:50 AM | DOGE | DOWN | 2.2 min | +0.168% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 1:41:45 AM | HYPE | DOWN | 3.2 min | +0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 1:41:45 AM | BRENT | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 1:41:45 AM | SILVER | DOWN | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
