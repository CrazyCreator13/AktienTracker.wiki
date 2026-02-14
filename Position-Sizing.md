# Position Sizing

## Deutsch

### Was ist Position Sizing?

Am oberen Rand der Position-Sizing-Ansicht befindet sich eine Erklaerungskarte **"Was ist Position-Sizing?"**, die das Konzept kurz und verstaendlich zusammenfasst. Diese Erklaerungskarten sind in allen ProFeatures-Tabs verfuegbar und helfen besonders Einsteigern, die Analyse-Werkzeuge besser zu verstehen.

Position Sizing beantwortet die Frage: **"Wie viele Aktien sollte ich kaufen?"** Viele Anleger kaufen "aus dem Bauch heraus" -- 10 Stueck hier, 50 Stueck dort. Professionelle Investoren berechnen die optimale Anzahl dagegen systematisch, basierend auf Risikotoleranz und Portfoliogroesse.

**Einfaches Beispiel:** Sie haben 50.000 EUR im Portfolio und moechten Apple-Aktien kaufen (Kurs: 185 EUR). Sollten Sie 5 Stueck (925 EUR = 1,9%) oder 50 Stueck (9.250 EUR = 18,5%) kaufen? Die Antwort haengt von Ihrem Risikoprofil, der Volatilitaet der Aktie und Ihrer bestehenden Portfolio-Zusammensetzung ab.

**Warum ist das wichtig?** Zu grosse Positionen koennen Ihr Portfolio bei einem Kurseinbruch ruinieren. Zu kleine Positionen bringen kaum spuerbaren Gewinn. Position Sizing findet den goldenen Mittelweg: gross genug fuer relevante Gewinne, klein genug fuer begrenzte Verluste.

### Risikoprofile

Waehlen Sie ein Profil basierend auf Ihrer Risikobereitschaft:

| Profil | Risiko pro Trade | Max. Positionsgroesse | Kelly-Faktor | Fuer wen? |
|--------|:----------------:|:---------------------:|:------------:|-----------|
| **Konservativ** | 1% des Portfolios | 5% des Portfolios | 0,25 | Sicherheitsorientierte Anleger, Anfaenger, Rentner |
| **Moderat** | 2% des Portfolios | 10% des Portfolios | 0,50 | Ausgewogene Anleger (Standard-Einstellung) |
| **Aggressiv** | 3% des Portfolios | 15% des Portfolios | 0,75 | Risikobereite Anleger mit langem Zeithorizont |

**Was bedeuten die Parameter?**
- **Risiko pro Trade:** Der maximale Betrag, den Sie mit EINEM Trade riskieren. Bei 50.000 EUR Portfolio und 2% Risiko riskieren Sie maximal 1.000 EUR pro Trade. Das heisst: Wenn die Aktie komplett einbricht, verlieren Sie hoechstens 1.000 EUR durch diesen einen Trade.
- **Max. Positionsgroesse:** Eine einzelne Position darf nicht groesser werden als dieser Prozentsatz. Verhindert Klumpenrisiko -- selbst wenn die Kelly-Formel mehr empfehlen wuerde.
- **Kelly-Faktor:** Reduziert die mathematisch optimale Groesse auf ein praxistaugliches Mass (weil die Kelly-Formel oft zu aggressiv ist und kleine Schaetzfehler grosse Auswirkungen haben).

### Die 3 Methoden

Die App berechnet drei verschiedene Positionsgroessen und empfiehlt dann das **Minimum** aller drei -- die sicherste Variante. So stellt sie sicher, dass keine einzelne Methode zu einer uebermaessig grossen Position fuehrt.

#### Methode 1: Kelly-Kriterium

**Was ist das?** Eine mathematische Formel aus der Spieltheorie (siehe [[Berechnungsformeln|Kelly-Kriterium]]), die die optimale "Wettgroesse" berechnet, basierend auf Ihren bisherigen Erfolgen.

Die App analysiert Ihre **Transaktionshistorie** und berechnet:
- **Gewinnquote (p):** Wie viel Prozent Ihrer bisherigen Trades waren profitabel? (z.B. 62% = 0,62)
- **Payoff Ratio (b):** Wie viel haben Sie im Schnitt bei Gewinntrades verdient im Verhaeltnis zu Verlusttrades? (z.B. 1,8 = Gewinne waren 80% groesser als Verluste)

**Formel:** f* = [(p x (b + 1) - 1) / b] x Kelly-Faktor

