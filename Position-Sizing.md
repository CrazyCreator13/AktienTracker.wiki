# Position Sizing

Berechnung optimaler Positionsgrößen mit mehreren Methoden, Stop-Loss-Vorschlägen und What-If-Szenarien. Premium-Feature.

Calculate optimal position sizes using multiple methods, with stop-loss suggestions and what-if scenarios. Premium feature.

---

## 🇩🇪 Übersicht

Das Position-Sizing-Tool hilft Ihnen, die optimale Anzahl von Anteilen für einen neuen Trade zu bestimmen. Es kombiniert drei wissenschaftliche Methoden und berücksichtigt Ihr individuelles Risikoprofil.

### Haupt-Ergebnisse

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Empfohlene Anteile** | Optimale Anzahl zu kaufender Anteile | Minimum von Kelly, Volatilität und MaxRisk | Stück (Integer) |
| **Empfohlener Betrag** | Gesamtkosten der Position | Empfohlene Anteile × Aktueller Preis | EUR |
| **Portfolio-Anteil** | Prozentsatz des Portfolios | (Empfohlener Betrag / Portfoliowert) × 100 | % |
| **Volatilität** | Annualisierte Volatilität des Assets | stdDev(3M tägliche Returns) × √252 × 100<br>Begrenzt auf 5-80% | % |
| **Portfolio-Korrelation** | Korrelation zum Gesamtportfolio | Pearson-Korrelation zwischen Asset-Returns und gewichteten Portfolio-Returns (Top 10 Assets, 3M) | Dezimal (-1 bis +1) |

---

## 🇩🇪 Risikoprofile

Wählen Sie ein Risikoprofil basierend auf Ihrer Risikobereitschaft:

| Profil | Risiko/Trade | Max Position | Kelly-Faktor | Beschreibung |
|--------|:------------:|:------------:|:------------:|--------------|
| **Konservativ** | 1% | 5% | 0.25 | Für risikoscheue Anleger. Minimale Exposition pro Trade. |
| **Moderat** | 2% | 10% | 0.50 | Ausgewogenes Risiko-Rendite-Verhältnis. Standardeinstellung. |
| **Aggressiv** | 3% | 15% | 0.75 | Für risikobereite Anleger mit langem Zeithorizont. |

**Parameter-Erklärung:**
- **Risiko/Trade:** Maximaler Prozentsatz des Portfolios, der bei einem Trade riskiert wird
- **Max Position:** Maximale Positionsgröße als Prozentsatz des Portfolios (Konzentrationslimit)
- **Kelly-Faktor:** Anpassungsfaktor für das Kelly-Kriterium (reduziert Überoptimismus)

---

## 🇩🇪 Methode 1: Kelly-Kriterium

Das Kelly-Kriterium ist eine mathematische Formel zur Bestimmung der optimalen Positionsgröße basierend auf historischer Win-Rate und Payoff-Ratio.

### Kennzahlen

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Kelly-Anteile** | Empfohlene Anteile nach Kelly | (Portfoliowert × Kelly-Fraktion) / Preis | Stück (Integer) |
| **Gewinnquote (p)** | Prozentsatz profitabler Trades | Profitable Trades / Gesamt Trades (aus Transaktionshistorie) | Dezimal |
| **Payoff Ratio (b)** | Durchschnittlicher Gewinn vs. Verlust | Ø Gewinn / Ø Verlust (aus Transaktionshistorie) | Dezimal |
| **Kelly-Fraktion (f*)** | Optimaler Portfolioanteil | (p × (b + 1) - 1) / b × Kelly-Faktor | Dezimal |

### Kelly-Formel

```
f* = [(p × (b + 1) - 1) / b] × Kelly-Faktor

wobei:
- p = Gewinnwahrscheinlichkeit (Win Rate)
- b = Payoff Ratio (Gewinn/Verlust-Verhältnis)
- Kelly-Faktor = 0.25 / 0.50 / 0.75 (je nach Risikoprofil)
```

