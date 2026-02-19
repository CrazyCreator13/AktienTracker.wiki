# Portfolio

## Deutsch

Die Portfolio-Ansicht ist das Herzstueck von AktienTracker. Hier sehen Sie alle Ihre Wertpapiere in einer uebersichtlichen Tabelle, koennen detaillierte Charts mit technischen Indikatoren analysieren und erhalten AI-basierte Bewertungen fuer jedes Asset.

### Asset-Tabelle -- Alle Ihre Positionen auf einen Blick

Die Haupttabelle zeigt alle Wertpapiere in Ihrem Portfolio mit 13 Spalten plus einem Detail-Icon. Die Tabelle ist professionell gestaltet: Kopfzeilen sind zentriert, Zahlen rechtsbuendig, Text (wie der Sektor) zentriert. Wenn Sie eine Zeile anklicken, wird sie mit einer abgerundeten Markierung hervorgehoben.

**Die 13 Spalten im Detail:**

| Spalte | Breite | Was zeigt sie? | Erklaerung fuer Einsteiger | Beispiel |
|--------|--------|----------------|----------------------------|----------|
| **ASSET** | 250px | Icon, Name (oben) und Symbol (unten) | Das Unternehmenslogo, der volle Name und der Boersenticker. Der Name wird ueber dem Symbol angezeigt. | Apple Inc. (oben), AAPL (unten), mit Apple-Logo |
| **INVEST** | - | Ihr investierter Betrag | Wie viel Geld Sie fuer diese Position ausgegeben haben. Berechnung: Durchschnittspreis x Anzahl Anteile. | 1.700,00 EUR (Sie haben 10 Aktien zu durchschnittlich 170 EUR gekauft) |
| **MENGE** | - | Anzahl Ihrer Anteile | Wie viele Aktien, ETF-Anteile oder Krypto-Einheiten Sie besitzen. Kaeufe erhoehen, Verkaeufe verringern diese Zahl. | 10,00 (Sie besitzen 10 Aktien) |
| **BUYIN** | - | Durchschnittlicher Kaufpreis | Der Preis, den Sie im Durchschnitt pro Anteil bezahlt haben. Wenn Sie zu verschiedenen Zeitpunkten gekauft haben, wird der gewichtete Durchschnitt berechnet. | 170,00 EUR (gewichteter Durchschnitt aller Kaeufe) |
| **KURS** | - | Aktueller Marktpreis | Der aktuelle Preis des Wertpapiers an der Boerse. Wird von Yahoo Finance bereitgestellt (Echtzeit oder 15 Min. verzoegert). | 185,00 EUR (aktueller Apple-Kurs) |
| **WERT** | - | Aktueller Positionswert | Was Ihre Position gerade wert ist. Berechnung: Aktueller Kurs x Anzahl Anteile. | 1.850,00 EUR (10 x 185) |
| **TAG EUR** | - | Heutige Aenderung in EUR | Wie viel Geld Sie mit dieser Position heute gewonnen oder verloren haben. | +15,00 EUR (der Kurs ist heute um 1,50 EUR pro Aktie gestiegen, x 10 Aktien) |
| **TAG %** | - | Heutige Aenderung in Prozent | Die prozentuale Kursaenderung heute. | +0,82% |
| **G/V EUR** | - | Gesamter Gewinn/Verlust in EUR | Die Differenz zwischen aktuellem Wert und Investition. Positiv = Gewinn, Negativ = Verlust. Gruen bei Gewinn, Rot bei Verlust. | +150,00 EUR (1.850 - 1.700) |
| **G/V %** | - | Gesamter Gewinn/Verlust in Prozent | Ihre prozentuale Rendite auf diese Position. | +8,82% (150 / 1.700 x 100) |
| **ANTEIL** | - | Portfolio-Allokation | Wie viel Prozent Ihres gesamten Portfoliowerts diese Position ausmacht. Hilft zu erkennen, ob eine Position zu dominant ist. | 35,2% (diese Position macht 35,2% Ihres Portfolios aus) |
| **SEKTOR** | - | Branchenzugehoerigkeit | Der Wirtschaftssektor, zu dem das Unternehmen gehoert. | Technologie |
| **DIV** | - | Kumulierte [[Dividenden]] | Die Gesamtsumme aller Dividenden, die Sie von diesem Asset erhalten haben. | 42,50 EUR (Summe aller bisherigen Dividendenzahlungen) |
| **Detail-Icon** | - | Chevron-Pfeil | Klicken Sie auf den Pfeil, um das [[Transaktionen|Transaktions-Sheet]] fuer dieses Asset zu oeffnen. Dort sehen Sie alle Transaktionen und koennen sie bearbeiten. | Pfeil-Icon am rechten Rand |

