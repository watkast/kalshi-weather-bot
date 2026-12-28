# 15-Minute 1¢ Study

*Updated Sun Dec 27, 9:09 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6664 finished bets | 1% | $146.35 | +20% | +2.20¢ | $103.55 / $42.80 |

*Expect about **73 buys a day** (~$11.00/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6295 | $77.20 | +12% |
| Volatility model ≥ 2%, hold to the close | 12525 | -$98.55 | -7% |
| Momentum model ≥ 2%, hold to the close | 10330 | -$130.10 | -11% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 93515 | 93426 | 348 (0%) | 1.07% | -$6,370.20 (-57%) | Hold to the close: -$6,370.20 (-57%) |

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
| Volatility model | 54982 | 4.5% | 0.4% (222) | -644% | ❌ Worse |
| Momentum model | 54982 | 4.4% | 0.4% (222) | -668% | ❌ Worse |
| Mean-reversion model | 54982 | 7.9% | 0.4% (222) | -789% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 54982 | 222 | -47% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12525 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6664 | 62 | +20% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3853 | 39 | +51% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10330 | 74 | -11% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6295 | 53 | +12% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4092 | 35 | +25% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22723 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15857 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10478 | 85 | -7% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55240 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21856 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16330 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93426 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 348 | 0% | -$6,370.20 | -57% | — |
| Sell at 2¢ | 4021 | 4% | -$9,748.74 | -87% | 47 sec |
| Sell at 3¢ | 2695 | 3% | -$9,743.15 | -87% | 49 sec |
| Sell at 5¢ | 1782 | 2% | -$9,607.90 | -85% | 63 sec |
| Sell at 10¢ | 1056 | 1% | -$9,256.84 | -82% | 66 sec |
| Sell at 25¢ | 573 | 1% | -$8,533.57 | -76% | 80 sec |
| Sell at 50¢ | 364 | 0% | -$7,707.20 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5409 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30653 | 153 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 22665 | 83 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34684 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6168 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6165 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6156 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6147 | 27 | 5% | 2% | -42% | -86% | -86% |
| DOGE | 6144 | 19 | 5% | 2% | -60% | -86% | -86% |
| SOL | 6144 | 24 | 5% | 2% | -49% | -87% | -87% |
| XRP | 6111 | 22 | 4% | 2% | -54% | -88% | -88% |
| BTC | 6105 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6100 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3200 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3134 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3063 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2791 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2749 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2717 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2652 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2645 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2639 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2548 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2262 | 10 | 3% | 1% | -59% | -91% | -90% |
| USDCAD | 2128 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1823 | 4 | 2% | 1% | -80% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 500 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47199 | 191 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46227 | 157 | 4% | 2% | -61% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7401 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8339 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13414 | 47 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 18010 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8015 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23265 | 66 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25555 | 73 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,666 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/27 8:59:46 PM | PALLADIUM | UP | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 8:59:30 PM | SILVER | UP | 29 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:59:30 PM | USDCAD | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 8:59:30 PM | USDMXN | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 8:59:14 PM | NATGAS | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 8:59:14 PM | PLATINUM | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 8:58:30 PM | HYPE | DOWN | 1.5 min | +0.197% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:57:58 PM | EURUSD | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 8:57:42 PM | BTC | DOWN | 2.3 min | +0.183% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:57:25 PM | NEAR | DOWN | 2.6 min | +0.321% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:57:09 PM | BRENT | DOWN | 2.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:57:09 PM | COPPER | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 8:56:53 PM | BNB | DOWN | 3.1 min | +0.098% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:56:37 PM | ETH | DOWN | 3.4 min | +0.208% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:56:37 PM | SOL | DOWN | 3.4 min | +0.271% | 0¢ | ❌ Lost | -$0.15 |
| 12/27 8:56:37 PM | XRP | DOWN | 3.4 min | +0.205% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:56:37 PM | ZEC | DOWN | 3.4 min | +0.507% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:56:16 PM | DOGE | DOWN | 3.7 min | +0.246% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:55:06 PM | GBPUSD | UP | 4.9 min | — | 8¢ | ❌ Lost | -$0.15 |
| 12/27 8:55:06 PM | WTI | DOWN | 4.9 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/27 8:54:34 PM | USDJPY | DOWN | 5.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 8:53:59 PM | GOLD | UP | 6.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:44:45 PM | BTC | UP | 15 sec | -0.018% | 0¢ | ❌ Lost | $0.00 |
| 12/27 8:44:45 PM | DOGE | DOWN | 15 sec | -0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/27 8:44:45 PM | SOL | DOWN | 15 sec | +0.071% | 0¢ | ❌ Lost | $0.00 |
| 12/27 8:44:23 PM | NEAR | DOWN | 37 sec | +0.156% | 0¢ | ❌ Lost | $0.00 |
| 12/27 8:44:23 PM | XRP | DOWN | 37 sec | +0.064% | 0¢ | ❌ Lost | $0.00 |
| 12/27 8:44:23 PM | ZEC | DOWN | 37 sec | +0.066% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 8:44:07 PM | EURUSD | UP | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 8:43:51 PM | BNB | UP | 69 sec | -0.083% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
