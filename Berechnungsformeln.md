# Berechnungsformeln / Calculation Formulas

Zentrale Referenz aller mathematischen Formeln, die in AktienTracker verwendet werden.

Central reference of all mathematical formulas used in AktienTracker.

---

## 🇩🇪 Deutsch

### 1. Pearson-Korrelation

**Formel**:
```
r = Σ[(xᵢ - μx)(yᵢ - μy)] / √[Σ(xᵢ - μx)² × Σ(yᵢ - μy)²]
```

**Beschreibung**: Misst die lineare Beziehung zwischen zwei Assets basierend auf täglichen Renditen.

**Parameter**:
- `xᵢ`, `yᵢ` = Tägliche Renditen der Assets x und y
- `μx`, `μy` = Durchschnittliche Renditen
- Mindestens 20 gemeinsame Datenpunkte erforderlich

**Wertebereich**: -1 (perfekt negativ korreliert) bis +1 (perfekt positiv korreliert)

**Interpretation**:
- **r > 0.7**: Starke positive Korrelation (Assets bewegen sich zusammen)
- **r 0.3-0.7**: Moderate positive Korrelation
- **r -0.3 bis 0.3**: Schwache/keine Korrelation (gut für Diversifikation)
- **r -0.7 bis -0.3**: Moderate negative Korrelation
- **r < -0.7**: Starke negative Korrelation (Assets bewegen sich entgegengesetzt)

**Anwendung**:
- Korrelations-Analyse zwischen zwei Assets
- Portfolio-Korrelation (Asset vs. gewichteter Portfolio-Return)
- Diversifikations-Score-Berechnung

---

### 2. Kelly-Kriterium

**Formel**:
```
f* = (p × (b + 1) - 1) / b
```

**Beschreibung**: Optimale Positionsgröße basierend auf historischer Gewinnwahrscheinlichkeit und Auszahlungsverhältnis.

**Parameter**:
- `p` = Gewinnrate (profitable Trades / Gesamt-Trades)
- `b` = Payoff-Ratio (durchschnittlicher Gewinn / durchschnittlicher Verlust)
- `f*` = Optimaler Anteil des Portfolios für diesen Trade

**Risikoprofil-Anpassung**:
- **Konservativ**: `f_adjusted = f* × 0.25`
- **Moderat**: `f_adjusted = f* × 0.50`
- **Aggressiv**: `f_adjusted = f* × 0.75`

**Positionsgrößen-Berechnung**:
```
Shares = (portfolioValue × f_adjusted) / assetPrice
```

**Fallback**: Wenn keine ausreichende Trade-Historie vorhanden ist:
- `p = 0.55` (leicht positive Erwartung)
- `b = 1.5` (1.5:1 Gewinn-Verlust-Verhältnis)

**Anwendung**:
- Position Sizing (Kelly-Methode)
- Backtest-Strategie

---

### 3. Volatilität (Annualisiert)

**Formel**:
```
daily_return = (priceₜ - priceₜ₋₁) / priceₜ₋₁
σ_daily = stdDev(daily_returns)
σ_annual = σ_daily × √252
```

**Beschreibung**: Standardabweichung der täglichen Renditen, hochskaliert auf Jahresbasis.

**Parameter**:
- `priceₜ` = Schlusskurs am Tag t
- `σ_daily` = Tägliche Standardabweichung
- `252` = Ungefähre Anzahl Handelstage pro Jahr

**Datenquelle**: 3 Monate (63 Handelstage) historische Daten

**Clamping**: Auf 5-80% begrenzt (extrem niedrige/hohe Werte werden abgeschnitten)

**Interpretation**:
- **< 15%**: Geringe Volatilität (stabil)
- **15-30%**: Moderate Volatilität (normal für Aktien)
- **> 30%**: Hohe Volatilität (riskant)

**Anwendung**:
- Volatilitätsbasierte Positionsgrößen
- Risk Budget (Inverse Volatility)
- Asset Score (Risiko-Kategorie)
- Monte Carlo Simulation

---

### 4. Value at Risk (VaR)

