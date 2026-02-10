# Risiko-Analyse / Risk Analysis

Umfassende Risikoanalyse mit Monte-Carlo-Simulation, Risikobudgetierung, Backtesting und Sektorrotation. Premium-Funktionen.

Comprehensive risk analysis including Monte Carlo simulation, risk budgeting, backtesting, and sector rotation. Premium features.

---

## 🇩🇪 Deutsch

### MONTE-CARLO-SIMULATION

Die Monte-Carlo-Simulation erstellt 1.000 mögliche Zukunftsszenarien für Ihr Portfolio basierend auf historischer Volatilität und Korrelationen. Dies hilft, das Risiko extremer Verluste besser zu verstehen.

#### Kernkennzahlen

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Median Drawdown** | Mittlerer maximaler Verlust über alle 1.000 simulierten Pfade | Median der maximalen Drawdowns aller Pfade | % (negativ) |
| **Median-Rendite** | Mittlere Endrendite des Portfolios | Median der finalen Portfolio-Renditen | % |
| **95. Perzentil** | Verlustgrenze, die in 95% der Szenarien nicht überschritten wird | 95. Perzentil der maximalen Drawdowns | % |
| **99. Perzentil** | Extremes Tail-Risiko, nur in 1% der Fälle schlechter | 99. Perzentil der maximalen Drawdowns | % |
| **Value at Risk (VaR)** | Maximaler erwarteter Verlust in 95% der Szenarien | Entspricht 95. Perzentil | % |

#### Simulationsparameter

- **Pfade**: 1.000 simulierte Szenarien (20 werden im Chart angezeigt)
- **Methode**: Box-Muller-Transformation für normalverteilte Zufallsrenditen
- **Portfolio-Gewichte**: Wertgewichtete Renditen der Top 15 Portfolio-Assets
- **Zeithorizonte**: 1 Monat, 3 Monate, 6 Monate, 1 Jahr

#### Histogramm

Das Histogramm zeigt die Verteilung der maximalen Drawdowns über alle 1.000 Pfade. Risikozonen sind farblich markiert:
- **Grün**: Geringe Verluste (<10%)
- **Gelb**: Moderate Verluste (10-20%)
- **Orange**: Hohe Verluste (20-30%)
- **Rot**: Extreme Verluste (>30%)

#### Risiko-Bewertung

| Szenario | Bewertung |
|----------|-----------|
| 95%-Szenario zeigt >30% Verlust | **Hohes Risiko** - Diversifikation überprüfen |
| 95%-Szenario zeigt 15-30% Verlust | **Mittleres Risiko** - Normalbereich für Aktienportfolios |
| 95%-Szenario zeigt <15% Verlust | **Niedriges Risiko** - Gut diversifiziert oder defensiv |

---

### RISIKOBUDGET

Risikobudgetierung analysiert, wie viel jedes Asset zum Gesamtrisiko des Portfolios beiträgt, und optimiert die Gewichtungen basierend auf verschiedenen Methoden.

#### Methoden

| Methode | Beschreibung | Einsatz |
|---------|--------------|---------|
| **Risk Parity** | Gleicher Risikobeitrag von jedem Asset | Maximale Risiko-Diversifikation |
| **Inverse Volatilität** | Gewichtung umgekehrt proportional zur Volatilität | Weniger volatile Assets erhalten höheres Gewicht |
| **Max Diversifikation** | Maximiert das Diversifikationsverhältnis | Optimiert für niedrigste Portfolio-Korrelation |

#### Portfolio-Metriken

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Portfolio-Volatilität** | Annualisierte Standardabweichung des Portfolios | Gewichtete Summe der Asset-Volatilitäten inkl. Korrelationen | % |
| **Konzentration (HHI)** | Herfindahl-Hirschman-Index | Summe der quadrierten Gewichte: Σ(wᵢ²) | Dezimal (1/N bis 1.0) |
| **Assets** | Anzahl der analysierten Assets | Zählung | Anzahl |

**HHI-Interpretation**:
- **1/N**: Perfekte Diversifikation (alle Assets gleich gewichtet)
- **0.1-0.2**: Gut diversifiziert
- **0.2-0.4**: Moderate Konzentration
- **>0.4**: Hohe Konzentration, Klumpenrisiko

#### Asset-Tabelle

