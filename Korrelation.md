# Korrelation / Correlation

## Deutsch

### Was ist Korrelation?

Korrelation misst, wie stark sich zwei Wertpapiere gemeinsam bewegen. Wenn Apple und Microsoft fast immer gleichzeitig steigen und fallen, sind sie stark korreliert. Wenn Gold steigt, waehrend Aktien fallen, sind Gold und Aktien negativ korreliert.

**Warum ist das wichtig?** Wenn alle Ihre Aktien miteinander korreliert sind, bewegt sich Ihr gesamtes Portfolio in die gleiche Richtung. An einem schlechten Tag fallen dann ALLE Ihre Positionen gleichzeitig. Mit unkorrelierten Assets gleichen sich Verluste und Gewinne teilweise aus -- das ist der Kern der Diversifikation.

**Einfache Analogie:** Stellen Sie sich vor, Sie besitzen zwei Eisdielen. Eine am Strand (gut bei Sonne) und eine in den Bergen (gut bei Regen). Beide zusammen sorgen dafuer, dass Sie bei JEDEM Wetter Umsatz machen. Das ist negative Korrelation -- und genau das wollen Sie in Ihrem Portfolio.

### Die Korrelations-Skala

Der Korrelationskoeffizient (r) liegt zwischen -1 und +1:

| Wert | Bedeutung | Was heisst das fuer Ihr Portfolio? | Beispiel |
|------|-----------|-----------------------------------|----------|
| **+1,0** | Perfekt positiv korreliert | Die Assets bewegen sich IMMER in die gleiche Richtung. Keinen Diversifikationsnutzen. | Zwei ETFs auf den gleichen Index |
| **+0,7 bis +1,0** | Stark positiv korreliert | Die Assets bewegen sich fast immer zusammen. WARNUNG: Klumpenrisiko! | Apple und Microsoft (beide Tech-Giganten) |
| **+0,4 bis +0,7** | Moderat positiv korreliert | Die Assets bewegen sich oft zusammen, aber nicht immer. | Tech-Aktie und Industrie-Aktie |
| **-0,3 bis +0,3** | Schwach/keine Korrelation | Die Assets bewegen sich unabhaengig voneinander. IDEAL fuer Diversifikation! | US-Aktie und Goldminenaktie |
| **-0,7 bis -0,3** | Moderat negativ korreliert | Wenn eines steigt, faellt das andere oft. Guter Hedging-Effekt. | Aktien und Anleihen |
| **-1,0** | Perfekt negativ korreliert | Die Assets bewegen sich IMMER entgegengesetzt. Perfekter Hedge, aber selten in der Realitaet. | Theorie, kommt praktisch nicht vor |

### Portfolio-Korrelation

Am oberen Rand der Korrelations-Ansicht befindet sich eine Erklaerungskarte **"Was ist Korrelation?"**, die das Konzept kurz und verstaendlich zusammenfasst. Diese Erklaerungskarten sind in allen ProFeatures-Tabs verfuegbar und helfen besonders Einsteigern, die Analyse-Werkzeuge besser zu verstehen.

Die App berechnet die [[Berechnungsformeln|Pearson-Korrelation]] zwischen allen Ihren Assets auf Basis der **taeglichen Renditen** (nicht der Rohpreise -- siehe [[Berechnungsformeln]] fuer Details). Mindestens 20 gemeinsame Datenpunkte sind erforderlich.

**Zusammenfassung:**

| Kennzahl | Was bedeutet das? | Beispiel |
|----------|-------------------|----------|
| **Durchschnittliche Korrelation** | Der Mittelwert aller paarweisen Korrelationen. Je niedriger, desto besser diversifiziert. | 0,42 (moderater Zusammenhang) |
| **Hoechstes Paar** | Die zwei Assets, die am staerksten zusammen bewegen. | AAPL und MSFT: 0,85 (sehr hoch -- Klumpenrisiko!) |
| **[[Berechnungsformeln|Diversifikations-Score]]** | (1 - Durchschnittliche Korrelation) x 100. Je hoeher, desto besser. | 58/100 (akzeptable Diversifikation) |

**Warnsystem:** Die App warnt automatisch bei Asset-Paaren mit Korrelation ueber 0,7 und empfiehlt zu pruefen, ob beide Positionen noetig sind.

**Steuerung:** Zeitraum (1M, 3M, 6M, 1J) und maximale Anzahl Assets (10, 15, 20 nach Wert) einstellbar.