**Formel**:
```
VaR_95 = percentile(maxDrawdowns, 95)
maxDrawdown = max((peak - trough) / peak) per simulated path
```

**Beschreibung**: Maximaler erwarteter Verlust in 95% aller Szenarien.

**Parameter**:
- `maxDrawdowns` = Array der maximalen Drawdowns über alle 1.000 simulierten Pfade
- `percentile(arr, 95)` = 95. Perzentil der Verteilung

**Interpretation**:
- **VaR 95% = -15%**: In 95% der Szenarien liegt der maximale Verlust unter 15%
- **VaR 99% = -25%**: In 99% der Szenarien liegt der maximale Verlust unter 25%

**Anwendung**:
- Monte Carlo Simulation (Risiko-Bewertung)

---

### 5. Box-Muller-Transformation

**Formel**:
```
z₁ = √(-2 × ln(u₁)) × cos(2π × u₂)
z₂ = √(-2 × ln(u₁)) × sin(2π × u₂)
```

**Beschreibung**: Konvertiert gleichverteilte Zufallszahlen in normalverteilte Zufallszahlen.

**Parameter**:
- `u₁`, `u₂` = Gleichverteilte Zufallszahlen im Bereich [0, 1]
- `z₁`, `z₂` = Standardnormalverteilte Zufallszahlen (μ=0, σ=1)

**Skalierung für Asset-Renditen**:
```
simulatedReturn = expectedReturn + (z × volatility × √(timeHorizon / 252))
```

**Anwendung**:
- Monte Carlo Simulation (Generierung zufälliger Renditen)

---

### 6. Diversifikations-Score

**Formel**:
```
score = (1 - avgCorrelation) × 100
avgCorrelation = mean(all pairwise Pearson correlations)
```

**Beschreibung**: Maß für die Diversifikation des Portfolios basierend auf durchschnittlicher Korrelation.

**Wertebereich**: 0 (alle Assets perfekt korreliert) bis 100 (alle Assets perfekt unkorreliert)

**Interpretation**:
- **> 70**: Ausgezeichnete Diversifikation
- **50-70**: Gute Diversifikation
- **30-50**: Moderate Diversifikation
- **< 30**: Schwache Diversifikation (Klumpenrisiko)

**Anwendung**:
- Risiko-Analyse-View (Korrelations-Score)
- Portfolio-Qualitäts-Bewertung

---

### 7. Herfindahl-Hirschman-Index (HHI)

**Formel**:
```
HHI = Σ(wᵢ²)
```

**Beschreibung**: Maß für die Konzentration des Portfolios.

**Parameter**:
- `wᵢ` = Gewichtung des Assets i im Portfolio (als Dezimal, z.B. 0.15 für 15%)

**Wertebereich**: 1/N (perfekte Diversifikation) bis 1.0 (Einzelaktie)

**Beispiele**:
- **10 Assets zu je 10%**: HHI = 10 × (0.1)² = 0.1
- **1 Asset zu 50%, 5 zu je 10%**: HHI = (0.5)² + 5 × (0.1)² = 0.25 + 0.05 = 0.30

**Interpretation**:
- **< 0.1**: Gut diversifiziert
- **0.1-0.2**: Moderate Konzentration
- **0.2-0.4**: Hohe Konzentration
- **> 0.4**: Sehr hohe Konzentration (Klumpenrisiko)

**Anwendung**:
- Risk Budget (Konzentrations-Metrik)

---

### 8. Sharpe Ratio

**Formel**:
```
Sharpe = (Rp - Rf) / σp
```

**Beschreibung**: Maß für risikoadjustierte Rendite.

**Parameter**:
- `Rp` = Portfolio-Rendite (annualisiert)
- `Rf` = Risikofreier Zinssatz (typischerweise ~4% annualisiert)
- `σp` = Portfolio-Standardabweichung (annualisiert)

**Interpretation**:
- **> 2.0**: Ausgezeichnet
- **1.0-2.0**: Gut
- **0.5-1.0**: Akzeptabel
- **< 0.5**: Suboptimal

**Beispiel**:
- Portfolio-Rendite: 12%
- Risikofreier Zins: 4%
- Volatilität: 15%
- Sharpe = (12% - 4%) / 15% = 0.53

