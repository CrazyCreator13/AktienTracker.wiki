# Asset Score & Ratings

KI-basiertes Asset-Bewertungssystem, Analysten-Ratings und Preis-Alarm-Management. Premium-Funktionen.

AI-based asset scoring system, analyst ratings, and price alert management. Premium features.

---

## 🇩🇪 Deutsch

### ASSET SCORE (0-100)

Der Asset Score ist eine ganzheitliche Bewertung von 0 bis 100 Punkten, die fundamentale Daten, Bewertungskennzahlen, technische Indikatoren, Risikometriken und Marktstimmung kombiniert.

#### Gesamt-Score

| Score-Bereich | Empfehlung | Farbcodierung | Bedeutung |
|---------------|------------|---------------|-----------|
| **≥ 75** | Kaufen | Dunkelgrün | Starke fundamentale und technische Signale |
| **60-74** | Kauf bei Rücksetzer | Hellgrün | Gute Qualität, auf besseren Einstieg warten |
| **50-59** | Halten | Gelb | Neutral, keine klare Richtung |
| **45-49** | Beobachten | Orange | Schwächesignale, engmaschig überwachen |
| **< 45** | Verkaufen | Rot | Multiple negative Signale |

#### Datenvollständigkeit

| Kennzahl | Beschreibung | Einheit |
|----------|--------------|---------|
| **Datenvollständigkeit** | Prozentsatz verfügbarer Datenpunkte | % |

**Interpretation**:
- **≥ 50%**: Verlässliche Bewertung möglich
- **30-50%**: Begrenzte Datenqualität, Vorsicht
- **< 30%**: Unzureichende Daten, Score nicht aussagekräftig

---

### KATEGORIE 1: FUNDAMENTAL (40% Gewichtung)

Diese Kategorie bewertet die geschäftliche Gesundheit und finanzielle Stabilität des Unternehmens.

| Kennzahl | Beschreibung | Bewertung | Einheit |
|----------|--------------|-----------|---------|
| **Umsatzwachstum** | Jährliche Wachstumsrate des Umsatzes | > 15%: Exzellent (10 Pkt)<br>5-15%: Gut (5 Pkt)<br>< 5%: Schwach (0 Pkt) | % |
| **Profitabilität (Gewinnmarge)** | Nettomarge (Net Profit Margin) | > 20%: Exzellent (10 Pkt)<br>10-20%: Gut (5 Pkt)<br>< 10%: Schwach (0 Pkt) | % |
| **Stabilität (Eigenkapitalquote)** | Eigenkapital / Bilanzsumme | > 40%: Sehr stabil (10 Pkt)<br>25-40%: Solide (5 Pkt)<br>< 25%: Riskant (0 Pkt) | % |
| **Cashflow** | Operativer Cashflow | Positiv & wachsend: 10 Pkt<br>Positiv & stabil: 5 Pkt<br>Negativ: 0 Pkt | EUR |

**Gewichtung innerhalb Fundamental**:
- Umsatzwachstum: 25%
- Profitabilität: 30%
- Stabilität: 25%
- Cashflow: 20%

**Sektor-Adjustierung**: Manche Kennzahlen werden sektorspezifisch angepasst (z.B. Technologie-Startups haben oft höhere Wachstumsraten, aber niedrigere Margen).

---

### KATEGORIE 2: BEWERTUNG (20% Gewichtung)

Diese Kategorie bewertet, ob der aktuelle Aktienkurs fair, günstig oder überteuert ist.

| Kennzahl | Beschreibung | Bewertung | Einheit |
|----------|--------------|-----------|---------|
| **KGV (Forward P/E)** | Kurs-Gewinn-Verhältnis (zukünftige Gewinne) | < 15: Günstig (10 Pkt)<br>15-30: Fair (5 Pkt)<br>> 30: Teuer (0 Pkt) | Ratio |
| **PEG Ratio** | KGV / Gewinnwachstumsrate | < 1: Unterbewertet (10 Pkt)<br>1-2: Fair (5 Pkt)<br>> 2: Überbewertet (0 Pkt) | Ratio |
| **Sektor-Vergleich** | KGV vs. Sektordurchschnitt | Unter Sektordurchschnitt: 10 Pkt<br>Im Durchschnitt: 5 Pkt<br>Über Durchschnitt: 0 Pkt | Relativ |