**Sortierung und Suche:**
- **Suche:** Tippen Sie in das Suchfeld, um die Tabelle nach Symbol oder Name zu filtern. Wenn Sie z.B. "App" eingeben, wird nur Apple angezeigt.
- **Sortierung:** Klicken Sie auf eine Spalten-Ueberschrift, um nach dieser Spalte aufsteigend oder absteigend zu sortieren. Ein zweiter Klick kehrt die Reihenfolge um.
- **Kontextmenue:** Rechtsklick auf eine Zeile oeffnet ein Menue fuer schnelle Aktionen (Bearbeiten, Loeschen, Details).
- **Mehrfachauswahl:** Sie koennen mehrere Zeilen gleichzeitig auswaehlen fuer Batch-Operationen.

### Chart-Bereich -- Technische Analyse

Wenn Sie ein Asset in der Tabelle auswaehlen, erscheint ein detaillierter Chart. Der Chart-Typ-Picker befindet sich unterhalb des Charts, direkt neben den Indikator-Buttons.

**Was ist ein Candlestick-Chart?** Ein Candlestick-Chart (Kerzen-Chart) zeigt fuer jeden Zeitraum vier Preispunkte: den Eroeffnungskurs (Open), den Hoechstkurs (High), den Tiefstkurs (Low) und den Schlusskurs (Close). Gruene Kerzen bedeuten: Der Kurs ist gestiegen. Rote Kerzen bedeuten: Der Kurs ist gefallen. Weitere Informationen zu [[Berechnungsformeln|Volatilitaet und Standardabweichung]] finden Sie auf der Formelseite.

**Technische Indikatoren (Plus/Premium):**

Unterhalb des Charts koennen Sie verschiedene Indikatoren ein- und ausschalten:

| Indikator | Was ist das? | Wie liest man ihn? | Beispiel |
|-----------|-------------|-------------------|----------|
| **SMA** (Simple Moving Average) | Der einfache gleitende Durchschnitt. Die App berechnet den Durchschnitt der Schlusskurse ueber die letzten N Tage (20, 50 oder 200). | Liegt der Kurs ueber dem SMA, ist der Trend aufwaerts. Liegt er darunter, ist der Trend abwaerts. Der SMA 200 gilt als wichtigste Trendlinie. | Apple-Kurs: 185 EUR, SMA 50: 178 EUR. Der Kurs ist ueber dem 50-Tage-Durchschnitt -- positives Signal. |
| **EMA** (Exponential Moving Average) | Wie SMA, aber neuere Kurse werden staerker gewichtet. Reagiert schneller auf Kursaenderungen. | Wie SMA, aber empfindlicher. Wenn der EMA den SMA von unten nach oben kreuzt, ist das ein Kaufsignal ("Golden Cross"). | EMA 50 kreuzt SMA 50 von unten nach oben -- moegliches Kaufsignal. |
| **RSI** (Relative Strength Index) | Ein Momentum-Indikator von 0 bis 100. Zeigt an, ob ein Asset "ueberkauft" oder "ueberverkauft" ist. | RSI > 70: Das Asset ist moeglicherweise ueberkauft (zu teuer) und koennte fallen. RSI < 30: Das Asset ist moeglicherweise ueberverkauft (zu billig) und koennte steigen. 30-70 ist neutral. | RSI = 25: Die Aktie ist stark gefallen und koennte sich erholen. |
| **MACD** (Moving Average Convergence Divergence) | Zeigt die Beziehung zwischen zwei gleitenden Durchschnitten. Hilfreich fuer Trendwechsel. | Wenn die MACD-Linie die Signal-Linie von unten kreuzt, ist das ein Kaufsignal. Von oben kreuzen ist ein Verkaufssignal. | MACD kreuzt Signal-Linie aufwaerts -- der Trend koennte sich umkehren. |
| **Bollinger** (Bollinger-Baender) | Zwei Baender um den 20-Tage-SMA herum, die 2 Standardabweichungen entfernt sind. Zeigen die Volatilitaet. | Enge Baender: Geringe Volatilitaet, oft vor grossen Bewegungen. Weite Baender: Hohe Volatilitaet. Kurs nahe am oberen Band: Moeglicherweise ueberkauft. Kurs nahe am unteren Band: Moeglicherweise ueberverkauft. | Die Baender verengen sich -- eine grosse Preisbewegung koennte bevorstehen. |
| **Support/Resistance** | Automatisch berechnete Unterstuetzungs- und Widerstandslinien basierend auf den letzten 20 Candlestick-Tiefs und -Hochs. | Support-Linien zeigen Preisbereiche, in denen die Aktie in der Vergangenheit Halt gefunden hat. Resistance-Linien zeigen Bereiche, an denen der Kurs abgeprallt ist. | Support bei 170 EUR, Resistance bei 195 EUR -- der Kurs bewegt sich in diesem Korridor. |
| **Volumen-Durchschnitt** | 20-Perioden gleitender Durchschnitt des Handelsvolumens, dargestellt als horizontale Linie ueber den Volumenbalken. | Liegt das aktuelle Volumen ueber dem Durchschnitt, ist das Handelsinteresse ueberdurchschnittlich hoch -- das bestaetigt Kursbewegungen. | Volumen heute: 5 Mio., Durchschnitt: 3 Mio. -- ueberdurchschnittliches Interesse. |