**Anwendung**:
- Portfolio-Performance-Bewertung (nicht direkt in UI, aber konzeptionell relevant)

---

### 9. EUR-Konvertierung

**Formel**:
```
valueEUR = CurrencyService.convert(amount, from: currency)
```

**Beschreibung**: Konvertiert Fremdwährungsbeträge in EUR.

**Datenquelle**: Echtzeit-Wechselkurse von der Europäischen Zentralbank (ECB)

**Cache**: Wechselkurse werden gecacht und periodisch aktualisiert

**Anwendung**:
- Preis-Konvertierung (alle Assets werden in EUR angezeigt)
- Dividenden-Konvertierung
- Gebühren-Konvertierung
- Gewinn/Verlust-Berechnung

**Beispiel**:
```swift
let priceUSD = 150.0
let priceEUR = CurrencyService.shared.convert(priceUSD, from: "USD")
// priceEUR ≈ 138.5 (bei Kurs 1 EUR = 1.083 USD)
```

---

### 10. Gewinn/Verlust-Berechnung

**Formeln**:
```
totalValueInEUR = currentPriceInEUR × shares
totalInvestmentInEUR = averagePriceInEUR × shares

P&L_EUR = totalValueInEUR - totalInvestmentInEUR
P&L_% = (P&L_EUR / totalInvestmentInEUR) × 100
```

**Beschreibung**: Berechnet realisierten und unrealisierten Gewinn/Verlust.

**Parameter**:
- `currentPriceInEUR` = Aktueller Marktpreis in EUR
- `averagePriceInEUR` = Gewichteter Durchschnittspreis aller Käufe
- `shares` = Anzahl gehaltener Aktien

**Realisiert vs. Unrealisiert**:
- **Unrealisierter P&L**: Basierend auf aktuellen Positionen
- **Realisierter P&L**: Basierend auf abgeschlossenen Verkäufen

**Anwendung**:
- Asset-Details-View
- Portfolio-Übersicht
- Performance-Tracking

---

### 11. Durchschnittspreis

**Formel**:
```
avgPrice = Σ(transactionAmount × transactionPrice) / Σ(transactionAmount)
```

**Beschreibung**: Gewichteter Durchschnitt aller Kauftransaktionen.

**Parameter**:
- `transactionAmount` = Anzahl gekaufter Aktien in dieser Transaktion
- `transactionPrice` = Preis pro Aktie in dieser Transaktion

**Beispiel**:
```
Kauf 1: 10 Aktien zu 100 EUR = 1.000 EUR
Kauf 2: 20 Aktien zu 110 EUR = 2.200 EUR
Kauf 3: 15 Aktien zu  90 EUR = 1.350 EUR

avgPrice = (1.000 + 2.200 + 1.350) / (10 + 20 + 15)
         = 4.550 / 45
         = 101,11 EUR
```

**Anpassung bei Verkäufen**:
- **FIFO** (First In, First Out): Älteste Käufe werden zuerst verkauft
- **Average Cost Basis**: Durchschnittspreis bleibt unverändert

**Anwendung**:
- P&L-Berechnung
- Asset-Details (durchschnittlicher Kaufpreis)

---

### 12. 52-Wochen-Position

**Formel**:
```
position = (currentPrice - fiftyTwoWeekLow) / (fiftyTwoWeekHigh - fiftyTwoWeekLow)
positionPercent = position × 100
```

**Beschreibung**: Position des aktuellen Kurses zwischen 52-Wochen-Hoch und -Tief.

**Wertebereich**: 0 (am 52-Wochen-Tief) bis 1 (am 52-Wochen-Hoch)

**Interpretation**:
- **0-20%**: Nahe 52-Wochen-Tief (potenziell günstig)
- **40-60%**: Mittleres Niveau
- **80-100%**: Nahe 52-Wochen-Hoch (potenziell teuer)

**Anwendung**:
- Asset-Details (technische Indikatoren)
- Asset Score (Support/Resistance)

---

### 13. Relative Stärke

**Formel**:
```
RS = (1 + sectorReturn) / (1 + indexReturn)
```

