# Dividenden / Dividends

## 🇩🇪 Deutsch

### Übersicht

Der Dividenden-Bereich bietet umfassende Analysen und Planungstools für Dividendeneinkommen. Dies ist ein Premium-Feature und umfasst: Kalender-Übersicht, Jahresprojektionen, Wachstumsanalyse und Reinvestment-Planer.

### Kalender-Übersicht

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Gesamt [Jahr]** | Summe aller erhaltenen Dividenden im gewählten Jahr | Summe historischer Dividendenzahlungen | EUR |
| **Prognostiziert** | Summe prognostizierter zukünftiger Dividenden für das Jahr | Basierend auf erkannter Zahlungsfrequenz und letzten bekannten Beträgen | EUR |
| **Ø Rendite** | Durchschnittliche Dividendenrendite im Portfolio | Mittelwert von (annualDividend / currentPrice × 100) pro Asset | % |
| **Verfügbares Budget** | Im laufenden Jahr erhaltene Dividenden (für Reinvestition) | Summe der Dividenden im aktuellen Jahr | EUR |
| **Anzahl Zahlungen** | Anzahl der Dividendeneinträge im gewählten Jahr | Zählung der Dividendenzahlungen | Anzahl |
| **Ø Monatlich** | Durchschnittliches monatliches Dividendeneinkommen | totalHistorical / 12 | EUR |

### Monatsbalken

| Element | Beschreibung | Berechnung | Darstellung |
|---------|--------------|------------|-------------|
| **Historisch** | Tatsächlich erhaltene Dividenden pro Monat | Summe der Dividenden pro Monat | Blau |
| **Prognostiziert** | Erwartete zukünftige Dividenden pro Monat | Basierend auf erkannter Frequenz + letztem bekannten Betrag | Blau (heller) |

### Pro Dividenden-Eintrag

| Feld | Beschreibung | Berechnung | Einheit |
|------|--------------|------------|---------|
| **Symbol** | Börsenticker | - | Text |
| **Name** | Unternehmensname | - | Text |
| **Betrag** | Gesamtdividendenbetrag | amountPerShare × shares, in EUR konvertiert | EUR |
| **Pro Aktie** | Dividendenbetrag pro Aktie | - | Originalwährung |
| **Datum** | Zahlungsdatum | - | dd.MM.yyyy |
| **Währung** | Originalwährung der Zahlung | - | USD, EUR, etc. |
| **Anteile** | Anzahl gehaltener Aktien zum Zahlungszeitpunkt | - | Dezimalzahl |

### Wachstumsanalyse

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Rendite** | Aktuelle Dividendenrendite | (annualDividend / currentPrice) × 100 | % |
| **Letzte Dividende** | Letzte Dividendenzahlung pro Aktie | - | EUR |
| **Wachstumsrate** | Veränderung zum Vorjahr | ((currentYearSum - previousYearSum) / previousYearSum) × 100 | % (mit Vorzeichen) |
| **Frequenz** | Zahlungsfrequenz | Durchschnittlicher Abstand zwischen Zahlungen:<br>< 45 Tage = Monatlich<br>< 100 Tage = Vierteljährlich<br>< 200 Tage = Halbjährlich<br>< 400 Tage = Jährlich<br>Sonst = Unregelmäßig | Text |
| **Jährliche Dividende** | Summe der Pro-Aktie-Dividenden im letzten Jahr mit Daten | Summe der Dividenden pro Aktie | EUR |

### Frequenz-Erkennung (Details)

| Intervall | Frequenz | Beschreibung |
|-----------|----------|--------------|
| < 45 Tage | Monatlich | Monatliche Dividendenzahlungen |
| < 100 Tage | Vierteljährlich | Quartalsweise Zahlungen (Standard in USA) |
| < 200 Tage | Halbjährlich | Halbjährliche Zahlungen |
| < 400 Tage | Jährlich | Jährliche Dividendenzahlungen |
| ≥ 400 Tage | Unregelmäßig | Keine erkennbare Regelmäßigkeit |

### Reinvest-Planer

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Verfügbares Budget** | Für Reinvestition verfügbares Dividendeneinkommen | Summe der im laufenden Jahr erhaltenen Dividenden | EUR |
| **Symbol** | Asset für Reinvestition | - | Text |
| **Aktueller Kurs** | Aktueller Preis des Ziel-Assets | Quelle: YahooService | EUR |
| **Rendite** | Dividendenrendite des Ziel-Assets | (annualDividend / currentPrice) × 100 | % |
| **Kaufbare Anteile** | Anzahl kaufbarer Aktien mit verfügbarem Budget | floor(budget / currentPrice) | Ganzzahl |
| **Investitionsbetrag** | Tatsächlicher Investitionsbetrag | affordableShares × currentPrice | EUR |
| **Erwartete Jahresdividende** | Erwartete jährliche Dividende nach Reinvestition | affordableShares × annualDividendPerShare | EUR |

### Zeitraum

| Element | Beschreibung | Optionen |
|---------|--------------|----------|
| **Jahr-Auswahl** | Auswahl des anzuzeigenden Jahres | Letzte 5 Jahre + nächstes Jahr |

