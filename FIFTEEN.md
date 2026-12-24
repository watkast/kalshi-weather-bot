# 15-Minute 1¢ Study

*Updated Wed Dec 23, 9:11 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6307 finished bets | 1% | $186.85 | +27% | +2.96¢ | $81.35 / $105.50 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5988 | $109.45 | +17% |
| Volatility model ≥ 2%, hold to the close | 11859 | -$32.15 | -2% |
| Momentum model ≥ 2%, hold to the close | 9840 | -$74.00 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 89969 | 89880 | 340 (0%) | 1.07% | -$6,086.05 (-56%) | Hold to the close: -$6,086.05 (-56%) |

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
| Volatility model | 52159 | 4.5% | 0.4% (217) | -632% | ❌ Worse |
| Momentum model | 52159 | 4.4% | 0.4% (217) | -657% | ❌ Worse |
| Mean-reversion model | 52159 | 7.9% | 0.4% (217) | -773% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52159 | 217 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11859 | 98 | -2% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6307 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3648 | 39 | +60% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9840 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5988 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3890 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21530 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15002 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9903 | 85 | -2% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52416 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21410 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16054 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 89880 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,086.05 | -56% | — |
| Sell at 2¢ | 3831 | 4% | -$9,443.99 | -87% | 47 sec |
| Sell at 3¢ | 2562 | 3% | -$9,440.87 | -87% | 49 sec |
| Sell at 5¢ | 1703 | 2% | -$9,305.10 | -86% | 63 sec |
| Sell at 10¢ | 1016 | 1% | -$8,955.09 | -83% | 65 sec |
| Sell at 25¢ | 553 | 1% | -$8,259.62 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,448.05 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5137 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29416 | 151 | 8% | 3% | -49% | -85% | -85% |
| 1–2 min | 21858 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33454 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5858 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5850 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5843 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5836 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5831 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5829 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5794 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5792 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5783 | 23 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 3095 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3090 | 11 | 4% | 1% | -55% | -78% | -80% |
| SILVER | 3027 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2762 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2706 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2672 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2610 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2606 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2582 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2520 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2221 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2086 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1724 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 783 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 763 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 745 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 680 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 467 | 1 | 1% | 0% | -80% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45446 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44434 | 155 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7012 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7878 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12663 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17031 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7772 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22513 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24572 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,345 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 8:59:50 PM | PLATINUM | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:59:44 PM | SILVER | DOWN | 16 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:59:38 PM | USDJPY | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:58:48 PM | NEAR | DOWN | 72 sec | +0.041% | 89¢ | ✅ Won | $13.85 |
| 12/23 8:58:42 PM | EURUSD | DOWN | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:58:30 PM | ZEC | DOWN | 1.5 min | +0.367% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:58:18 PM | ETH | DOWN | 1.7 min | +0.264% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:58:10 PM | XRP | DOWN | 1.8 min | +0.180% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:58:08 PM | BNB | DOWN | 1.9 min | +0.091% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:57:41 PM | WTI | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:57:27 PM | BRENT | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:57:21 PM | SOL | DOWN | 2.6 min | +0.170% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:57:11 PM | BTC | DOWN | 2.8 min | +0.158% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:55:43 PM | DOGE | DOWN | 4.3 min | +0.261% | 2¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:34 PM | NATGAS | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:34 PM | NEAR | UP | 25 sec | -0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:44:26 PM | XRP | DOWN | 33 sec | +0.064% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:44:26 PM | DOGE | UP | 33 sec | -0.201% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:44:01 PM | BTC | UP | 58 sec | -0.069% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:44:01 PM | BRENT | UP | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:44:01 PM | WTI | UP | 58 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:43:58 PM | PALLADIUM | DOWN | 61 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:43:58 PM | BNB | UP | 61 sec | -0.214% | 0¢ | ❌ Lost | $0.00 |
| 12/23 8:43:58 PM | AUDUSD | UP | 61 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:43:58 PM | HYPE | UP | 61 sec | -0.139% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:43:58 PM | SOL | UP | 61 sec | -0.101% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:43:58 PM | EURUSD | UP | 61 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 8:43:58 PM | GOLD | DOWN | 61 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:41:16 PM | ZEC | UP | 3.7 min | -0.588% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 8:41:16 PM | ETH | UP | 3.7 min | -0.280% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
