# Korrelation / Correlation

Portfolio-Korrelationsanalyse, Sektor-Korrelation und historische Rolling-Korrelation. Premium-Features.

Portfolio correlation analysis, sector correlation, and historical rolling correlation. Premium features.

---

## 🇩🇪 Portfolio-Korrelation

### Übersicht

Die Portfolio-Korrelationsanalyse zeigt, wie stark Ihre Assets miteinander korreliert sind. Eine niedrige durchschnittliche Korrelation bedeutet bessere Diversifikation und geringeres Klumpenrisiko.

### Zusammenfassung

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Ø-Korrelation** | Durchschnitt aller paarweisen Pearson-Korrelationen | Mittelwert aller Korrelationskoeffizienten | Dezimal (-1 bis +1) |
| **Höchstes Paar** | Asset-Paar mit der stärksten positiven Korrelation | Anzeige: "SYMBOL1 ↔ SYMBOL2" | Dezimal |
| **Diversifikations-Score** | Wie gut das Portfolio diversifiziert ist | (1 - Ø-Korrelation) × 100, begrenzt auf 0-100 | X/100 |

**Mindestanforderung:** 20 gemeinsame Datenpunkte für eine gültige Korrelationsberechnung

### Korrelationsmatrix

Die Matrix zeigt alle paarweisen Korrelationen zwischen Assets:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Zellenwert** | Pearson-Korrelationskoeffizient | r = Σ[(x-μx)(y-μy)] / √[Σ(x-μx)² × Σ(y-μy)²]<br>Berechnet auf täglichen Returns (nicht Rohpreisen) | Dezimal (±0.XXX) |
| **Geteilte Tage** | Anzahl der Tage mit Daten für beide Assets | Count(gemeinsame Datenpunkte) | Stück |
| **Richtung** | Bewegungsrichtung der Assets | **Gleichlaufend** (positiv): Assets bewegen sich zusammen<br>**Gegenläufig** (negativ): Assets bewegen sich entgegengesetzt | Text |
| **Stärke** | Stärke der Korrelation | **Gering** (<0.4): Gute Diversifikation<br>**Mittel** (0.4-0.7): Moderate Korrelation<br>**Hoch** (>0.7): Klumpenrisiko | Text |

### Pearson-Korrelation: Detaillierte Formel

Die Korrelation wird auf **täglichen Returns** berechnet, nicht auf Rohpreisen:

```
Return_i = (Preis_i - Preis_(i-1)) / Preis_(i-1)

r = Σ[(Return_x - μ_x)(Return_y - μ_y)] / √[Σ(Return_x - μ_x)² × Σ(Return_y - μ_y)²]

wobei:
- Return_x, Return_y = tägliche Returns der Assets X und Y
- μ_x, μ_y = Durchschnittliche Returns
- r = Korrelationskoeffizient (-1 bis +1)
```

### Hohe Korrelationen (Warnungen)

Das System zeigt automatisch alle Asset-Paare mit Korrelation > 0.7:

- **Warnung:** Klumpenrisiko durch hohe Korrelation
- **Anzeige:** SYMBOL1 ↔ SYMBOL2 + Korrelationswert + geteilte Tage
- **Empfehlung:** Überprüfen Sie, ob beide Positionen notwendig sind

### Steuerung

| Option | Werte | Beschreibung |
|--------|-------|--------------|
| **Zeitraum** | 1M, 3M, 6M, 1J | Zeitraum für historische Daten |
| **Max Assets** | 10, 15, 20 | Anzahl der Top-Assets nach Wert |

---

## 🇬🇧 Portfolio Correlation

### Overview

The portfolio correlation analysis shows how strongly your assets are correlated with each other. A low average correlation means better diversification and lower cluster risk.

### Summary

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Avg. Correlation** | Average of all pairwise Pearson correlations | Mean of all correlation coefficients | Decimal (-1 to +1) |
| **Highest Pair** | Asset pair with the strongest positive correlation | Display: "SYMBOL1 ↔ SYMBOL2" | Decimal |
| **Diversification Score** | How well the portfolio is diversified | (1 - Avg. Correlation) × 100, clamped to 0-100 | X/100 |

**Minimum Requirement:** 20 shared data points for a valid correlation calculation

### Correlation Matrix

The matrix shows all pairwise correlations between assets:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Cell Value** | Pearson correlation coefficient | r = Σ[(x-μx)(y-μy)] / √[Σ(x-μx)² × Σ(y-μy)²]<br>Calculated on daily returns (not raw prices) | Decimal (±0.XXX) |
| **Shared Days** | Number of dates with data for both assets | Count(shared data points) | Count |
| **Direction** | Movement direction of assets | **Positive**: Assets move together<br>**Negative**: Assets move opposite | Text |
| **Strength** | Strength of correlation | **Low** (<0.4): Good diversification<br>**Medium** (0.4-0.7): Moderate correlation<br>**High** (>0.7): Cluster risk | Text |