| Spalte | Beschreibung | Einheit |
|--------|--------------|---------|
| **Name** | Asset-Symbol | - |
| **Volatilität** | Individuelle annualisierte Volatilität | % |
| **Aktuell** | Aktuelle Portfolio-Gewichtung | % |
| **Risiko** | Risikobeitrag (Marginal Risk Contribution × Gewicht) | % |
| **Optimal** | Empfohlene Gewichtung nach gewählter Methode | % |
| **Delta** | Differenz zwischen aktuell und optimal (farbcodiert) | % (mit Vorzeichen) |

**Farbcodierung Delta**:
- **Grün** (positiv): Asset sollte höher gewichtet werden
- **Rot** (negativ): Asset sollte niedriger gewichtet werden

#### Chart

Gruppiertes Balkendiagramm der Top 10 Assets:
- Blauer Balken: Aktuelle Gewichtung
- Grüner Balken: Optimale Gewichtung

---

### BACKTEST

Der Backtest vergleicht Ihre tatsächlichen Transaktionen mit einer volatilitätsbasierten Positionsgrößen-Strategie. So sehen Sie, ob eine systematische Größenbestimmung bessere Ergebnisse erzielt hätte.

#### Zusammenfassende Kennzahlen

| Kennzahl | Beschreibung | Einheit |
|----------|--------------|---------|
| **Tatsächlich** | Tatsächlicher Gewinn/Verlust aus realen Transaktionen | EUR |
| **Strategie** | Gewinn/Verlust bei Verwendung volatilitätsbasierter Positionsgrößen | EUR |
| **Differenz** | Strategie - Tatsächlich (positiv = Strategie besser) | EUR |
| **Gewinnquote** | Prozentsatz profitabler Trades (tatsächlich) | % |
| **Strategie-Quote** | Prozentsatz profitabler Trades (Strategie) | % |
| **Trades** | Anzahl analysierter Transaktionen | Anzahl |

#### Equity Curve

Doppellinien-Chart:
- **Blaue Linie**: Tatsächlicher Portfolio-Wert über Zeit
- **Grüne Linie**: Portfolio-Wert bei Strategie-Anwendung

Zeigt visuell, wo die Strategie out- oder underperformt hätte.

#### Trade-Vergleich-Tabelle

| Spalte | Beschreibung | Einheit |
|--------|--------------|---------|
| **Datum** | Transaktionsdatum | Datum |
| **Asset** | Asset-Symbol | - |
| **Ist-Stückzahl** | Tatsächlich gehandelte Aktien | Dezimal |
| **Soll-Stückzahl** | Strategie-empfohlene Aktien | Dezimal |
| **Differenz** | Ist - Soll (hervorgehoben bei signifikanter Abweichung) | Dezimal |

#### Risikoprofile

Die volatilitätsbasierte Positionsgrößen-Strategie nutzt eines von drei Risikoprofilen:

| Profil | Risiko-Budget | Max. Konzentration | Kelly-Faktor |
|--------|---------------|-------------------|--------------|
| **Konservativ** | 1% des Portfolios pro Trade | 5% | 0.25 |
| **Moderat** | 2% des Portfolios pro Trade | 10% | 0.50 |
| **Aggressiv** | 3% des Portfolios pro Trade | 15% | 0.75 |

**Berechnung Positionsgröße**:
```
Shares = min(
  Kelly-basiert,
  (riskBudget / volatilität) × portfolioValue / price,
  maxConcentration × portfolioValue / price
)
```

---

### SEKTOR-BACKTEST

Der Sektor-Backtest simuliert eine Sektorrotations-Strategie über die letzten 12 Monate und vergleicht sie mit einer gleichgewichteten Benchmark.

#### Strategie-Details

- **Checkpoints**: Monatliche Neugewichtung basierend auf Marktphase
- **Daten**: 1-Jahres-Historie mit rollierenden SMAs
- **Phasenerkennung**: 50-Tage-SMA + 200-Tage-SMA auf S&P 500
- **ETF-Universum**: 11 Sektor-ETFs (XLK, XLF, XLV, XLY, XLP, XLE, XLI, XLB, XLRE, XLU, XLC)
- **Rotations-Logik**: Gewichtung nach Marktphase und Relativer Stärke
- **Benchmark**: Gleichgewichtete Allokation (9.09% pro Sektor)

#### Equity Curve

Doppellinien-Chart:
- **Grüne Linie**: Rotations-Strategie
- **Graue Linie**: Gleichgewichtete Benchmark

#### Performance-Metriken