### Fallback-Werte

Wenn **weniger als 5 Trades** in der Historie vorhanden sind:
- **p = 0.55** (leicht profitable Marktannahme)
- **b = 1.5** (Durchschnittlicher Gewinn ist 50% höher als durchschnittlicher Verlust)

### Begründung

Die Anzeige zeigt:
- **Mit Historie:** "Gewinnquote: 62%, Payoff: 1.8x (aus 23 Trades)"
- **Ohne Historie:** "Markt-Durchschnitt (zu wenig eigene Trades)"

---

## 🇩🇪 Methode 2: Volatilitätsbasiert

Diese Methode passt die Positionsgröße basierend auf der Volatilität des Assets an. Höhere Volatilität = kleinere Position.

### Kennzahlen

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Volatilitäts-Anteile** | Empfohlene Anteile basierend auf Volatilität | (Risikobudget × Portfoliowert) / (Volatilität_decimal × Preis) | Stück (Integer) |
| **Risikobudget** | Maximaler Risikobetrag pro Trade | **Konservativ:** 1% des Portfolios<br>**Moderat:** 2% des Portfolios<br>**Aggressiv:** 3% des Portfolios | EUR |
| **Volatilität (annualisiert)** | Standardabweichung der Returns | stdDev(tägliche Returns) × √252 × 100 | % |
| **Tägliche Volatilität** | Standardabweichung der täglichen Returns | stdDev(3-Monats-Returns) | Dezimal |

### Formel

```
Anteile = (Risikobudget × Portfoliowert) / (Volatilität × Preis)

Beispiel (Moderat-Profil):
- Portfoliowert: 50.000 EUR
- Risikobudget: 2% = 1.000 EUR
- Volatilität: 30% = 0.30
- Preis: 100 EUR

Anteile = 1.000 / (0.30 × 100) = 33 Stück
```

### Begründung

Anzeige: "2% Risiko bei 30% Volatilität"

---

## 🇩🇪 Methode 3: Max-Risiko (Konzentrationslimit)

Diese Methode begrenzt die maximale Positionsgröße als Prozentsatz des Portfolios, um Klumpenrisiko zu vermeiden.

### Kennzahlen

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **MaxRisk-Anteile** | Maximal erlaubte Anteile | (Portfoliowert × Max-Konzentration) / Preis | Stück (Integer) |
| **Max-Konzentration** | Maximaler Portfolioanteil pro Position | **Konservativ:** 5%<br>**Moderat:** 10%<br>**Aggressiv:** 15% | % |

### Formel

```
Anteile = (Portfoliowert × Max-Konzentration) / Preis

Beispiel (Moderat-Profil):
- Portfoliowert: 50.000 EUR
- Max-Konzentration: 10% = 0.10
- Preis: 100 EUR

Anteile = (50.000 × 0.10) / 100 = 50 Stück
```

### Begründung

Anzeige: "Max. 10% Konzentration pro Position"

---

## 🇩🇪 Stop-Loss Vorschläge

Das System berechnet drei verschiedene Stop-Loss-Levels basierend auf unterschiedlichen Methoden.

### 1. Volatilitätsbasierter Stop-Loss

Verwendet die tägliche Volatilität des Assets:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Stop-Preis** | Empfohlener Stop-Loss-Preis | Preis × (1 - Multiplikator × TagesVol) | EUR |
| **Distanz** | Prozentuale Distanz zum aktuellen Preis | ((Preis - Stop-Preis) / Preis) × 100 | % |
| **Multiplikator** | Abhängig vom Risikoprofil | **Konservativ:** 1.5<br>**Moderat:** 2.0<br>**Aggressiv:** 2.5 | - |

**Beispiel:**
- Preis: 100 EUR
- TagesVol: 2% = 0.02
- Multiplikator (Moderat): 2.0
- Stop-Preis = 100 × (1 - 2.0 × 0.02) = 96 EUR
- Distanz = 4%