### Pearson Correlation: Detailed Formula

Correlation is calculated on **daily returns**, not raw prices:

```
Return_i = (Price_i - Price_(i-1)) / Price_(i-1)

r = Σ[(Return_x - μ_x)(Return_y - μ_y)] / √[Σ(Return_x - μ_x)² × Σ(Return_y - μ_y)²]

where:
- Return_x, Return_y = daily returns of assets X and Y
- μ_x, μ_y = average returns
- r = correlation coefficient (-1 to +1)
```

### High Correlations (Warnings)

The system automatically shows all asset pairs with correlation > 0.7:

- **Warning:** Cluster risk due to high correlation
- **Display:** SYMBOL1 ↔ SYMBOL2 + correlation value + shared days
- **Recommendation:** Review whether both positions are necessary

### Controls

| Option | Values | Description |
|--------|--------|-------------|
| **Time Range** | 1M, 3M, 6M, 1J | Period for historical data |
| **Max Assets** | 10, 15, 20 | Number of top assets by value |

---

## 🇩🇪 Sektor-Korrelation

### Übersicht

Analysiert die Korrelation zwischen verschiedenen Marktsektoren anhand von 11 repräsentativen ETFs. Hilft beim Verständnis von sektorübergreifenden Abhängigkeiten.

### 11 Sektor-ETFs

| Sektor | ETF | Ticker |
|--------|-----|--------|
| **Technologie** | Technology Select Sector SPDR | XLK |
| **Finanzen** | Financial Select Sector SPDR | XLF |
| **Gesundheit** | Health Care Select Sector SPDR | XLV |
| **Zyklischer Konsum** | Consumer Discretionary Select Sector SPDR | XLY |
| **Basiskonsumgüter** | Consumer Staples Select Sector SPDR | XLP |
| **Energie** | Energy Select Sector SPDR | XLE |
| **Industrie** | Industrial Select Sector SPDR | XLI |
| **Grundstoffe** | Materials Select Sector SPDR | XLB |
| **Immobilien** | Real Estate Select Sector SPDR | XLRE |
| **Versorger** | Utilities Select Sector SPDR | XLU |
| **Kommunikation** | Communication Services Select Sector SPDR | XLC |

### 11×11 Korrelationsmatrix

Die Matrix zeigt die Pearson-Korrelationen zwischen allen Sektorpaaren basierend auf täglichen ETF-Returns.

### Zusammenfassung

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Ø Sektor-Korrelation** | Durchschnitt aller Sektor-Paar-Korrelationen | Mittelwert der Matrix (ohne Diagonale) | Dezimal |
| **Höchstes Paar** | Am stärksten korreliertes Sektorpaar | Max(Korrelationsmatrix) | Dezimal |
| **Niedrigstes Paar** | Am schwächsten korreliertes Sektorpaar (beste Diversifikation) | Min(Korrelationsmatrix) | Dezimal |

### Interpretation

- **Defensive Sektoren** (Versorger, Basiskonsumgüter): Oft negativ oder schwach korreliert mit zyklischen Sektoren
- **Zyklische Sektoren** (Technologie, Zyklischer Konsum): Meist stark positiv korreliert untereinander
- **Energie:** Oft einzigartige Korrelationsmuster aufgrund von Rohstoffpreisen

---

## 🇬🇧 Sector Correlation

### Overview

Analyzes the correlation between different market sectors using 11 representative ETFs. Helps understand cross-sector dependencies.

### 11 Sector ETFs

| Sector | ETF | Ticker |
|--------|-----|--------|
| **Technology** | Technology Select Sector SPDR | XLK |
| **Financials** | Financial Select Sector SPDR | XLF |
| **Healthcare** | Health Care Select Sector SPDR | XLV |
| **Consumer Discretionary** | Consumer Discretionary Select Sector SPDR | XLY |
| **Consumer Staples** | Consumer Staples Select Sector SPDR | XLP |
| **Energy** | Energy Select Sector SPDR | XLE |
| **Industrials** | Industrial Select Sector SPDR | XLI |
| **Materials** | Materials Select Sector SPDR | XLB |
| **Real Estate** | Real Estate Select Sector SPDR | XLRE |
| **Utilities** | Utilities Select Sector SPDR | XLU |
| **Communication** | Communication Services Select Sector SPDR | XLC |

### 11×11 Correlation Matrix

The matrix shows Pearson correlations between all sector pairs based on daily ETF returns.

### Summary

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Avg. Sector Correlation** | Average of all sector-pair correlations | Mean of matrix (excluding diagonal) | Decimal |
| **Highest Pair** | Most correlated sector pair | Max(correlation matrix) | Decimal |
| **Lowest Pair** | Least correlated sector pair (best diversification) | Min(correlation matrix) | Decimal |

