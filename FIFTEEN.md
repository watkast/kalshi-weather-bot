# 15-Minute 1¢ Study

*Updated Wed Dec 30, 9:49 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6814 finished bets | 1% | $145.65 | +20% | +2.14¢ | $109.60 / $36.05 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6428 | $64.45 | +10% |
| Momentum model ≥ 2%, hold to the close | 10565 | -$114.05 | -10% |
| Volatility model ≥ 2%, hold to the close | 12829 | -$119.80 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96882 | 96793 | 366 (0%) | 1.07% | -$6,527.85 (-56%) | Hold to the close: -$6,527.85 (-56%) |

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
| Volatility model | 56489 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56489 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56489 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56489 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12829 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6814 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3949 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10565 | 77 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6428 | 53 | +10% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4178 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23338 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16303 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10761 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56748 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22851 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17194 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96793 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 366 | 0% | -$6,527.85 | -56% | — |
| Sell at 2¢ | 4198 | 4% | -$10,112.37 | -87% | 47 sec |
| Sell at 3¢ | 2818 | 3% | -$10,090.83 | -87% | 49 sec |
| Sell at 5¢ | 1869 | 2% | -$9,919.00 | -85% | 63 sec |
| Sell at 10¢ | 1103 | 1% | -$9,520.92 | -82% | 66 sec |
| Sell at 25¢ | 598 | 1% | -$8,776.47 | -75% | 81 sec |
| Sell at 50¢ | 379 | 0% | -$7,903.60 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5734 | 24 | 11% | 4% | -60% | -82% | -83% |
| 2–5 min | 31832 | 161 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23329 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35882 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6336 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6330 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6326 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6316 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6313 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6309 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6278 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6273 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6267 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3324 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3260 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3196 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2926 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2862 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2837 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2778 | 12 | 3% | 1% | -60% | -78% | -78% |
| COPPER | 2758 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2758 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2669 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2393 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2253 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1940 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 831 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 800 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 796 | 3 | 3% | 2% | -65% | -95% | -96% |
| 2YRRATE | 716 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 592 | 2 | 2% | 1% | -68% | -81% | -81% |
| INX | 356 | 1 | 3% | 1% | -74% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48954 | 201 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47839 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7577 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8565 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13787 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18583 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8174 | 34 | 7% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22511 | 103 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,597 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 9:44:57 AM | AUDUSD | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:44:57 AM | INX | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:44:41 AM | COPPER | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:44:41 AM | GOLD | DOWN | 19 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:44:41 AM | SOL | UP | 19 sec | -0.150% | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:44:26 AM | HYPE | UP | 33 sec | -0.118% | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:44:26 AM | NATGAS | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:44:26 AM | PLATINUM | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:44:07 AM | GBPUSD | UP | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:44:07 AM | USDJPY | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:44:07 AM | ZEC | DOWN | 53 sec | +0.382% | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:43:51 AM | EURUSD | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:43:51 AM | NEAR | DOWN | 69 sec | +0.760% | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:43:20 AM | BTC | UP | 1.6 min | -0.221% | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:42:59 AM | 2YRRATE | UP | 2.0 min | — | 12¢ | ❌ Lost | -$0.15 |
| 12/30 9:42:43 AM | BNB | UP | 2.3 min | -0.213% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 9:42:43 AM | WTI | UP | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 9:41:58 AM | DOGE | UP | 3.0 min | -0.381% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 9:41:58 AM | ETH | UP | 3.0 min | -0.300% | 2¢ | ❌ Lost | -$0.15 |
| 12/30 9:41:58 AM | NEAR | UP | 3.0 min | -0.732% | 100¢ | ✅ Won | $13.85 |
| 12/30 9:41:26 AM | PALLADIUM | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:41:10 AM | USDCAD | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:41:10 AM | XRP | UP | 3.8 min | -0.360% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 9:39:34 AM | USDMXN | DOWN | 5.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 9:29:59 AM | 5YRRATE | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:29:59 AM | BRENT | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:29:59 AM | COPPER | DOWN | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:29:59 AM | GBPUSD | UP | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 9:29:59 AM | HYPE | UP | 0 sec | -0.058% | 0¢ | ❌ Lost | $0.00 |
| 12/30 9:29:59 AM | INX | UP | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
