# 1¢ Study

*Updated Fri Jan 1, 10:10 AM MT. Paper money: each bet buys 14 contracts at 1¢ (14¢ + 1¢ fee). Prices come from Kalshi's own trade records and minute-by-minute bid/ask.*

[← Back to all bots](README.md)

## Current strategy

🔴 **Sit out.** No rule has made money yet, so if we turned it on now it would not buy anything.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| ESPN win probability ≥ 5%, hold to the end | 123 finished bets | 1% | -$4.45 | -24% | -3.62¢ | $4.85 / -$9.30 |

*Expect about **1 buys a day**, roughly **$0.21/day** at risk; max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| ESPN win probability ≥ 2%, hold to the end | 312 | -$4.80 | -10% |
| ESPN win probability ≥ 5%, sell at 50¢ | 123 | -$4.95 | -27% |
| ESPN win probability ≥ 5%, sell at 25¢ | 123 | -$5.21 | -28% |

</details>

*Re-picked automatically from the latest data every refresh. Rules only use what's knowable at the moment of buying (league, price, model reading), not hindsight like how the game ended.*

## Headline (verified live bets)

| 1¢ moments (all leagues) | Finished (verified) | Came back & won | Break-even win rate | Hold-to-end P&L | Best exit so far |
|---|---|---|---|---|---|
| 111847 | 5685 | 28 (0%) | 1.1% | -$460.75 (-54%) | Hold to the end: -$460.75 (-54%) |

*In play right now: 26. Verified = ESPN confirmed the game was still being played when we bought. Unverified leagues are shown separately below.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **ESPN win probability:** ESPN's live in-game win-probability model (NFL, NBA, WNBA, college football & basketball)

*Readings start with the next watch session (about 10:30 PM MT, Sep 27). Leagues ESPN doesn't model show no reading.*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| ESPN win probability | 1644 | 2.5% | 0.4% (6) | -122% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 1644 | 6 | -66% | -70% | -68% | -69% |
| ESPN win probability ≥ 2% | 312 | 3 | -10% | -59% | -55% | -57% |
| ESPN win probability ≥ 5% | 123 | 1 | -24% | -79% | -79% | -72% |
| ESPN win probability ≥ 10% | 74 | 1 | +26% | -84% | -82% | -82% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](study/charts/bounce.png)

## How high did the price bounce?

*Share of bets where someone later bid at least this much before the game ended.*

| Group | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Verified | 5685 | 14% | 10% | 7% | 3% | 1% | 1% |
| Unverified | 106136 | 5% | 3% | 2% | 1% | 0% | 0% |

## Exit strategies