### Funktionen

- **Kalenderansicht**: Monatliche Übersicht historischer und prognostizierter Dividenden
- **Wachstumsanalyse**: Detaillierte Analyse pro Asset mit Rendite, Frequenz und Wachstumsrate
- **Projektion**: Automatische Vorhersage zukünftiger Dividenden basierend auf Historie
- **Reinvestment-Planung**: Optimierung der Dividenden-Reinvestition
- **Währungskonvertierung**: Automatische Umrechnung in EUR

### Anwendungsfälle

- **Einkommensplanung**: Monatliches Passiveinkommen planen und optimieren
- **Dividendenwachstum**: Wachstumsraten verschiedener Positionen vergleichen
- **Reinvestitionsstrategie**: Dividenden gezielt reinvestieren für Zinseszinseffekt
- **Diversifikation**: Zahlungsfrequenzen und -zeitpunkte optimieren

---

## 🇬🇧 English

### Overview

The Dividend section provides comprehensive analysis and planning tools for dividend income. This is a premium feature and includes: calendar overview, annual projections, growth analysis, and reinvestment planner.

### Calendar Overview

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Total [Year]** | Sum of all dividends received in selected year | Sum of historical dividend payments | EUR |
| **Projected** | Sum of projected future dividends for the year | Based on detected payment frequency and last known amounts | EUR |
| **Avg. Yield** | Average dividend yield across portfolio | Mean of (annualDividend / currentPrice × 100) per asset | % |
| **Available Budget** | Dividends received in current year (for reinvestment) | Sum of dividends in current year | EUR |
| **Payment Count** | Number of dividend entries in selected year | Count of dividend payments | Count |
| **Avg. Monthly** | Average monthly dividend income | totalHistorical / 12 | EUR |

### Monthly Bars

| Element | Description | Calculation | Display |
|---------|-------------|-------------|---------|
| **Historical** | Actual dividends received per month | Sum of dividends per month | Blue |
| **Projected** | Expected future dividends per month | Based on detected frequency + last known amount | Blue (lighter) |

### Per Dividend Entry

| Field | Description | Calculation | Unit |
|-------|-------------|-------------|------|
| **Symbol** | Stock ticker | - | Text |
| **Name** | Company name | - | Text |
| **Amount** | Total dividend amount | amountPerShare × shares, converted to EUR | EUR |
| **Per Share** | Dividend amount per share | - | Original currency |
| **Date** | Payment date | - | dd.MM.yyyy |
| **Currency** | Original payment currency | - | USD, EUR, etc. |
| **Shares** | Number of shares held at payment time | - | Decimal |

### Growth Analysis

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Yield** | Current dividend yield | (annualDividend / currentPrice) × 100 | % |
| **Latest Dividend** | Most recent dividend payment per share | - | EUR |
| **Growth Rate** | Year-over-year change | ((currentYearSum - previousYearSum) / previousYearSum) × 100 | % (signed) |
| **Frequency** | Payment frequency | Average interval between payments:<br>< 45 days = Monthly<br>< 100 days = Quarterly<br>< 200 days = Semi-annual<br>< 400 days = Annual<br>Else = Irregular | Text |
| **Annual Dividend** | Sum of per-share dividends in most recent year with data | Sum of dividends per share | EUR |

### Frequency Detection (Details)

| Interval | Frequency | Description |
|----------|-----------|-------------|
| < 45 days | Monthly | Monthly dividend payments |
| < 100 days | Quarterly | Quarterly payments (US standard) |
| < 200 days | Semi-annual | Semi-annual payments |
| < 400 days | Annual | Annual dividend payments |
| ≥ 400 days | Irregular | No recognizable pattern |

### Reinvestment Planner

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Available Budget** | Dividend income available for reinvestment | Sum of dividends received in current year | EUR |
| **Symbol** | Asset to reinvest in | - | Text |
| **Current Price** | Current price of target asset | Source: YahooService | EUR |
| **Yield** | Dividend yield of target asset | (annualDividend / currentPrice) × 100 | % |
| **Affordable Shares** | Number of shares affordable with available budget | floor(budget / currentPrice) | Integer |
| **Investment Amount** | Actual investment amount | affordableShares × currentPrice | EUR |
| **Expected Annual Dividend** | Expected annual dividend after reinvestment | affordableShares × annualDividendPerShare | EUR |

### Time Period

| Element | Description | Options |
|---------|--------------|---------|
| **Year Selector** | Selection of year to display | Last 5 years + next year |

### Features

- **Calendar View**: Monthly overview of historical and projected dividends
- **Growth Analysis**: Detailed per-asset analysis with yield, frequency, and growth rate
- **Projection**: Automatic prediction of future dividends based on history
- **Reinvestment Planning**: Optimization of dividend reinvestment
- **Currency Conversion**: Automatic conversion to EUR

### Use Cases

- **Income Planning**: Plan and optimize monthly passive income
- **Dividend Growth**: Compare growth rates of different positions
- **Reinvestment Strategy**: Strategically reinvest dividends for compound effect
- **Diversification**: Optimize payment frequencies and timing