**Gewichtung innerhalb Bewertung**:
- Forward P/E: 40%
- PEG Ratio: 40%
- Sektor-Vergleich: 20%

**Berechnung PEG Ratio**:
```
PEG = Forward P/E / Expected EPS Growth Rate
```

**Interpretation**:
- **PEG < 1**: Aktie ist unterbewertet relativ zum Wachstum
- **PEG = 1**: Faire Bewertung
- **PEG > 2**: Überteuert oder Wachstumserwartungen zu niedrig

---

### KATEGORIE 3: TECHNIK (20% Gewichtung)

Diese Kategorie analysiert Kurstrends und technische Indikatoren.

| Kennzahl | Beschreibung | Bewertung | Einheit |
|----------|--------------|-----------|---------|
| **MA50 (50-Tage-Durchschnitt)** | Kurs relativ zum 50-Tage gleitenden Durchschnitt | Kurs > MA50: 5 Pkt<br>Kurs < MA50: 0 Pkt | % Abweichung |
| **MA200 (200-Tage-Durchschnitt)** | Kurs relativ zum 200-Tage gleitenden Durchschnitt | Kurs > MA200: 5 Pkt<br>Kurs < MA200: 0 Pkt | % Abweichung |
| **RSI (Relative Strength Index)** | Momentum-Indikator | < 30: Überverkauft, Kaufsignal (10 Pkt)<br>30-70: Neutral (5 Pkt)<br>> 70: Überkauft, Verkaufssignal (0 Pkt) | Index (0-100) |
| **Support/Resistance** | Nähe zu wichtigen Unterstützungs-/Widerstandszonen | Nahe Support: 10 Pkt<br>Neutral: 5 Pkt<br>Nahe Resistance: 0 Pkt | - |

**Gewichtung innerhalb Technik**:
- MA50: 25%
- MA200: 25%
- RSI: 30%
- Support/Resistance: 20%

**RSI-Berechnung**:
```
RSI = 100 - (100 / (1 + RS))
RS = Average Gain / Average Loss (über 14 Perioden)
```

**Golden Cross / Death Cross**:
- **Golden Cross**: MA50 kreuzt MA200 nach oben → Bullish Signal (Bonus +5 Pkt)
- **Death Cross**: MA50 kreuzt MA200 nach unten → Bearish Signal (Abzug -5 Pkt)

---

### KATEGORIE 4: RISIKO (10% Gewichtung)

Diese Kategorie bewertet die Volatilität und das Marktrisiko des Assets.

| Kennzahl | Beschreibung | Bewertung | Einheit |
|----------|--------------|-----------|---------|
| **Volatilität (ATR)** | Average True Range (14 Tage) | < 2%: Ruhig (10 Pkt)<br>2-5%: Normal (5 Pkt)<br>> 5%: Volatil (0 Pkt) | % |
| **Beta** | Volatilität relativ zum Gesamtmarkt | < 1: Defensiv (10 Pkt)<br>1-1.5: Markt-konform (5 Pkt)<br>> 1.5: Aggressiv (0 Pkt) | Faktor |

**Gewichtung innerhalb Risiko**:
- Volatilität (ATR): 60%
- Beta: 40%

**Beta-Interpretation**:
- **Beta < 1**: Asset schwankt weniger als der Markt (defensiv)
- **Beta = 1**: Asset bewegt sich synchron mit dem Markt
- **Beta > 1**: Asset ist volatiler als der Markt (aggressiv)

**Beispiel**:
- Beta 0.8: Wenn Markt um 10% fällt, fällt Asset um ~8%
- Beta 1.5: Wenn Markt um 10% fällt, fällt Asset um ~15%