**Beschreibung**: Maß für die Outperformance eines Sektors relativ zum Gesamtmarkt.

**Parameter**:
- `sectorReturn` = Rendite des Sektors über Zeitraum (z.B. 3 Monate)
- `indexReturn` = Rendite des Referenz-Index (S&P 500) über gleichen Zeitraum

**Interpretation**:
- **RS > 1**: Sektor outperformt den Index
- **RS = 1**: Sektor bewegt sich synchron mit Index
- **RS < 1**: Sektor underperformt den Index

**Beispiel**:
```
Technologie-Rendite: +15%
S&P 500-Rendite: +8%

RS = (1 + 0.15) / (1 + 0.08)
   = 1.15 / 1.08
   = 1.065
```
→ Technologie outperformt um 6,5%

**Anwendung**:
- Sektor-Rotation (Ranking der Sektoren)

---

### 14. Dividendenrendite

**Formel**:
```
yield = (annualDividend / currentPrice) × 100
```

**Beschreibung**: Jährliche Dividendenausschüttung relativ zum aktuellen Aktienkurs.

**Parameter**:
- `annualDividend` = Summe der Dividenden pro Aktie im letzten Jahr
- `currentPrice` = Aktueller Aktienkurs

**Beispiel**:
```
Jährliche Dividende: 4,50 EUR
Aktueller Kurs: 150,00 EUR

yield = (4,50 / 150,00) × 100
      = 3,0%
```

**Interpretation**:
- **> 5%**: Hohe Dividendenrendite (prüfen auf Nachhaltigkeit)
- **2-5%**: Moderate Dividendenrendite (typisch)
- **< 2%**: Niedrige Dividendenrendite (Wachstumsaktien)

**Anwendung**:
- Dividenden-Kalender
- Asset-Details

---

### 15. Frequenzerkennung (Dividenden)

**Formel**:
```
avgInterval = mean(intervals between consecutive payments)
```

**Beschreibung**: Erkennt die Frequenz von Dividendenzahlungen basierend auf historischen Abständen.

**Klassifizierung**:

| Durchschnittlicher Abstand | Frequenz |
|----------------------------|----------|
| < 45 Tage | Monatlich |
| < 100 Tage | Vierteljährlich |
| < 200 Tage | Halbjährlich |
| < 400 Tage | Jährlich |
| ≥ 400 Tage | Unregelmäßig |

**Beispiel**:
```
Zahlungen: 01.01.2025, 01.04.2025, 01.07.2025, 01.10.2025
Intervalle: 90, 91, 92 Tage
Durchschnitt: 91 Tage
→ Vierteljährlich
```

**Anwendung**:
- Dividenden-Kalender (Frequenz-Anzeige)

---

### 16. Portfolio-Korrelation

**Formel**:
```
portfolioReturn = Σ(wᵢ × returnᵢ) for all assets
correlation = pearson(assetReturns, portfolioReturns)
```

**Beschreibung**: Korrelation eines einzelnen Assets mit dem gewichteten Portfolio-Return.

**Parameter**:
- `wᵢ` = Gewichtung des Assets i im Portfolio
- `returnᵢ` = Tägliche Rendite des Assets i
- `portfolioReturn` = Gewichtete Summe aller Asset-Renditen

**Interpretation**:
- **Hoch (> 0.7)**: Asset trägt wenig zur Diversifikation bei
- **Mittel (0.3-0.7)**: Asset trägt moderat zur Diversifikation bei
- **Niedrig (< 0.3)**: Asset trägt stark zur Diversifikation bei

**Anwendung**:
- Position Sizing (Diversifikations-Bewertung)
- Risiko-Analyse

---

### 17. Marginal Risk Contribution

**Formel**:
```
MRCᵢ = (wᵢ × σᵢ × Σ(wⱼ × ρᵢⱼ × σⱼ)) / σp
```

**Beschreibung**: Beitrag eines einzelnen Assets zum Portfolio-Risiko.

**Parameter**:
- `wᵢ` = Gewichtung des Assets i
- `σᵢ` = Volatilität des Assets i
- `ρᵢⱼ` = Korrelation zwischen Asset i und j
- `σp` = Portfolio-Volatilität

