# 15-Minute 1¢ Study

*Updated Tue Dec 22, 4:07 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6216 finished bets | 1% | $182.75 | +27% | +2.94¢ | $85.40 / $97.35 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5906 | $104.15 | +17% |
| Volatility model ≥ 2%, hold to the close | 11681 | -$38.55 | -3% |
| Momentum model ≥ 2%, hold to the close | 9701 | -$71.65 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88198 | 88109 | 334 (0%) | 1.07% | -$5,950.15 (-56%) | Hold to the close: -$5,950.15 (-56%) |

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
| Volatility model | 51331 | 4.5% | 0.4% (214) | -634% | ❌ Worse |
| Momentum model | 51331 | 4.4% | 0.4% (214) | -659% | ❌ Worse |
| Mean-reversion model | 51331 | 7.9% | 0.4% (214) | -773% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51331 | 214 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11681 | 96 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6216 | 61 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3597 | 38 | +58% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9701 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5906 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3839 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21187 | 140 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14758 | 115 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9746 | 84 | -1% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51588 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20897 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15624 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 88109 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 334 | 0% | -$5,950.15 | -56% | — |
| Sell at 2¢ | 3740 | 4% | -$9,275.75 | -87% | 47 sec |
| Sell at 3¢ | 2505 | 3% | -$9,271.20 | -87% | 49 sec |
| Sell at 5¢ | 1670 | 2% | -$9,134.65 | -86% | 63 sec |
| Sell at 10¢ | 1001 | 1% | -$8,796.84 | -83% | 65 sec |
| Sell at 25¢ | 547 | 1% | -$8,101.58 | -76% | 80 sec |
| Sell at 50¢ | 348 | 0% | -$7,297.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5012 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28838 | 149 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21453 | 78 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32792 | 87 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5766 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5757 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5746 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5744 | 24 | 5% | 2% | -45% | -86% | -87% |
| DOGE | 5742 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5738 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5705 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5698 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5692 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3029 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3027 | 10 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2956 | 12 | 5% | 2% | -51% | -84% | -84% |
| PLATINUM | 2697 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2646 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2612 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2550 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2544 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2520 | 11 | 3% | 1% | -59% | -81% | -80% |
| PALLADIUM | 2459 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2154 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2033 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1659 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 762 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 749 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 725 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 422 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 311 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44540 | 181 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43569 | 153 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6932 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7791 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12455 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16735 | 81 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7615 | 32 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21263 | 104 | 4% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,353 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 3:59:55 PM | USDJPY | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 3:59:55 PM | AUDUSD | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 3:59:39 PM | ZEC | DOWN | 21 sec | +0.136% | 0¢ | ❌ Lost | $0.00 |
| 12/22 3:58:09 PM | HYPE | DOWN | 1.9 min | +0.930% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 3:57:22 PM | NEAR | DOWN | 2.6 min | +1.004% | 0¢ | ❌ Lost | $0.00 |
| 12/22 3:57:22 PM | SOL | DOWN | 2.6 min | +0.761% | 0¢ | ❌ Lost | $0.00 |
| 12/22 3:56:30 PM | DOGE | DOWN | 3.5 min | +0.748% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:56:30 PM | BNB | DOWN | 3.5 min | +0.534% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 3:55:23 PM | XRP | DOWN | 4.6 min | +0.817% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:55:07 PM | ETH | DOWN | 4.9 min | +0.891% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:55:07 PM | BTC | DOWN | 4.9 min | +0.876% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:44:44 PM | USDJPY | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 3:44:44 PM | HYPE | DOWN | 16 sec | +0.580% | 0¢ | ❌ Lost | $0.00 |
| 12/22 3:43:02 PM | NEAR | UP | 1.9 min | -1.052% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:43:02 PM | SOL | UP | 1.9 min | -0.653% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:43:02 PM | BNB | UP | 1.9 min | -0.457% | 0¢ | ❌ Lost | $0.00 |
| 12/22 3:42:41 PM | ZEC | UP | 2.3 min | -1.967% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:41:54 PM | XRP | UP | 3.1 min | -0.735% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:41:54 PM | BTC | UP | 3.1 min | -0.734% | 2¢ | ❌ Lost | -$0.15 |
| 12/22 3:41:02 PM | DOGE | UP | 4.0 min | -0.898% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:40:09 PM | ETH | UP | 4.8 min | -1.010% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:29:40 PM | HYPE | UP | 19 sec | -0.518% | 0¢ | ❌ Lost | $0.00 |
| 12/22 3:29:40 PM | SOL | UP | 19 sec | -0.560% | 0¢ | ❌ Lost | $0.00 |
| 12/22 3:29:40 PM | XRP | UP | 19 sec | -0.543% | 0¢ | ❌ Lost | $0.00 |
| 12/22 3:28:30 PM | SOL | DOWN | 1.5 min | +0.427% | 100¢ | ✅ Won | $13.85 |
| 12/22 3:27:58 PM | XRP | DOWN | 2.0 min | +0.366% | 100¢ | ✅ Won | $13.85 |
| 12/22 3:27:07 PM | NEAR | DOWN | 2.9 min | +1.331% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:26:51 PM | DOGE | DOWN | 3.1 min | +0.828% | 77¢ | ✅ Won | $13.85 |
| 12/22 3:25:16 PM | ETH | DOWN | 4.7 min | +0.955% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 3:23:25 PM | BTC | DOWN | 6.6 min | +1.655% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
