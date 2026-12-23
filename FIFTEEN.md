# 15-Minute 1¢ Study

*Updated Wed Dec 23, 3:45 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6285 finished bets | 1% | $174.95 | +26% | +2.78¢ | $81.95 / $93.00 |

*Expect about **73 buys a day** (~$10.88/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5969 | $97.25 | +15% |
| Volatility model ≥ 2%, hold to the close | 11826 | -$42.70 | -3% |
| Momentum model ≥ 2%, hold to the close | 9813 | -$85.30 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 89620 | 89530 | 339 (0%) | 1.07% | -$6,058.20 (-56%) | Hold to the close: -$6,058.20 (-56%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 51985 | 4.5% | 0.4% (216) | -631% | ❌ Worse |
| Momentum model | 51985 | 4.4% | 0.4% (216) | -657% | ❌ Worse |
| Mean-reversion model | 51985 | 7.9% | 0.4% (216) | -772% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51985 | 216 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11826 | 97 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6285 | 61 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3633 | 38 | +56% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9813 | 73 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5969 | 52 | +15% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3877 | 34 | +28% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21464 | 142 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14955 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9872 | 84 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52242 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21307 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15981 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 89530 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 339 | 0% | -$6,058.20 | -56% | — |
| Sell at 2¢ | 3815 | 4% | -$9,406.30 | -87% | 47 sec |
| Sell at 3¢ | 2552 | 3% | -$9,402.92 | -87% | 49 sec |
| Sell at 5¢ | 1697 | 2% | -$9,267.15 | -86% | 63 sec |
| Sell at 10¢ | 1014 | 1% | -$8,915.86 | -83% | 66 sec |
| Sell at 25¢ | 551 | 1% | -$8,224.39 | -76% | 80 sec |
| Sell at 50¢ | 350 | 0% | -$7,419.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5115 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29313 | 151 | 8% | 3% | -49% | -85% | -85% |
| 1–2 min | 21774 | 79 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33313 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5839 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5830 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5822 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5817 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5813 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5810 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5775 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5772 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5764 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3083 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3077 | 11 | 4% | 1% | -55% | -78% | -79% |
| SILVER | 3014 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2747 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2694 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2659 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2602 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2592 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2568 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2506 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2206 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2075 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1710 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 783 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 763 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 745 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 680 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 459 | 1 | 1% | 0% | -80% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45263 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44267 | 154 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6990 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7852 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12600 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16976 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7764 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22513 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21652 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24360 | 69 | 4% | 2% | -67% | -89% | -89% |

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
| 12/23 3:44:55 PM | USDCAD | UP | 5 sec | — | 0¢ | In play | — |
| 12/23 3:43:10 PM | HYPE | UP | 1.8 min | -0.296% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 3:42:39 PM | ZEC | UP | 2.3 min | -0.589% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:42:39 PM | NEAR | UP | 2.3 min | -0.508% | 0¢ | ❌ Lost | $0.00 |
| 12/23 3:41:46 PM | BTC | UP | 3.2 min | -0.246% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:40:38 PM | XRP | UP | 4.3 min | -0.361% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:40:38 PM | ETH | UP | 4.3 min | -0.359% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:40:22 PM | BNB | UP | 4.6 min | -0.296% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:40:02 PM | DOGE | UP | 5.0 min | -0.409% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:40:02 PM | SOL | UP | 5.0 min | -0.386% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:29:55 PM | XRP | DOWN | 5 sec | +0.000% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:29:55 PM | USDJPY | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 3:29:55 PM | SOL | DOWN | 5 sec | +0.029% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:29:39 PM | ZEC | UP | 21 sec | +0.033% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 3:29:08 PM | AUDUSD | DOWN | 52 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:28:52 PM | DOGE | DOWN | 68 sec | +0.102% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:28:52 PM | HYPE | DOWN | 68 sec | +0.209% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:27:27 PM | NEAR | DOWN | 2.5 min | +0.181% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:27:27 PM | BTC | UP | 2.5 min | -0.216% | 2¢ | ❌ Lost | -$0.15 |
| 12/23 3:26:03 PM | ETH | UP | 4.0 min | -0.433% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:11:17 PM | HYPE | DOWN | 3.7 min | +0.577% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:09:51 PM | NEAR | DOWN | 5.2 min | +0.707% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:09:20 PM | XRP | DOWN | 5.7 min | +0.572% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:09:20 PM | ZEC | DOWN | 5.7 min | +1.234% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:09:20 PM | SOL | DOWN | 5.7 min | +0.554% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:09:03 PM | BNB | DOWN | 5.9 min | +0.230% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:09:03 PM | BTC | DOWN | 5.9 min | +0.512% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 3:05:58 PM | DOGE | DOWN | 9.0 min | +0.756% | 2¢ | ❌ Lost | -$0.15 |
| 12/23 3:04:50 PM | ETH | DOWN | 10.2 min | +1.082% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 2:59:53 PM | ZEC | DOWN | 7 sec | +0.115% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