**Beispiel:** Gewinnquote 62%, Payoff 1,8x, Portfolio 50.000 EUR, Apple-Kurs 185 EUR, Moderat-Profil (Kelly-Faktor 0,50):
- f* = [(0,62 x 2,8 - 1) / 1,8] x 0,50 = [(1,736 - 1) / 1,8] x 0,50 = 0,204 x 0,50 = 0,102
- Empfohlene Anteile: (50.000 x 0,102) / 185 = **27 Stueck**

Falls Sie weniger als 5 Trades haben, nutzt die App konservative Marktwerte (p=0,55, b=1,5).

#### Methode 2: Volatilitaetsbasiert

**Was ist das?** Volatile (stark schwankende) Aktien bekommen eine kleinere Position als stabile Aktien (basierend auf der [[Berechnungsformeln|Volatilitaet]]). Logik: Bei einer Aktie, die taeglich 5% schwankt, brauchen Sie weniger Stueck als bei einer, die nur 1% schwankt -- weil das Verlustpotenzial pro Stueck hoeher ist.

**Formel:** Anteile = (Risikobudget x Portfoliowert) / (Volatilitaet x Preis)

**Beispiel (Moderat):** Portfolio 50.000 EUR, Risikobudget 2% = 1.000 EUR, Apple-Volatilitaet 25% (0,25), Kurs 185 EUR:
- Anteile = 1.000 / (0,25 x 185) = 1.000 / 46,25 = **21 Stueck**

**Vergleich:** Eine hochvolatile Aktie (z.B. Bitcoin-ETF mit 60% Volatilitaet) wuerde nur Anteile = 1.000 / (0,60 x 185) = 9 Stueck bekommen -- deutlich weniger, weil das Risiko pro Stueck hoeher ist.

#### Methode 3: Max-Risiko (Konzentrationslimit)

**Was ist das?** Eine einfache Obergrenze: Keine einzelne Position darf mehr als X% des Portfolios ausmachen. Das ist der "Sicherheitsgurt" -- egal was die anderen Methoden sagen.

**Beispiel (Moderat, Max 10%):** Portfolio 50.000 EUR, Apple-Kurs 185 EUR:
- Anteile = (50.000 x 0,10) / 185 = 5.000 / 185 = **27 Stueck**

#### Endergebnis

Die App nimmt das **Minimum** aller drei: min(27, 21, 27) = **21 Stueck** (3.885 EUR = 7,8% des Portfolios).

Warum das Minimum? Weil jede Methode ein anderes Risiko betrachtet. Kelly schaut auf Ihre Trade-Historie, Volatilitaet schaut auf die Aktien-Schwankung, Max-Risiko schaut auf die Konzentration. Das Minimum stellt sicher, dass KEINES dieser Risiken ueberschritten wird.

### Stop-Loss Vorschlaege

Ein Stop-Loss ist ein vorher festgelegter Kurs, bei dem Sie automatisch verkaufen, um Verluste zu begrenzen. Die App berechnet drei Varianten:

| Methode | Beschreibung | Beispiel (Apple 185 EUR, Moderat) |
|---------|-------------|-----------------------------------|
| **Volatilitaetsbasiert** | Basierend auf der taeglichen Volatilitaet der Aktie mit Multiplikator (1,5/2,0/2,5 je nach Profil) | Stop bei 177,60 EUR (-4,0%) |
| **ATR-basiert** | Basierend auf der geschaetzten Average True Range mit Multiplikator (2,0/2,5/3,0) | Stop bei 171,88 EUR (-7,1%) |
| **Prozentbasiert** | Fester Prozentsatz unter dem Einstieg (5%/8%/12% je nach Profil) | Stop bei 170,20 EUR (-8,0%) |

**Was bedeutet das?** Bei einem Stop-Loss von 177,60 EUR wuerden Sie Apple automatisch verkaufen, wenn der Kurs auf 177,60 EUR faellt. Ihr maximaler Verlust pro Aktie waere dann 7,40 EUR (185 - 177,60). Bei 21 Stueck waere der maximale Gesamtverlust: 21 x 7,40 = 155,40 EUR.

### What-If Szenarien

Zeigt potenzielle Gewinne/Verluste bei verschiedenen Kursentwicklungen (basierend auf der empfohlenen Position von 21 Stueck a 185 EUR = 3.885 EUR):

