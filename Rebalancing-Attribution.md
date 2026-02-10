# Rebalancing & Attribution

Portfolio-Rebalancing mit Zielallokation und Gewinn-/Verlustattribution. Premium-Features.

Portfolio rebalancing with target allocation and P&L attribution analysis. Premium features.

---

## 🇩🇪 Rebalancing

### Übersicht

Das Rebalancing-Feature hilft Ihnen, Ihr Portfolio systematisch an Ihre Zielallokation anzupassen. Sie können nach verschiedenen Kriterien gruppieren und Trade-Vorschläge erhalten, um Abweichungen zu korrigieren.

### Allokations-Modi

| Modus | Beschreibung |
|-------|--------------|
| **Sektor** | Gruppierung nach S&P-Sektorklassifikation (z.B. Technologie, Finanzen, Gesundheit) |
| **Region** | Gruppierung nach Land/Region basierend auf custom regionForCountry-Mapping |
| **Asset-Typ** | Gruppierung nach Anlageklasse (Aktie, ETF, Krypto) |

### Vergleichstabelle

Die Vergleichstabelle zeigt die Ist-Allokation im Vergleich zur Soll-Allokation:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Name** | Name der Gruppe (Sektor/Region/Asset-Typ) | - | Text |
| **Ist %** | Aktuelle Allokation | (Gruppenwert / Gesamtportfoliowert) × 100 | % |
| **Soll %** | Benutzerdefinierte Zielallokation | Gespeichert in UserDefaults pro Modus | % |
| **Abweichung** | Differenz zwischen Ist und Soll | Ist % - Soll % | % (mit Vorzeichen) |
| **Aktueller Wert** | Summe aller Asset-Werte in der Gruppe | Σ (Asset-Wert) | EUR |
| **Zielwert** | Berechneter Zielwert basierend auf Portfolio | Gesamtportfoliowert × (Soll % / 100) | EUR |
| **Anzahl Assets** | Anzahl der Assets in dieser Gruppe | Count | Stück |

**Abweichungs-Warnschwelle:** ±0.5% (farblich markiert bei Überschreitung)

### Ziel-Allokation Editor

Im Editor können Sie Ihre Zielallokation anpassen:

- **Prozent-Felder:** Bearbeitbare Prozentsätze pro Gruppe
- **Gleichverteilung:** Button zum automatischen Verteilen (100% / Anzahl Gruppen)
- **Summen-Validierung:** Fehleranzeige, wenn Summe ≠ 100%
- **Speicherung:** Targets werden in UserDefaults persistiert mit Key: `REBALANCING_TARGETS_{mode.rawValue}`

### Trade-Vorschläge

Das System generiert konkrete Handelsvorschläge basierend auf Abweichungen:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Aktion** | Handelsrichtung | "Kaufen" oder "Verkaufen" | Text |
| **Symbol** | Asset-Ticker | - | Text |
| **Name** | Asset-Name | - | Text |
| **Anteile** | Anzahl zu handelnder Anteile | Kauf: floor(Defizit / Preis)<br>Verkauf: min(ceil(Überschuss / Preis), Bestand) | Dezimal |
| **Preis pro Anteil** | Aktueller Marktpreis | - | EUR |
| **Gesamtbetrag** | Gesamtkosten des Trades | Anteile × Preis pro Anteil | EUR |
| **Grund** | Begründung für den Trade | "[Gruppe] untergewichtet" oder "[Gruppe] übergewichtet" | Text |

**Konfigurierbare Mindest-Handelsgröße:** 25€, 50€, 100€, 250€, 500€

### Trade-Ausführung

Vorgeschlagene Trades können direkt ausgeführt werden über:
```swift
FirebaseDataService.shared.addTransaction(_:name:isin:)
```

---

## 🇬🇧 Rebalancing

### Overview

The Rebalancing feature helps you systematically adjust your portfolio to match your target allocation. You can group by various criteria and receive trade suggestions to correct deviations.

### Allocation Modes

| Mode | Description |
|------|-------------|
| **Sector** | Grouping by S&P sector classification (e.g., Technology, Financials, Healthcare) |
| **Region** | Grouping by country/region based on custom regionForCountry mapping |
| **Asset Type** | Grouping by asset class (Stock, ETF, Crypto) |

### Comparison Table

The comparison table shows current allocation versus target allocation:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Name** | Group name (sector/region/asset type) | - | Text |
| **Current %** | Current allocation | (groupValue / totalPortfolioValue) × 100 | % |
| **Target %** | User-defined target allocation | Stored in UserDefaults per mode | % |
| **Deviation** | Difference between current and target | Current % - Target % | % (signed) |
| **Current Value** | Sum of all asset values in the group | Σ (asset value) | EUR |
| **Target Value** | Calculated target value based on portfolio | totalPortfolioValue × (Target % / 100) | EUR |
| **Asset Count** | Number of assets in this group | Count | Count |

**Deviation Warning Threshold:** ±0.5% (color-coded when exceeded)

### Target Allocation Editor

In the editor you can adjust your target allocation:

- **Percent Fields:** Editable percentage per group
- **Equal Distribution:** Button to automatically distribute evenly (100% / number of groups)
- **Sum Validation:** Error display if sum ≠ 100%
- **Persistence:** Targets are stored in UserDefaults with key: `REBALANCING_TARGETS_{mode.rawValue}`

### Trade Suggestions