**Volumen:** Unterhalb des Preis-Charts sehen Sie Volumenbalken. Das Volumen zeigt, wie viele Aktien an einem Tag gehandelt wurden. Hohes Volumen bei Kursaenderungen bestaetigt den Trend.

### Detail-Panel -- Zusaetzliche Informationen

Rechts neben dem Chart erscheint ein Detail-Panel fuer das ausgewaehlte Asset:

**52-Wochen-Bereich:**
Der 52-Wochen-Bereich zeigt den niedrigsten und hoechsten Kurs der letzten 12 Monate als Fortschrittsbalken. Sie sehen sofort, wo der aktuelle Kurs im Vergleich zu seinem Jahreshoch und -tief liegt.

*Beispiel:* Apple hatte ein 52-Wochen-Tief von 150 EUR und ein -Hoch von 200 EUR. Der aktuelle Kurs ist 185 EUR. Position: (185 - 150) / (200 - 150) = 70%. Das bedeutet: Der Kurs liegt bei 70% seines Jahres-Bereichs -- naeher am Hoch als am Tief.

**Asset Score (Plus/Premium):**
Eine AI-basierte Gesamtbewertung von 0 bis 100 Punkten, die fundamentale Daten, Bewertung, Technik, Risiko und Marktstimmung kombiniert. Mehr dazu auf der Seite [[Asset-Score-Ratings]].

| Score | Empfehlung | Was bedeutet das? |
|-------|------------|-------------------|
| 75-100 | Kaufen | Starke positive Signale in fast allen Bereichen |
| 60-74 | Kauf bei Ruecksetzer | Gute Qualitaet, aber warten Sie auf einen guenstigeren Einstiegspreis |
| 50-59 | Halten | Neutral -- weder kaufen noch verkaufen |
| 45-49 | Beobachten | Schwaeche-Signale -- engmaschig ueberwachen |
| 0-44 | Verkaufen | Mehrere negative Signale -- Verkauf erwaegen |

**Navigation zu Details:** Der Asset Score wird als farbiges Badge im Detail-Panel angezeigt. Klicken Sie auf "Details anzeigen", um direkt in den ProFeatures Asset-Score-Tab zu navigieren -- das ausgewaehlte Asset ist dabei automatisch vorselektiert. So koennen Sie die detaillierte Aufschluesselung nach Fundamentaldaten, Bewertung, Technik, Risiko und Sentiment sofort einsehen.

**Datenvollstaendigkeit:** Zeigt an, wie viele Datenpunkte fuer die Score-Berechnung verfuegbar waren. Ab 50% gilt der Score als zuverlaessig.

### Detail-Sheet -- Transaktionen bearbeiten

Klicken Sie auf das Detail-Icon (Chevron) in der Tabelle, um das Detail-Sheet zu oeffnen. Alle [[Transaktionen]] fuer dieses Asset werden hier angezeigt:

- **Kopfbereich:** Anteile, Investition, aktueller Wert und G/V mit Farbcodierung
- **Kategorie-Picker:** Aendern Sie den Asset-Typ (Aktie, ETF, Krypto)
- **52-Wochen-Bereich:** Wie im Detail-Panel, mit genauer Prozentangabe
- **Transaktionsliste:** Alle Transaktionen fuer dieses Asset als scrollbare Liste
  - Jede Transaktion zeigt: Typ-Icon, Datum, Menge x Preis, Gebuehren, Gesamtsumme
  - Klicken Sie auf eine Transaktion, um sie in das Bearbeitungsformular zu laden
  - Jede Transaktion hat einen Loeschen-Button mit Bestaetigungsdialog

---

### Advanced Charts (Premium-Feature)

Premium-Nutzer koennen detaillierte Charts mit technischen Indikatoren in einer erweiterten Ansicht oeffnen.

**Wie oeffnen Sie Advanced Charts?**
- **Doppelklick** auf ein Asset in der Portfolio-Tabelle
- Klick auf das **Chart-Icon** rechts neben dem Asset-Namen

**Sheet-Ansicht (1000×650px):**
- **Asset-Header:** Zeigt Icon, Name, Symbol und aktuellen Kurs
- **Candlestick-Chart:** OHLC-Daten (Open, High, Low, Close) als gruene/rote Kerzen
- **Zeitraeume:** 1D, 1W, 1M, 3M, 6M, 1Y, 5Y, Max
- **Volumen-Balken:** Unterhalb des Haupt-Charts

**5 Technische Indikatoren (einzeln ein-/ausschaltbar):**

| Indikator | Beschreibung | Darstellung |
|-----------|-------------|------------|
| **SMA** | Simple Moving Average | Gelbe Linie im Haupt-Chart |
| **EMA** | Exponential Moving Average | Hellgelbe Linie im Haupt-Chart |
| **RSI** | Relative Strength Index | Separates Panel unterhalb des Haupt-Charts (0-100 Skala) |
| **MACD** | Moving Average Convergence Divergence | Separates Panel unterhalb des Haupt-Charts (MACD-Linie + Signal-Linie + Histogramm) |
| **Bollinger** | Bollinger-Baender | Zwei farbige Baender um den SMA im Haupt-Chart |

**Hover-Tooltips:**
- Bewegen Sie die Maus ueber den Chart, um fuer jeden Zeitpunkt zu sehen:
  - Datum und Uhrzeit
  - Open, High, Low, Close (OHLC)
  - Handelsvolumen
  - Indikator-Werte (wenn aktiviert)

**Indikator-Panels:**
- RSI und MACD werden in separaten Panels **unter** dem Haupt-Chart angezeigt
- Jedes Panel hat seine eigene Y-Achse mit passender Skalierung
- Standardlinien: RSI zeigt 30 (ueberverkauft) und 70 (ueberkauft) als gestrichelte Linien

---

## English

The Portfolio view is the heart of AktienTracker. Here you can see all your securities in a clear table, analyze detailed charts with technical indicators, and receive AI-based ratings for each asset.

### Asset Table -- All Your Positions at a Glance

The main table shows all securities in your portfolio with 13 columns plus a detail icon. The table is professionally designed: headers are centered, numbers are right-aligned, text (like sector) is centered. When you click a row, it is highlighted with a rounded selection indicator.

**The 13 columns in detail:**