---

### KATEGORIE 5: STIMMUNG (10% Gewichtung)

Diese Kategorie erfasst die Meinung von Analysten und die allgemeine Marktstimmung.

| Kennzahl | Beschreibung | Bewertung | Einheit |
|----------|--------------|-----------|---------|
| **Analysten-Rating** | Konsensus-Rating von Analysten | 1.0-1.5: Strong Buy (10 Pkt)<br>1.5-2.5: Buy (7 Pkt)<br>2.5-3.5: Hold (5 Pkt)<br>3.5-4.5: Sell (2 Pkt)<br>4.5-5.0: Strong Sell (0 Pkt) | Skala 1-5 |
| **Marktstimmung** | Allgemeine Marktstimmung (VIX, Sentiment-Indikatoren) | Sehr positiv: 5 Pkt<br>Neutral: 2.5 Pkt<br>Sehr negativ: 0 Pkt | - |

**Gewichtung innerhalb Stimmung**:
- Analysten-Rating: 70%
- Marktstimmung: 30%

---

## ANALYSTEN-RATINGS

Zusammenfassung der Empfehlungen professioneller Analysten von führenden Banken und Research-Firmen.

### Rating-Skala

| Rating | Wert | Bedeutung | Erwartung |
|--------|------|-----------|-----------|
| **Strong Buy** | 1.0 | Starke Kaufempfehlung | Signifikantes Aufwärtspotenzial (>20%) |
| **Buy** | 2.0 | Kaufempfehlung | Moderates Aufwärtspotenzial (10-20%) |
| **Hold** | 3.0 | Halten | Begrenztes Potenzial (-5% bis +10%) |
| **Sell** | 4.0 | Verkaufsempfehlung | Abwärtspotenzial (-10% bis -20%) |
| **Strong Sell** | 5.0 | Starke Verkaufsempfehlung | Signifikantes Abwärtspotenzial (< -20%) |

**Konsensus-Rating**: Durchschnitt aller Analysten-Ratings (z.B. 1.8 = zwischen Strong Buy und Buy)

### Asset-Details

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Empfehlung** | Konsensus von Strong Buy bis Strong Sell | Durchschnitt aller Analysten-Ratings | Skala 1.0-5.0 |
| **Anzahl Analysten** | Wie viele Analysten dieses Asset abdecken | Zählung | Anzahl |
| **Durchschnittliches Kursziel** | Mittleres Kursziel aller Analysten | Arithmetisches Mittel aller Kursziele | EUR |
| **Potenzial** | Aufwärtspotenzial zum aktuellen Kurs | ((targetPrice - currentPrice) / currentPrice) × 100 | % (mit Vorzeichen) |
| **Rating-Änderung** | Ob Empfehlung kürzlich geändert wurde | Vergleich mit vorherigem Konsensus | ↑ / ↓ / - |

### Balkenvisualisierung

Zeigt die Verteilung der Analysten-Meinungen:

| Kategorie | Farbe | Beschreibung |
|-----------|-------|--------------|
| **Strong Buy** | Dunkelgrün | Anzahl Analysten mit starker Kaufempfehlung |
| **Buy** | Hellgrün | Anzahl Analysten mit Kaufempfehlung |
| **Hold** | Grau | Anzahl Analysten mit Halte-Empfehlung |
| **Sell** | Hellorange | Anzahl Analysten mit Verkaufsempfehlung |
| **Strong Sell** | Rot | Anzahl Analysten mit starker Verkaufsempfehlung |

**Beispiel**:
```
Strong Buy: ████████████ 12
Buy:        ████████ 8
Hold:       ████ 4
Sell:       ██ 2
Strong Sell: █ 1
```

### Filter-Optionen