**Anwendung**:
- Risk Budget (Risikobeitrags-Tabelle)

---

### 18. Optimale Gewichte (Risk Parity)

**Ziel**:
```
MRCᵢ = konstant für alle Assets
```

**Beschreibung**: Jedes Asset trägt gleichviel zum Portfolio-Risiko bei.

**Näherung**:
```
wᵢ ∝ 1 / σᵢ
wᵢ_normalized = (1 / σᵢ) / Σ(1 / σⱼ)
```

**Anwendung**:
- Risk Budget (Risk Parity Methode)

---

### 19. Optimale Gewichte (Inverse Volatility)

**Formel**:
```
wᵢ = (1 / σᵢ) / Σ(1 / σⱼ)
```

**Beschreibung**: Weniger volatile Assets erhalten höhere Gewichtungen.

**Beispiel**:
```
Asset A: σ = 20% → 1/σ = 5.0
Asset B: σ = 40% → 1/σ = 2.5
Summe: 7.5

wA = 5.0 / 7.5 = 66,7%
wB = 2.5 / 7.5 = 33,3%
```

**Anwendung**:
- Risk Budget (Inverse Volatility Methode)

---

### 20. Diversifikationsverhältnis (Max Diversification)

**Formel**:
```
DR = (Σ(wᵢ × σᵢ)) / σp
```

**Beschreibung**: Verhältnis zwischen gewichtetem Durchschnitt der Einzelvolatilitäten und Portfolio-Volatilität.

**Ziel**: Maximiere DR (höher = besser diversifiziert)

**Interpretation**:
- **DR = 1**: Keine Diversifikation (alle perfekt korreliert)
- **DR > 1**: Diversifikationseffekt vorhanden
- **DR → N**: Perfekte Diversifikation (N = Anzahl Assets)

**Anwendung**:
- Risk Budget (Max Diversification Methode)

---

## 🇬🇧 English

### 1. Pearson Correlation

**Formula**:
```
r = Σ[(xᵢ - μx)(yᵢ - μy)] / √[Σ(xᵢ - μx)² × Σ(yᵢ - μy)²]
```

**Description**: Measures the linear relationship between two assets based on daily returns.

**Parameters**:
- `xᵢ`, `yᵢ` = Daily returns of assets x and y
- `μx`, `μy` = Average returns
- Minimum 20 shared data points required

**Range**: -1 (perfect negative correlation) to +1 (perfect positive correlation)

**Interpretation**:
- **r > 0.7**: Strong positive correlation (assets move together)
- **r 0.3-0.7**: Moderate positive correlation
- **r -0.3 to 0.3**: Weak/no correlation (good for diversification)
- **r -0.7 to -0.3**: Moderate negative correlation
- **r < -0.7**: Strong negative correlation (assets move oppositely)

**Application**:
- Correlation analysis between two assets
- Portfolio correlation (asset vs. weighted portfolio return)
- Diversification score calculation

---

### 2. Kelly Criterion

**Formula**:
```
f* = (p × (b + 1) - 1) / b
```

**Description**: Optimal position size based on historical win probability and payoff ratio.

**Parameters**:
- `p` = Win rate (profitable trades / total trades)
- `b` = Payoff ratio (average win / average loss)
- `f*` = Optimal fraction of portfolio for this trade

**Risk Profile Adjustment**:
- **Conservative**: `f_adjusted = f* × 0.25`
- **Moderate**: `f_adjusted = f* × 0.50`
- **Aggressive**: `f_adjusted = f* × 0.75`

**Position Size Calculation**:
```
Shares = (portfolioValue × f_adjusted) / assetPrice
```

**Fallback**: When insufficient trade history is available:
- `p = 0.55` (slightly positive expectation)
- `b = 1.5` (1.5:1 win-loss ratio)

**Application**:
- Position Sizing (Kelly method)
- Backtest strategy

---

### 3. Volatility (Annualized)

**Formula**:
```
daily_return = (priceₜ - priceₜ₋₁) / priceₜ₋₁
σ_daily = stdDev(daily_returns)
σ_annual = σ_daily × √252
```