| Szenario | Kursaenderung | G/V |
|----------|:------------:|-----|
| Sehr pessimistisch | -20% | -777 EUR |
| Pessimistisch | -10% | -389 EUR |
| Leicht negativ | -5% | -194 EUR |
| Optimistisch | +10% | +389 EUR |
| Sehr optimistisch | +20% | +777 EUR |

So koennen Sie vor dem Kauf abschaetzen: "Kann ich mit einem Verlust von 777 EUR leben, falls Apple um 20% faellt?"

### Dual Pie Charts -- Aktuelle vs. Optimale Verteilung

Zwei Tortendiagramme zeigen nebeneinander:
- **Links (Aktuell):** Wie Ihr Portfolio derzeit verteilt ist
- **Rechts (Optimal):** Wie die optimale Verteilung basierend auf einem Composite Score aussehen wuerde

Der Composite Score besteht aus: [[Asset-Score-Ratings|Asset-Qualitaet]] (40%), [[Berechnungsformeln|Sharpe Ratio]] (30%), Momentum (20%) und Stabilitaet (10%). Assets mit hohem Score bekommen eine groessere optimale Gewichtung.

### Warnungen

Die App warnt automatisch bei zwei kritischen Situationen:
- **Hohe Volatilitaet (>40%):** "Kleinere Position empfohlen" -- die Aktie schwankt so stark, dass selbst eine kleine Position grosse Verluste verursachen kann. Besondere Vorsicht geboten.
- **Hohe [[Korrelation|Portfolio-Korrelation]] (>0,7):** "Redundanzrisiko" -- das neue Asset bewegt sich sehr aehnlich wie Ihr bestehendes Portfolio. Sie erhoehen damit das Klumpenrisiko, anstatt zu diversifizieren.

---

## English

### What Is Position Sizing?

At the top of the Position Sizing view, there is an explanation card **"Was ist Position-Sizing?"** (What is Position Sizing?) that briefly and clearly summarizes the concept. These explanation cards are available across all ProFeatures tabs and are especially helpful for beginners to better understand the analysis tools.

Position Sizing answers the question: **"How many shares should I buy?"** Many investors buy "by gut feeling" -- 10 here, 50 there. Professional investors calculate the optimal number systematically, based on risk tolerance and portfolio size.

**Simple example:** You have 50,000 EUR in your portfolio and want to buy Apple shares (price: 185 EUR). Should you buy 5 shares (925 EUR = 1.9%) or 50 shares (9,250 EUR = 18.5%)? The answer depends on your risk profile, the stock's volatility, and your existing portfolio composition.

**Why does this matter?** Positions that are too large can ruin your portfolio if the stock crashes. Positions that are too small barely produce noticeable gains. Position Sizing finds the golden middle: large enough for meaningful gains, small enough for limited losses.

The tool combines three scientific methods and recommends the **minimum** of all three -- the safest option. This ensures no single method leads to an excessively large position.

### Risk Profiles

Choose a profile based on your risk appetite:

| Profile | Risk/Trade | Max Position | Kelly Factor | For whom? |
|---------|:----------:|:------------:|:------------:|-----------|
| **Conservative** | 1% | 5% | 0.25 | Safety-oriented investors, beginners, retirees |
| **Moderate** | 2% | 10% | 0.50 | Balanced investors (default) |
| **Aggressive** | 3% | 15% | 0.75 | Risk-tolerant investors with long time horizon |

**What do the parameters mean?**
- **Risk per Trade:** The maximum amount you risk on ONE trade. With a 50,000 EUR portfolio and 2% risk, you risk at most 1,000 EUR per trade.
- **Max Position Size:** No single position may exceed this percentage. Prevents cluster risk -- even if the Kelly formula recommends more.
- **Kelly Factor:** Reduces the mathematically optimal size to a practical level (because the Kelly formula is often too aggressive and small estimation errors have large consequences).

### The 3 Methods

#### Method 1: Kelly Criterion

**What is it?** A mathematical formula from game theory (see [[Berechnungsformeln|Kelly Criterion]]) that calculates the optimal "bet size" based on your past trading success.

The app analyzes your **transaction history** and calculates:
- **Win Rate (p):** What percentage of your past trades were profitable? (e.g., 62% = 0.62)
- **Payoff Ratio (b):** How much did you earn on average in winning trades relative to losing trades? (e.g., 1.8 = wins were 80% larger than losses)

**Formula:** f* = [(p x (b+1) - 1) / b] x Kelly Factor