*Sell the first time the bid reaches the target (after Kalshi's selling fee); if it never does, hold to the end. Based on the best bid each minute, assuming a 14-contract sale would fill.*

| Strategy | Hits | Hit rate | P&L | Return |
|---|---|---|---|---|
| Hold to the end | 28 | 0% | -$460.75 | -54% |
| Sell at 2¢ | 804 | 14% | -$643.71 | -75% |
| Sell at 3¢ | 573 | 10% | -$629.28 | -74% |
| Sell at 5¢ | 379 | 7% | -$606.40 | -71% |
| Sell at 10¢ | 166 | 3% | -$635.29 | -74% |
| Sell at 25¢ | 66 | 1% | -$634.29 | -74% |
| Sell at 50¢ | 47 | 1% | -$535.50 | -63% |

![Exit strategies](study/charts/exits.png)

## By league

| League | Verified | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ return | Typical time left |
|---|---|---|---|---|---|---|---|---|
| eSoccer Game | ✘ | 57719 | 71 | 2% | 1% | -89% | -96% | 3 min |
| eBasketball Game | ✘ | 5739 | 17 | 6% | 3% | -72% | -88% | 3 min |
| Russia Liga Pro Match | ✘ | 5163 | 0 | 2% | 1% | -100% | -97% | 4 min |
| Counter-Strike 2 Game | ✘ | 2438 | 4 | 6% | 3% | -85% | -90% | 12 min |
| ITF Women's Match | ✘ | 2277 | 8 | 13% | 6% | -67% | -77% | 4 min |
| ITF Men's Match | ✘ | 2171 | 5 | 14% | 6% | -79% | -76% | 5 min |
| eFootball Game | ✘ | 1977 | 8 | 4% | 2% | -62% | -94% | 2 min |
| Men's College Basketball Game | partly | 1924 | 6 | 20% | 9% | -71% | -66% | 26 min |
| Women's College Basketball Game | partly | 1782 | 8 | 15% | 6% | -58% | -74% | 30 min |
| Challenger ATP  | ✘ | 1524 | 6 | 13% | 5% | -63% | -78% | 5 min |
| TT Elite Series Match | ✘ | 1304 | 0 | 1% | 1% | -100% | -98% | 5 min |
| College Football Game | partly | 829 | 5 | 11% | 5% | -44% | -80% | 23 min |
| Dota 2 Game | ✘ | 665 | 1 | 2% | 2% | -86% | -96% | 31 min |
| Darts Match | ✘ | 623 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Men's T20 Cricket Match | ✘ | 620 | 3 | 14% | 7% | -55% | -76% | 28 min |
| Serie C Game | ✘ | 616 | 3 | 6% | 3% | -55% | -90% | 8 min |
| NHL Game | ✔ | 535 | 4 | 13% | 7% | -30% | -77% | 5 min |
| Women's College Volleyball Match | ✘ | 498 | 2 | 3% | 2% | -63% | -94% | 56 min |
| NBA Game | partly | 472 | 0 | 20% | 8% | -100% | -65% | 11 min |
| AHL Game | ✘ | 455 | 1 | 4% | 2% | -79% | -93% | 7 min |
| ITF Women's Singles Match | ✘ | 423 | 2 | 14% | 7% | -56% | -75% | 7 min |
| ITF Men's Singles Match | ✘ | 380 | 0 | 14% | 6% | -100% | -75% | 7 min |
| College Hockey Game | ✘ | 375 | 0 | 1% | 0% | -100% | -99% | 18 min |
| Challenger WTA | ✘ | 346 | 1 | 13% | 4% | -73% | -77% | 9 min |
| Valorant game winner | ✘ | 339 | 0 | 6% | 5% | -100% | -90% | 26 min |
| TT Star Series Match | ✘ | 320 | 1 | 2% | 2% | -71% | -97% | 5 min |
| EFL Championship Game | ✔ | 304 | 1 | 10% | 6% | -69% | -82% | 8 min |
| English National League Game | ✘ | 268 | 1 | 7% | 4% | -65% | -88% | 10 min |
| Major League Soccer Game | partly | 256 | 1 | 10% | 5% | -64% | -82% | 8 min |
| KHL Game | ✘ | 256 | 1 | 5% | 2% | -64% | -92% | 6 min |
| EFL League One Game | ✔ | 243 | 2 | 9% | 3% | -23% | -85% | 7 min |
| Japan J2 League Game | ✘ | 234 | 1 | 12% | 5% | -60% | -79% | 8 min |
| Women's T20 Match | ✘ | 225 | 0 | 14% | 6% | -100% | -75% | 28 min |
| Serie B Game | ✘ | 224 | 0 | 12% | 4% | -100% | -79% | 10 min |
| Men's ODI Cricket Match | ✘ | 218 | 3 | 14% | 6% | +28% | -76% | 73 min |
| UEFA Nations League Game | ✔ | 215 | 0 | 13% | 7% | -100% | -78% | 10 min |
| LaLiga 2 Game | partly | 209 | 1 | 17% | 8% | -55% | -71% | 9 min |
| English Premier League Game | ✔ | 208 | 2 | 13% | 8% | -10% | -77% | 10 min |
| Liga DIMAYOR Game | ✘ | 207 | 1 | 10% | 3% | -55% | -83% | 8 min |
| Japan J League Game | ✘ | 206 | 2 | 15% | 5% | -9% | -75% | 10 min |
| WTA Tennis Match | ✘ | 203 | 0 | 13% | 3% | -100% | -77% | 5 min |
| Japan B League Game | ✘ | 198 | 1 | 11% | 4% | -53% | -82% | 15 min |
| Argentina Primera Division Game | ✘ | 197 | 2 | 16% | 8% | -5% | -73% | 9 min |
| German 3. Liga Game | ✘ | 189 | 0 | 10% | 4% | -100% | -83% | 11 min |
| Liiga Game | ✘ | 186 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Indonesia Super League Game | ✘ | 186 | 1 | 13% | 8% | -50% | -78% | 12 min |
| Eerste Divisie Game | ✘ | 182 | 0 | 9% | 5% | -100% | -84% | 11 min |
| Ettan Game | ✘ | 177 | 0 | 5% | 1% | -100% | -92% | 10 min |
| Serie A Game | ✔ | 174 | 0 | 11% | 6% | -100% | -81% | 12 min |
| Argentine Nacional B Game | ✘ | 173 | 0 | 9% | 5% | -100% | -85% | 8 min |
| League of Legends Game | ✘ | 172 | 0 | 7% | 2% | -100% | -88% | 12 min |
| Brasileiro Serie B Game | ✘ | 170 | 1 | 8% | 3% | -45% | -87% | 10 min |
| Brasileiro Serie A Game | partly | 168 | 1 | 12% | 6% | -44% | -79% | 9 min |
| National League Game | ✘ | 163 | 2 | 1% | 1% | +15% | -98% | 6 min |
| ELH Game | ✘ | 162 | 0 | 1% | 1% | -100% | -98% | 6 min |
| NFL Game | ✔ | 162 | 3 | 17% | 6% | +73% | -71% | 8 min |
| La Liga Game | ✔ | 160 | 0 | 17% | 9% | -100% | -71% | 10 min |
| Chinese Basketball Association Game  | ✘ | 159 | 0 | 10% | 4% | -100% | -83% | 11 min |
| CONCACAF Nations League Game | partly | 156 | 2 | 20% | 8% | +20% | -66% | 20 min |
| ATP Tennis Match | ✘ | 155 | 0 | 15% | 6% | -100% | -73% | 4 min |
| Tweede Divisie Game | ✘ | 153 | 0 | 1% | 1% | -100% | -98% | 8 min |
| TFF 1. Lig Game | ✘ | 153 | 0 | 9% | 5% | -100% | -84% | 12 min |
| Bundesliga Game | ✔ | 152 | 1 | 14% | 7% | -39% | -75% | 9 min |
| DEL Game | ✘ | 151 | 0 | 2% | 1% | -100% | -97% | 6 min |
| Italy Serie A2 Game | ✘ | 150 | 1 | 1% | 1% | -38% | -98% | 6 min |
| UEFA Champions League Game | partly | 147 | 2 | 13% | 5% | +27% | -78% | 8 min |
| Liga MX Game | ✔ | 146 | 0 | 15% | 7% | -100% | -74% | 6 min |
| Overwatch Game | ✘ | 146 | 0 | 2% | 1% | -100% | -96% | 6 min |
| UEFA Conference League Game | partly | 144 | 0 | 12% | 7% | -100% | -78% | 13 min |
| EuroCup Basketball Game | ✘ | 143 | 0 | 8% | 6% | -100% | -87% | 11 min |
| ATP Challenger Singles Match  | ✘ | 142 | 0 | 11% | 4% | -100% | -80% | 6 min |
| Turkish Super Lig Game | ✘ | 137 | 1 | 20% | 7% | -32% | -66% | 14 min |
| SHL Game | ✘ | 136 | 0 | 2% | 1% | -100% | -96% | 7 min |
| EFL League Two Game | ✔ | 135 | 1 | 9% | 4% | -31% | -85% | 5 min |
| Bundesliga 2 Game | ✔ | 134 | 1 | 14% | 7% | -30% | -75% | 9 min |
| Euroleague Game | ✘ | 133 | 0 | 19% | 6% | -100% | -67% | 13 min |
| Thai League 1 Game | ✘ | 133 | 0 | 14% | 5% | -100% | -77% | 12 min |
| Polish Ekstraklasa Game | ✘ | 133 | 0 | 12% | 5% | -100% | -79% | 12 min |
| Coupe de France Game | ✘ | 133 | 1 | 5% | 4% | -30% | -91% | 64 min |
| Eredivisie Game | ✔ | 132 | 1 | 10% | 6% | -29% | -83% | 6 min |
| Scottish Premiership Game | ✘ | 132 | 0 | 8% | 2% | -100% | -86% | 12 min |
| Liga Leumit Game | ✘ | 130 | 0 | 4% | 2% | -100% | -93% | 15 min |
| Belgian Pro League Game | ✘ | 128 | 0 | 14% | 5% | -100% | -76% | 15 min |
| Liga Portugal Game | ✘ | 126 | 0 | 11% | 4% | -100% | -81% | 12 min |
| Brazil NBB Basketball Game | ✘ | 126 | 0 | 10% | 2% | -100% | -82% | 18 min |
| Peru Liga 1 Game | ✘ | 124 | 0 | 15% | 6% | -100% | -75% | 14 min |
| LNB Elite 2 Game | ✘ | 122 | 0 | 2% | 1% | -100% | -96% | 7 min |
| Saudi Pro League Game | ✘ | 122 | 3 | 18% | 11% | +130% | -69% | 13 min |
| R6 Game | ✘ | 121 | 1 | 10% | 4% | -23% | -83% | 8 min |
| USL Championship Game | partly | 120 | 0 | 11% | 4% | -100% | -81% | 5 min |
| Czech First League Game | ✘ | 120 | 0 | 10% | 2% | -100% | -83% | 12 min |
| Ligue 1 Game | ✔ | 119 | 1 | 16% | 8% | -22% | -72% | 8 min |
| Super League Greece Game | ✘ | 118 | 1 | 17% | 6% | -21% | -71% | 15 min |
| Eliteserien Game | ✘ | 117 | 0 | 15% | 4% | -100% | -73% | 16 min |
| AFC Champions League Game | ✘ | 115 | 1 | 13% | 6% | -19% | -77% | 14 min |
| Ligue 2 Game | ✘ | 114 | 0 | 8% | 4% | -100% | -86% | 11 min |
| Bolivia Premier Division Game | ✘ | 114 | 0 | 7% | 2% | -100% | -88% | 11 min |
| FIBA Europe Cup Game | ✘ | 113 | 0 | 9% | 5% | -100% | -85% | 12 min |
| Romanian Liga I Game | ✘ | 113 | 1 | 9% | 4% | -17% | -85% | 15 min |
| Chile Liga de Primera Game | ✘ | 111 | 0 | 15% | 5% | -100% | -73% | 13 min |
| Mexican Pacific League | ✘ | 111 | 0 | 0% | 0% | -100% | -100% | 3 min |
| International Friendly Game | partly | 110 | 1 | 15% | 5% | -15% | -73% | 17 min |
| AFCON Game Winner | ✘ | 109 | 1 | 17% | 6% | -14% | -71% | 20 min |
| Allsvenskan Game | ✘ | 109 | 1 | 12% | 6% | -14% | -79% | 12 min |
| Ecuador Liga Pro Game | ✘ | 109 | 0 | 10% | 4% | -100% | -83% | 11 min |
| Israeli Premier League Game | ✘ | 108 | 0 | 6% | 2% | -100% | -90% | 11 min |
| Korea K-League 2 Game | ✘ | 104 | 0 | 10% | 5% | -100% | -83% | 9 min |
| UEFA Europa League Game | partly | 104 | 1 | 15% | 8% | -10% | -73% | 12 min |
| APF Division de Honor Game | ✘ | 103 | 0 | 17% | 5% | -100% | -70% | 12 min |
| Liga Expansion Game | ✘ | 103 | 0 | 7% | 3% | -100% | -88% | 13 min |
| Egyptian Premier League Game | ✘ | 103 | 0 | 17% | 10% | -100% | -70% | 5 min |
| Copa Del Rey Game | ✘ | 101 | 0 | 6% | 5% | -100% | -90% | 39 min |
| Mobile Legends Bang Bang Game | ✘ | 101 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Slovakian 2. Liga Game | ✘ | 100 | 0 | 5% | 4% | -100% | -91% | 44 min |
| Uruguay Primera Division Game | ✘ | 98 | 0 | 12% | 6% | -100% | -79% | 10 min |
| Japan B.League One Game | ✘ | 98 | 0 | 5% | 2% | -100% | -91% | 345 min |
| Serbian SuperLiga Game | ✘ | 97 | 0 | 7% | 2% | -100% | -87% | 16 min |
| England Women's Super League Game | ✘ | 96 | 0 | 14% | 6% | -100% | -77% | 21 min |
| Vietnam V-League 1 Game | ✘ | 94 | 1 | 7% | 3% | -1% | -87% | 12 min |
| Adriatic ABA Game | ✘ | 92 | 1 | 11% | 4% | +1% | -81% | 9 min |
| Spain Liga ACB Game | ✘ | 91 | 0 | 9% | 2% | -100% | -85% | 14 min |
| Liga Nacional de Basquetbol Game | ✘ | 91 | 0 | 4% | 0% | -100% | -92% | 11 min |
| Korea KBL Game | ✘ | 90 | 0 | 7% | 3% | -100% | -88% | 7 min |
| China League 1 Game | ✘ | 89 | 0 | 9% | 4% | -100% | -84% | 12 min |
| Bundesliga Basketball Game | ✘ | 89 | 0 | 11% | 6% | -100% | -81% | 13 min |
| LNB Elite Game | ✘ | 88 | 1 | 7% | 1% | +6% | -88% | 10 min |
| Korea K League Game | ✘ | 88 | 1 | 14% | 6% | +6% | -76% | 9 min |
| Hungarian NB I Game | ✘ | 88 | 0 | 12% | 6% | -100% | -78% | 9 min |
| Spanish Liga F Game | ✘ | 86 | 0 | 13% | 7% | -100% | -78% | 14 min |
| Czech NBL Game | ✘ | 85 | 1 | 9% | 4% | +10% | -84% | 18 min |
| Finland Korisliiga Game | ✘ | 84 | 1 | 6% | 4% | +11% | -90% | 11 min |
| Taca de Portugal Game | ✘ | 84 | 0 | 17% | 6% | -100% | -71% | 16 min |
| Australian A League Game | ✘ | 84 | 1 | 13% | 5% | +11% | -77% | 10 min |
| Swiss Super League Game | ✘ | 83 | 1 | 8% | 4% | +12% | -85% | 8 min |
| Croatia HNL Game | ✘ | 82 | 1 | 10% | 4% | +14% | -83% | 16 min |
| Ligue Magnus Game | ✘ | 82 | 0 | 1% | 1% | -100% | -98% | 7 min |
| NWSL Game | ✔ | 81 | 0 | 6% | 1% | -100% | -89% | 7 min |
| Serie A Femminile Game | ✘ | 81 | 1 | 7% | 4% | +15% | -87% | 15 min |
| Italy Serie A Game | ✘ | 81 | 0 | 7% | 6% | -100% | -87% | 8 min |
| Czech National Football League Game | ✘ | 81 | 0 | 14% | 7% | -100% | -76% | 11 min |
| Australia NBL Game | ✘ | 80 | 0 | 6% | 4% | -100% | -89% | 12 min |
| Danish Superliga Game | ✘ | 77 | 0 | 8% | 5% | -100% | -86% | 13 min |
| Indian Super League Game | ✘ | 76 | 0 | 13% | 5% | -100% | -77% | 9 min |
| French Women's Première Ligue Game | ✘ | 74 | 0 | 9% | 7% | -100% | -84% | 15 min |
| Sweden SBL Game | ✘ | 72 | 0 | 8% | 6% | -100% | -86% | 13 min |
| Turkey BSL Game | ✘ | 72 | 0 | 6% | 3% | -100% | -90% | 13 min |
| FIFA Women's Game | ✘ | 72 | 1 | 12% | 7% | +30% | -78% | 43 min |
| Qatar Stars League | ✘ | 69 | 0 | 14% | 9% | -100% | -75% | 10 min |
| LNBP Basketball Game | ✘ | 68 | 0 | 10% | 3% | -100% | -82% | 12 min |
| Austrian Bundesliga Game | ✘ | 68 | 0 | 10% | 4% | -100% | -82% | 13 min |
| Polish Hockey Game | ✘ | 68 | 0 | 3% | 1% | -100% | -95% | 8 min |
| Venezuelan Winter League (LVBP) | ✘ | 68 | 1 | 3% | 1% | +37% | -95% | 50 min |
| Slovenian Prva Liga Game | ✘ | 67 | 0 | 9% | 1% | -100% | -84% | 12 min |
| UAE Pro League | ✘ | 67 | 0 | 6% | 4% | -100% | -90% | 14 min |
| Lithuania NKL Game | ✘ | 67 | 0 | 6% | 1% | -100% | -90% | 74 min |
| Champions League Women's Game | partly | 66 | 1 | 20% | 9% | +41% | -66% | 36 min |
| Venezuela Liga FUTVE game | ✘ | 64 | 0 | 19% | 11% | -100% | -68% | 8 min |
| German Women's Bundesliga Game | ✘ | 64 | 0 | 12% | 6% | -100% | -78% | 24 min |
| BNXT League Game | ✘ | 63 | 0 | 8% | 2% | -100% | -86% | 11 min |
| Austria BSL Game | ✘ | 62 | 0 | 5% | 3% | -100% | -92% | 10 min |
| Chinese Super League Game | ✘ | 62 | 1 | 11% | 6% | +51% | -80% | 19 min |
| Russia VTB United Game | ✘ | 61 | 0 | 8% | 3% | -100% | -86% | 17 min |
| FIBA Champions League Game | ✘ | 60 | 0 | 7% | 5% | -100% | -88% | 10 min |
| Liga Portugal 2 Game | ✘ | 60 | 0 | 13% | 8% | -100% | -77% | 8 min |
| Slovakia SBL Game | ✘ | 59 | 0 | 2% | 0% | -100% | -97% | 13 min |
| England Super League Basketball Game | ✘ | 58 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Eredivisie Vrouwen Game | ✘ | 58 | 0 | 5% | 3% | -100% | -91% | 9 min |
| Women's ODI Cricket Match | ✘ | 57 | 0 | 12% | 4% | -100% | -79% | 49 min |
| KBO Game | ✘ | 57 | 0 | 11% | 5% | -100% | -82% | 6 min |
| Malaysia Super League Game | ✘ | 56 | 0 | 11% | 5% | -100% | -81% | 9 min |
| South African Premiership Game | ✘ | 56 | 0 | 0% | 0% | -100% | -100% | 7 min |
| EFL Trophy Game | ✘ | 55 | 0 | 13% | 5% | -100% | -78% | 43 min |
| KNVB Cup Game | ✘ | 55 | 0 | 18% | 13% | -100% | -68% | 15 min |
| LKL Lithuania Game | ✘ | 54 | 0 | 2% | 0% | -100% | -97% | 11 min |
| Dominican Winter League (LIDOM) | ✘ | 54 | 0 | 0% | 0% | -100% | -100% | 47 min |
| Belgium Challenger Pro League Game | ✘ | 54 | 2 | 15% | 6% | +246% | -74% | 12 min |
| Slovakia Niké liga Game | ✘ | 51 | 0 | 8% | 4% | -100% | -86% | 15 min |
| Rugby French 14 Match | ✘ | 50 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Scottish Championship Game | ✘ | 50 | 0 | 6% | 4% | -100% | -90% | 14 min |
| Puerto Rican Winter League (LBPRC) | ✘ | 48 | 2 | 4% | 4% | +289% | -93% | 48 min |
| Croatia Premijer Liga Game | ✘ | 47 | 0 | 2% | 0% | -100% | -96% | 8 min |
| Call of Duty Games | ✘ | 46 | 0 | 0% | 0% | -100% | -100% | 35 min |
| Latvian Virsliga Game | ✘ | 45 | 0 | 16% | 7% | -100% | -73% | 22 min |
| Australia A League Women Game | ✘ | 42 | 1 | 10% | 5% | +122% | -83% | 6 min |
| China CBA (W) Game | ✘ | 42 | 0 | 12% | 2% | -100% | -79% | 15 min |
| Slovenia 1. SKL Game | ✘ | 41 | 0 | 5% | 5% | -100% | -92% | 15 min |
| Israel Super League Game | ✘ | 41 | 0 | 10% | 10% | -100% | -83% | 5 min |
| Canadian Premier League | ✘ | 40 | 1 | 15% | 12% | +133% | -74% | 17 min |
| Faroe Islands Premier League Game | ✘ | 40 | 0 | 2% | 0% | -100% | -96% | 31 min |
| Men's Iceland Basketball Premier League Game | ✘ | 40 | 1 | 15% | 8% | +133% | -74% | 9 min |
| Turkey TBL Game | ✘ | 40 | 0 | 10% | 5% | -100% | -83% | 12 min |
| Poland PLK Game | ✘ | 39 | 0 | 13% | 3% | -100% | -78% | 14 min |
| FA Cup Game | ✘ | 38 | 0 | 18% | 11% | -100% | -68% | 34 min |
| Singapore Premier League Game | ✘ | 37 | 0 | 11% | 3% | -100% | -81% | 20 min |
| GBL Basketball Game | ✘ | 37 | 0 | 5% | 0% | -100% | -91% | 13 min |
| Japan NPB Game | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 2 min |
| NBL Australia (W) Game | ✘ | 34 | 0 | 6% | 3% | -100% | -90% | 17 min |
| Latvian-Estonian Basketball League Game | ✘ | 33 | 0 | 6% | 3% | -100% | -89% | 10 min |
| EuroLeague (W) Game | ✘ | 32 | 0 | 6% | 0% | -100% | -89% | 24 min |
| DFB Pokal Game | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 18 min |
| Portugal LPB Game | ✘ | 31 | 0 | 10% | 3% | -100% | -83% | 23 min |
| Ukrainian Premier League Game | ✘ | 31 | 0 | 3% | 0% | -100% | -94% | 14 min |
| EuroBasket (W) Game | ✘ | 31 | 0 | 10% | 0% | -100% | -83% | 11 min |
| T10 Match | ✘ | 31 | 0 | 10% | 6% | -100% | -83% | 11 min |
| Slovakian Cup Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 16 min |
| Israel National League Game | ✘ | 30 | 1 | 13% | 3% | +211% | -77% | 27 min |
| Colombian Winter League (LPB) | ✘ | 30 | 0 | 0% | 0% | -100% | -100% | 23 min |
| Australian Baseball League (ABL) | ✘ | 30 | 0 | 0% | 0% | -100% | -100% | 10 min |
| Bulgaria First League Game | ✘ | 28 | 0 | 14% | 11% | -100% | -75% | 10 min |
| RAF Match Result | ✘ | 28 | 0 | 11% | 7% | -100% | -81% | 712 min |
| Morocco Botola Pro Game | ✘ | 26 | 0 | 8% | 0% | -100% | -87% | 35 min |
| Women's Bundesliga Basketball Game | ✘ | 25 | 0 | 4% | 4% | -100% | -93% | 9 min |
| Korea KBL (W) Game | ✘ | 25 | 0 | 8% | 4% | -100% | -86% | 12 min |
| Scottish Women Premier League Game | ✘ | 24 | 0 | 12% | 0% | -100% | -78% | 9 min |
| United Rugby Championship Match | ✘ | 23 | 0 | 0% | 0% | -100% | -100% | 12 min |
| Philippines PBA Game | ✘ | 23 | 0 | 4% | 0% | -100% | -92% | 11 min |
| Ukraine SuperLeague Game | ✘ | 23 | 0 | 9% | 0% | -100% | -85% | 14 min |
| Romania Division A Game | ✘ | 23 | 0 | 4% | 4% | -100% | -92% | 13 min |
| Professional Baseball Game | partly | 22 | 0 | 14% | 9% | -100% | -76% | 2 min |
| Greek Cup Game | ✘ | 22 | 0 | 14% | 5% | -100% | -76% | 12 min |
| EFL Cup Game | ✘ | 22 | 0 | 18% | 0% | -100% | -68% | 17 min |
| USL Super League Women Game | ✘ | 22 | 0 | 9% | 5% | -100% | -84% | 8 min |
| AFC Champions League Two Game | ✘ | 22 | 0 | 14% | 5% | -100% | -76% | 14 min |
| FIBA Game | ✘ | 22 | 0 | 14% | 9% | -100% | -76% | 16 min |
| Finnish Ykkosliiga Game | ✘ | 21 | 1 | 10% | 5% | +344% | -83% | 6 min |
| Colombia LBP Basketball Game | ✘ | 21 | 0 | 0% | 0% | -100% | -100% | 15 min |
| Serbia KLS Game | ✘ | 21 | 0 | 5% | 5% | -100% | -92% | 7 min |
| Uruguay LUB Basketball Game | ✘ | 21 | 0 | 19% | 5% | -100% | -67% | 12 min |
| CFL Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 8 min |
| WTA Challenger Singles Match | ✘ | 19 | 0 | 16% | 11% | -100% | -73% | 10 min |
| Women's Pro Basketball Game | ✔ | 18 | 0 | 22% | 6% | -100% | -61% | 6 min |
| Powerslap Match Winner | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 6 min |
| England Women League Cup Game | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 60 min |
| Italy Serie A (W) Game | ✘ | 18 | 0 | 6% | 0% | -100% | -90% | 12 min |
| France Top 14 Rugby Match | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 25 min |
| Bare Knuckle Fight Match | ✘ | 17 | 0 | 12% | 0% | -100% | -80% | 23 min |
| Brasileiro Serie C Game | ✘ | 16 | 0 | 19% | 12% | -100% | -68% | 5 min |
| PREM Rugby Match | ✘ | 16 | 0 | 0% | 0% | -100% | -100% | 16 min |
| Coppa Italia Lega Pro Game | ✘ | 16 | 0 | 6% | 6% | -100% | -89% | 9 min |
| France National Division 1 Game | ✘ | 16 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Hungary NB I. A Game | ✘ | 15 | 1 | 20% | 13% | +522% | -65% | 10 min |
| Bosnia Division I Game | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 24 min |
| National Lacrosse League Game | ✘ | 13 | 0 | 0% | 0% | -100% | -100% | 115 min |
| Champions League Hockey | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Denmark Basketligaen Game | ✘ | 12 | 0 | 8% | 0% | -100% | -86% | 22 min |
| FIDE World Chess Championship Match | ✘ | 12 | 0 | 8% | 0% | -100% | -86% | 100 min |
| Bulgaria NBL Game | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Womens TGL Match | ✘ | 11 | 0 | 9% | 0% | -100% | -84% | 51 min |
| WTA Singles Match | ✘ | 11 | 0 | 18% | 9% | -100% | -68% | 6 min |
| CONMEBOL Sudamericana Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 10 min |
| SAFF Championship Game | ✘ | 10 | 0 | 30% | 10% | -100% | -48% | 31 min |
| Liga MX Women Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 5 min |
| Slovenian Cup Game | ✘ | 10 | 0 | 10% | 10% | -100% | -83% | 20 min |
| Switzerland SBL Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 9 min |
| Rocket League Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 39 min |
| CONMEBOL Libertadores Game | ✘ | 9 | 0 | 33% | 0% | -100% | -42% | 11 min |
| Copa do Brasil Game | ✘ | 9 | 0 | 22% | 0% | -100% | -61% | 19 min |
| Europe Adriatic League 2 Game | ✘ | 8 | 0 | 12% | 12% | -100% | -78% | 24 min |
| Puerto Rico BSN (W) Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Padel Match | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Georgia Superleague Game | ✘ | 8 | 0 | 12% | 12% | -100% | -78% | 74 min |
| Hong Kong Premier League Game | ✘ | 8 | 0 | 12% | 12% | -100% | -78% | 10 min |
| Professional Football Game | ✔ | 6 | 0 | 17% | 0% | -100% | -71% | 6 min |
| Japan J League Cup Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Davis Cup Match | ✘ | 6 | 0 | 33% | 0% | -100% | -42% | 11 min |
| East Asia Super League Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 88 min |
| Men's Rugby Union Nations Championship Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Women's Global Lacrosse Games Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 78 min |
| Club Friendlies | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 17 min |
| State Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 137 min |
| Scottish Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Paraguay Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Serbian Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 12 min |
| Women's PPL Match | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 16 min |
| ATP Singles Match | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 4 min |
| FIFA Intercontinental Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 60 min |
| European North Basketball League Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 49 min |
| Men's Test Cricket Match | ✘ | 3 | 0 | 33% | 0% | -100% | -42% | 2766 min |
| Six Kings Slam Match | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 28 min |
| China NBL Game | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 116 min |
| USL Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 2 min |
| National League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 122 min |
| US Open Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Premier League Cup Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 17 min |
| UEFA Women Europa Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Argentina Super Cup Game | ✘ | 2 | 0 | 50% | 0% | -100% | -13% | 16 min |
| Argentina Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 24 min |
| USL League One Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 12 min |
| Peru League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 87 min |
| Sweden Superettan Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 121 min |
| Liga Sudamericana Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 6 min |
| FIVB Women's Club World Championship Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 34 min |
| LOVB Pro Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 12 min |
| Italy Super Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 4 min |
| TGL Golf Match | ✘ | 2 | 0 | 50% | 0% | -100% | -13% | 63 min |
| England Super League Rugby Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Rugby NRL Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Men's Global Lacrosse Games Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 208 min |
| European Professional Club Rugby Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 283 min |
| College Football Division III Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 98 min |
| College Football Division II Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 9 min |
| United Cup Tennis Match | ✘ | 1 | 0 | 100% | 100% | -100% | +73% | 4 min |

## By time left when it hit 1¢

| Time left in game | Bets | ≥2¢ | ≥5¢ | Won | Sell@2¢ return |
|---|---|---|---|---|---|
| Under 5 min | 2008 | 4% | 1% | 0% | -94% |
| 5–15 min | 1294 | 16% | 7% | 1% | -73% |
| 15–30 min | 895 | 24% | 12% | 1% | -58% |
| 30–60 min | 711 | 21% | 12% | 1% | -64% |
| Over 60 min | 744 | 22% | 10% | 0% | -62% |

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
| 01-01 17:09 | eBasketball Game | New York Knicks (Tatum) | ✘ | — | — | In play | — |
| 01-01 17:06 | eSoccer Game | Montpellier (July) | ✘ | — | — | In play | — |
| 01-01 17:06 | eSoccer Game | Nantes (Lucy) | ✘ | — | — | In play | — |
| 01-01 17:05 | eBasketball Game | Golden State Warriors (Dirk) | ✘ | — | — | In play | — |
| 01-01 17:05 | eSoccer Game | Sunderland (Rendeto) | ✘ | — | — | In play | — |
| 01-01 17:05 | Women's College Basketball Game | Purdue | ✔ | 9:22 - 1st · MICH 2 - PUR 0 | — | In play | — |
| 01-01 17:05 | eSoccer Game | Manchester City (Elastico) | ✘ | — | — | In play | — |
| 01-01 17:05 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 01-01 17:04 | EFL Championship Game | Tie | ✔ | 90'+12' · POR 1 - BIR 2 | 0¢ | ❌ Lost | -$0.15 |
| 01-01 17:04 | eSoccer Game | RC Lens (Nicol) | ✘ | — | — | In play | — |
| 01-01 17:03 | EFL League One Game | Blackpool | ✔ | 90'+4' · DON 2 - BLP 2 | 0¢ | ❌ Lost | -$0.15 |
| 01-01 17:03 | EFL League One Game | Doncaster | ✔ | 90'+4' · DON 2 - BLP 2 | 0¢ | ❌ Lost | -$0.15 |
| 01-01 17:03 | EFL Championship Game | Portsmouth | ✔ | 90'+10' · POR 1 - BIR 2 | 0¢ | ❌ Lost | -$0.15 |
| 01-01 17:03 | eFootball Game | Cincinnati (Knox) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 17:03 | eSoccer Game | Crystal Palace (Paolo) | ✘ | — | — | In play | — |
| 01-01 17:03 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 01-01 17:03 | England Super League Basketball Game | Liverpool | ✘ | — | — | In play | — |
| 01-01 13:31 | eSoccer Game | Nottingham Forest (NINJA) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:30 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:29 | eSoccer Game | Werder Bremen (Thomas) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:27 | eSoccer Game | Argentina (Moana) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:27 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:26 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:26 | eSoccer Game | FC Bayern (Nazario) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:25 | Chinese Basketball Association Game  | Sichuan Blue Whales | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:25 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:24 | eSoccer Game | United States (Rose) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:18 | Chinese Basketball Association Game  | Shanghai Sharks | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:18 | eBasketball Game | Dallas Mavericks (Melo) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 01-01 13:15 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [study/bets.csv](study/bets.csv) — one row per bet with every metric
- `study/ticks/` — every Kalshi trade from the first 1¢ trade to the end, per bet
- `study/candles/` — minute-by-minute bid / ask / volume, per bet