| Kennzahl | Beschreibung | Einheit |
|----------|--------------|---------|
| **Gesamt-Rendite (Rotation)** | Kumulative Rendite der Rotations-Strategie | % |
| **Gesamt-Rendite (Benchmark)** | Kumulative Rendite der Benchmark | % |
| **Alpha** | Rotation - Benchmark (Mehrrendite) | % |
| **Maximaler Drawdown (Rotation)** | Größter Peak-to-Trough-Verlust | % |
| **Maximaler Drawdown (Benchmark)** | Größter Peak-to-Trough-Verlust | % |

---

### SEKTOR-ROTATION

Sektor-Rotation hilft, die aktuelle Marktphase zu erkennen und das Portfolio entsprechend zu positionieren.

#### Marktphasen-Erkennung

Basierend auf S&P 500 (^GSPC) mit 1-Jahres-Daten:

| Phase | Erkennung | Empfehlung |
|-------|-----------|------------|
| **Bullenmarkt** | Kurs > 50-SMA > 200-SMA | Zyklische Sektoren bevorzugen (Technologie, Finanzen, Industrie) |
| **Bärenmarkt** | Kurs < 50-SMA < 200-SMA | Defensive Sektoren bevorzugen (Gesundheit, Versorger, Basiskonsumgüter) |
| **Seitwärtsmarkt** | Gemischte Signale | Qualitätssektoren bevorzugen (Gesundheit, Technologie) |

#### Markt-Indikatoren

| Kennzahl | Beschreibung | Einheit |
|----------|--------------|---------|
| **50-SMA** | 50-Tage gleitender Durchschnitt des S&P 500 | Punkte |
| **200-SMA** | 200-Tage gleitender Durchschnitt | Punkte |
| **Trend** | Aufwärts, Abwärts oder Seitwärts | - |
| **Momentum (3M)** | 3-Monats-Rendite des S&P 500 | % |
| **Aktueller Kurs** | S&P 500 Schlusskurs | Punkte |

#### Relative Stärke (11 Sektoren)

| Sektor (ETF) | Beschreibung |
|--------------|--------------|
| XLK | Technologie |
| XLF | Finanzen |
| XLV | Gesundheit |
| XLY | Zyklischer Konsum |
| XLP | Basiskonsumgüter |
| XLE | Energie |
| XLI | Industrie |
| XLB | Grundstoffe |
| XLRE | Immobilien |
| XLU | Versorger |
| XLC | Kommunikation |

**RS Score Berechnung**:
```
RS = (1 + sectorReturn) / (1 + indexReturn)
```

**Interpretation**:
- **RS > 1.05**: Starke Outperformance (grün)
- **RS 0.95-1.05**: Neutrale Performance (gelb)
- **RS < 0.95**: Underperformance (rot)

#### Allokationsvergleich

| Spalte | Beschreibung | Quelle | Einheit |
|--------|--------------|--------|---------|
| **Sektor** | Sektorname (Deutsch) | - | - |
| **Ist** | Aktuelle Portfolio-Allokation | PortfolioCalculator.sectorDistribution | % |
| **Optimal** | Empfohlene Allokation für aktuelle Marktphase | Hardcodiert pro Phase | % |
| **Abweichung** | Optimal - Ist (farbcodiert) | Berechnet | % (mit Vorzeichen) |

#### VIX-Indikator (Angst-Index)

| VIX-Level | Interpretation | Empfehlung |
|-----------|----------------|------------|
| **< 20** | Markt ruhig, niedrige Angst | Zyklische Positionierung möglich |
| **20-30** | Erhöhte Unsicherheit | Vorsicht bei zyklischen Sektoren |
| **> 30** | Panik-Niveau! | Defensive Positionierung empfohlen |

#### Phasen-spezifische Allokationen

**Bullenmarkt**:
- Technologie: 25%
- Finanzen: 20%
- Industrie: 15%
- Zyklischer Konsum: 15%
- Andere: 25%

**Bärenmarkt**:
- Gesundheit: 25%
- Versorger: 20%
- Basiskonsumgüter: 20%
- Andere: 35%

**Seitwärtsmarkt**:
- Gesundheit: 20%
- Technologie: 20%
- Finanzen: 15%
- Andere: 45%

---

## 🇬🇧 English

### MONTE CARLO SIMULATION

The Monte Carlo simulation creates 1,000 possible future scenarios for your portfolio based on historical volatility and correlations. This helps better understand the risk of extreme losses.

#### Key Metrics

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Median Drawdown** | Average maximum loss across all 1,000 simulated paths | Median of maximum drawdowns of all paths | % (negative) |
| **Median Return** | Average final portfolio return | Median of final portfolio returns | % |
| **95th Percentile** | Loss threshold not exceeded in 95% of scenarios | 95th percentile of maximum drawdowns | % |
| **99th Percentile** | Extreme tail risk, only 1% of cases worse | 99th percentile of maximum drawdowns | % |
| **Value at Risk (VaR)** | Maximum expected loss in 95% of scenarios | Equals 95th percentile | % |

