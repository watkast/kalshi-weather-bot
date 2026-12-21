# 15-Minute 1¢ Study

*Updated Mon Dec 21, 4:14 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6169 finished bets | 1% | $187.85 | +28% | +3.05¢ | $87.80 / $100.05 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5864 | $108.35 | +17% |
| Volatility model ≥ 2%, hold to the close | 11586 | -$27.30 | -2% |
| Momentum model ≥ 2%, hold to the close | 9622 | -$63.10 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 87167 | 87075 | 329 (0%) | 1.07% | -$5,892.35 (-56%) | Hold to the close: -$5,892.35 (-56%) |

*In play or awaiting result: 17. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 50872 | 4.5% | 0.4% (211) | -639% | ❌ Worse |
| Momentum model | 50872 | 4.4% | 0.4% (211) | -664% | ❌ Worse |
| Mean-reversion model | 50872 | 7.9% | 0.4% (211) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50872 | 211 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11586 | 96 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6169 | 61 | +28% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3574 | 38 | +59% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9622 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5864 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3816 | 34 | +30% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20985 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14618 | 112 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9653 | 82 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51129 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20607 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15339 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87075 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 329 | 0% | -$5,892.35 | -56% | — |
| Sell at 2¢ | 3688 | 4% | -$9,161.47 | -87% | 47 sec |
| Sell at 3¢ | 2468 | 3% | -$9,157.83 | -87% | 49 sec |
| Sell at 5¢ | 1651 | 2% | -$9,019.20 | -86% | 63 sec |
| Sell at 10¢ | 990 | 1% | -$8,683.45 | -83% | 65 sec |
| Sell at 25¢ | 541 | 1% | -$8,007.64 | -76% | 80 sec |
| Sell at 50¢ | 343 | 0% | -$7,217.10 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4948 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28473 | 147 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21209 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32431 | 85 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5714 | 22 | 5% | 2% | -49% | -88% | -87% |
| ZEC | 5707 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5694 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5692 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5690 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5686 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5657 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5647 | 30 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 5642 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 2991 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 2985 | 10 | 6% | 2% | -59% | -82% | -83% |
| SILVER | 2915 | 11 | 5% | 2% | -55% | -84% | -84% |
| PLATINUM | 2660 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2610 | 10 | 3% | 1% | -64% | -91% | -91% |
| GBPUSD | 2579 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2519 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2507 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2491 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2425 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2118 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 1996 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1621 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 736 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 731 | 2 | 3% | 1% | -74% | -82% | -81% |
| 5YRRATE | 711 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 656 | 4 | 3% | 1% | -43% | -66% | -66% |
| USDMXN | 403 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 292 | 1 | 3% | 1% | -68% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44078 | 180 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 42997 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6899 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7744 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12351 | 44 | 4% | 2% | -51% | -89% | -89% |
| 0.2–0.5% | 16581 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7494 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21856 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20377 | 96 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 20950 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23892 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,363 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/21 4:13:51 PM | HYPE | UP | 69 sec | -0.202% | — | In play | — |
| 12/21 4:13:51 PM | SOL | UP | 69 sec | -0.131% | — | In play | — |
| 12/21 4:13:35 PM | NEAR | UP | 85 sec | -0.280% | — | In play | — |
| 12/21 4:13:19 PM | USDCAD | DOWN | 1.7 min | — | — | In play | — |
| 12/21 4:12:45 PM | DOGE | UP | 2.2 min | -0.203% | — | In play | — |
| 12/21 4:12:45 PM | BTC | UP | 2.2 min | -0.217% | — | In play | — |
| 12/21 4:12:45 PM | XRP | UP | 2.2 min | -0.199% | — | In play | — |
| 12/21 4:11:07 PM | ETH | UP | 3.9 min | -0.295% | — | In play | — |
| 12/21 4:10:31 PM | BNB | UP | 4.5 min | -0.227% | — | In play | — |
| 12/21 4:10:15 PM | USDJPY | UP | 4.8 min | — | — | In play | — |
| 12/21 4:10:15 PM | ZEC | UP | 4.8 min | -0.646% | — | In play | — |
| 12/21 1:29:57 PM | NATGAS | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 1:29:57 PM | EURUSD | UP | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 1:29:41 PM | INX | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 1:29:41 PM | USDJPY | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 1:29:41 PM | GOLD | DOWN | 19 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/21 1:29:41 PM | PLATINUM | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 1:29:05 PM | COPPER | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 1:29:05 PM | BRENT | DOWN | 55 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 1:28:34 PM | GBPUSD | UP | 85 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/21 1:27:59 PM | SOL | UP | 2.0 min | -0.714% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 1:27:59 PM | BTC | UP | 2.0 min | -0.572% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 1:27:43 PM | ZEC | UP | 2.3 min | -0.340% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 1:27:09 PM | XRP | UP | 2.8 min | -0.227% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 1:27:09 PM | WTI | DOWN | 2.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/21 1:27:09 PM | DOGE | UP | 2.8 min | -0.333% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 1:26:53 PM | BNB | UP | 3.1 min | -0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 1:26:20 PM | ETH | UP | 3.7 min | -0.300% | 0¢ | ❌ Lost | $0.00 |
| 12/21 1:24:38 PM | HYPE | UP | 5.3 min | -0.563% | 1¢ | ❌ Lost | -$0.15 |
| 12/21 1:23:50 PM | NEAR | UP | 6.2 min | -0.708% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