### 2. ATR-basierter Stop-Loss

Verwendet den Average True Range (ATR) als Maß für Volatilität:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **ATR-Schätzung** | Geschätzter Average True Range | TagesVol × Preis × 1.5 | EUR |
| **Stop-Preis** | Empfohlener Stop-Loss-Preis | Preis - (Multiplikator × ATR) | EUR |
| **Multiplikator** | Abhängig vom Risikoprofil | **Konservativ:** 2.0<br>**Moderat:** 2.5<br>**Aggressiv:** 3.0 | - |

**Beispiel:**
- Preis: 100 EUR
- TagesVol: 2% = 0.02
- ATR = 0.02 × 100 × 1.5 = 3 EUR
- Multiplikator (Moderat): 2.5
- Stop-Preis = 100 - (2.5 × 3) = 92.50 EUR

### 3. Prozentbasierter Stop-Loss

Einfacher fester Prozentsatz unterhalb des Einstiegspreises:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Stop-Preis** | Empfohlener Stop-Loss-Preis | Preis × (1 - Prozent-Drop) | EUR |
| **Prozent-Drop** | Fester prozentualer Abstand | **Konservativ:** 5%<br>**Moderat:** 8%<br>**Aggressiv:** 12% | % |

**Beispiel (Moderat):**
- Preis: 100 EUR
- Prozent-Drop: 8%
- Stop-Preis = 100 × (1 - 0.08) = 92 EUR

---

## 🇩🇪 What-If Szenarien

Zeigt potenzielle Gewinne/Verluste bei verschiedenen Preisentwicklungen.

### Szenarien

| Szenario | Änderung | G/V Berechnung | Beispiel (100 Anteile à 50€) |
|----------|:--------:|----------------|------------------------------|
| **Sehr pessimistisch** | -20% | Positionswert × -0.20 | -1.000 EUR |
| **Pessimistisch** | -10% | Positionswert × -0.10 | -500 EUR |
| **Leicht negativ** | -5% | Positionswert × -0.05 | -250 EUR |
| **Optimistisch** | +10% | Positionswert × +0.10 | +500 EUR |
| **Sehr optimistisch** | +20% | Positionswert × +0.20 | +1.000 EUR |

### Anzeige

Jedes Szenario zeigt:
- **Änderung:** Prozentuale Preisänderung
- **G/V:** Gewinn oder Verlust in EUR (farbcodiert: rot/grün)
- **Neuer Portfoliowert:** Aktueller Portfoliowert + G/V

---

## 🇩🇪 Verteilungs-Charts (Dual Pie)

Zwei Tortendiagramme zeigen die aktuelle und optimale Portfolio-Verteilung.

### Aktuell (Current Distribution)

Zeigt die bestehende Portfolio-Verteilung nach gewählter Gruppierung:
- Asset (einzelne Assets)
- Sektor
- Branche
- Land
- Währung
- Asset-Typ

### Optimal (Score-Weighted Distribution)

Berechnet eine optimale Verteilung basierend auf einem Composite Score:

| Komponente | Gewichtung | Beschreibung |
|------------|:----------:|--------------|
| **Asset Quality** | 40% | Fundamentale Qualität des Assets |
| **Sharpe Ratio** | 30% | Risiko-adjustierte Rendite |
| **Momentum** | 20% | Kurstrend und Stärke |
| **Stability** | 10% | Stabilität der Returns |

### Composite Score Formel

```
Composite Score = (0.40 × Asset Quality Score) +
                  (0.30 × Sharpe Ratio Score) +
                  (0.20 × Momentum Score) +
                  (0.10 × Stability Score)
```

### Gewichtungs-Algorithmus

```
Raw Weight = (Score / 100)^Exponent × (1 / Volatilität)

wobei Exponent abhängig vom Risikoprofil:
- Konservativ: 0.5 (weniger aggressiv, mehr Gleichgewicht)
- Moderat: 1.0 (linear)
- Aggressiv: 2.0 (stark übergewichtet hohe Scores)
```

