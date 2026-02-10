# Portfolio

## 🇩🇪 Deutsch

Die Portfolio-Ansicht bietet eine detaillierte Übersicht über alle Assets mit umfangreicher Tabelle, Charts, technischen Indikatoren und Detail-Panels.

### Asset-Tabelle

Die Haupttabelle zeigt alle Portfolio-Positionen mit allen wichtigen Kennzahlen:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **ASSET** | Symbol + Unternehmensname mit Logo | Ticker-Symbol, Firmenname, Logo-Icon | Text |
| **Kauf-Badge** | Anzahl Kauf-Transaktionen für dieses Asset | Zählung aller Transaktionen vom Typ "Kauf" | Anzahl |
| **MENGE** | Anzahl gehaltener Anteile | Summe aus allen Transaktionen (Käufe - Verkäufe) | Dezimal |
| **INVEST** | Gesamtinvestierter Betrag | averagePriceInEUR × shares | EUR |
| **Ø PREIS** | Durchschnittlicher Kaufpreis pro Anteil | Gewichteter Durchschnitt aus allen Kauf-Transaktionen, konvertiert zu EUR | EUR |
| **KURS** | Aktueller Marktpreis | Quelle: YahooService Echtzeit-/Verzögerte Daten | EUR |
| **WERT** | Aktueller Positionswert | currentPriceInEUR × shares | EUR |
| **G/V €** | Absoluter Gewinn/Verlust | WERT - INVEST (totalValueInEUR - totalInvestmentInEUR) | EUR (vorzeichen, grün/rot) |
| **G/V %** | Prozentualer Gewinn/Verlust | (profitLossEUR / totalInvestmentInEUR) × 100 | % (vorzeichen, farbig) |
| **Live / 15 Min. Badge** | Indikator für Datenaktualität | "Live" für Echtzeitzugriff, "15 Min." für verzögerte Kurse | Badge |

### Chart-Bereich

Der Chart-Bereich bietet umfangreiche technische Analyse-Tools:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Candlestick-Chart** | Open/High/Low/Close Preisverlauf | Quelle: ChartDataService | Visuell |
| **SMA** | Simple Moving Average (Gleitender Durchschnitt) | Durchschnittlicher Schlusskurs über N Perioden<br>Perioden: 20, 50, 200 Tage | Preis |
| **EMA** | Exponential Moving Average | Gewichteter gleitender Durchschnitt mit mehr Gewicht auf neuere Preise | Preis |
| **RSI** | Relative Strength Index | Momentum-Oszillator (0-100)<br>>70 = überkauft, <30 = überverkauft | Index |
| **MACD** | Moving Average Convergence Divergence | Trendfolge-Momentum-Indikator<br>Differenz zwischen schneller und langsamer EMA | Wert |
| **Bollinger Bänder** | Volatilitätsbänder | ±2 Standardabweichungen vom 20-Tage-SMA | Preis |
| **Volumen** | Handelsvolumen | Volumenbalken unterhalb des Preis-Charts | Anzahl |

### Detail-Panel

Das Detail-Panel zeigt zusätzliche Informationen zum ausgewählten Asset:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **52-Wochen-Bereich** | Niedrigster und höchster Preis der letzten 52 Wochen | Zeigt aktuelle Position als Fortschrittsbalken<br>fiftyTwoWeekPosition = (currentPrice - low) / (high - low) | EUR-Bereich + % Position |
| **Asset Score** | KI-basierte zusammengesetzte Bewertung | Composite Rating 0-100 aus mehreren Faktoren<br>Siehe Asset Score & Ratings Seite für vollständige Aufschlüsselung | Score (0-100) |
| **Empfehlung** | Ableitung aus Asset Score | ≥75: Kaufen<br>60-74: Kauf bei Rücksetzer<br>50-59: Halten<br>45-49: Beobachten<br><45: Verkaufen | Empfehlung |
| **Datenvollständigkeit** | Prozentsatz verfügbarer Datenpunkte für Score-Berechnung | ≥50% gilt als zuverlässig | % |

### Detail-Sheet (Modal)

Das Detail-Sheet bietet eine detaillierte Transaktionsübersicht:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Anteile** | Gesamtzahl gehaltener Anteile | Summe aus allen Transaktionen | Dezimal |
| **Invest** | Gesamtinvestition | Summe aus (Kaufpreis × Anteile) für alle Käufe | EUR |
| **Wert** | Aktueller Gesamtwert | currentPriceInEUR × shares | EUR |
| **G/V** | Gewinn/Verlust mit Farbcodierung | Wert - Invest<br>Grün bei Gewinn, Rot bei Verlust | EUR (vorzeichen) |
| **Kategorie** | Asset-Typ Auswahl | Picker für Aktie/ETF/Krypto | Kategorie |
| **52-Wochen-Bereich** | Wie im Detail-Panel | Mit zusätzlichem Label "Aktuell: X%" | EUR + % |
| **Transaktionsliste** | Alle Transaktionen für dieses Asset | Liste mit:<br>- Typ-Icon (Kauf/Verkauf)<br>- Datum<br>- Menge × Preis<br>- Gebühren<br>- Gesamtsumme | Liste |

