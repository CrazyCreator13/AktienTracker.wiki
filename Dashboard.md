# Dashboard

## 🇩🇪 Deutsch

Das Dashboard ist die Hauptübersicht der App und bietet einen schnellen Einblick in alle wichtigen Portfolio-Kennzahlen, Charts und Marktinformationen.

### Hero Card

Die Hero Card zeigt die wichtigsten Portfolio-Metriken auf einen Blick:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Portfoliowert** | Gesamtwert aller Positionen | Summe aus (Anzahl Anteile × aktueller Preis in EUR) für alle Assets | EUR |
| **Heute** | Tägliche Portfolio-Veränderung | Summe aus (tägliche Änderung pro Anteil × Anzahl Anteile) für alle Assets | EUR + % |
| **Investiert** | Gesamtes investiertes Kapital | Summe aus (Durchschnittspreis × Anzahl Anteile) für alle Assets | EUR |
| **G/V** | Gesamtgewinn/-verlust | Portfoliowert - Investiert<br>Prozentual: (G/V / Investiert) × 100 | EUR + % |
| **Aktien** | Anzahl Aktien im Portfolio | Anzahl der Assets vom Typ "Aktie" mit Anteilen > 0 | Anzahl |
| **ETFs** | Anzahl ETFs im Portfolio | Anzahl der Assets vom Typ "ETF" mit Anteilen > 0 | Anzahl |
| **Krypto** | Anzahl Kryptowährungen | Anzahl der Assets vom Typ "Krypto" mit Anteilen > 0 | Anzahl |
| **Watchlist** | Anzahl beobachteter Assets | Anzahl der Assets auf der Watchlist | Anzahl |

### Fortschrittsbalken

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Fortschrittsbalken** | Visualisiert Portfoliowert relativ zur Investition | Skalenmaximum = max(Portfoliowert, Investiert) × 1,3<br>Grün bei Gewinn, Rot bei Verlust<br>Balken erreicht nie volle Breite | Visuell |
| **Investitions-Marker** | Vertikale Linie zeigt investierten Betrag auf Skala | Position: Investiert / Skalenmaximum | Position |

### Portfolio-Verlauf

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Chart-Wert** | Gewichteter Portfoliowert über Zeit | Gewichteter Durchschnitt der Top 5 Assets nach Wert, skaliert auf Portfolio-Gesamtwert | EUR |
| **Zeiträume** | Verfügbare Zeitfenster | 1T (1 Tag, HH:mm), 1W (1 Woche), 1M (1 Monat), 3M, 6M, 1J (1 Jahr), Max | Zeitraum |
| **Invest-Linie** | Zeigt kumulierte Investition über Zeit | Gestrichelte Linie: Summe aus allen Kauf-/Verkaufs-Transaktionen chronologisch | EUR |
| **Perioden-G/V** | Gewinn/Verlust für gewählten Zeitraum | Letzter Chart-Wert - Erster Chart-Wert | EUR + % |
| **Hover-Tooltip** | Zeigt Details bei Maus-Hover | Datum + Portfoliowert + Investitionswert an Cursor-Position | Info |

### Top & Flop

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Top 3 Gewinner** | Assets mit höchster täglicher Veränderung | Top 3 Assets sortiert nach täglicher % oder EUR-Änderung (umschaltbar) | % oder EUR |
| **Top 3 Verlierer** | Assets mit niedrigster täglicher Veränderung | Top 3 Assets sortiert nach niedrigster % oder EUR-Änderung (umschaltbar) | % oder EUR |
| **Toggle %/€** | Umschalter zwischen Prozent- und Absolutwerten | Wechselt Anzeige zwischen Prozent und EUR | Toggle |

### Sektoren-Donut

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Sektoren** | Donut-Chart der Top 5 Sektoren + "Sonstige" | PortfolioCalculator.sectorDistribution:<br>Summe der Asset-Werte pro Sektor / Gesamtwert | % |
| **Sektor-Anzahl** | Anzahl unterschiedlicher Sektoren | Anzahl eindeutiger Sektoren (Zentrum-Label) | Anzahl |
| **Legende** | Paarung von Kurz- und Langnamen mit Prozenten | 2-spaltige Anordnung mit Sektornamen und Prozentanteilen | Info |

### Asset-Typen-Donut

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Asset-Typen** | Donut-Chart zeigt Verteilung Aktien/ETFs/Krypto/Watchlist | Summe der Asset-Werte pro Typ / Gesamtwert | % |
| **Gesamt-Anzahl** | Summe aller Asset-Zählungen | Summe aus allen Asset-Counts (Zentrum-Label) | Anzahl |
| **Legende** | Typname (Anzahl) + Prozentanteil | Liste mit Typ, Count in Klammern und Prozent | Info |

### Portfolio-Treiber

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Top 3 Impact** | Assets mit größter absoluter täglicher EUR-Änderung | Sortiert nach \|totalDailyChangeEUR\| (positiv oder negativ) | EUR oder % |
| **Toggle %/€** | Umschalter zwischen Prozent- und Absolutwerten | Wechselt Anzeige zwischen Prozent und EUR | Toggle |