### Normalisierung

Alle Raw Weights werden auf 100% normalisiert:

```
Finales Gewicht = (Raw Weight / Summe aller Raw Weights) × 100
```

### Gruppierungsoptionen

| Option | Beschreibung |
|--------|--------------|
| **Asset** | Individuelle Asset-Verteilung |
| **Sektor** | Verteilung nach S&P-Sektoren |
| **Branche** | Detaillierte Branchenverteilung |
| **Land** | Geografische Verteilung nach Hauptsitz |
| **Währung** | Verteilung nach Handelswährung |
| **Asset-Typ** | Verteilung nach Aktie/ETF/Krypto |

---

## 🇩🇪 Warnungen

Das System zeigt automatisch Warnungen bei Risikofaktoren:

### Hohe Volatilität

**Schwellenwert:** Volatilität > 40%

**Warnung:** "Hohe Volatilität — kleinere Position empfohlen"

**Empfehlung:** Reduzieren Sie die Positionsgröße oder verwenden Sie engere Stop-Loss-Levels.

### Hohe Korrelation

**Schwellenwert:** Portfolio-Korrelation > 0.7

**Warnung:** "Hohe Korrelation zum Portfolio — Redundanzrisiko"

**Empfehlung:** Das Asset bewegt sich sehr ähnlich zu Ihrem bestehenden Portfolio. Überprüfen Sie, ob die Position zusätzliche Diversifikation bietet.

---

## 🇬🇧 Overview

The Position Sizing tool helps you determine the optimal number of shares for a new trade. It combines three scientific methods and considers your individual risk profile.

### Main Results

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Recommended Shares** | Optimal number of shares to buy | Minimum of Kelly, Volatility, and MaxRisk | Count (Integer) |
| **Recommended Amount** | Total cost of the position | Recommended Shares × Current Price | EUR |
| **Portfolio Percent** | Percentage of portfolio | (Recommended Amount / Portfolio Value) × 100 | % |
| **Volatility** | Annualized asset volatility | stdDev(3M daily returns) × √252 × 100<br>Clamped to 5-80% | % |
| **Portfolio Correlation** | Correlation to overall portfolio | Pearson correlation between asset returns and weighted portfolio returns (Top 10 assets, 3M) | Decimal (-1 to +1) |

---

## 🇬🇧 Risk Profiles

Choose a risk profile based on your risk tolerance:

| Profile | Risk/Trade | Max Position | Kelly Factor | Description |
|---------|:----------:|:------------:|:------------:|-------------|
| **Conservative** | 1% | 5% | 0.25 | For risk-averse investors. Minimal exposure per trade. |
| **Moderate** | 2% | 10% | 0.50 | Balanced risk-return ratio. Default setting. |
| **Aggressive** | 3% | 15% | 0.75 | For risk-tolerant investors with long time horizon. |

**Parameter Explanation:**
- **Risk/Trade:** Maximum percentage of portfolio risked in a single trade
- **Max Position:** Maximum position size as percentage of portfolio (concentration limit)
- **Kelly Factor:** Adjustment factor for Kelly Criterion (reduces over-optimism)

---

## 🇬🇧 Method 1: Kelly Criterion

The Kelly Criterion is a mathematical formula for determining optimal position size based on historical win rate and payoff ratio.

### Metrics

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Kelly Shares** | Recommended shares by Kelly | (Portfolio Value × Kelly Fraction) / Price | Count (Integer) |
| **Win Rate (p)** | Percentage of profitable trades | Profitable Trades / Total Trades (from transaction history) | Decimal |
| **Payoff Ratio (b)** | Average win vs. loss | Avg Win / Avg Loss (from transaction history) | Decimal |
| **Kelly Fraction (f*)** | Optimal portfolio fraction | (p × (b + 1) - 1) / b × Kelly Factor | Decimal |

### Kelly Formula