### Zusätzliche Funktionen

| Funktion | Beschreibung | Einheit |
|----------|--------------|---------|
| **Such-/Filterleiste** | Filtert Asset-Tabelle nach Symbol oder Name | Text-Eingabe |
| **Sortierung** | Sortierung nach jeder Spalte (auf-/absteigend) | Toggle |
| **Auswahl-Modus** | Mehrfach-Auswahl für Batch-Operationen | Checkbox |
| **Kontextmenü** | Rechtsklick-Menü für schnelle Aktionen (Bearbeiten, Löschen, Details) | Menü |

---

## 🇬🇧 English

The Portfolio view provides a detailed overview of all assets with comprehensive table, charts, technical indicators, and detail panels.

### Asset Table

The main table displays all portfolio positions with all important metrics:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **ASSET** | Symbol + company name with logo | Ticker symbol, company name, logo icon | Text |
| **Buy Badge** | Number of buy transactions for this asset | Count of all transactions with type "Buy" | Count |
| **SHARES** | Number of shares held | Sum of all transactions (buys - sells) | Decimal |
| **INVEST** | Total invested amount | averagePriceInEUR × shares | EUR |
| **AVG PRICE** | Average purchase price per share | Weighted average from all buy transactions, converted to EUR | EUR |
| **PRICE** | Current market price | Source: YahooService real-time/delayed data | EUR |
| **VALUE** | Current position value | currentPriceInEUR × shares | EUR |
| **P&L €** | Absolute profit/loss | VALUE - INVEST (totalValueInEUR - totalInvestmentInEUR) | EUR (signed, green/red) |
| **P&L %** | Percentage profit/loss | (profitLossEUR / totalInvestmentInEUR) × 100 | % (signed, colored) |
| **Live / 15 Min. Badge** | Data freshness indicator | "Live" for real-time access, "15 Min." for delayed quotes | Badge |

### Chart Area

The chart area offers comprehensive technical analysis tools:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Candlestick Chart** | Open/High/Low/Close price history | Source: ChartDataService | Visual |
| **SMA** | Simple Moving Average | Average closing price over N periods<br>Periods: 20, 50, 200 days | Price |
| **EMA** | Exponential Moving Average | Weighted moving average giving more weight to recent prices | Price |
| **RSI** | Relative Strength Index | Momentum oscillator (0-100)<br>>70 = overbought, <30 = oversold | Index |
| **MACD** | Moving Average Convergence Divergence | Trend-following momentum indicator<br>Difference between fast and slow EMA | Value |
| **Bollinger Bands** | Volatility bands | ±2 standard deviations from 20-day SMA | Price |
| **Volume** | Trading volume | Volume bars below price chart | Count |

### Detail Panel

The detail panel shows additional information about the selected asset:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **52-Week Range** | Lowest and highest price in last 52 weeks | Shows current position as progress bar<br>fiftyTwoWeekPosition = (currentPrice - low) / (high - low) | EUR range + % position |
| **Asset Score** | AI-based composite rating | Composite rating 0-100 from multiple factors<br>See Asset Score & Ratings page for full breakdown | Score (0-100) |
| **Recommendation** | Derived from Asset Score | ≥75: Buy<br>60-74: Buy on Dip<br>50-59: Hold<br>45-49: Watch<br><45: Sell | Recommendation |
| **Data Completeness** | Percentage of available data points for score calculation | ≥50% considered reliable | % |

### Detail Sheet (Modal)

The detail sheet provides a detailed transaction overview:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Shares** | Total shares held | Sum of all transactions | Decimal |
| **Invest** | Total investment | Sum of (purchase price × shares) for all buys | EUR |
| **Value** | Current total value | currentPriceInEUR × shares | EUR |
| **P&L** | Profit/loss with color coding | Value - Invest<br>Green for profit, red for loss | EUR (signed) |
| **Category** | Asset type picker | Picker for Stock/ETF/Crypto | Category |
| **52-Week Range** | Same as detail panel | With additional label "Current: X%" | EUR + % |
| **Transaction List** | All transactions for this asset | List with:<br>- Type icon (Buy/Sell)<br>- Date<br>- Amount × Price<br>- Fees<br>- Total | List |

### Additional Features

| Feature | Description | Unit |
|---------|-------------|------|
| **Search/Filter Bar** | Filters asset table by symbol or name | Text input |
| **Sorting** | Sort by any column (ascending/descending) | Toggle |
| **Selection Mode** | Multiple selection for batch operations | Checkbox |
| **Context Menu** | Right-click menu for quick actions (Edit, Delete, Details) | Menu |