**Praxisbeispiel:** Maria hat 8 Assets im Portfolio. Die Korrelationsmatrix zeigt: Apple/Microsoft haben r = 0,85, Apple/NVIDIA r = 0,78, Microsoft/NVIDIA r = 0,80. Das bedeutet: Ihre drei groessten Positionen bewegen sich fast synchron. Wenn Tech-Aktien fallen, fallen ALLE drei gleichzeitig. Der Diversifikations-Score ist nur 35/100. Die App empfiehlt: "Pruefen Sie, ob Sie alle drei Tech-Positionen benoetigen. Erwaegen Sie, einen Teil in einen anderen Sektor umzuschichten (z.B. Gesundheit, Energie oder Gold)." Die [[Rebalancing-Attribution|Rebalancing]]-Funktion kann dabei helfen, Ihr Portfolio neu auszurichten.

### Sektor-Korrelation -- 11x11 Matrix

Zeigt die Korrelation zwischen den 11 S&P-Sektoren anhand repraesentativer ETFs:

| Sektor | ETF-Ticker |
|--------|-----------|
| Technologie | XLK |
| Finanzen | XLF |
| Gesundheit | XLV |
| Zyklischer Konsum | XLY |
| Basiskonsumgueter | XLP |
| Energie | XLE |
| Industrie | XLI |
| Grundstoffe | XLB |
| Immobilien | XLRE |
| Versorger | XLU |
| Kommunikation | XLC |

**Typische Muster:**
- **Defensive Sektoren** (Versorger, Basiskonsumgueter) sind oft schwach oder negativ korreliert mit zyklischen Sektoren -- ideal als Stabilisator im Portfolio
- **Zyklische Sektoren** (Technologie, Konsum, Finanzen) sind meist stark positiv korreliert -- im Aufschwung steigen alle, im Abschwung fallen alle
- **Energie** hat oft einzigartige Muster aufgrund von Rohstoffpreisen -- kann als Diversifizierer wirken

**Wie liest man die Matrix?** Die 11x11-Heatmap zeigt fuer jedes Sektorpaar die Korrelation als Farbe: Dunkelgruen = stark positiv korreliert, Weiss = keine Korrelation, Dunkelrot = stark negativ korreliert. Die Diagonale (Sektor mit sich selbst) ist immer +1,0.

### Historische Korrelation -- Rolling Window

Korrelationen sind nicht statisch -- sie aendern sich ueber die Zeit. In einer Krise koennen ploetzlich Assets korreliert sein, die normalerweise unabhaengig sind (das sogenannte "Korrelations-Clustering in Krisen"). Die historische Korrelation zeigt, wie sich die Beziehung zwischen zwei Assets ueber die Zeit entwickelt hat.

**Fenstergroessen:** 20, 30 oder 60 Handelstage mit einer Schrittweite von Fenster/5.

**Beispiel:** 30-Tage-Fenster mit 6-Tage-Schritten: Berechnung 1 nutzt Tag 1-30, Berechnung 2 nutzt Tag 7-36, Berechnung 3 nutzt Tag 13-42, usw. So entsteht eine Zeitreihe der Korrelation.

| Kennzahl | Was bedeutet das? | Beispiel |
|----------|-------------------|----------|
| **Durchschnitt** | Mittlere Korrelation ueber alle Fenster | 0,55 |
| **Min / Max** | Niedrigster und hoechster beobachteter Wert | Min: 0,12 / Max: 0,89 |
| **Stabilitaet** | Wie konstant die Korrelation bleibt (basierend auf Standardabweichung) | "Stabil" (Standardabweichung < 0,1), "Moderat" (0,1-0,2), "Instabil" (> 0,2) |

**Interpretation:**
- **Stabile hohe Korrelation (>0,7):** Dauerhaftes Redundanzrisiko -- die Assets bewegen sich zverlaessig zusammen. Erwaegen Sie, eine Position zu reduzieren.
- **Instabile Korrelation:** Die Beziehung ist unzuverlaessig -- manchmal bewegen sich die Assets zusammen, manchmal nicht. Weniger planbar.
- **Stabile niedrige Korrelation (<0,4):** Gute, zuverlaessige Diversifikation -- die Assets bewegen sich dauerhaft unabhaengig. Ideal!

---

## English

### What Is Correlation?

Correlation measures how strongly two securities move together. If Apple and Microsoft almost always rise and fall at the same time, they are strongly correlated. If gold rises while stocks fall, gold and stocks are negatively correlated.

**Why is this important?** If all your stocks are correlated with each other, your entire portfolio moves in the same direction. On a bad day, ALL your positions fall simultaneously. With uncorrelated assets, losses and gains partially offset each other -- this is the core of diversification.

**Simple analogy:** Imagine you own two ice cream shops. One at the beach (good in sunshine) and one in the mountains (good in rain). Together they ensure you have revenue in ANY weather. That is negative correlation -- and exactly what you want in your portfolio.

### The Correlation Scale

The correlation coefficient (r) ranges from -1 to +1:

| Value | Meaning | What does it mean for your portfolio? | Example |
|-------|---------|--------------------------------------|---------|
| **+1.0** | Perfectly positively correlated | Assets ALWAYS move in the same direction. No diversification benefit. | Two ETFs on the same index |
| **+0.7 to +1.0** | Strongly positively correlated | Assets almost always move together. WARNING: Cluster risk! | Apple and Microsoft (both tech giants) |
| **+0.4 to +0.7** | Moderately positively correlated | Assets often move together, but not always. | Tech stock and industrial stock |
| **-0.3 to +0.3** | Weak/no correlation | Assets move independently. IDEAL for diversification! | US stock and gold mining stock |
| **-0.7 to -0.3** | Moderately negatively correlated | When one rises, the other often falls. Good hedging effect. | Stocks and bonds |
| **-1.0** | Perfectly negatively correlated | Assets ALWAYS move oppositely. Perfect hedge, but rare in reality. | Theory, practically never occurs |

### Portfolio Correlation

At the top of the correlation view, there is an explanation card **"Was ist Korrelation?"** (What is Correlation?) that briefly and clearly summarizes the concept. These explanation cards are available across all ProFeatures tabs and are especially helpful for beginners to better understand the analysis tools.

The app calculates the [[Berechnungsformeln|Pearson correlation]] between all your assets based on **daily returns** (not raw prices -- see [[Berechnungsformeln|Calculation Formulas]] for details). At least 20 shared data points are required.

**Summary:**

| Metric | What does it mean? | Example |
|--------|-------------------|---------|
| **Average Correlation** | The mean of all pairwise correlations. Lower = better diversified. | 0.42 (moderate relationship) |
| **Highest Pair** | The two assets that move together most strongly. | AAPL and MSFT: 0.85 (very high -- cluster risk!) |
| **[[Berechnungsformeln|Diversification Score]]** | (1 - Average Correlation) x 100. Higher = better. | 58/100 (acceptable diversification) |

**Warning system:** The app automatically warns about asset pairs with correlation above 0.7 and recommends reviewing whether both positions are necessary.

**Controls:** Time period (1M, 3M, 6M, 1Y) and maximum number of assets (10, 15, 20 by value) are adjustable.

**Practical example:** Maria has 8 assets. The correlation matrix shows: Apple/Microsoft r = 0.85, Apple/NVIDIA r = 0.78, Microsoft/NVIDIA r = 0.80. Her three largest positions move almost in sync. If tech stocks fall, ALL three fall simultaneously. Diversification Score: only 35/100. The app recommends considering shifting some allocation to a different sector (e.g., healthcare, energy, or gold). The [[Rebalancing-Attribution|Rebalancing]] feature can help you realign your portfolio.

### Sector Correlation -- 11x11 Matrix

Shows the correlation between the 11 S&P sectors using representative ETFs (XLK, XLF, XLV, XLY, XLP, XLE, XLI, XLB, XLRE, XLU, XLC).

**How to read the matrix:** The 11x11 heatmap shows each sector pair's correlation as a color: dark green = strongly positively correlated, white = no correlation, dark red = strongly negatively correlated. The diagonal (sector with itself) is always +1.0.

**Typical patterns:**
- **Defensive sectors** (Utilities, Consumer Staples) are often weakly or negatively correlated with cyclical sectors -- ideal as a portfolio stabilizer
- **Cyclical sectors** (Technology, Consumer Discretionary, Financials) are usually strongly positively correlated -- in upswings they all rise, in downturns they all fall
- **Energy** often has unique patterns due to commodity prices -- can act as a diversifier

### Historical Correlation -- Rolling Window

Correlations are not static -- they change over time. In a crisis, assets that are normally independent can suddenly become correlated (so-called "correlation clustering in crises"). Historical correlation shows how the relationship between two assets has evolved over time.

**Window sizes:** 20, 30, or 60 trading days with step size = window/5.

**Example:** 30-day window with 6-day steps: Calculation 1 uses days 1-30, Calculation 2 uses days 7-36, Calculation 3 uses days 13-42, etc. This creates a time series of correlation.

| Metric | What does it mean? | Example |
|--------|-------------------|---------|
| **Average** | Mean correlation across all windows | 0.55 |
| **Min / Max** | Lowest and highest observed values | Min: 0.12 / Max: 0.89 |
| **Stability** | How constant the correlation remains (based on standard deviation) | "Stable" (std dev < 0.1), "Moderate" (0.1-0.2), "Unstable" (> 0.2) |

**Interpretation:**
- **Stable high correlation (>0.7):** Persistent redundancy risk -- the assets reliably move together. Consider reducing one position.
- **Unstable correlation:** The relationship is unreliable -- sometimes assets move together, sometimes not. Less predictable.
- **Stable low correlation (<0.4):** Good, reliable diversification -- the assets persistently move independently. Ideal!

---

*Dieses Feature ist Teil des Premium-Abonnements. / This feature is part of the Premium subscription.*