### Markt News (Premium)

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **News-Karten** | Horizontal scrollender News-Feed | Quelle: GermanNewsService + FinnhubService | Karten |
| **Kategorie** | News-Kategorien | Allgemein, Devisen, Krypto, M&A, Quartalszahlen, Wirtschaft | Kategorie |
| **Quelle + Zeit** | News-Quelle und Zeitstempel | Quellenname + relative Zeitangabe (z.B. "vor 2h") | Info |

### Earnings dieser Woche (Premium)

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Symbol** | Ticker der Aktie mit anstehenden Quartalszahlen | Ticker-Symbol aus EarningsService | Symbol |
| **Datum** | Datum der Earnings-Veröffentlichung | Datum aus Earnings-Kalender | Datum |
| **Empfehlung** | Analystenkonsens | Stark kaufen, Kaufen, Halten, Verkaufen | Rating |

---

## 🇬🇧 English

The Dashboard is the app's main overview screen, providing quick insight into all important portfolio metrics, charts, and market information.

### Hero Card

The Hero Card displays the most important portfolio metrics at a glance:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Portfolio Value** | Total value of all positions | Sum of (number of shares × current price in EUR) for all assets | EUR |
| **Today** | Daily portfolio change | Sum of (daily change per share × number of shares) for all assets | EUR + % |
| **Invested** | Total capital invested | Sum of (average price × number of shares) for all assets | EUR |
| **P&L** | Total profit/loss | Portfolio Value - Invested<br>Percentage: (P&L / Invested) × 100 | EUR + % |
| **Stocks** | Number of stocks in portfolio | Count of assets with type "Stock" and shares > 0 | Count |
| **ETFs** | Number of ETFs in portfolio | Count of assets with type "ETF" and shares > 0 | Count |
| **Crypto** | Number of cryptocurrencies | Count of assets with type "Crypto" and shares > 0 | Count |
| **Watchlist** | Number of watched assets | Count of assets on the watchlist | Count |

### Progress Bar

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Progress Bar** | Visualizes portfolio value relative to investment | Scale maximum = max(Portfolio Value, Invested) × 1.3<br>Green for profit, red for loss<br>Bar never reaches full width | Visual |
| **Investment Marker** | Vertical line showing invested amount on scale | Position: Invested / Scale Maximum | Position |

### Portfolio Chart

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Chart Value** | Weighted portfolio value over time | Weighted average of top 5 assets by value, scaled to total portfolio value | EUR |
| **Time Ranges** | Available time windows | 1D (1 day, HH:mm), 1W (1 week), 1M (1 month), 3M, 6M, 1Y (1 year), Max | Time Range |
| **Investment Line** | Shows cumulative investment over time | Dashed line: Sum of all buy/sell transactions chronologically | EUR |
| **Period P&L** | Gain/loss for selected period | Last chart value - First chart value | EUR + % |
| **Hover Tooltip** | Shows details on mouse hover | Date + portfolio value + investment value at cursor position | Info |

### Top & Flop

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Top 3 Gainers** | Assets with highest daily change | Top 3 assets sorted by daily % or EUR change (toggleable) | % or EUR |
| **Top 3 Losers** | Assets with lowest daily change | Top 3 assets sorted by lowest % or EUR change (toggleable) | % or EUR |
| **Toggle %/€** | Switch between percentage and absolute values | Switches display between percent and EUR | Toggle |

### Sectors Donut

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Sectors** | Donut chart of top 5 sectors + "Others" | PortfolioCalculator.sectorDistribution:<br>Sum of asset values per sector / total value | % |
| **Sector Count** | Number of different sectors | Count of unique sectors (center label) | Count |
| **Legend** | Pairing of short and long names with percentages | 2-column layout with sector names and percentage shares | Info |

### Asset Types Donut

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Asset Types** | Donut chart showing Stocks/ETFs/Crypto/Watchlist distribution | Sum of asset values per type / total value | % |
| **Total Count** | Sum of all asset counts | Sum of all asset counts (center label) | Count |
| **Legend** | Type name (count) + percentage | List with type, count in parentheses, and percent | Info |

### Portfolio Drivers

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Top 3 Impact** | Assets with largest absolute daily EUR change | Sorted by \|totalDailyChangeEUR\| (positive or negative) | EUR or % |
| **Toggle %/€** | Switch between percentage and absolute values | Switches display between percent and EUR | Toggle |

### Market News (Premium)

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **News Cards** | Horizontally scrolling news feed | Source: GermanNewsService + FinnhubService | Cards |
| **Category** | News categories | General, Forex, Crypto, M&A, Earnings, Economy | Category |
| **Source + Time** | News source and timestamp | Source name + relative timestamp (e.g., "2h ago") | Info |

### Earnings This Week (Premium)

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Symbol** | Ticker of stock with upcoming earnings | Ticker symbol from EarningsService | Symbol |
| **Date** | Earnings report date | Date from earnings calendar | Date |
| **Recommendation** | Analyst consensus | Strong Buy, Buy, Hold, Sell | Rating |