| Filter | Beschreibung |
|--------|--------------|
| **Alle** | Zeigt alle verfügbaren Assets mit Analysten-Coverage |
| **Portfolio** | Nur Assets, die sich im Portfolio befinden |
| **Watchlist** | Nur Assets auf der Watchlist |
| **Geändert** | Nur Assets, deren Rating sich kürzlich geändert hat |

### Sortierung

| Sortierung | Beschreibung |
|------------|--------------|
| **Empfehlung** | Nach Konsensus-Rating (aufsteigend: Strong Buy zuerst) |
| **Potenzial** | Nach Aufwärtspotenzial (absteigend: höchstes Potenzial zuerst) |
| **Name** | Alphabetisch nach Asset-Symbol |
| **Analysten** | Nach Anzahl der Analysten (absteigend: meiste Coverage zuerst) |

---

## PREIS-ALARME

Automatische Benachrichtigungen bei Erreichen definierter Bedingungen. Dual-Delivery: System-Benachrichtigung + In-App-Toast.

### 6 Alarm-Typen

| Typ | Beschreibung | Eingabe | Auslöser |
|-----|--------------|---------|----------|
| **Kurs über X** | Benachrichtigung, wenn Kurs über Zielwert steigt | EUR | currentPrice > targetValue |
| **Kurs unter X** | Benachrichtigung, wenn Kurs unter Zielwert fällt | EUR | currentPrice < targetValue |
| **Portfolio-Verlust >X%** | Benachrichtigung bei Portfolio-Verlust | % | totalProfitLossPercent < -targetValue |
| **Portfolio-Gewinn >X%** | Benachrichtigung bei Portfolio-Gewinn | % | totalProfitLossPercent > targetValue |
| **Earnings-Erinnerung** | Benachrichtigung vor Quartalsbericht | Tage vorher | earningsDate - today ≤ reminderDays |
| **Dividenden-Erinnerung** | Benachrichtigung vor Dividendenzahlung | Tage vorher | dividendDate - today ≤ reminderDays |

### 4 Status

| Status | Beschreibung | Symbol |
|--------|--------------|--------|
| **Aktiv** | Alarm überwacht Bedingung | 🟢 |
| **Pausiert** | Alarm temporär deaktiviert | ⏸️ |
| **Ausgelöst** | Alarm-Bedingung wurde erfüllt | 🔔 |
| **Abgelaufen** | Alarm ist abgelaufen (nur für zeitbasierte) | ⏱️ |

### Alarm-Details

| Feld | Beschreibung | Typ | Einheit |
|------|--------------|-----|---------|
| **Asset Symbol** | Welches Asset überwacht werden soll | Text | - |
| **Zielwert** | Schwellenwert für Alarm | Dezimal | EUR oder % |
| **Wiederholen** | Ob Alarm sich nach Auslösung reaktiviert | Boolean | Ja/Nein |
| **Notiz** | Optionale Notiz zum Alarm | Text | - |
| **Erstellt** | Erstellungsdatum des Alarms | Datum | - |

### Benachrichtigungs-Beispiele

**Kurs über X**:
```
🔔 Preisalarm für AAPL
Kurs: 185,50 EUR (Ziel: 180,00 EUR)
```

**Portfolio-Verlust**:
```
⚠️ Portfolio-Alarm
Gesamtverlust: -12,3% (Schwelle: -10,0%)
```

**Earnings-Erinnerung**:
```
📅 Earnings-Erinnerung für MSFT
Quartalsbericht in 2 Tagen (12.02.2026)
```

**Dividenden-Erinnerung**:
```
💰 Dividenden-Erinnerung für JNJ
Ex-Dividenden-Datum morgen (11.02.2026)
Erwartete Dividende: 1,19 USD
```

### Alarm-Historie

Liste aller ausgelösten Alarme mit:
- **Asset**: Symbol des Assets
- **Typ**: Art des Alarms
- **Ausgelöst am**: Zeitstempel der Auslösung
- **Wert**: Wert zum Zeitpunkt der Auslösung
- **Zielwert**: Definierter Schwellenwert

**Sortierung**: Neueste zuerst (absteigende Zeitstempel)