**Example:** Win rate 62%, Payoff 1.8x, Portfolio 50,000 EUR, Apple price 185 EUR, Moderate profile (Kelly Factor 0.50):
- f* = [(0.62 x 2.8 - 1) / 1.8] x 0.50 = 0.204 x 0.50 = 0.102
- Recommended shares: (50,000 x 0.102) / 185 = **27 shares**

Falls back to market averages (p=0.55, b=1.5) if fewer than 5 trades exist.

#### Method 2: Volatility-Based

**What is it?** Volatile (highly fluctuating) stocks get a smaller position than stable stocks (based on [[Berechnungsformeln|volatility]]). Logic: a stock swinging 5% daily needs fewer shares than one swinging only 1% -- because the loss potential per share is higher.

**Formula:** Shares = (Risk Budget x Portfolio Value) / (Volatility x Price)

**Example (Moderate):** Portfolio 50,000 EUR, Risk budget 2% = 1,000 EUR, Apple volatility 25%, Price 185 EUR:
- Shares = 1,000 / (0.25 x 185) = 1,000 / 46.25 = **21 shares**

**Comparison:** A highly volatile stock (e.g., Bitcoin ETF with 60% volatility) would only get: Shares = 1,000 / (0.60 x 185) = 9 shares -- significantly fewer because the risk per share is higher.

#### Method 3: Max-Risk (Concentration Limit)

**What is it?** A simple cap: no single position may exceed X% of the portfolio. This is the "seatbelt" -- regardless of what other methods suggest.

**Example (Moderate, Max 10%):** Portfolio 50,000 EUR, Apple price 185 EUR:
- Shares = (50,000 x 0.10) / 185 = 5,000 / 185 = **27 shares**

#### Final Result

The app takes the **minimum** of all three: min(27, 21, 27) = **21 shares** (3,885 EUR = 7.8% of portfolio).

Why the minimum? Because each method examines a different risk dimension. Kelly looks at your trade history, Volatility looks at the stock's fluctuation, Max-Risk looks at concentration. The minimum ensures NONE of these risks is exceeded.

### Stop-Loss Suggestions

A stop-loss is a predetermined price at which you automatically sell to limit losses. The app calculates three variants:

| Method | Description | Example (Apple 185 EUR, Moderate) |
|--------|------------|-----------------------------------|
| **Volatility-based** | Based on daily volatility with multiplier (1.5/2.0/2.5 depending on profile) | Stop at 177.60 EUR (-4.0%) |
| **ATR-based** | Based on estimated Average True Range with multiplier (2.0/2.5/3.0) | Stop at 171.88 EUR (-7.1%) |
| **Percentage-based** | Fixed percentage below entry (5%/8%/12% depending on profile) | Stop at 170.20 EUR (-8.0%) |

**What does this mean?** With a stop-loss at 177.60 EUR, you would automatically sell Apple if the price drops to 177.60 EUR. Your maximum loss per share would be 7.40 EUR (185 - 177.60). For 21 shares, the maximum total loss: 21 x 7.40 = 155.40 EUR.

### What-If Scenarios

Shows potential profits/losses at various price changes (based on the recommended 21 shares at 185 EUR = 3,885 EUR):

| Scenario | Price Change | P&L |
|----------|:----------:|-----|
| Very pessimistic | -20% | -777 EUR |
| Pessimistic | -10% | -389 EUR |
| Slightly negative | -5% | -194 EUR |
| Optimistic | +10% | +389 EUR |
| Very optimistic | +20% | +777 EUR |

This lets you assess before buying: "Can I live with a 777 EUR loss if Apple drops 20%?"

### Dual Pie Charts

Current vs. optimal portfolio distribution based on a composite score ([[Asset-Score-Ratings|Asset Quality]] 40%, [[Berechnungsformeln|Sharpe Ratio]] 30%, Momentum 20%, Stability 10%). Assets with higher scores get larger optimal allocations.

### Warnings

Automatic warnings for two critical situations:
- **High Volatility (>40%):** "Smaller position recommended" -- the stock fluctuates so much that even a small position can cause large losses
- **High [[Korrelation|Portfolio Correlation]] (>0.7):** "Redundancy risk" -- the new asset moves very similarly to your existing portfolio, increasing cluster risk instead of diversifying

---

*Dieses Feature ist Teil des Premium-Abonnements. / This feature is part of the Premium subscription.*
