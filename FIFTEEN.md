# 15-Minute 1¢ Study

*Updated Mon Nov 30, 10:04 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5237 finished bets | 1% | $201.80 | +36% | +3.85¢ | $95.00 / $106.80 |

*Expect about **83 buys a day** (~$12.39/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4953 | $104.70 | +20% |
| Volatility model ≥ 2%, hold to the close | 9751 | $3.70 | +0% |
| Momentum model ≥ 2%, hold to the close | 8102 | -$48.65 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 71345 | 71308 | 263 (0%) | 1.07% | -$4,937.45 (-57%) | Hold to the close: -$4,937.45 (-57%) |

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
| Volatility model | 42301 | 4.6% | 0.4% (171) | -663% | ❌ Worse |
| Momentum model | 42301 | 4.5% | 0.4% (171) | -685% | ❌ Worse |
| Mean-reversion model | 42301 | 7.9% | 0.4% (171) | -804% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42301 | 171 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9751 | 83 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5237 | 55 | +36% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3035 | 34 | +67% | -61% | -60% | -57% |
| Momentum model ≥ 2% | 8102 | 62 | -5% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4953 | 45 | +20% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3233 | 30 | +35% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17355 | 116 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12096 | 95 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8024 | 68 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42513 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16899 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11896 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71308 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 263 | 0% | -$4,937.45 | -57% | — |
| Sell at 2¢ | 2930 | 4% | -$7,535.65 | -87% | 47 sec |
| Sell at 3¢ | 1975 | 3% | -$7,527.20 | -87% | 48 sec |
| Sell at 5¢ | 1334 | 2% | -$7,402.35 | -86% | 63 sec |
| Sell at 10¢ | 817 | 1% | -$7,115.18 | -83% | 65 sec |
| Sell at 25¢ | 442 | 1% | -$6,568.43 | -76% | 80 sec |
| Sell at 50¢ | 281 | 0% | -$5,952.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3740 | 18 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23142 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17698 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26715 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4761 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4744 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4741 | 20 | 5% | 2% | -45% | -86% | -86% |
| BNB | 4730 | 22 | 5% | 2% | -40% | -86% | -86% |
| DOGE | 4729 | 14 | 5% | 2% | -62% | -86% | -86% |
| ETH | 4723 | 19 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4701 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4693 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4691 | 16 | 4% | 2% | -56% | -88% | -88% |
| GOLD | 2491 | 8 | 5% | 2% | -61% | -83% | -84% |
| WTI | 2480 | 9 | 4% | 2% | -55% | -86% | -87% |
| SILVER | 2435 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2202 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2168 | 7 | 3% | 1% | -70% | -91% | -90% |
| GBPUSD | 2109 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2090 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2065 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2049 | 10 | 2% | 1% | -54% | -78% | -77% |
| PALLADIUM | 1994 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1642 | 7 | 2% | 1% | -60% | -91% | -91% |
| USDCAD | 1536 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1158 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 566 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 528 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 526 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 516 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 148 | 1 | 2% | 1% | -37% | -96% | -96% |
| USDMXN | 92 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36281 | 136 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35027 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6150 | 25 | 2% | 1% | -24% | -79% | -79% |
| 0.05–0.1% | 6751 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10535 | 37 | 5% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 13410 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5652 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17018 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 16883 | 82 | 4% | 2% | -44% | -86% | -85% |
| Afternoon (12–6pm) | 17513 | 76 | 4% | 2% | -49% | -86% | -86% |
| Evening (6pm–12am) | 19894 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,190 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/30 9:59:32 AM | GBPUSD | DOWN | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:58:43 AM | SILVER | DOWN | 76 sec | — | 1¢ | ❌ Lost | $0.00 |
| 11/30 9:58:11 AM | USDJPY | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:58:11 AM | HYPE | DOWN | 1.8 min | +0.459% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:57:53 AM | NATGAS | DOWN | 2.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:57:37 AM | GOLD | DOWN | 2.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:57:21 AM | PLATINUM | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:57:21 AM | NEAR | DOWN | 2.6 min | +0.355% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:57:21 AM | AUDUSD | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:57:06 AM | ETH | DOWN | 2.9 min | +0.305% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:57:06 AM | BNB | DOWN | 2.9 min | +0.207% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:57:06 AM | BTC | DOWN | 2.9 min | +0.249% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:56:50 AM | INX | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:56:18 AM | XRP | DOWN | 3.7 min | +0.270% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:56:01 AM | COPPER | DOWN | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:55:43 AM | SOL | DOWN | 4.3 min | +0.391% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:55:43 AM | DOGE | DOWN | 4.3 min | +0.401% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:55:27 AM | ZEC | DOWN | 4.5 min | +0.955% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 9:44:56 AM | PALLADIUM | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:44:56 AM | GOLD | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:44:40 AM | SOL | UP | 20 sec | -0.149% | 0¢ | ❌ Lost | $0.00 |
| 11/30 9:44:40 AM | INX | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:44:40 AM | XRP | UP | 20 sec | -0.097% | 0¢ | ❌ Lost | $0.00 |
| 11/30 9:44:25 AM | ETH | UP | 35 sec | -0.124% | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:44:25 AM | BNB | UP | 35 sec | -0.105% | 0¢ | ❌ Lost | $0.00 |
| 11/30 9:44:25 AM | HYPE | UP | 35 sec | -0.252% | 0¢ | ❌ Lost | $0.00 |
| 11/30 9:44:25 AM | PLATINUM | UP | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 9:44:25 AM | NEAR | UP | 35 sec | -0.321% | 0¢ | ❌ Lost | $0.00 |
| 11/30 9:44:25 AM | BTC | UP | 35 sec | -0.223% | 0¢ | ❌ Lost | $0.00 |
| 11/30 9:44:25 AM | DOGE | DOWN | 35 sec | +0.040% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