```
f* = [(p × (b + 1) - 1) / b] × Kelly Factor

where:
- p = Win probability (Win Rate)
- b = Payoff Ratio (Win/Loss ratio)
- Kelly Factor = 0.25 / 0.50 / 0.75 (depending on risk profile)
```

### Fallback Values

When **fewer than 5 trades** exist in history:
- **p = 0.55** (slightly profitable market assumption)
- **b = 1.5** (average win is 50% higher than average loss)

### Reasoning

Display shows:
- **With History:** "Win Rate: 62%, Payoff: 1.8x (from 23 trades)"
- **Without History:** "Market Average (insufficient trade history)"

---

## 🇬🇧 Method 2: Volatility-Based

This method adjusts position size based on asset volatility. Higher volatility = smaller position.

### Metrics

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Volatility Shares** | Recommended shares based on volatility | (Risk Budget × Portfolio Value) / (Volatility_decimal × Price) | Count (Integer) |
| **Risk Budget** | Maximum risk amount per trade | **Conservative:** 1% of portfolio<br>**Moderate:** 2% of portfolio<br>**Aggressive:** 3% of portfolio | EUR |
| **Volatility (annualized)** | Standard deviation of returns | stdDev(daily returns) × √252 × 100 | % |
| **Daily Volatility** | Standard deviation of daily returns | stdDev(3-month returns) | Decimal |

### Formula

```
Shares = (Risk Budget × Portfolio Value) / (Volatility × Price)

Example (Moderate Profile):
- Portfolio Value: 50,000 EUR
- Risk Budget: 2% = 1,000 EUR
- Volatility: 30% = 0.30
- Price: 100 EUR

Shares = 1,000 / (0.30 × 100) = 33 shares
```

### Reasoning

Display: "2% Risk at 30% Volatility"

---

## 🇬🇧 Method 3: Max-Risk (Concentration Limit)

This method limits maximum position size as a percentage of portfolio to avoid cluster risk.

### Metrics

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **MaxRisk Shares** | Maximum allowed shares | (Portfolio Value × Max Concentration) / Price | Count (Integer) |
| **Max Concentration** | Maximum portfolio fraction per position | **Conservative:** 5%<br>**Moderate:** 10%<br>**Aggressive:** 15% | % |

### Formula

```
Shares = (Portfolio Value × Max Concentration) / Price

Example (Moderate Profile):
- Portfolio Value: 50,000 EUR
- Max Concentration: 10% = 0.10
- Price: 100 EUR

Shares = (50,000 × 0.10) / 100 = 50 shares
```

### Reasoning

Display: "Max. 10% Concentration per Position"

---

## 🇬🇧 Stop-Loss Suggestions

The system calculates three different stop-loss levels based on different methods.

### 1. Volatility-Based Stop-Loss

Uses the asset's daily volatility:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Stop Price** | Recommended stop-loss price | Price × (1 - Multiplier × DailyVol) | EUR |
| **Distance** | Percentage distance to current price | ((Price - Stop Price) / Price) × 100 | % |
| **Multiplier** | Depends on risk profile | **Conservative:** 1.5<br>**Moderate:** 2.0<br>**Aggressive:** 2.5 | - |

**Example:**
- Price: 100 EUR
- DailyVol: 2% = 0.02
- Multiplier (Moderate): 2.0
- Stop Price = 100 × (1 - 2.0 × 0.02) = 96 EUR
- Distance = 4%

### 2. ATR-Based Stop-Loss

Uses Average True Range (ATR) as a measure of volatility:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **ATR Estimate** | Estimated Average True Range | DailyVol × Price × 1.5 | EUR |
| **Stop Price** | Recommended stop-loss price | Price - (Multiplier × ATR) | EUR |
| **Multiplier** | Depends on risk profile | **Conservative:** 2.0<br>**Moderate:** 2.5<br>**Aggressive:** 3.0 | - |

