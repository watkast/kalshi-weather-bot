# 1¢ Study

*Updated Sat Dec 12, 10:04 AM MT. Paper money: each bet buys 14 contracts at 1¢ (14¢ + 1¢ fee). Prices come from Kalshi's own trade records and minute-by-minute bid/ask.*

[← Back to all bots](README.md)

## Current strategy

🔴 **Sit out.** No rule has made money yet, so if we turned it on now it would not buy anything.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| ESPN win probability ≥ 5%, hold to the end | 99 finished bets | 1% | -$0.85 | -6% | -0.86¢ | $6.65 / -$7.50 |

*Expect about **1 buys a day**, roughly **$0.21/day** at risk; max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| ESPN win probability ≥ 5%, sell at 50¢ | 99 | -$8.10 | -55% |
| ESPN win probability ≥ 5%, sell at 25¢ | 99 | -$8.23 | -55% |
| ESPN win probability ≥ 2%, hold to the end | 244 | -$8.60 | -23% |

</details>

*Re-picked automatically from the latest data every refresh. Rules only use what's knowable at the moment of buying (league, price, model reading), not hindsight like how the game ended.*

## Headline (verified live bets)

| 1¢ moments (all leagues) | Finished (verified) | Came back & won | Break-even win rate | Hold-to-end P&L | Best exit so far |
|---|---|---|---|---|---|
| 89518 | 4865 | 24 (0%) | 1.1% | -$393.75 (-54%) | Hold to the end: -$393.75 (-54%) |

*In play right now: 48. Verified = ESPN confirmed the game was still being played when we bought. Unverified leagues are shown separately below.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **ESPN win probability:** ESPN's live in-game win-probability model (NFL, NBA, WNBA, college football & basketball)

*Readings start with the next watch session (about 10:30 PM MT, Sep 27). Leagues ESPN doesn't model show no reading.*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| ESPN win probability | 1303 | 2.8% | 0.3% (4) | -163% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 1303 | 4 | -71% | -71% | -69% | -71% |
| ESPN win probability ≥ 2% | 244 | 2 | -23% | -60% | -57% | -61% |
| ESPN win probability ≥ 5% | 99 | 1 | -6% | -84% | -87% | -87% |
| ESPN win probability ≥ 10% | 66 | 1 | +41% | -84% | -84% | -87% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](study/charts/bounce.png)

## How high did the price bounce?

*Share of bets where someone later bid at least this much before the game ended.*

| Group | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Verified | 4865 | 14% | 10% | 7% | 3% | 1% | 1% |
| Unverified | 84605 | 4% | 3% | 2% | 1% | 0% | 0% |

## Exit strategies