**Description**: Standard deviation of daily returns, scaled up to annual basis.

**Parameters**:
- `priceₜ` = Closing price on day t
- `σ_daily` = Daily standard deviation
- `252` = Approximate number of trading days per year

**Data Source**: 3 months (63 trading days) of historical data

**Clamping**: Limited to 5-80% (extremely low/high values are clipped)

**Interpretation**:
- **< 15%**: Low volatility (stable)
- **15-30%**: Moderate volatility (normal for stocks)
- **> 30%**: High volatility (risky)

**Application**:
- Volatility-based position sizing
- Risk Budget (Inverse Volatility)
- Asset Score (risk category)
- Monte Carlo simulation

---

### 4. Value at Risk (VaR)

**Formula**:
```
VaR_95 = percentile(maxDrawdowns, 95)
maxDrawdown = max((peak - trough) / peak) per simulated path
```

**Description**: Maximum expected loss in 95% of all scenarios.

**Parameters**:
- `maxDrawdowns` = Array of maximum drawdowns across all 1,000 simulated paths
- `percentile(arr, 95)` = 95th percentile of distribution

**Interpretation**:
- **VaR 95% = -15%**: In 95% of scenarios, maximum loss is under 15%
- **VaR 99% = -25%**: In 99% of scenarios, maximum loss is under 25%

**Application**:
- Monte Carlo simulation (risk assessment)

---

### 5. Box-Muller Transform

**Formula**:
```
z₁ = √(-2 × ln(u₁)) × cos(2π × u₂)
z₂ = √(-2 × ln(u₁)) × sin(2π × u₂)
```

**Description**: Converts uniformly distributed random numbers to normally distributed random numbers.

**Parameters**:
- `u₁`, `u₂` = Uniformly distributed random numbers in range [0, 1]
- `z₁`, `z₂` = Standard normal distributed random numbers (μ=0, σ=1)

**Scaling for Asset Returns**:
```
simulatedReturn = expectedReturn + (z × volatility × √(timeHorizon / 252))
```

**Application**:
- Monte Carlo simulation (generating random returns)

---

### 6. Diversification Score

**Formula**:
```
score = (1 - avgCorrelation) × 100
avgCorrelation = mean(all pairwise Pearson correlations)
```

**Description**: Measure of portfolio diversification based on average correlation.

**Range**: 0 (all assets perfectly correlated) to 100 (all assets perfectly uncorrelated)

**Interpretation**:
- **> 70**: Excellent diversification
- **50-70**: Good diversification
- **30-50**: Moderate diversification
- **< 30**: Weak diversification (cluster risk)

**Application**:
- Risk Analysis View (correlation score)
- Portfolio quality assessment

---

### 7. Herfindahl-Hirschman Index (HHI)

**Formula**:
```
HHI = Σ(wᵢ²)
```

**Description**: Measure of portfolio concentration.

**Parameters**:
- `wᵢ` = Weight of asset i in portfolio (as decimal, e.g., 0.15 for 15%)

**Range**: 1/N (perfect diversification) to 1.0 (single stock)

**Examples**:
- **10 assets at 10% each**: HHI = 10 × (0.1)² = 0.1
- **1 asset at 50%, 5 at 10% each**: HHI = (0.5)² + 5 × (0.1)² = 0.25 + 0.05 = 0.30

**Interpretation**:
- **< 0.1**: Well diversified
- **0.1-0.2**: Moderate concentration
- **0.2-0.4**: High concentration
- **> 0.4**: Very high concentration (cluster risk)

**Application**:
- Risk Budget (concentration metric)

---

### 8. Sharpe Ratio

**Formula**:
```
Sharpe = (Rp - Rf) / σp
```

**Description**: Measure of risk-adjusted return.

**Parameters**:
- `Rp` = Portfolio return (annualized)
- `Rf` = Risk-free rate (typically ~4% annualized)
- `σp` = Portfolio standard deviation (annualized)

**Interpretation**:
- **> 2.0**: Excellent
- **1.0-2.0**: Good
- **0.5-1.0**: Acceptable
- **< 0.5**: Suboptimal