**Example:**
- Price: 100 EUR
- DailyVol: 2% = 0.02
- ATR = 0.02 × 100 × 1.5 = 3 EUR
- Multiplier (Moderate): 2.5
- Stop Price = 100 - (2.5 × 3) = 92.50 EUR

### 3. Percentage-Based Stop-Loss

Simple fixed percentage below entry price:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Stop Price** | Recommended stop-loss price | Price × (1 - Percent Drop) | EUR |
| **Percent Drop** | Fixed percentage distance | **Conservative:** 5%<br>**Moderate:** 8%<br>**Aggressive:** 12% | % |

**Example (Moderate):**
- Price: 100 EUR
- Percent Drop: 8%
- Stop Price = 100 × (1 - 0.08) = 92 EUR

---

## 🇬🇧 What-If Scenarios

Shows potential profits/losses at different price developments.

### Scenarios

| Scenario | Change | P&L Calculation | Example (100 shares @ 50€) |
|----------|:------:|-----------------|----------------------------|
| **Very Pessimistic** | -20% | Position Value × -0.20 | -1,000 EUR |
| **Pessimistic** | -10% | Position Value × -0.10 | -500 EUR |
| **Slightly Negative** | -5% | Position Value × -0.05 | -250 EUR |
| **Optimistic** | +10% | Position Value × +0.10 | +500 EUR |
| **Very Optimistic** | +20% | Position Value × +0.20 | +1,000 EUR |

### Display

Each scenario shows:
- **Change:** Percentage price change
- **P&L:** Profit or loss in EUR (color-coded: red/green)
- **New Portfolio Value:** Current Portfolio Value + P&L

---

## 🇬🇧 Distribution Charts (Dual Pie)

Two pie charts show current and optimal portfolio distribution.

### Current Distribution

Shows existing portfolio distribution by selected grouping:
- Asset (individual assets)
- Sector
- Industry
- Country
- Currency
- Asset Type

### Optimal (Score-Weighted Distribution)

Calculates an optimal distribution based on a Composite Score:

| Component | Weight | Description |
|-----------|:------:|-------------|
| **Asset Quality** | 40% | Fundamental quality of the asset |
| **Sharpe Ratio** | 30% | Risk-adjusted return |
| **Momentum** | 20% | Price trend and strength |
| **Stability** | 10% | Stability of returns |

### Composite Score Formula

```
Composite Score = (0.40 × Asset Quality Score) +
                  (0.30 × Sharpe Ratio Score) +
                  (0.20 × Momentum Score) +
                  (0.10 × Stability Score)
```

### Weighting Algorithm

```
Raw Weight = (Score / 100)^Exponent × (1 / Volatility)

where Exponent depends on risk profile:
- Conservative: 0.5 (less aggressive, more balance)
- Moderate: 1.0 (linear)
- Aggressive: 2.0 (strongly overweights high scores)
```

### Normalization

All Raw Weights are normalized to 100%:

```
Final Weight = (Raw Weight / Sum of all Raw Weights) × 100
```

### Grouping Options

| Option | Description |
|--------|-------------|
| **Asset** | Individual asset distribution |
| **Sector** | Distribution by S&P sectors |
| **Industry** | Detailed industry distribution |
| **Country** | Geographic distribution by headquarters |
| **Currency** | Distribution by trading currency |
| **Asset Type** | Distribution by Stock/ETF/Crypto |

---

## 🇬🇧 Warnings

The system automatically shows warnings for risk factors:

### High Volatility

**Threshold:** Volatility > 40%

**Warning:** "High volatility — smaller position recommended"

**Recommendation:** Reduce position size or use tighter stop-loss levels.

### High Correlation

**Threshold:** Portfolio Correlation > 0.7

**Warning:** "High correlation to portfolio — redundancy risk"

**Recommendation:** The asset moves very similarly to your existing portfolio. Review whether the position provides additional diversification.

---

*Dieses Feature ist Teil des Premium-Abonnements. / This feature is part of the Premium subscription.*