---

## 🇬🇧 English

### ASSET SCORE (0-100)

The Asset Score is a holistic rating from 0 to 100 points that combines fundamental data, valuation metrics, technical indicators, risk metrics, and market sentiment.

#### Overall Score

| Score Range | Recommendation | Color Coding | Meaning |
|-------------|----------------|--------------|---------|
| **≥ 75** | Strong Buy | Dark Green | Strong fundamental and technical signals |
| **60-74** | Buy on Dip | Light Green | Good quality, wait for better entry |
| **50-59** | Hold | Yellow | Neutral, no clear direction |
| **45-49** | Watch | Orange | Weakness signals, monitor closely |
| **< 45** | Sell | Red | Multiple negative signals |

#### Data Completeness

| Metric | Description | Unit |
|--------|-------------|------|
| **Data Completeness** | Percentage of available data points | % |

**Interpretation**:
- **≥ 50%**: Reliable assessment possible
- **30-50%**: Limited data quality, caution
- **< 30%**: Insufficient data, score not meaningful

---

### CATEGORY 1: FUNDAMENTAL (40% Weight)

This category assesses the business health and financial stability of the company.

| Metric | Description | Rating | Unit |
|--------|-------------|--------|------|
| **Revenue Growth** | Annual revenue growth rate | > 15%: Excellent (10 pts)<br>5-15%: Good (5 pts)<br>< 5%: Weak (0 pts) | % |
| **Profitability (Profit Margin)** | Net profit margin | > 20%: Excellent (10 pts)<br>10-20%: Good (5 pts)<br>< 10%: Weak (0 pts) | % |
| **Stability (Equity Ratio)** | Equity / Total Assets | > 40%: Very stable (10 pts)<br>25-40%: Solid (5 pts)<br>< 25%: Risky (0 pts) | % |
| **Cash Flow** | Operating cash flow | Positive & growing: 10 pts<br>Positive & stable: 5 pts<br>Negative: 0 pts | EUR |

**Weighting within Fundamental**:
- Revenue Growth: 25%
- Profitability: 30%
- Stability: 25%
- Cash Flow: 20%

**Sector Adjustment**: Some metrics are adjusted sector-specifically (e.g., tech startups often have higher growth rates but lower margins).

---

### CATEGORY 2: VALUATION (20% Weight)

This category assesses whether the current stock price is fair, cheap, or overpriced.

| Metric | Description | Rating | Unit |
|--------|-------------|--------|------|
| **P/E (Forward)** | Price-to-Earnings ratio (future earnings) | < 15: Cheap (10 pts)<br>15-30: Fair (5 pts)<br>> 30: Expensive (0 pts) | Ratio |
| **PEG Ratio** | P/E / Earnings growth rate | < 1: Undervalued (10 pts)<br>1-2: Fair (5 pts)<br>> 2: Overvalued (0 pts) | Ratio |
| **Sector Comparison** | P/E vs. sector average | Below sector avg: 10 pts<br>At average: 5 pts<br>Above average: 0 pts | Relative |

**Weighting within Valuation**:
- Forward P/E: 40%
- PEG Ratio: 40%
- Sector Comparison: 20%

**PEG Ratio Calculation**:
```
PEG = Forward P/E / Expected EPS Growth Rate
```

**Interpretation**:
- **PEG < 1**: Stock is undervalued relative to growth
- **PEG = 1**: Fair valuation
- **PEG > 2**: Overpriced or growth expectations too low

---

### CATEGORY 3: TECHNICAL (20% Weight)

This category analyzes price trends and technical indicators.

