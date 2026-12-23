# 15-Minute 1¢ Study

*Updated Wed Dec 23, 7:37 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6265 finished bets | 1% | $177.65 | +26% | +2.84¢ | $82.70 / $94.95 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5950 | $99.80 | +16% |
| Volatility model ≥ 2%, hold to the close | 11775 | -$49.95 | -4% |
| Momentum model ≥ 2%, hold to the close | 9781 | -$81.25 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 89148 | 89059 | 337 (0%) | 1.07% | -$6,029.05 (-56%) | Hold to the close: -$6,029.05 (-56%) |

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
| Volatility model | 51770 | 4.5% | 0.4% (215) | -633% | ❌ Worse |
| Momentum model | 51770 | 4.4% | 0.4% (215) | -659% | ❌ Worse |
| Mean-reversion model | 51770 | 7.9% | 0.4% (215) | -774% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51770 | 215 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11775 | 96 | -4% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6265 | 61 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3623 | 38 | +57% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9781 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5950 | 52 | +16% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3866 | 34 | +28% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21383 | 141 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14895 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9833 | 84 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52027 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21183 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15849 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 89059 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 337 | 0% | -$6,029.05 | -56% | — |
| Sell at 2¢ | 3793 | 4% | -$9,368.87 | -87% | 47 sec |
| Sell at 3¢ | 2538 | 3% | -$9,365.23 | -87% | 49 sec |
| Sell at 5¢ | 1690 | 2% | -$9,228.55 | -86% | 63 sec |
| Sell at 10¢ | 1011 | 1% | -$8,876.64 | -83% | 66 sec |
| Sell at 25¢ | 550 | 1% | -$8,184.55 | -76% | 80 sec |
| Sell at 50¢ | 349 | 0% | -$7,383.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5076 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29184 | 150 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21664 | 78 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33121 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5816 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5805 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5797 | 26 | 7% | 3% | -43% | -82% | -82% |
| SOL | 5792 | 24 | 5% | 2% | -45% | -86% | -87% |
| DOGE | 5790 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5788 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5750 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5748 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5741 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3066 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3061 | 11 | 4% | 2% | -55% | -78% | -79% |
| SILVER | 2997 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2733 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2681 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2646 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2587 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2576 | 7 | 2% | 1% | -75% | -96% | -95% |
| NATGAS | 2554 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2490 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2191 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2064 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1695 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 770 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 756 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 734 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 674 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 446 | 1 | 1% | 0% | -79% | -78% | -78% |
| INX | 311 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45072 | 183 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43987 | 154 | 4% | 2% | -59% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6964 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7831 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12546 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16906 | 81 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7720 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22513 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 20795 | 98 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21391 | 105 | 5% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 24360 | 69 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,348 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 7:29:50 AM | GBPUSD | UP | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:29:50 AM | NATGAS | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:29:31 AM | NEAR | UP | 29 sec | -0.199% | 0¢ | ❌ Lost | $0.00 |
| 12/23 7:29:15 AM | SILVER | UP | 45 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 7:29:15 AM | SOL | UP | 45 sec | -0.076% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:29:15 AM | AUDUSD | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:28:59 AM | USDJPY | DOWN | 61 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:28:44 AM | PLATINUM | UP | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:28:44 AM | PALLADIUM | UP | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:28:26 AM | 5YRRATE | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:28:26 AM | GOLD | UP | 1.6 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 7:28:10 AM | 30YRRATE | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:27:38 AM | ZEC | UP | 2.4 min | -0.673% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:27:38 AM | BTC | UP | 2.4 min | -0.358% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:25:45 AM | COPPER | UP | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:25:12 AM | HYPE | UP | 4.8 min | -0.513% | 3¢ | ❌ Lost | -$0.15 |
| 12/23 7:25:12 AM | BNB | UP | 4.8 min | -0.536% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:25:12 AM | ETH | UP | 4.8 min | -0.577% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:24:53 AM | DOGE | UP | 5.1 min | -0.571% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:23:47 AM | BRENT | UP | 6.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:23:15 AM | WTI | UP | 6.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:14:13 AM | DOGE | DOWN | 46 sec | +0.084% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:13:57 AM | BTC | DOWN | 62 sec | +0.111% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:13:57 AM | BNB | DOWN | 62 sec | +0.040% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:13:57 AM | USDJPY | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:13:43 AM | XRP | DOWN | 77 sec | +0.185% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:13:43 AM | ETH | DOWN | 77 sec | +0.136% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:13:43 AM | AUDUSD | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 7:13:22 AM | WTI | UP | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 7:13:22 AM | COPPER | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