**Example**:
- Portfolio return: 12%
- Risk-free rate: 4%
- Volatility: 15%
- Sharpe = (12% - 4%) / 15% = 0.53

**Application**:
- Portfolio performance assessment (not directly in UI, but conceptually relevant)

---

### 9. EUR Conversion

**Formula**:
```
valueEUR = CurrencyService.convert(amount, from: currency)
```

**Description**: Converts foreign currency amounts to EUR.

**Data Source**: Real-time exchange rates from European Central Bank (ECB)

**Cache**: Exchange rates are cached and periodically updated

**Application**:
- Price conversion (all assets displayed in EUR)
- Dividend conversion
- Fee conversion
- Profit/loss calculation

**Example**:
```swift
let priceUSD = 150.0
let priceEUR = CurrencyService.shared.convert(priceUSD, from: "USD")
// priceEUR ≈ 138.5 (at rate 1 EUR = 1.083 USD)
```

---

### 10. Profit/Loss Calculation

**Formulas**:
```
totalValueInEUR = currentPriceInEUR × shares
totalInvestmentInEUR = averagePriceInEUR × shares

P&L_EUR = totalValueInEUR - totalInvestmentInEUR
P&L_% = (P&L_EUR / totalInvestmentInEUR) × 100
```

**Description**: Calculates realized and unrealized profit/loss.

**Parameters**:
- `currentPriceInEUR` = Current market price in EUR
- `averagePriceInEUR` = Weighted average price of all purchases
- `shares` = Number of shares held

**Realized vs. Unrealized**:
- **Unrealized P&L**: Based on current positions
- **Realized P&L**: Based on completed sales

**Application**:
- Asset details view
- Portfolio overview
- Performance tracking

---

### 11. Average Price

**Formula**:
```
avgPrice = Σ(transactionAmount × transactionPrice) / Σ(transactionAmount)
```

**Description**: Weighted average of all purchase transactions.

**Parameters**:
- `transactionAmount` = Number of shares purchased in this transaction
- `transactionPrice` = Price per share in this transaction

**Example**:
```
Purchase 1: 10 shares at 100 EUR = 1,000 EUR
Purchase 2: 20 shares at 110 EUR = 2,200 EUR
Purchase 3: 15 shares at  90 EUR = 1,350 EUR

avgPrice = (1,000 + 2,200 + 1,350) / (10 + 20 + 15)
         = 4,550 / 45
         = 101.11 EUR
```

**Adjustment on Sales**:
- **FIFO** (First In, First Out): Oldest purchases are sold first
- **Average Cost Basis**: Average price remains unchanged

**Application**:
- P&L calculation
- Asset details (average purchase price)

---

### 12. 52-Week Position

**Formula**:
```
position = (currentPrice - fiftyTwoWeekLow) / (fiftyTwoWeekHigh - fiftyTwoWeekLow)
positionPercent = position × 100
```

**Description**: Position of current price between 52-week high and low.

**Range**: 0 (at 52-week low) to 1 (at 52-week high)

**Interpretation**:
- **0-20%**: Near 52-week low (potentially cheap)
- **40-60%**: Mid-level
- **80-100%**: Near 52-week high (potentially expensive)

**Application**:
- Asset details (technical indicators)
- Asset Score (support/resistance)

---

### 13. Relative Strength

**Formula**:
```
RS = (1 + sectorReturn) / (1 + indexReturn)
```

**Description**: Measure of sector outperformance relative to overall market.

**Parameters**:
- `sectorReturn` = Sector return over period (e.g., 3 months)
- `indexReturn` = Reference index (S&P 500) return over same period

**Interpretation**:
- **RS > 1**: Sector outperforms index
- **RS = 1**: Sector moves in sync with index
- **RS < 1**: Sector underperforms index

**Example**:
```
Technology return: +15%
S&P 500 return: +8%

RS = (1 + 0.15) / (1 + 0.08)
   = 1.15 / 1.08
   = 1.065
```
→ Technology outperforms by 6.5%

**Application**:
- Sector Rotation (sector ranking)

---

### 14. Dividend Yield