*Sell the first time the bid reaches the target (after Kalshi's selling fee); if it never does, hold to the end. Based on the best bid each minute, assuming a 14-contract sale would fill.*

| Strategy | Hits | Hit rate | P&L | Return |
|---|---|---|---|---|
| Hold to the end | 24 | 0% | -$393.75 | -54% |
| Sell at 2¢ | 691 | 14% | -$550.09 | -75% |
| Sell at 3¢ | 491 | 10% | -$538.26 | -74% |
| Sell at 5¢ | 324 | 7% | -$519.15 | -71% |
| Sell at 10¢ | 145 | 3% | -$539.80 | -74% |
| Sell at 25¢ | 57 | 1% | -$541.08 | -74% |
| Sell at 50¢ | 41 | 1% | -$453.00 | -62% |

![Exit strategies](study/charts/exits.png)

## By league

| League | Verified | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ return | Typical time left |
|---|---|---|---|---|---|---|---|---|
| eSoccer Game | ✘ | 43591 | 42 | 1% | 1% | -91% | -97% | 3 min |
| Russia Liga Pro Match | ✘ | 5163 | 0 | 2% | 1% | -100% | -97% | 4 min |
| eBasketball Game | ✘ | 4347 | 11 | 5% | 3% | -76% | -89% | 3 min |
| ITF Women's Match | ✘ | 2277 | 8 | 13% | 6% | -67% | -77% | 4 min |
| ITF Men's Match | ✘ | 2171 | 5 | 14% | 6% | -79% | -76% | 5 min |
| Counter-Strike 2 Game | ✘ | 2162 | 4 | 6% | 3% | -83% | -90% | 12 min |
| Challenger ATP  | ✘ | 1524 | 6 | 13% | 5% | -63% | -78% | 5 min |
| Men's College Basketball Game | partly | 1370 | 5 | 19% | 8% | -66% | -67% | 23 min |
| TT Elite Series Match | ✘ | 1304 | 0 | 1% | 1% | -100% | -98% | 5 min |
| Women's College Basketball Game | partly | 1279 | 4 | 14% | 6% | -71% | -75% | 28 min |
| eFootball Game | ✘ | 1166 | 3 | 3% | 2% | -76% | -96% | 2 min |
| College Football Game | partly | 792 | 5 | 11% | 5% | -41% | -81% | 23 min |
| Serie C Game | ✘ | 543 | 2 | 6% | 3% | -66% | -90% | 8 min |
| Darts Match | ✘ | 528 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Dota 2 Game | ✘ | 523 | 1 | 1% | 1% | -82% | -98% | 31 min |
| Women's College Volleyball Match | ✘ | 494 | 2 | 3% | 2% | -62% | -94% | 63 min |
| Men's T20 Cricket Match | ✘ | 491 | 2 | 15% | 6% | -62% | -75% | 27 min |
| NHL Game | ✔ | 440 | 4 | 15% | 8% | -15% | -75% | 5 min |
| AHL Game | ✘ | 372 | 0 | 4% | 2% | -100% | -93% | 6 min |
| College Hockey Game | ✘ | 364 | 0 | 1% | 0% | -100% | -99% | 18 min |
| Challenger WTA | ✘ | 346 | 1 | 13% | 4% | -73% | -77% | 9 min |
| NBA Game | partly | 346 | 0 | 19% | 8% | -100% | -66% | 10 min |
| TT Star Series Match | ✘ | 320 | 1 | 2% | 2% | -71% | -97% | 5 min |
| Valorant game winner | ✘ | 303 | 0 | 4% | 3% | -100% | -93% | 23 min |
| Major League Soccer Game | partly | 254 | 1 | 10% | 5% | -63% | -82% | 8 min |
| EFL Championship Game | ✔ | 248 | 1 | 10% | 6% | -62% | -83% | 8 min |
| Japan J2 League Game | ✘ | 230 | 1 | 12% | 5% | -59% | -80% | 8 min |
| English National League Game | ✘ | 224 | 1 | 8% | 5% | -58% | -87% | 10 min |
| UEFA Nations League Game | ✔ | 215 | 0 | 13% | 7% | -100% | -78% | 10 min |
| KHL Game | ✘ | 207 | 0 | 3% | 1% | -100% | -95% | 6 min |
| Liga DIMAYOR Game | ✘ | 203 | 1 | 10% | 3% | -54% | -83% | 8 min |
| WTA Tennis Match | ✘ | 203 | 0 | 13% | 3% | -100% | -77% | 5 min |
| Argentina Primera Division Game | ✘ | 197 | 2 | 16% | 8% | -5% | -73% | 9 min |
| Women's T20 Match | ✘ | 197 | 0 | 16% | 7% | -100% | -73% | 28 min |
| LaLiga 2 Game | partly | 185 | 1 | 17% | 8% | -50% | -70% | 9 min |
| EFL League One Game | ✔ | 183 | 1 | 9% | 2% | -49% | -84% | 9 min |
| Serie B Game | ✘ | 180 | 0 | 11% | 4% | -100% | -81% | 10 min |
| Ettan Game | ✘ | 177 | 0 | 5% | 1% | -100% | -92% | 10 min |
| Japan J League Game | ✘ | 174 | 2 | 16% | 6% | +7% | -72% | 10 min |
| League of Legends Game | ✘ | 172 | 0 | 7% | 2% | -100% | -88% | 12 min |
| Argentine Nacional B Game | ✘ | 171 | 0 | 9% | 5% | -100% | -85% | 8 min |
| Brasileiro Serie B Game | ✘ | 170 | 1 | 8% | 3% | -45% | -87% | 10 min |
| Brasileiro Serie A Game | partly | 168 | 1 | 12% | 6% | -44% | -79% | 9 min |
| German 3. Liga Game | ✘ | 167 | 0 | 10% | 5% | -100% | -82% | 11 min |
| Eerste Divisie Game | ✘ | 162 | 0 | 10% | 5% | -100% | -83% | 12 min |
| Serie A Game | ✔ | 157 | 0 | 11% | 6% | -100% | -81% | 12 min |
| ITF Women's Singles Match | ✘ | 157 | 1 | 15% | 8% | -41% | -74% | 9 min |
| CONCACAF Nations League Game | partly | 156 | 2 | 20% | 8% | +20% | -66% | 20 min |
| ATP Tennis Match | ✘ | 155 | 0 | 15% | 6% | -100% | -73% | 4 min |
| English Premier League Game | ✔ | 150 | 2 | 13% | 7% | +24% | -78% | 9 min |
| Liiga Game | ✘ | 149 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Tweede Divisie Game | ✘ | 148 | 0 | 1% | 1% | -100% | -98% | 8 min |
| UEFA Champions League Game | partly | 147 | 2 | 13% | 5% | +27% | -78% | 8 min |
| Overwatch Game | ✘ | 146 | 0 | 2% | 1% | -100% | -96% | 6 min |
| Liga MX Game | ✔ | 145 | 0 | 15% | 7% | -100% | -74% | 6 min |
| La Liga Game | ✔ | 137 | 0 | 17% | 9% | -100% | -71% | 8 min |
| Japan B League Game | ✘ | 135 | 1 | 7% | 1% | -31% | -87% | 13 min |
| National League Game | ✘ | 133 | 1 | 1% | 1% | -30% | -99% | 6 min |
| ELH Game | ✘ | 132 | 0 | 1% | 1% | -100% | -99% | 5 min |
| TFF 1. Lig Game | ✘ | 132 | 0 | 11% | 5% | -100% | -82% | 12 min |
| Bundesliga Game | ✔ | 132 | 1 | 14% | 8% | -29% | -75% | 9 min |
| Indonesia Super League Game | ✘ | 129 | 0 | 13% | 8% | -100% | -77% | 12 min |
| Polish Ekstraklasa Game | ✘ | 127 | 0 | 11% | 5% | -100% | -81% | 12 min |
| NFL Game | ✔ | 126 | 2 | 17% | 7% | +48% | -70% | 9 min |
| DEL Game | ✘ | 123 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Peru Liga 1 Game | ✘ | 122 | 0 | 15% | 7% | -100% | -74% | 14 min |
| R6 Game | ✘ | 121 | 1 | 10% | 4% | -23% | -83% | 8 min |
| USL Championship Game | partly | 120 | 0 | 11% | 4% | -100% | -81% | 5 min |
| Czech First League Game | ✘ | 118 | 0 | 9% | 2% | -100% | -84% | 12 min |
| Bundesliga 2 Game | ✔ | 117 | 1 | 15% | 8% | -20% | -75% | 9 min |
| Eliteserien Game | ✘ | 117 | 0 | 15% | 4% | -100% | -73% | 16 min |
| Ligue 1 Game | ✔ | 117 | 1 | 15% | 8% | -20% | -73% | 8 min |
| Italy Serie A2 Game | ✘ | 116 | 1 | 2% | 1% | -20% | -97% | 6 min |
| Turkish Super Lig Game | ✘ | 116 | 0 | 20% | 6% | -100% | -66% | 14 min |
| ITF Men's Singles Match | ✘ | 115 | 0 | 14% | 8% | -100% | -76% | 7 min |
| Liga Leumit Game | ✘ | 114 | 0 | 4% | 3% | -100% | -92% | 17 min |
| Men's ODI Cricket Match | ✘ | 114 | 3 | 20% | 8% | +146% | -65% | 53 min |
| EuroCup Basketball Game | ✘ | 113 | 0 | 5% | 4% | -100% | -91% | 11 min |
| AFC Champions League Game | ✘ | 113 | 1 | 12% | 5% | -17% | -79% | 14 min |
| Ligue 2 Game | ✘ | 112 | 0 | 8% | 4% | -100% | -86% | 11 min |
| Chile Liga de Primera Game | ✘ | 111 | 0 | 15% | 5% | -100% | -73% | 13 min |
| Eredivisie Game | ✔ | 111 | 1 | 11% | 7% | -16% | -81% | 5 min |
| AFCON Game Winner | ✘ | 109 | 1 | 17% | 6% | -14% | -71% | 20 min |
| Allsvenskan Game | ✘ | 109 | 1 | 12% | 6% | -14% | -79% | 12 min |
| International Friendly Game | partly | 108 | 1 | 16% | 5% | -14% | -73% | 17 min |
| Bolivia Premier Division Game | ✘ | 108 | 0 | 7% | 2% | -100% | -87% | 11 min |
| UEFA Conference League Game | partly | 108 | 0 | 13% | 8% | -100% | -78% | 13 min |
| SHL Game | ✘ | 107 | 0 | 3% | 2% | -100% | -95% | 6 min |
| Euroleague Game | ✘ | 106 | 0 | 20% | 6% | -100% | -66% | 13 min |
| Ecuador Liga Pro Game | ✘ | 105 | 0 | 10% | 3% | -100% | -83% | 11 min |
| Korea K-League 2 Game | ✘ | 104 | 0 | 10% | 5% | -100% | -83% | 9 min |
| UEFA Europa League Game | partly | 104 | 1 | 15% | 8% | -10% | -73% | 12 min |
| APF Division de Honor Game | ✘ | 103 | 0 | 17% | 5% | -100% | -70% | 12 min |
| Liga Expansion Game | ✘ | 103 | 0 | 7% | 3% | -100% | -88% | 13 min |
| Chinese Basketball Association Game  | ✘ | 101 | 0 | 8% | 2% | -100% | -86% | 10 min |
| Slovakian 2. Liga Game | ✘ | 100 | 0 | 5% | 4% | -100% | -91% | 44 min |
| Saudi Pro League Game | ✘ | 100 | 3 | 18% | 12% | +180% | -69% | 14 min |
| Uruguay Primera Division Game | ✘ | 98 | 0 | 12% | 6% | -100% | -79% | 10 min |
| Scottish Premiership Game | ✘ | 97 | 0 | 8% | 1% | -100% | -86% | 13 min |
| Serbian SuperLiga Game | ✘ | 97 | 0 | 7% | 2% | -100% | -87% | 16 min |
| Romanian Liga I Game | ✘ | 97 | 1 | 9% | 3% | -4% | -84% | 14 min |
| Belgian Pro League Game | ✘ | 95 | 0 | 13% | 3% | -100% | -78% | 17 min |
| Super League Greece Game | ✘ | 95 | 0 | 14% | 3% | -100% | -76% | 15 min |
| LNB Elite 2 Game | ✘ | 94 | 0 | 2% | 1% | -100% | -96% | 7 min |
| Liga Portugal Game | ✘ | 93 | 0 | 10% | 3% | -100% | -83% | 14 min |
| Thai League 1 Game | ✘ | 92 | 0 | 12% | 5% | -100% | -79% | 15 min |
| China League 1 Game | ✘ | 89 | 0 | 9% | 4% | -100% | -84% | 12 min |
| Korea K League Game | ✘ | 88 | 1 | 14% | 6% | +6% | -76% | 9 min |
| EFL League Two Game | ✔ | 87 | 0 | 9% | 5% | -100% | -84% | 7 min |
| Israeli Premier League Game | ✘ | 86 | 0 | 7% | 2% | -100% | -88% | 13 min |
| Copa Del Rey Game | ✘ | 85 | 0 | 6% | 5% | -100% | -90% | 40 min |
| Brazil NBB Basketball Game | ✘ | 85 | 0 | 6% | 2% | -100% | -90% | 18 min |
| Spanish Liga F Game | ✘ | 82 | 0 | 10% | 6% | -100% | -83% | 14 min |
| NWSL Game | ✔ | 81 | 0 | 6% | 1% | -100% | -89% | 7 min |
| England Women's Super League Game | ✘ | 81 | 0 | 14% | 6% | -100% | -76% | 20 min |
| Mobile Legends Bang Bang Game | ✘ | 81 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Czech National Football League Game | ✘ | 81 | 0 | 14% | 7% | -100% | -76% | 11 min |
| FIBA Europe Cup Game | ✘ | 80 | 0 | 6% | 2% | -100% | -89% | 9 min |
| ATP Challenger Singles Match  | ✘ | 80 | 0 | 10% | 4% | -100% | -83% | 7 min |
| Serie A Femminile Game | ✘ | 79 | 1 | 8% | 4% | +18% | -87% | 15 min |
| Vietnam V-League 1 Game | ✘ | 78 | 1 | 4% | 3% | +20% | -93% | 11 min |
| Coupe de France Game | ✘ | 78 | 0 | 3% | 3% | -100% | -96% | 105 min |
| Danish Superliga Game | ✘ | 77 | 0 | 8% | 5% | -100% | -86% | 13 min |
| Finland Korisliiga Game | ✘ | 73 | 1 | 5% | 3% | +28% | -91% | 9 min |
| Taca de Portugal Game | ✘ | 73 | 0 | 16% | 5% | -100% | -72% | 14 min |
| Adriatic ABA Game | ✘ | 72 | 1 | 7% | 4% | +30% | -88% | 9 min |
| FIFA Women's Game | ✘ | 72 | 1 | 12% | 7% | +30% | -78% | 43 min |
| Croatia HNL Game | ✘ | 72 | 1 | 8% | 4% | +30% | -86% | 14 min |
| Hungarian NB I Game | ✘ | 72 | 0 | 10% | 6% | -100% | -83% | 9 min |
| Spain Liga ACB Game | ✘ | 71 | 0 | 7% | 3% | -100% | -88% | 14 min |
| Swiss Super League Game | ✘ | 71 | 1 | 10% | 4% | +31% | -83% | 8 min |
| Qatar Stars League | ✘ | 69 | 0 | 14% | 9% | -100% | -75% | 10 min |
| LNBP Basketball Game | ✘ | 68 | 0 | 10% | 3% | -100% | -82% | 12 min |
| Egyptian Premier League Game | ✘ | 68 | 0 | 15% | 7% | -100% | -75% | 8 min |
| Bundesliga Basketball Game | ✘ | 67 | 0 | 6% | 3% | -100% | -90% | 13 min |
| Slovenian Prva Liga Game | ✘ | 67 | 0 | 9% | 1% | -100% | -84% | 12 min |
| Italy Serie A Game | ✘ | 66 | 0 | 3% | 2% | -100% | -95% | 8 min |
| Indian Super League Game | ✘ | 66 | 0 | 14% | 6% | -100% | -76% | 12 min |
| Australia NBL Game | ✘ | 65 | 0 | 6% | 5% | -100% | -89% | 10 min |
| Venezuela Liga FUTVE game | ✘ | 64 | 0 | 19% | 11% | -100% | -68% | 8 min |
| Austrian Bundesliga Game | ✘ | 64 | 0 | 11% | 5% | -100% | -81% | 12 min |
| Czech NBL Game | ✘ | 63 | 0 | 3% | 2% | -100% | -94% | 15 min |
| LNB Elite Game | ✘ | 62 | 0 | 2% | 0% | -100% | -97% | 9 min |
| Chinese Super League Game | ✘ | 62 | 1 | 11% | 6% | +51% | -80% | 19 min |
| Korea KBL Game | ✘ | 62 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Liga Nacional de Basquetbol Game | ✘ | 62 | 0 | 2% | 0% | -100% | -97% | 8 min |
| Sweden SBL Game | ✘ | 61 | 0 | 5% | 5% | -100% | -91% | 14 min |
| Australian A League Game | ✘ | 58 | 1 | 14% | 7% | +61% | -76% | 10 min |
| KBO Game | ✘ | 57 | 0 | 11% | 5% | -100% | -82% | 6 min |
| French Women's Première Ligue Game | ✘ | 55 | 0 | 11% | 7% | -100% | -81% | 14 min |
| Polish Hockey Game | ✘ | 55 | 0 | 4% | 2% | -100% | -94% | 8 min |
| Champions League Women's Game | partly | 54 | 1 | 20% | 9% | +73% | -65% | 26 min |
| Turkey BSL Game | ✘ | 54 | 0 | 6% | 4% | -100% | -90% | 11 min |
| Ligue Magnus Game | ✘ | 53 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Austria BSL Game | ✘ | 51 | 0 | 6% | 4% | -100% | -90% | 9 min |
| EFL Trophy Game | ✘ | 51 | 0 | 10% | 4% | -100% | -83% | 43 min |
| Rugby French 14 Match | ✘ | 50 | 0 | 0% | 0% | -100% | -100% | 8 min |
| BNXT League Game | ✘ | 50 | 0 | 6% | 2% | -100% | -90% | 10 min |
| German Women's Bundesliga Game | ✘ | 50 | 0 | 6% | 2% | -100% | -90% | 22 min |
| Slovakia Niké liga Game | ✘ | 49 | 0 | 8% | 4% | -100% | -86% | 15 min |
| Lithuania NKL Game | ✘ | 49 | 0 | 4% | 2% | -100% | -93% | 71 min |
| Russia VTB United Game | ✘ | 48 | 0 | 4% | 0% | -100% | -93% | 16 min |
| Eredivisie Vrouwen Game | ✘ | 48 | 0 | 4% | 4% | -100% | -93% | 8 min |
| KNVB Cup Game | ✘ | 47 | 0 | 17% | 11% | -100% | -70% | 13 min |
| Mexican Pacific League | ✘ | 46 | 0 | 0% | 0% | -100% | -100% | 3 min |
| South African Premiership Game | ✘ | 46 | 0 | 0% | 0% | -100% | -100% | 7 min |
| England Super League Basketball Game | ✘ | 45 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Latvian Virsliga Game | ✘ | 45 | 0 | 16% | 7% | -100% | -73% | 22 min |
| Japan B.League One Game | ✘ | 44 | 0 | 7% | 5% | -100% | -88% | 373 min |
| Slovakia SBL Game | ✘ | 43 | 0 | 2% | 0% | -100% | -96% | 15 min |
| UAE Pro League | ✘ | 43 | 0 | 5% | 5% | -100% | -92% | 15 min |
| FIBA Champions League Game | ✘ | 42 | 0 | 2% | 2% | -100% | -96% | 10 min |
| Call of Duty Games | ✘ | 42 | 0 | 0% | 0% | -100% | -100% | 36 min |
| LKL Lithuania Game | ✘ | 41 | 0 | 2% | 0% | -100% | -96% | 10 min |
| Canadian Premier League | ✘ | 40 | 1 | 15% | 12% | +133% | -74% | 17 min |
| Faroe Islands Premier League Game | ✘ | 40 | 0 | 2% | 0% | -100% | -96% | 31 min |
| Croatia Premijer Liga Game | ✘ | 39 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Liga Portugal 2 Game | ✘ | 38 | 0 | 8% | 5% | -100% | -86% | 10 min |
| FA Cup Game | ✘ | 38 | 0 | 18% | 11% | -100% | -68% | 34 min |
| Women's ODI Cricket Match | ✘ | 37 | 0 | 14% | 5% | -100% | -77% | 41 min |
| Singapore Premier League Game | ✘ | 37 | 0 | 11% | 3% | -100% | -81% | 20 min |
| Venezuelan Winter League (LVBP) | ✘ | 37 | 0 | 0% | 0% | -100% | -100% | 50 min |
| Japan NPB Game | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Malaysia Super League Game | ✘ | 36 | 0 | 6% | 0% | -100% | -90% | 9 min |
| Slovenia 1. SKL Game | ✘ | 35 | 0 | 3% | 3% | -100% | -95% | 15 min |
| DFB Pokal Game | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 18 min |
| Scottish Championship Game | ✘ | 32 | 0 | 9% | 6% | -100% | -84% | 23 min |
| Belgium Challenger Pro League Game | ✘ | 32 | 2 | 16% | 9% | +483% | -73% | 7 min |
| EuroBasket (W) Game | ✘ | 31 | 0 | 10% | 0% | -100% | -83% | 11 min |
| Slovakian Cup Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 16 min |
| Men's Iceland Basketball Premier League Game | ✘ | 30 | 1 | 17% | 10% | +211% | -71% | 8 min |
| Bulgaria First League Game | ✘ | 28 | 0 | 14% | 11% | -100% | -75% | 10 min |
| Ukrainian Premier League Game | ✘ | 28 | 0 | 4% | 0% | -100% | -94% | 14 min |
| Dominican Winter League (LIDOM) | ✘ | 27 | 0 | 0% | 0% | -100% | -100% | 50 min |
| EuroLeague (W) Game | ✘ | 26 | 0 | 8% | 0% | -100% | -87% | 17 min |
| Israel Super League Game | ✘ | 25 | 0 | 8% | 8% | -100% | -86% | 5 min |
| Professional Baseball Game | partly | 22 | 0 | 14% | 9% | -100% | -76% | 2 min |
| GBL Basketball Game | ✘ | 22 | 0 | 5% | 0% | -100% | -92% | 12 min |
| USL Super League Women Game | ✘ | 22 | 0 | 9% | 5% | -100% | -84% | 8 min |
| Turkey TBL Game | ✘ | 22 | 0 | 14% | 9% | -100% | -76% | 15 min |
| AFC Champions League Two Game | ✘ | 22 | 0 | 14% | 5% | -100% | -76% | 14 min |
| FIBA Game | ✘ | 22 | 0 | 14% | 9% | -100% | -76% | 16 min |
| Finnish Ykkosliiga Game | ✘ | 21 | 1 | 10% | 5% | +344% | -83% | 6 min |
| Colombia LBP Basketball Game | ✘ | 21 | 0 | 0% | 0% | -100% | -100% | 15 min |
| Puerto Rican Winter League (LBPRC) | ✘ | 21 | 1 | 5% | 5% | +344% | -92% | 48 min |
| CFL Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 8 min |
| NBL Australia (W) Game | ✘ | 20 | 0 | 0% | 0% | -100% | -100% | 16 min |
| Poland PLK Game | ✘ | 20 | 0 | 0% | 0% | -100% | -100% | 19 min |
| Philippines PBA Game | ✘ | 19 | 0 | 5% | 0% | -100% | -91% | 11 min |
| T10 Match | ✘ | 19 | 0 | 11% | 5% | -100% | -82% | 14 min |
| Women's Pro Basketball Game | ✔ | 18 | 0 | 22% | 6% | -100% | -61% | 6 min |
| Powerslap Match Winner | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 6 min |
| Women's Bundesliga Basketball Game | ✘ | 18 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Ukraine SuperLeague Game | ✘ | 18 | 0 | 6% | 0% | -100% | -90% | 12 min |
| Australia A League Women Game | ✘ | 18 | 0 | 6% | 0% | -100% | -90% | 5 min |
| Bare Knuckle Fight Match | ✘ | 17 | 0 | 12% | 0% | -100% | -80% | 23 min |
| Brasileiro Serie C Game | ✘ | 16 | 0 | 19% | 12% | -100% | -68% | 5 min |
| Portugal LPB Game | ✘ | 16 | 0 | 6% | 6% | -100% | -89% | 9 min |
| EFL Cup Game | ✘ | 16 | 0 | 19% | 0% | -100% | -68% | 15 min |
| Coppa Italia Lega Pro Game | ✘ | 16 | 0 | 6% | 6% | -100% | -89% | 9 min |
| RAF Match Result | ✘ | 16 | 0 | 0% | 0% | -100% | -100% | 2815 min |
| Greek Cup Game | ✘ | 15 | 0 | 7% | 0% | -100% | -88% | 12 min |
| Italy Serie A (W) Game | ✘ | 15 | 0 | 7% | 0% | -100% | -88% | 11 min |
| Latvian-Estonian Basketball League Game | ✘ | 14 | 0 | 0% | 0% | -100% | -100% | 8 min |
| China CBA (W) Game | ✘ | 14 | 0 | 0% | 0% | -100% | -100% | 10 min |
| Uruguay LUB Basketball Game | ✘ | 13 | 0 | 8% | 8% | -100% | -87% | 8 min |
| Australian Baseball League (ABL) | ✘ | 13 | 0 | 0% | 0% | -100% | -100% | 6 min |
| United Rugby Championship Match | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Champions League Hockey | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Korea KBL (W) Game | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 16 min |
| FIDE World Chess Championship Match | ✘ | 12 | 0 | 8% | 0% | -100% | -86% | 100 min |
| Serbia KLS Game | ✘ | 11 | 0 | 9% | 9% | -100% | -84% | 6 min |
| Israel National League Game | ✘ | 11 | 1 | 18% | 9% | +748% | -68% | 14 min |
| Colombian Winter League (LPB) | ✘ | 11 | 0 | 0% | 0% | -100% | -100% | 21 min |
| CONMEBOL Sudamericana Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 10 min |
| SAFF Championship Game | ✘ | 10 | 0 | 30% | 10% | -100% | -48% | 31 min |
| Scottish Women Premier League Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 8 min |
| Slovenian Cup Game | ✘ | 10 | 0 | 10% | 10% | -100% | -83% | 20 min |
| CONMEBOL Libertadores Game | ✘ | 9 | 0 | 33% | 0% | -100% | -42% | 11 min |
| Copa do Brasil Game | ✘ | 9 | 0 | 22% | 0% | -100% | -61% | 19 min |
| Romania Division A Game | ✘ | 9 | 0 | 11% | 11% | -100% | -81% | 19 min |
| France National Division 1 Game | ✘ | 9 | 0 | 0% | 0% | -100% | -100% | 7 min |
| PREM Rugby Match | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 9 min |
| Liga MX Women Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 12 min |
| Puerto Rico BSN (W) Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Padel Match | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Rocket League Game | ✘ | 7 | 0 | 14% | 0% | -100% | -75% | 33 min |
| Professional Football Game | ✔ | 6 | 0 | 17% | 0% | -100% | -71% | 6 min |
| Womens TGL Match | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 71 min |
| Bosnia Division I Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 166 min |
| Japan J League Cup Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Davis Cup Match | ✘ | 6 | 0 | 33% | 0% | -100% | -42% | 11 min |
| National Lacrosse League Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 107 min |
| Morocco Botola Pro Game | ✘ | 6 | 0 | 17% | 0% | -100% | -71% | 263 min |
| Hungary NB I. A Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 10 min |
| Men's Rugby Union Nations Championship Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 52 min |
| France Top 14 Rugby Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 25 min |
| Denmark Basketligaen Game | ✘ | 4 | 0 | 25% | 0% | -100% | -57% | 27 min |
| State Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 137 min |
| Scottish Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Paraguay Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Serbian Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 12 min |
| England Women League Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 75 min |
| Women's PPL Match | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 16 min |
| Women's Global Lacrosse Games Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 122 min |
| Men's Test Cricket Match | ✘ | 3 | 0 | 33% | 0% | -100% | -42% | 2766 min |
| ATP Singles Match | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Club Friendlies | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 12 min |
| USL Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 2 min |
| National League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 122 min |
| US Open Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Premier League Cup Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 17 min |
| UEFA Women Europa Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Argentina Super Cup Game | ✘ | 2 | 0 | 50% | 0% | -100% | -13% | 16 min |
| Argentina Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 24 min |
| USL League One Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 12 min |
| Peru League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 87 min |
| Europe Adriatic League 2 Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Sweden Superettan Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 121 min |
| Georgia Superleague Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 78 min |
| Liga Sudamericana Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Switzerland SBL Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 8 min |
| FIVB Women's Club World Championship Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 34 min |
| England Super League Rugby Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Rugby NRL Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 7 min |
| WTA Challenger Singles Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 14 min |
| Men's Global Lacrosse Games Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 208 min |

## By time left when it hit 1¢

| Time left in game | Bets | ≥2¢ | ≥5¢ | Won | Sell@2¢ return |
|---|---|---|---|---|---|
| Under 5 min | 1744 | 4% | 1% | 0% | -93% |
| 5–15 min | 1096 | 16% | 8% | 1% | -72% |
| 15–30 min | 778 | 24% | 11% | 1% | -59% |
| 30–60 min | 606 | 20% | 12% | 1% | -65% |
| Over 60 min | 610 | 23% | 10% | 0% | -61% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 38 sec later |
| Time from 1¢ to its best bounce (bounced bets) | 5 min |
| Contracts traded at 1¢ after our buy (how much you could buy) | 0 |

![Price paths](study/charts/paths.png)

## Latest bets

*Times are UTC. Peak = best bid after our buy.*

| When | League | Pick | Verified | Situation at 1¢ | Peak | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12-12 17:04 | eBasketball Game | New York Knicks (Mick) | ✘ | — | — | In play | — |
| 12-12 17:03 | La Liga Game | Tie | ✔ | 90'+1' · RAY 0 - VIL 1 | — | In play | — |
| 12-12 17:03 | Latvian-Estonian Basketball League Game | Taltech | ✘ | — | — | In play | — |
| 12-12 17:03 | Turkey TBL Game | MKE Ankaragucu Basketbol | ✘ | — | — | In play | — |
| 12-12 17:01 | eFootball Game | San Francisco (Speed) | ✘ | — | — | In play | — |
| 12-12 17:01 | EFL League One Game | Bromley | ✔ | 90'+8' · BRO 1 - DON 1 | — | In play | — |
| 12-12 17:01 | EFL League One Game | Doncaster | ✔ | 90'+8' · BRO 1 - DON 1 | — | In play | — |
| 12-12 16:59 | Men's T20 Cricket Match | Mali | ✘ | — | — | In play | — |
| 12-12 16:59 | ITF Women's Singles Match | Marie Vogt | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:57 | EFL League Two Game | Tie | ✔ | 90'+6' · COL 0 - SAL 1 | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:56 | EFL League One Game | Barnsley | ✔ | 90'+4' · BAR 0 - PET 0 | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:56 | EFL League One Game | Peterborough | ✔ | 90'+4' · BAR 0 - PET 0 | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:56 | Super League Greece Game | Tie | ✘ | — | — | In play | — |
| 12-12 16:55 | Belgium Challenger Pro League Game | Tie | ✘ | — | — | In play | — |
| 12-12 16:55 | eSoccer Game | Crystal Palace (Raze) | ✘ | — | — | In play | — |
| 12-12 16:55 | eSoccer Game | Sunderland (Vandar) | ✘ | — | — | In play | — |
| 12-12 16:55 | eSoccer Game | Mönchengladbach (Mantis) | ✘ | — | — | In play | — |
| 12-12 16:55 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 12-12 16:55 | EFL League Two Game | Tie | ✔ | 90'+7' · CAX 2 - CHL 3 | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:54 | Belgium Challenger Pro League Game | Tie | ✘ | — | — | In play | — |
| 12-12 16:54 | EFL League One Game | Tie | ✔ | 90'+8' · PLY 0 - NCO 1 | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:54 | EFL League One Game | Tie | ✔ | 90'+7' · WIM 1 - BRA 2 | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:54 | EFL Championship Game | Tie | ✔ | 90'+7' · BIR 1 - POR 0 | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:54 | EFL League Two Game | Crawley | ✔ | 90'+6' · NEW 2 - CRA 2 | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:54 | EFL League Two Game | Newport | ✔ | 90'+6' · NEW 2 - CRA 2 | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:54 | Scottish Premiership Game | Aberdeen | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:54 | Scottish Premiership Game | Falkirk | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:54 | Belgian Pro League Game | Kortrijk | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:53 | Belgian Pro League Game | Lommel | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-12 16:53 | EFL League One Game | Tie | ✔ | 90'+1' · WGA 3 - LTN 1 | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [study/bets.csv](study/bets.csv) — one row per bet with every metric
- `study/ticks/` — every Kalshi trade from the first 1¢ trade to the end, per bet
- `study/candles/` — minute-by-minute bid / ask / volume, per bet