| Metric | Description | Rating | Unit |
|--------|-------------|--------|------|
| **MA50 (50-Day Average)** | Price relative to 50-day moving average | Price > MA50: 5 pts<br>Price < MA50: 0 pts | % Deviation |
| **MA200 (200-Day Average)** | Price relative to 200-day moving average | Price > MA200: 5 pts<br>Price < MA200: 0 pts | % Deviation |
| **RSI (Relative Strength Index)** | Momentum indicator | < 30: Oversold, buy signal (10 pts)<br>30-70: Neutral (5 pts)<br>> 70: Overbought, sell signal (0 pts) | Index (0-100) |
| **Support/Resistance** | Proximity to key support/resistance zones | Near support: 10 pts<br>Neutral: 5 pts<br>Near resistance: 0 pts | - |

**Weighting within Technical**:
- MA50: 25%
- MA200: 25%
- RSI: 30%
- Support/Resistance: 20%

**RSI Calculation**:
```
RSI = 100 - (100 / (1 + RS))
RS = Average Gain / Average Loss (over 14 periods)
```

**Golden Cross / Death Cross**:
- **Golden Cross**: MA50 crosses MA200 upward → Bullish signal (Bonus +5 pts)
- **Death Cross**: MA50 crosses MA200 downward → Bearish signal (Penalty -5 pts)

---

### CATEGORY 4: RISK (10% Weight)

This category assesses the volatility and market risk of the asset.

| Metric | Description | Rating | Unit |
|--------|-------------|--------|------|
| **Volatility (ATR)** | Average True Range (14 days) | < 2%: Calm (10 pts)<br>2-5%: Normal (5 pts)<br>> 5%: Volatile (0 pts) | % |
| **Beta** | Volatility relative to overall market | < 1: Defensive (10 pts)<br>1-1.5: Market-conform (5 pts)<br>> 1.5: Aggressive (0 pts) | Factor |

**Weighting within Risk**:
- Volatility (ATR): 60%
- Beta: 40%

**Beta Interpretation**:
- **Beta < 1**: Asset fluctuates less than the market (defensive)
- **Beta = 1**: Asset moves in sync with the market
- **Beta > 1**: Asset is more volatile than the market (aggressive)

**Example**:
- Beta 0.8: If market falls 10%, asset falls ~8%
- Beta 1.5: If market falls 10%, asset falls ~15%

---

### CATEGORY 5: SENTIMENT (10% Weight)

This category captures analyst opinion and general market sentiment.

| Metric | Description | Rating | Unit |
|--------|-------------|--------|------|
| **Analyst Rating** | Consensus rating from analysts | 1.0-1.5: Strong Buy (10 pts)<br>1.5-2.5: Buy (7 pts)<br>2.5-3.5: Hold (5 pts)<br>3.5-4.5: Sell (2 pts)<br>4.5-5.0: Strong Sell (0 pts) | Scale 1-5 |
| **Market Sentiment** | Overall market sentiment (VIX, sentiment indicators) | Very positive: 5 pts<br>Neutral: 2.5 pts<br>Very negative: 0 pts | - |

**Weighting within Sentiment**:
- Analyst Rating: 70%
- Market Sentiment: 30%

---

## ANALYST RATINGS

Summary of recommendations from professional analysts at leading banks and research firms.

### Rating Scale

| Rating | Value | Meaning | Expectation |
|--------|-------|---------|-------------|
| **Strong Buy** | 1.0 | Strong buy recommendation | Significant upside potential (>20%) |
| **Buy** | 2.0 | Buy recommendation | Moderate upside potential (10-20%) |
| **Hold** | 3.0 | Hold | Limited potential (-5% to +10%) |
| **Sell** | 4.0 | Sell recommendation | Downside potential (-10% to -20%) |
| **Strong Sell** | 5.0 | Strong sell recommendation | Significant downside potential (< -20%) |

**Consensus Rating**: Average of all analyst ratings (e.g., 1.8 = between Strong Buy and Buy)

### Asset Details

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Recommendation** | Consensus from Strong Buy to Strong Sell | Average of all analyst ratings | Scale 1.0-5.0 |
| **Number of Analysts** | How many analysts cover this stock | Count | Number |
| **Average Target Price** | Mean analyst price target | Arithmetic mean of all price targets | EUR |
| **Upside Potential** | Upside potential to current price | ((targetPrice - currentPrice) / currentPrice) × 100 | % (signed) |
| **Rating Change** | Whether recommendation changed recently | Comparison with previous consensus | ↑ / ↓ / - |