#### Simulation Parameters

- **Paths**: 1,000 simulated scenarios (20 displayed on chart)
- **Method**: Box-Muller transform for normally distributed random returns
- **Portfolio Weights**: Value-weighted returns of top 15 portfolio assets
- **Time Horizons**: 1 month, 3 months, 6 months, 1 year

#### Histogram

The histogram shows the distribution of maximum drawdowns across all 1,000 paths. Risk zones are color-coded:
- **Green**: Low losses (<10%)
- **Yellow**: Moderate losses (10-20%)
- **Orange**: High losses (20-30%)
- **Red**: Extreme losses (>30%)

#### Risk Assessment

| Scenario | Assessment |
|----------|------------|
| 95% scenario shows >30% loss | **High Risk** - Review diversification |
| 95% scenario shows 15-30% loss | **Medium Risk** - Normal range for equity portfolios |
| 95% scenario shows <15% loss | **Low Risk** - Well diversified or defensive |

---

### RISK BUDGET

Risk budgeting analyzes how much each asset contributes to the portfolio's total risk and optimizes weights based on different methods.

#### Methods

| Method | Description | Use Case |
|--------|-------------|----------|
| **Risk Parity** | Equal risk contribution from each asset | Maximum risk diversification |
| **Inverse Volatility** | Weight inversely proportional to volatility | Less volatile assets get higher weight |
| **Max Diversification** | Maximizes diversification ratio | Optimizes for lowest portfolio correlation |

#### Portfolio Metrics

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Portfolio Volatility** | Annualized portfolio standard deviation | Weighted sum of asset volatilities incl. correlations | % |
| **Concentration (HHI)** | Herfindahl-Hirschman Index | Sum of squared weights: Σ(wᵢ²) | Decimal (1/N to 1.0) |
| **Assets** | Number of analyzed assets | Count | Number |

**HHI Interpretation**:
- **1/N**: Perfect diversification (all assets equally weighted)
- **0.1-0.2**: Well diversified
- **0.2-0.4**: Moderate concentration
- **>0.4**: High concentration, cluster risk

#### Asset Table

| Column | Description | Unit |
|--------|-------------|------|
| **Name** | Asset symbol | - |
| **Volatility** | Individual annualized volatility | % |
| **Current** | Current portfolio weight | % |
| **Risk** | Risk contribution (Marginal Risk Contribution × weight) | % |
| **Optimal** | Recommended weight by selected method | % |
| **Delta** | Difference between current and optimal (color-coded) | % (signed) |

**Delta Color Coding**:
- **Green** (positive): Asset should be weighted higher
- **Red** (negative): Asset should be weighted lower

#### Chart

Grouped bar chart of top 10 assets:
- Blue bar: Current weight
- Green bar: Optimal weight

---

### BACKTEST

The backtest compares your actual transactions with a volatility-based position sizing strategy. See whether systematic sizing would have achieved better results.

#### Summary Metrics

| Metric | Description | Unit |
|--------|-------------|------|
| **Actual** | Actual profit/loss from real transactions | EUR |
| **Strategy** | Profit/loss using volatility-based position sizing | EUR |
| **Difference** | Strategy - Actual (positive = strategy better) | EUR |
| **Win Rate** | Percentage of profitable trades (actual) | % |
| **Strategy Win Rate** | Percentage of profitable trades (strategy) | % |
| **Trades** | Number of analyzed transactions | Count |

#### Equity Curve

Dual-line chart:
- **Blue line**: Actual portfolio value over time
- **Green line**: Portfolio value with strategy application

Shows visually where the strategy would have out- or underperformed.

#### Trade Comparison Table

| Column | Description | Unit |
|--------|-------------|------|
| **Date** | Transaction date | Date |
| **Asset** | Asset symbol | - |
| **Actual Shares** | Actually traded shares | Decimal |
| **Recommended Shares** | Strategy-recommended shares | Decimal |
| **Difference** | Actual - Recommended (highlighted when significant) | Decimal |

#### Risk Profiles

The volatility-based position sizing strategy uses one of three risk profiles:

| Profile | Risk Budget | Max Concentration | Kelly Factor |
|---------|-------------|-------------------|--------------|
| **Conservative** | 1% of portfolio per trade | 5% | 0.25 |
| **Moderate** | 2% of portfolio per trade | 10% | 0.50 |
| **Aggressive** | 3% of portfolio per trade | 15% | 0.75 |