| Column | Width | What does it show? | Explanation for beginners | Example |
|--------|-------|-------------------|--------------------------|---------|
| **ASSET** | 250px | Icon, name (top) and symbol (bottom) | The company logo, full name, and stock ticker. The name is displayed above the symbol. | Apple Inc. (top), AAPL (bottom), with Apple logo |
| **INVEST** | - | Your invested amount | How much money you spent on this position. Calculation: average price x number of shares. | 1,700.00 EUR (you bought 10 shares at an average of 170 EUR) |
| **MENGE** (Quantity) | - | Number of your shares | How many stocks, ETF units, or crypto units you own. Purchases increase, sales decrease this number. | 10.00 (you own 10 shares) |
| **BUYIN** | - | Average purchase price | The price you paid per share on average. If you bought at different times, the weighted average is calculated. This term comes from poker/trading -- it is literally the price at which you "bought in". | 170.00 EUR (weighted average of all purchases) |
| **KURS** (Price) | - | Current market price | The current price of the security on the stock exchange. Provided by Yahoo Finance (real-time or 15 min. delayed). | 185.00 EUR (current Apple price) |
| **WERT** (Value) | - | Current position value | What your position is currently worth. Calculation: current price x number of shares. | 1,850.00 EUR (10 x 185) |
| **TAG EUR** (Day EUR) | - | Today's change in EUR | How much money you gained or lost with this position today. | +15.00 EUR (the price rose 1.50 EUR per share today, x 10 shares) |
| **TAG %** (Day %) | - | Today's change in percent | The percentage price change today. | +0.82% |
| **G/V EUR** (P&L EUR) | - | Total profit/loss in EUR | The difference between current value and investment. Positive = profit, negative = loss. Green for profit, red for loss. | +150.00 EUR (1,850 - 1,700) |
| **G/V %** (P&L %) | - | Total profit/loss in percent | Your percentage return on this position. | +8.82% (150 / 1,700 x 100) |
| **ANTEIL** (Share) | - | Portfolio allocation | What percentage of your total portfolio value this position represents. Helps identify if a position is too dominant. | 35.2% (this position makes up 35.2% of your portfolio) |
| **SEKTOR** (Sector) | - | Industry classification | The economic sector the company belongs to. | Technology |
| **DIV** ([[Dividenden|Dividends]]) | - | Accumulated dividends | The total sum of all dividends you have received from this asset. | 42.50 EUR (sum of all dividend payments received so far) |
| **Detail Icon** | - | Chevron arrow | Click the arrow to open the [[Transaktionen|transaction sheet]] for this asset. There you can see all transactions and edit them. | Arrow icon on the right edge |

**Sorting and Search:**
- **Search:** Type in the search field to filter the table by symbol or name. For example, if you type "App", only Apple is shown.
- **Sorting:** Click a column header to sort ascending or descending by that column. A second click reverses the order.
- **Context menu:** Right-click a row to open a menu for quick actions (Edit, Delete, Details).
- **Multi-select:** You can select multiple rows simultaneously for batch operations.

### Chart Area -- Technical Analysis

When you select an asset in the table, a detailed chart appears. The chart type picker is located below the chart, right next to the indicator buttons.

**What is a candlestick chart?** A candlestick chart shows four price points for each time period: the opening price (Open), the highest price (High), the lowest price (Low), and the closing price (Close). Green candles mean: the price rose. Red candles mean: the price fell. For details on [[Berechnungsformeln|volatility and standard deviation]], see the Calculation Formulas page.

**Technical Indicators (Plus/Premium):**

Below the chart you can toggle various indicators on and off:

| Indicator | What is it? | How to read it? | Example |
|-----------|------------|----------------|---------|
| **SMA** (Simple Moving Average) | The simple moving average. The app calculates the average of closing prices over the last N days (20, 50, or 200). | If the price is above the SMA, the trend is up. If below, the trend is down. The SMA 200 is considered the most important trend line. | Apple price: 185 EUR, SMA 50: 178 EUR. The price is above the 50-day average -- positive signal. |
| **EMA** (Exponential Moving Average) | Like SMA, but recent prices are weighted more heavily. Reacts faster to price changes. | Like SMA, but more sensitive. When the EMA crosses the SMA from below, it is a buy signal ("Golden Cross"). | EMA 50 crosses SMA 50 from below -- possible buy signal. |
| **RSI** (Relative Strength Index) | A momentum indicator from 0 to 100. Shows whether an asset is "overbought" or "oversold". | RSI > 70: The asset may be overbought (too expensive) and could fall. RSI < 30: The asset may be oversold (too cheap) and could rise. 30-70 is neutral. | RSI = 25: The stock has fallen heavily and could recover. |
| **MACD** (Moving Average Convergence Divergence) | Shows the relationship between two moving averages. Helpful for trend reversals. | When the MACD line crosses the signal line from below, it is a buy signal. Crossing from above is a sell signal. | MACD crosses signal line upward -- the trend could be reversing. |
| **Bollinger** (Bollinger Bands) | Two bands around the 20-day SMA, placed 2 standard deviations away. Show volatility. | Narrow bands: Low volatility, often before big moves. Wide bands: High volatility. Price near upper band: Possibly overbought. Price near lower band: Possibly oversold. | The bands are narrowing -- a big price move could be coming. |
| **Support/Resistance** | Automatically calculated support and resistance lines based on the last 20 candlestick lows and highs. | Support lines show price areas where the stock has found footing in the past. Resistance lines show areas where the price has bounced off. | Support at 170 EUR, Resistance at 195 EUR -- the price moves within this corridor. |
| **Volume Moving Average** | 20-period moving average of trading volume, shown as a horizontal line over the volume bars. | When current volume is above the average, trading interest is above average -- this confirms price movements. | Volume today: 5M, Average: 3M -- above-average interest. |