### Bar Visualization

Shows the distribution of analyst opinions:

| Category | Color | Description |
|----------|-------|-------------|
| **Strong Buy** | Dark Green | Number of analysts with strong buy recommendation |
| **Buy** | Light Green | Number of analysts with buy recommendation |
| **Hold** | Gray | Number of analysts with hold recommendation |
| **Sell** | Light Orange | Number of analysts with sell recommendation |
| **Strong Sell** | Red | Number of analysts with strong sell recommendation |

**Example**:
```
Strong Buy: ████████████ 12
Buy:        ████████ 8
Hold:       ████ 4
Sell:       ██ 2
Strong Sell: █ 1
```

### Filter Options

| Filter | Description |
|--------|-------------|
| **All** | Shows all available assets with analyst coverage |
| **Portfolio** | Only assets in the portfolio |
| **Watchlist** | Only assets on the watchlist |
| **Changed** | Only assets whose rating changed recently |

### Sorting

| Sort | Description |
|------|-------------|
| **Recommendation** | By consensus rating (ascending: Strong Buy first) |
| **Potential** | By upside potential (descending: highest potential first) |
| **Name** | Alphabetically by asset symbol |
| **Analysts** | By number of analysts (descending: most coverage first) |

---

## PRICE ALERTS

Automatic notifications when defined conditions are met. Dual delivery: system notification + in-app toast.

### 6 Alert Types

| Type | Description | Input | Trigger |
|------|-------------|-------|---------|
| **Price Above X** | Notification when price rises above target | EUR | currentPrice > targetValue |
| **Price Below X** | Notification when price falls below target | EUR | currentPrice < targetValue |
| **Portfolio Loss >X%** | Notification on portfolio loss | % | totalProfitLossPercent < -targetValue |
| **Portfolio Gain >X%** | Notification on portfolio gain | % | totalProfitLossPercent > targetValue |
| **Earnings Reminder** | Notification before earnings report | Days before | earningsDate - today ≤ reminderDays |
| **Dividend Reminder** | Notification before dividend payment | Days before | dividendDate - today ≤ reminderDays |

### 4 Statuses

| Status | Description | Symbol |
|--------|-------------|--------|
| **Active** | Alert is monitoring condition | 🟢 |
| **Paused** | Alert temporarily disabled | ⏸️ |
| **Triggered** | Alert condition was met | 🔔 |
| **Expired** | Alert has expired (only for time-based) | ⏱️ |

### Alert Details

| Field | Description | Type | Unit |
|-------|-------------|------|------|
| **Asset Symbol** | Which asset to monitor | Text | - |
| **Target Value** | Threshold value for alert | Decimal | EUR or % |
| **Repeating** | Whether alert reactivates after triggering | Boolean | Yes/No |
| **Note** | Optional note for alert | Text | - |
| **Created** | Alert creation date | Date | - |

### Notification Examples

**Price Above X**:
```
🔔 Price Alert for AAPL
Price: 185.50 EUR (Target: 180.00 EUR)
```

**Portfolio Loss**:
```
⚠️ Portfolio Alert
Total Loss: -12.3% (Threshold: -10.0%)
```

**Earnings Reminder**:
```
📅 Earnings Reminder for MSFT
Earnings report in 2 days (12.02.2026)
```

**Dividend Reminder**:
```
💰 Dividend Reminder for JNJ
Ex-dividend date tomorrow (11.02.2026)
Expected dividend: 1.19 USD
```

### Alert History

List of all triggered alerts with:
- **Asset**: Asset symbol
- **Type**: Alert type
- **Triggered At**: Trigger timestamp
- **Value**: Value at time of trigger
- **Target Value**: Defined threshold

**Sorting**: Newest first (descending timestamps)