The system generates concrete trade suggestions based on deviations:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Action** | Trade direction | "Buy" or "Sell" | Text |
| **Symbol** | Asset ticker | - | Text |
| **Name** | Asset name | - | Text |
| **Shares** | Number of shares to trade | Buy: floor(deficit / price)<br>Sell: min(ceil(surplus / price), holdings) | Decimal |
| **Price per Share** | Current market price | - | EUR |
| **Total Amount** | Total cost of the trade | shares × pricePerShare | EUR |
| **Reason** | Justification for the trade | "[Group] underweight" or "[Group] overweight" | Text |

**Configurable Minimum Trade Size:** 25€, 50€, 100€, 250€, 500€

### Trade Execution

Suggested trades can be executed directly via:
```swift
FirebaseDataService.shared.addTransaction(_:name:isin:)
```

---

## 🇩🇪 Attribution

### Übersicht

Die Attribution-Analyse zeigt detailliert, welche Assets, Sektoren oder Regionen am meisten zu Ihrer Gesamtperformance beigetragen haben.

### Gruppen-Modi

| Modus | Beschreibung |
|-------|--------------|
| **Asset** | Gewinn/Verlust pro einzelnem Asset |
| **Sektor** | Gewinn/Verlust summiert nach Sektor |
| **Region** | Gewinn/Verlust summiert nach Region |

### Zeiträume

| Zeitraum | Beschreibung |
|----------|--------------|
| **1M** | Letzter Monat |
| **3M** | Letzte 3 Monate |
| **6M** | Letzte 6 Monate |
| **1J** | Letztes Jahr |
| **Max** | All-Time (gesamter Zeitraum) |

### Zusammenfassung

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **G/V Gesamt** | Gesamter Gewinn oder Verlust | Σ (Asset G/V) | EUR (mit Vorzeichen) |
| **G/V Gesamt %** | Prozentuale Gesamtrendite | (G/V Gesamt / Gesamtinvestition) × 100 | % (mit Vorzeichen) |
| **Gewinner** | Anzahl profitabler Positionen | Count(G/V > 0) | Stück |
| **Verlierer** | Anzahl verlustbringender Positionen | Count(G/V < 0) | Stück |

### Detail-Tabelle

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Name** | Asset-Symbol, Sektorname oder Regionsname | - | Text |
| **G/V** | Gewinn oder Verlust | **All-Time:** Asset.profitLossEUR<br>**Period:** (aktuellerPreis - historischerPreis) × Anteile | EUR (mit Vorzeichen) |
| **G/V %** | Prozentuale Rendite | (G/V / Investment) × 100 | % (mit Vorzeichen) |
| **vs. Benchmark** | Über-/Unterperformance | G/V % - Benchmark-Rendite % | % mit Pfeil |
| **Beitrag** | Beitrag zum Gesamt-G/V | (Entry G/V / G/V Gesamt) × 100 | % |
| **Gewichtung** | Portfolio-Gewichtung | (aktueller Wert / Gesamtportfoliowert) × 100 | % |

### Benchmarks

Verfügbare Benchmarks für Vergleich:
- **S&P 500** (^GSPC)
- **NASDAQ 100** (^NDX)
- **DAX** (^GDAXI)
- **FTSE 100** (^FTSE)
- **Nikkei 225** (^N225)
- **Weitere internationale Indizes**

**Benchmark-Rendite Berechnung:**
```
((letzter Preis / erster Preis im Zeitraum) - 1) × 100
```

### Datenquellen

- **All-Time Performance:** Direkt aus `Asset.profitLossEUR`
- **Periodische Performance:** `ChartDataService.shared.getChartData()` für historische Preise am Periodenanfang

---

## 🇬🇧 Attribution

### Overview

The Attribution analysis shows in detail which assets, sectors, or regions contributed most to your overall performance.

### Group Modes

| Mode | Description |
|------|-------------|
| **Asset** | Profit/loss per individual asset |
| **Sector** | Profit/loss summed by sector |
| **Region** | Profit/loss summed by region |

### Time Ranges

| Range | Description |
|-------|-------------|
| **1M** | Last month |
| **3M** | Last 3 months |
| **6M** | Last 6 months |
| **1J** | Last year |
| **Max** | All-time (entire period) |

### Summary

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Total P&L** | Total profit or loss | Σ (asset P&L) | EUR (signed) |
| **Total P&L %** | Total percentage return | (Total P&L / Total Investment) × 100 | % (signed) |
| **Winners** | Number of profitable positions | Count(P&L > 0) | Count |
| **Losers** | Number of losing positions | Count(P&L < 0) | Count |

### Detail Table

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Name** | Asset symbol, sector name, or region name | - | Text |
| **P&L** | Profit or loss | **All-time:** Asset.profitLossEUR<br>**Period:** (currentPrice - historicalPrice) × shares | EUR (signed) |
| **P&L %** | Percentage return | (P&L / Investment) × 100 | % (signed) |
| **vs. Benchmark** | Out-/underperformance | P&L % - Benchmark Return % | % with arrow |
| **Contribution** | Contribution to total P&L | (Entry P&L / Total P&L) × 100 | % |
| **Weight** | Portfolio weight | (current value / totalPortfolioValue) × 100 | % |

### Benchmarks

Available benchmarks for comparison:
- **S&P 500** (^GSPC)
- **NASDAQ 100** (^NDX)
- **DAX** (^GDAXI)
- **FTSE 100** (^FTSE)
- **Nikkei 225** (^N225)
- **Additional international indices**

**Benchmark Return Calculation:**
```
((last price / first price in period) - 1) × 100
```

### Data Sources

- **All-Time Performance:** Directly from `Asset.profitLossEUR`
- **Periodic Performance:** `ChartDataService.shared.getChartData()` for historical prices at period start

---

*Diese Features sind Teil des Premium-Abonnements. / These features are part of the Premium subscription.*