**Volume:** Below the price chart you see volume bars. Volume shows how many shares were traded on a day. High volume during price changes confirms the trend.

### Detail Panel -- Additional Information

To the right of the chart, a detail panel appears for the selected asset:

**52-Week Range:**
The 52-week range shows the lowest and highest price over the last 12 months as a progress bar. You can immediately see where the current price sits compared to its annual high and low.

*Example:* Apple had a 52-week low of 150 EUR and a high of 200 EUR. The current price is 185 EUR. Position: (185 - 150) / (200 - 150) = 70%. This means: the price is at 70% of its annual range -- closer to the high than the low.

**Asset Score (Plus/Premium):**
An AI-based overall rating from 0 to 100 points that combines fundamental data, valuation, technicals, risk, and market sentiment. More details on the [[Asset-Score-Ratings]] page.

| Score | Recommendation | What does it mean? |
|-------|---------------|-------------------|
| 75-100 | Buy | Strong positive signals in almost all areas |
| 60-74 | Buy on Dip | Good quality, but wait for a better entry price |
| 50-59 | Hold | Neutral -- neither buy nor sell |
| 45-49 | Watch | Weakness signals -- monitor closely |
| 0-44 | Sell | Multiple negative signals -- consider selling |

**Navigation to Details:** The Asset Score is displayed as a colored badge in the detail panel. Click "Details anzeigen" (Show Details) to navigate directly to the ProFeatures Asset Score tab -- the selected asset is automatically preselected. This lets you immediately view the detailed breakdown by fundamentals, valuation, technicals, risk, and sentiment.

**Data Completeness:** Shows how many data points were available for the score calculation. From 50% onward, the score is considered reliable.

### Detail Sheet -- Edit Transactions

Click the detail icon (chevron) in the table to open the detail sheet. All [[Transaktionen|transactions]] for this asset are shown here:

- **Header area:** Shares, investment, current value, and P&L with color coding
- **Category picker:** Change the asset type (Stock, ETF, Crypto)
- **52-week range:** Like the detail panel, with exact percentage
- **Transaction list:** All transactions for this asset as a scrollable list
  - Each transaction shows: type icon, date, quantity x price, fees, total
  - Click a transaction to load it into the edit form
  - Each transaction has a delete button with confirmation dialog

---

### Advanced Charts (Premium Feature)

Premium users can open detailed charts with technical indicators in an extended view.

**How to open Advanced Charts?**
- **Double-click** an asset in the Portfolio table
- Click the **chart icon** to the right of the asset name

**Sheet view (1000×650px):**
- **Asset header:** Shows icon, name, symbol, and current price
- **Candlestick chart:** OHLC data (Open, High, Low, Close) as green/red candles
- **Time ranges:** 1D, 1W, 1M, 3M, 6M, 1Y, 5Y, Max
- **Volume bars:** Below the main chart

**5 Technical Indicators (individually toggleable):**

| Indicator | Description | Representation |
|-----------|------------|---------------|
| **SMA** | Simple Moving Average | Yellow line in main chart |
| **EMA** | Exponential Moving Average | Light yellow line in main chart |
| **RSI** | Relative Strength Index | Separate panel below main chart (0-100 scale) |
| **MACD** | Moving Average Convergence Divergence | Separate panel below main chart (MACD line + signal line + histogram) |
| **Bollinger** | Bollinger Bands | Two colored bands around the SMA in main chart |

**Hover tooltips:**
- Move your mouse over the chart to see for each time point:
  - Date and time
  - Open, High, Low, Close (OHLC)
  - Trading volume
  - Indicator values (if enabled)

**Indicator panels:**
- RSI and MACD are displayed in separate panels **below** the main chart
- Each panel has its own Y-axis with appropriate scaling
- Reference lines: RSI shows 30 (oversold) and 70 (overbought) as dashed lines