**Position Size Calculation**:
```
Shares = min(
  Kelly-based,
  (riskBudget / volatility) × portfolioValue / price,
  maxConcentration × portfolioValue / price
)
```

---

### SECTOR BACKTEST

The sector backtest simulates a sector rotation strategy over the past 12 months and compares it with an equal-weighted benchmark.

#### Strategy Details

- **Checkpoints**: Monthly rebalancing based on market phase
- **Data**: 1-year history with rolling SMAs
- **Phase Detection**: 50-day SMA + 200-day SMA on S&P 500
- **ETF Universe**: 11 sector ETFs (XLK, XLF, XLV, XLY, XLP, XLE, XLI, XLB, XLRE, XLU, XLC)
- **Rotation Logic**: Weighting by market phase and relative strength
- **Benchmark**: Equal-weighted allocation (9.09% per sector)

#### Equity Curve

Dual-line chart:
- **Green line**: Rotation strategy
- **Gray line**: Equal-weighted benchmark

#### Performance Metrics

| Metric | Description | Unit |
|--------|-------------|------|
| **Total Return (Rotation)** | Cumulative return of rotation strategy | % |
| **Total Return (Benchmark)** | Cumulative return of benchmark | % |
| **Alpha** | Rotation - Benchmark (excess return) | % |
| **Maximum Drawdown (Rotation)** | Largest peak-to-trough loss | % |
| **Maximum Drawdown (Benchmark)** | Largest peak-to-trough loss | % |

---

### SECTOR ROTATION

Sector rotation helps identify the current market phase and position the portfolio accordingly.

#### Market Phase Detection

Based on S&P 500 (^GSPC) with 1-year data:

| Phase | Detection | Recommendation |
|-------|-----------|----------------|
| **Bull Market** | Price > 50-SMA > 200-SMA | Favor cyclical sectors (Technology, Financials, Industrials) |
| **Bear Market** | Price < 50-SMA < 200-SMA | Favor defensive sectors (Healthcare, Utilities, Consumer Staples) |
| **Sideways Market** | Mixed signals | Favor quality sectors (Healthcare, Technology) |

#### Market Indicators

| Metric | Description | Unit |
|--------|-------------|------|
| **50-SMA** | 50-day simple moving average of S&P 500 | Points |
| **200-SMA** | 200-day simple moving average | Points |
| **Trend** | Up, Down, or Sideways | - |
| **Momentum (3M)** | 3-month return of S&P 500 | % |
| **Current Price** | S&P 500 closing price | Points |

#### Relative Strength (11 Sectors)

| Sector (ETF) | Description |
|--------------|-------------|
| XLK | Technology |
| XLF | Financials |
| XLV | Healthcare |
| XLY | Consumer Cyclical |
| XLP | Consumer Staples |
| XLE | Energy |
| XLI | Industrials |
| XLB | Materials |
| XLRE | Real Estate |
| XLU | Utilities |
| XLC | Communication |

**RS Score Calculation**:
```
RS = (1 + sectorReturn) / (1 + indexReturn)
```

**Interpretation**:
- **RS > 1.05**: Strong outperformance (green)
- **RS 0.95-1.05**: Neutral performance (yellow)
- **RS < 0.95**: Underperformance (red)

#### Allocation Comparison

| Column | Description | Source | Unit |
|--------|-------------|--------|------|
| **Sector** | Sector name | - | - |
| **Current** | Current portfolio allocation | PortfolioCalculator.sectorDistribution | % |
| **Optimal** | Recommended allocation for current market phase | Hardcoded per phase | % |
| **Deviation** | Optimal - Current (color-coded) | Calculated | % (signed) |

#### VIX Indicator (Fear Index)

| VIX Level | Interpretation | Recommendation |
|-----------|----------------|----------------|
| **< 20** | Market calm, low fear | Cyclical positioning possible |
| **20-30** | Elevated uncertainty | Caution with cyclical sectors |
| **> 30** | Panic level! | Defensive positioning recommended |

#### Phase-Specific Allocations

**Bull Market**:
- Technology: 25%
- Financials: 20%
- Industrials: 15%
- Consumer Cyclical: 15%
- Other: 25%

**Bear Market**:
- Healthcare: 25%
- Utilities: 20%
- Consumer Staples: 20%
- Other: 35%

**Sideways Market**:
- Healthcare: 20%
- Technology: 20%
- Financials: 15%
- Other: 45%