**Formula**:
```
yield = (annualDividend / currentPrice) × 100
```

**Description**: Annual dividend payout relative to current stock price.

**Parameters**:
- `annualDividend` = Sum of dividends per share in the last year
- `currentPrice` = Current stock price

**Example**:
```
Annual dividend: 4.50 EUR
Current price: 150.00 EUR

yield = (4.50 / 150.00) × 100
      = 3.0%
```

**Interpretation**:
- **> 5%**: High dividend yield (check sustainability)
- **2-5%**: Moderate dividend yield (typical)
- **< 2%**: Low dividend yield (growth stocks)

**Application**:
- Dividend calendar
- Asset details

---

### 15. Frequency Detection (Dividends)

**Formula**:
```
avgInterval = mean(intervals between consecutive payments)
```

**Description**: Detects dividend payment frequency based on historical intervals.

**Classification**:

| Average Interval | Frequency |
|------------------|-----------|
| < 45 days | Monthly |
| < 100 days | Quarterly |
| < 200 days | Semi-annual |
| < 400 days | Annual |
| ≥ 400 days | Irregular |

**Example**:
```
Payments: 01.01.2025, 01.04.2025, 01.07.2025, 01.10.2025
Intervals: 90, 91, 92 days
Average: 91 days
→ Quarterly
```

**Application**:
- Dividend calendar (frequency display)

---

### 16. Portfolio Correlation

**Formula**:
```
portfolioReturn = Σ(wᵢ × returnᵢ) for all assets
correlation = pearson(assetReturns, portfolioReturns)
```

**Description**: Correlation of an individual asset with weighted portfolio return.

**Parameters**:
- `wᵢ` = Weight of asset i in portfolio
- `returnᵢ` = Daily return of asset i
- `portfolioReturn` = Weighted sum of all asset returns

**Interpretation**:
- **High (> 0.7)**: Asset contributes little to diversification
- **Medium (0.3-0.7)**: Asset contributes moderately to diversification
- **Low (< 0.3)**: Asset contributes strongly to diversification

**Application**:
- Position Sizing (diversification assessment)
- Risk analysis

---

### 17. Marginal Risk Contribution

**Formula**:
```
MRCᵢ = (wᵢ × σᵢ × Σ(wⱼ × ρᵢⱼ × σⱼ)) / σp
```

**Description**: Contribution of an individual asset to portfolio risk.

**Parameters**:
- `wᵢ` = Weight of asset i
- `σᵢ` = Volatility of asset i
- `ρᵢⱼ` = Correlation between asset i and j
- `σp` = Portfolio volatility

**Application**:
- Risk Budget (risk contribution table)

---

### 18. Optimal Weights (Risk Parity)

**Goal**:
```
MRCᵢ = constant for all assets
```

**Description**: Each asset contributes equally to portfolio risk.

**Approximation**:
```
wᵢ ∝ 1 / σᵢ
wᵢ_normalized = (1 / σᵢ) / Σ(1 / σⱼ)
```

**Application**:
- Risk Budget (Risk Parity method)

---

### 19. Optimal Weights (Inverse Volatility)

**Formula**:
```
wᵢ = (1 / σᵢ) / Σ(1 / σⱼ)
```

**Description**: Less volatile assets receive higher weights.

**Example**:
```
Asset A: σ = 20% → 1/σ = 5.0
Asset B: σ = 40% → 1/σ = 2.5
Sum: 7.5

wA = 5.0 / 7.5 = 66.7%
wB = 2.5 / 7.5 = 33.3%
```

**Application**:
- Risk Budget (Inverse Volatility method)

---

### 20. Diversification Ratio (Max Diversification)

**Formula**:
```
DR = (Σ(wᵢ × σᵢ)) / σp
```

**Description**: Ratio between weighted average of individual volatilities and portfolio volatility.

**Goal**: Maximize DR (higher = better diversified)

**Interpretation**:
- **DR = 1**: No diversification (all perfectly correlated)
- **DR > 1**: Diversification effect present
- **DR → N**: Perfect diversification (N = number of assets)

**Application**:
- Risk Budget (Max Diversification method)