### Interpretation

- **Defensive Sectors** (Utilities, Consumer Staples): Often negatively or weakly correlated with cyclical sectors
- **Cyclical Sectors** (Technology, Consumer Discretionary): Usually strongly positively correlated with each other
- **Energy:** Often unique correlation patterns due to commodity prices

---

## 🇩🇪 Historische Korrelation

### Übersicht

Zeigt, wie sich die Korrelation zwischen Asset-Paaren über die Zeit verändert hat. Verwendet eine Rolling-Window-Analyse zur Identifikation von Stabilitäts- und Instabilitätsphasen.

### Rolling-Window-Analyse

| Parameter | Werte | Beschreibung |
|-----------|-------|--------------|
| **Fenster** | 20, 30, 60 Handelstage | Anzahl der Tage pro Korrelationsberechnung |
| **Schrittweite** | Fenster / 5 | Anzahl der Tage zwischen Berechnungen (z.B. 20-Tage-Fenster → 4-Tage-Schritte) |

**Beispiel:** Bei einem 30-Tage-Fenster mit 6-Tage-Schritten:
- Berechnung 1: Tag 1-30
- Berechnung 2: Tag 7-36
- Berechnung 3: Tag 13-42
- usw.

### Statistiken pro Asset-Paar

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Durchschnitt** | Durchschnittliche Korrelation über alle Fenster | Mittelwert aller Rolling-Korrelationen | Dezimal (±0.XXX) |
| **Min** | Niedrigste beobachtete Korrelation | Minimum aller Fenster | Dezimal |
| **Max** | Höchste beobachtete Korrelation | Maximum aller Fenster | Dezimal |
| **Spanne** | Variationsbreite | Max - Min | Dezimal |
| **Stabilität** | Wie stabil die Korrelation über Zeit ist | Basierend auf Standardabweichung σ:<br>**σ < 0.1:** Stabil<br>**0.1 ≤ σ < 0.2:** Moderat<br>**σ ≥ 0.2:** Instabil | Text |

### Chart-Darstellung

- **X-Achse:** Datum (monatliche Markierungen)
- **Y-Achse:** Korrelationskoeffizient (-1 bis +1)
- **Linie:** Rolling-Korrelation über Zeit
- **Gestrichelte Linie:** Durchschnittliche Korrelation
- **Farbcodierung:** Grün (negativ/gering), Gelb (mittel), Rot (hoch)

### Interpretation

**Stabile hohe Korrelation (>0.7):**
- Redundanzrisiko
- Überprüfen Sie Portfolio-Diversifikation

**Instabile Korrelation:**
- Beziehung zwischen Assets verändert sich
- Erhöhte Unsicherheit

**Stabile niedrige Korrelation (<0.4):**
- Gute Diversifikation
- Stabile Hedge-Beziehung

---

## 🇬🇧 Historical Correlation

### Overview

Shows how correlation between asset pairs has changed over time. Uses rolling-window analysis to identify stability and instability phases.

### Rolling-Window Analysis

| Parameter | Values | Description |
|-----------|--------|-------------|
| **Window** | 20, 30, 60 trading days | Number of days per correlation calculation |
| **Step Size** | Window / 5 | Number of days between calculations (e.g., 20-day window → 4-day steps) |

**Example:** With a 30-day window and 6-day steps:
- Calculation 1: Day 1-30
- Calculation 2: Day 7-36
- Calculation 3: Day 13-42
- etc.

### Statistics per Asset Pair

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Average** | Average correlation across all windows | Mean of all rolling correlations | Decimal (±0.XXX) |
| **Min** | Lowest observed correlation | Minimum across all windows | Decimal |
| **Max** | Highest observed correlation | Maximum across all windows | Decimal |
| **Range** | Variation range | Max - Min | Decimal |
| **Stability** | How stable the correlation is over time | Based on standard deviation σ:<br>**σ < 0.1:** Stable<br>**0.1 ≤ σ < 0.2:** Moderate<br>**σ ≥ 0.2:** Unstable | Text |

### Chart Display

- **X-Axis:** Date (monthly markers)
- **Y-Axis:** Correlation coefficient (-1 to +1)
- **Line:** Rolling correlation over time
- **Dashed Line:** Average correlation
- **Color Coding:** Green (negative/low), Yellow (medium), Red (high)

### Interpretation

**Stable High Correlation (>0.7):**
- Redundancy risk
- Review portfolio diversification

**Unstable Correlation:**
- Relationship between assets is changing
- Increased uncertainty

**Stable Low Correlation (<0.4):**
- Good diversification
- Stable hedge relationship

---

*Diese Features sind Teil des Premium-Abonnements. / These features are part of the Premium subscription.*
