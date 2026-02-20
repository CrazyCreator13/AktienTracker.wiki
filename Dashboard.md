# Dashboard

## Deutsch

Das Dashboard ist die Startseite von AktienTracker und gibt Ihnen auf einen Blick alle wichtigen Informationen ueber Ihr [[Portfolio]]. Stellen Sie sich das Dashboard wie das Armaturenbrett Ihres Autos vor: Alles Wichtige ist sofort sichtbar, ohne dass Sie in Untermenues navigieren muessen.

Wenn Sie die App oeffnen, landen Sie automatisch hier. Das Dashboard besteht aus mehreren Bereichen, die wir im Folgenden ausfuehrlich erklaeren.

### Hero Card -- Ihre wichtigsten Zahlen

Die Hero Card ist der prominenteste Bereich ganz oben auf dem Dashboard. Sie zeigt die wichtigsten Kennzahlen Ihres Portfolios in grossen, gut lesbaren Zahlen.

**Was zeigt die Hero Card?**

| Kennzahl | Was bedeutet das? | Wie wird es berechnet? | Beispiel |
|----------|-------------------|------------------------|----------|
| **Portfoliowert** | Der Gesamtwert aller Ihrer Wertpapiere zum aktuellen Zeitpunkt. Das ist das, was Sie bekommen wuerden, wenn Sie jetzt alles verkaufen wuerden (vor Gebuehren). | Fuer jedes Wertpapier: Anzahl Anteile x aktueller Preis in EUR. Dann alle zusammenzaehlen. | Sie haben 10 Apple-Aktien (je 185 EUR) und 20 ETF-Anteile (je 80 EUR): 10 x 185 + 20 x 80 = 1.850 + 1.600 = **3.450 EUR** |
| **Heute** | Wie viel hat sich Ihr Portfolio heute veraendert? Zeigt den Betrag in EUR und den Prozentsatz. | Fuer jedes Asset: heutige Kursaenderung pro Anteil x Anzahl Anteile. Alles zusammenzaehlen. | Apple ist heute um 2 EUR gestiegen, ETF um 0,50 EUR: 10 x 2 + 20 x 0,50 = 20 + 10 = **+30 EUR (+0,87%)** |
| **Investiert** | Wie viel Geld haben Sie insgesamt investiert? Das ist Ihr "Einsatz". | Fuer jedes Asset: Durchschnittlicher Kaufpreis x Anzahl Anteile. Alles zusammenzaehlen. | Sie haben Apple fuer durchschnittlich 170 EUR gekauft und den ETF fuer 75 EUR: 10 x 170 + 20 x 75 = 1.700 + 1.500 = **3.200 EUR** |
| **G/V (Gewinn/Verlust)** | Haben Sie insgesamt Geld verdient oder verloren? G/V ist die Differenz zwischen dem aktuellen Wert und Ihrer Investition. | Portfoliowert minus Investiert. Prozentual: (G/V / Investiert) x 100. | 3.450 - 3.200 = **+250 EUR (+7,81%)** -- Sie haben 250 EUR Gewinn gemacht! |
| **Aktien / ETFs / Krypto** | Wie viele verschiedene Wertpapiere jedes Typs besitzen Sie? | Zaehlt alle Assets mit Anteilen > 0 pro Typ. | **3 Aktien, 2 ETFs, 1 Krypto** |
| **[[Watchlist]]** | Wie viele Wertpapiere beobachten Sie, ohne sie zu besitzen? | Zaehlt alle Assets auf der Watchlist. | **5 auf der Watchlist** |

**Warum ist das nuetzlich?** Die Hero Card gibt Ihnen in Sekunden eine Antwort auf die wichtigsten Fragen: "Wie viel ist mein Portfolio wert?", "Habe ich heute Geld verloren oder gewonnen?" und "Bin ich insgesamt im Plus oder Minus?".

### Fortschrittsbalken -- Ihr Investitions-Thermometer

Unterhalb der Hero Card finden Sie einen visuellen Fortschrittsbalken. Er zeigt das Verhaeltnis zwischen Ihrem investierten Betrag und dem aktuellen Portfoliowert.

**Wie funktioniert der Fortschrittsbalken?**

- Der Balken hat eine **dynamische Skala**. Das Maximum der Skala ist: `max(Portfoliowert, Investiert) x 1,3` -- also 30% mehr als der groessere der beiden Werte. So erreicht der Balken nie die volle Breite und es bleibt Platz fuer zukuenftige Gewinne.
- **Gruen** bedeutet Gewinn: Ihr Portfoliowert ist hoeher als Ihre Investition.
- **Rot** bedeutet Verlust: Ihr Portfoliowert ist niedriger als Ihre Investition.
- Eine **vertikale Markierung** zeigt an, wo Ihr investierter Betrag auf der Skala liegt.

**Beispiel:** Sie haben 10.000 EUR investiert und Ihr Portfolio ist 11.500 EUR wert.
- Skala-Maximum: 11.500 x 1,3 = 14.950 EUR
- Der gruene Balken reicht bis 11.500 / 14.950 = ca. 77% der Breite
- Die Investitions-Markierung steht bei 10.000 / 14.950 = ca. 67%
- Sie koennen sofort sehen: Der gruene Balken geht ueber die Investitions-Markierung hinaus -- Sie sind im Gewinn!

### Portfolio-Verlauf -- Ihr Chart

Der Chart zeigt, wie sich Ihr Portfoliowert ueber die Zeit entwickelt hat. Sie koennen verschiedene Zeitraeume waehlen:

| Zeitraum | Abkuerzung | Was zeigt er? | Zeitformat |
|----------|------------|---------------|------------|
| 1 Tag | 1T | Heutiger Intraday-Verlauf | Stunden (HH:mm) |
| 1 Woche | 1W | Die letzten 7 Tage | Tage |
| 1 Monat | 1M | Die letzten 30 Tage | Tage |
| 3 Monate | 3M | Die letzten 3 Monate | Wochen |
| 6 Monate | 6M | Die letzten 6 Monate | Monate |
| 1 Jahr | 1J | Die letzten 12 Monate | Monate |
| Maximum | Max | Seit Ihrem allerersten Kauf | Jahre |

**Was ist im Chart zu sehen?**

- **Hauptlinie (durchgezogen):** Ihr Portfoliowert ueber die Zeit. Berechnet als gewichteter Index **aller** Portfolio-Assets (nicht nur Top 5), skaliert auf den aktuellen Gesamt-Portfoliowert.
- **Invest-Linie (gestrichelt):** Ihre kumulierte Investition ueber die Zeit (Cash-Flow-Methode: Kaeufe erhoehen, Verkaeufe senken die Linie). Am Endpunkt wird die Linie auf den "Investiert"-Wert der Hero Card normalisiert, damit beide Anzeigen konsistent sind.
- **Perioden-Gewinn/Verlust:** Oben im Chart sehen Sie, wie viel Sie im gewaehlten Zeitraum gewonnen oder verloren haben (in EUR und %). Bei "Max" werden die exakten Werte der Hero Card uebernommen. Bei anderen Zeitraeumen wird eine Deposit-bereinigte Formel verwendet: `(Endwert - Startwert) - (End-Invest - Start-Invest)`.
- **Hover-Tooltip:** Bewegen Sie die Maus ueber den Chart, um den genauen Portfoliowert und Investitionswert an jedem Datum zu sehen.

**Beispiel:** Im 1-Monats-Chart sehen Sie, dass Ihr Portfolio vor einem Monat 9.800 EUR wert war und heute 10.300 EUR. Das bedeutet: +500 EUR (+5,1%) in einem Monat.

### Top & Flop -- Tagesgewinner und -verlierer

Dieser Bereich zeigt Ihnen auf einen Blick, welche Ihrer Wertpapiere heute am besten und am schlechtesten abschneiden.

**Top 3 Gewinner:** Die drei Assets mit der hoechsten positiven Tagesaenderung.
**Top 3 Verlierer:** Die drei Assets mit der hoechsten negativen Tagesaenderung.

Sie koennen mit einem **Toggle** zwischen zwei Ansichten wechseln:
- **Prozent (%):** Zeigt die prozentuale Aenderung. Nuetzlich, um die relative Performance zu vergleichen.
- **Euro (EUR):** Zeigt die absolute Aenderung in EUR. Nuetzlich, um den tatsaechlichen Geldbetrag zu sehen.

**Beispiel:**
- Top 1: NVDA (NVIDIA) +4,2% (+126 EUR) -- Ihre NVIDIA-Aktien sind heute um 4,2% gestiegen
- Flop 1: BABA (Alibaba) -2,8% (-42 EUR) -- Ihre Alibaba-Aktien sind heute um 2,8% gefallen

### Portfolio-Treiber -- Wer bewegt Ihr Portfolio?

Die Portfolio-Treiber zeigen die 3 Assets, die den groessten absoluten Einfluss auf Ihre heutige Portfolio-Aenderung haben -- egal ob positiv oder negativ. Waehrend "Top & Flop" die prozentualen Gewinner/Verlierer zeigt, zeigen die Treiber, welche Assets den groessten EUR-Betrag zu Ihrer Tagesaenderung beitragen.

**Warum ist das wichtig?** Ein Asset kann prozentual stark steigen (+10%), aber wenn Sie nur wenig davon besitzen, hat es kaum Einfluss auf Ihr Portfolio. Umgekehrt kann ein Asset mit nur +1% Tagesaenderung Ihr Portfolio stark bewegen, wenn Sie eine grosse Position halten.

**Beispiel:** Apple steigt um +1,5% und Sie haben 50 Aktien. Das sind +138 EUR. Bitcoin steigt um +5%, aber Sie haben nur 0,01 BTC im Wert von 500 EUR. Das sind +25 EUR. Apple ist der staerkere Portfolio-Treiber, obwohl Bitcoin prozentual mehr gestiegen ist.

Wie bei Top & Flop koennen Sie auch hier zwischen EUR- und Prozent-Ansicht wechseln.

### Sektoren-Donut -- Wo ist Ihr Geld investiert?

Der Sektoren-Donut ist ein Kreisdiagramm (wie ein Donut), das zeigt, in welchen Branchen Ihr Geld steckt.

**Was ist ein Sektor?** Unternehmen werden nach ihrer Branche in Sektoren eingeteilt:
- **Technologie**: Apple, Microsoft, NVIDIA
- **Finanzen**: Deutsche Bank, Allianz, JPMorgan
- **Gesundheit**: Johnson & Johnson, Pfizer, Roche
- **Energie**: Shell, ExxonMobil, TotalEnergies
- **Und weitere...**

Der Donut zeigt die **Top 5 Sektoren** plus eine Kategorie "Sonstige" fuer alle weiteren. Die Berechnung: Gesamtwert aller Assets in einem Sektor geteilt durch den Gesamt-Portfoliowert.

Die Zahl in der Mitte des Donuts zeigt die **Anzahl verschiedener Sektoren** in Ihrem Portfolio. Die **2-spaltige Legende** darunter zeigt jeden Sektor mit seinem Prozentanteil.

**Beispiel:** Wenn 40% Ihres Portfoliowerts in Technologie-Aktien steckt, 25% in Finanzen und 35% verteilt auf andere Sektoren, sehen Sie das sofort im Donut.

**Warum ist das wichtig?** Wenn fast Ihr gesamtes Geld in einem Sektor steckt (z.B. 80% Technologie), haben Sie ein "Klumpenrisiko". Faellt der Technologie-Sektor, faellt Ihr gesamtes Portfolio. Diversifikation ueber mehrere Sektoren reduziert dieses Risiko. Mehr zur Diversifikation erfahren Sie unter [[Korrelation]].

### Asset-Typen-Donut -- Aktien vs. ETFs vs. Krypto

Ein zweiter Donut zeigt, wie sich Ihr Portfolio auf verschiedene Asset-Typen verteilt:
- **Aktien**: Einzelne Unternehmensanteile
- **ETFs**: Boersengehandelte Fonds (Pakete aus vielen Aktien)
- **Krypto**: Kryptowaehrungen

Jeder Typ wird mit seiner Anzahl und seinem Prozentanteil am Gesamtwert angezeigt. Die Mitte zeigt die Gesamtanzahl aller Assets.

### Markt News (Premium)

Premium-Nutzer sehen einen horizontal scrollbaren News-Feed mit aktuellen Finanznachrichten. Jede News-Karte zeigt:
- **Titel**: Die Ueberschrift der Nachricht
- **Kategorie**: Allgemein, Devisen, Krypto, M&A (Firmenfusionen), Quartalszahlen oder Wirtschaft
- **Quelle und Zeit**: Z.B. "Reuters -- vor 2 Stunden"

Die Nachrichten kommen von zwei Quellen: GermanNewsService fuer deutschsprachige Nachrichten und FinnhubService fuer internationale News.

**Warum sind News wichtig?** Nachrichten koennen Kurse stark beeinflussen. Wenn z.B. Apple neue Quartalszahlen veroeffentlicht, kann der Kurs an einem Tag um mehrere Prozent steigen oder fallen. Mit dem News-Feed bleiben Sie informiert, ohne die App verlassen zu muessen.

### Earnings dieser Woche (Premium)

**Was sind Earnings?** "Earnings" (Quartalszahlen) sind die vierteljaehrlichen Finanzberichte von boersennotierten Unternehmen. An den Tagen, an denen Unternehmen ihre Earnings veroeffentlichen, bewegen sich die Kurse oft besonders stark.

Dieser Bereich zeigt Ihnen, welche Unternehmen **diese Woche** ihre Quartalszahlen veroeffentlichen:
- **Symbol**: Der Boersenticker (z.B. AAPL fuer Apple)
- **Datum**: Wann der Bericht erscheint
- **Empfehlung**: Was Analysten erwarten (Stark kaufen, Kaufen, Halten, Verkaufen)

**Warum ist das nuetzlich?** Wenn ein Unternehmen in Ihrem Portfolio diese Woche Earnings hat, sollten Sie aufmerksam sein. Nach guten Zahlen kann der Kurs stark steigen, nach schlechten stark fallen.

---

## English

The Dashboard is the home screen of AktienTracker and gives you all important information about your [[Portfolio]] at a glance. Think of the Dashboard like the instrument panel of your car: everything important is immediately visible without having to navigate through submenus.

When you open the app, you automatically land here. The Dashboard consists of several sections, which we explain in detail below.

### Hero Card -- Your Key Numbers

The Hero Card is the most prominent area at the top of the Dashboard. It displays your portfolio's most important metrics in large, easy-to-read numbers.

**What does the Hero Card show?**

| Metric | What does it mean? | How is it calculated? | Example |
|--------|-------------------|----------------------|---------|
| **Portfolio Value** | The total value of all your securities right now. This is what you would get if you sold everything now (before fees). | For each security: number of shares x current price in EUR. Then add them all up. | You have 10 Apple shares (185 EUR each) and 20 ETF units (80 EUR each): 10 x 185 + 20 x 80 = 1,850 + 1,600 = **3,450 EUR** |
| **Today** | How much has your portfolio changed today? Shows the amount in EUR and the percentage. | For each asset: today's price change per share x number of shares. Add everything up. | Apple is up 2 EUR today, ETF up 0.50 EUR: 10 x 2 + 20 x 0.50 = 20 + 10 = **+30 EUR (+0.87%)** |
| **Invested** | How much money have you invested in total? This is your "stake". | For each asset: average purchase price x number of shares. Add everything up. | You bought Apple for an average of 170 EUR and the ETF for 75 EUR: 10 x 170 + 20 x 75 = 1,700 + 1,500 = **3,200 EUR** |
| **P&L (Profit/Loss)** | Have you made or lost money overall? P&L is the difference between current value and your investment. | Portfolio Value minus Invested. Percentage: (P&L / Invested) x 100. | 3,450 - 3,200 = **+250 EUR (+7.81%)** -- you made 250 EUR profit! |
| **Stocks / ETFs / Crypto** | How many different securities of each type do you own? | Counts all assets with shares > 0 per type. | **3 Stocks, 2 ETFs, 1 Crypto** |
| **[[Watchlist]]** | How many securities are you watching without owning? | Counts all assets on the watchlist. | **5 on the watchlist** |

**Why is this useful?** The Hero Card gives you answers to the most important questions in seconds: "How much is my portfolio worth?", "Did I gain or lose money today?" and "Am I up or down overall?".

### Progress Bar -- Your Investment Thermometer

Below the Hero Card you will find a visual progress bar. It shows the relationship between your invested amount and the current portfolio value.

**How does the progress bar work?**

- The bar has a **dynamic scale**. The scale maximum is: `max(Portfolio Value, Invested) x 1.3` -- so 30% more than the larger of the two values. This way the bar never reaches full width and there is room for future gains.
- **Green** means profit: your portfolio value is higher than your investment.
- **Red** means loss: your portfolio value is lower than your investment.
- A **vertical marker** shows where your invested amount sits on the scale.

**Example:** You invested 10,000 EUR and your portfolio is worth 11,500 EUR.
- Scale maximum: 11,500 x 1.3 = 14,950 EUR
- The green bar extends to 11,500 / 14,950 = approx. 77% of width
- The investment marker is at 10,000 / 14,950 = approx. 67%
- You can immediately see: the green bar extends beyond the investment marker -- you are in profit!

### Portfolio Chart -- Your Chart

The chart shows how your portfolio value has developed over time. You can choose different time periods:

| Period | Abbreviation | What does it show? | Time format |
|--------|-------------|-------------------|-------------|
| 1 Day | 1D | Today's intraday movement | Hours (HH:mm) |
| 1 Week | 1W | The last 7 days | Days |
| 1 Month | 1M | The last 30 days | Days |
| 3 Months | 3M | The last 3 months | Weeks |
| 6 Months | 6M | The last 6 months | Months |
| 1 Year | 1Y | The last 12 months | Months |
| Maximum | Max | Since your very first purchase | Years |

**What can you see in the chart?**

- **Main line (solid):** Your portfolio value over time. Calculated as a weighted index of **all** portfolio assets (not just top 5), scaled to the current total portfolio value.
- **Investment line (dashed):** Your cumulative investment over time (cash-flow method: purchases raise it, sales lower it). At the endpoint, the line is normalized to the Hero Card's "Invested" value so both displays are consistent.
- **Period P&L:** At the top of the chart you see how much you gained or lost in the selected period (in EUR and %). For "Max", the exact Hero Card values are used. For other periods, a deposit-adjusted formula is used: `(End Value - Start Value) - (End Invest - Start Invest)`.
- **Hover tooltip:** Move the mouse over the chart to see the exact portfolio value and investment value at each date.

**Example:** In the 1-month chart you see that your portfolio was worth 9,800 EUR one month ago and is 10,300 EUR today. That means: +500 EUR (+5.1%) in one month.

### Top & Flop -- Daily Winners and Losers

This section shows you at a glance which of your securities performed best and worst today.

**Top 3 Gainers:** The three assets with the highest positive daily change.
**Top 3 Losers:** The three assets with the highest negative daily change.

You can use a **toggle** to switch between two views:
- **Percent (%):** Shows the percentage change. Useful for comparing relative performance.
- **Euro (EUR):** Shows the absolute change in EUR. Useful for seeing the actual money amount.

**Example:**
- Top 1: NVDA (NVIDIA) +4.2% (+126 EUR) -- your NVIDIA shares are up 4.2% today
- Flop 1: BABA (Alibaba) -2.8% (-42 EUR) -- your Alibaba shares are down 2.8% today

### Portfolio Drivers -- What Moves Your Portfolio?

The portfolio drivers show the 3 assets that have the greatest absolute influence on your daily portfolio change -- whether positive or negative. While "Top & Flop" shows percentage winners/losers, the drivers show which assets contribute the largest EUR amount to your daily change.

**Why is this important?** An asset can rise strongly in percentage terms (+10%), but if you only own a small amount, it has little impact on your portfolio. Conversely, an asset with just +1% daily change can move your portfolio significantly if you hold a large position.

**Example:** Apple rises +1.5% and you have 50 shares. That is +138 EUR. Bitcoin rises +5%, but you only have 0.01 BTC worth 500 EUR. That is +25 EUR. Apple is the stronger portfolio driver, even though Bitcoin rose more in percentage terms.

Like with Top & Flop, you can switch between EUR and percentage view here as well.

### Sectors Donut -- Where Is Your Money Invested?

The sectors donut is a circular chart (shaped like a donut) that shows in which industries your money is invested.

**What is a sector?** Companies are categorized by their industry into sectors:
- **Technology**: Apple, Microsoft, NVIDIA
- **Financials**: Deutsche Bank, Allianz, JPMorgan
- **Healthcare**: Johnson & Johnson, Pfizer, Roche
- **Energy**: Shell, ExxonMobil, TotalEnergies
- **And more...**

The donut shows the **top 5 sectors** plus an "Others" category for all remaining. The calculation: total value of all assets in a sector divided by total portfolio value.

The number in the center of the donut shows the **number of different sectors** in your portfolio. The **2-column legend** below shows each sector with its percentage share.

**Example:** If 40% of your portfolio value is in technology stocks, 25% in financials, and 35% spread across other sectors, you see this immediately in the donut.

**Why is this important?** If almost all your money is in one sector (e.g. 80% technology), you have a "cluster risk". If the technology sector falls, your entire portfolio falls. Diversification across multiple sectors reduces this risk. Learn more about diversification under [[Korrelation|Correlation]].

### Asset Types Donut -- Stocks vs. ETFs vs. Crypto

A second donut shows how your portfolio is distributed across different asset types:
- **Stocks**: Individual company shares
- **ETFs**: Exchange-Traded Funds (bundles of many stocks)
- **Crypto**: Cryptocurrencies

Each type is shown with its count and percentage share of the total value. The center shows the total number of all assets.

### Market News (Premium)

Premium users see a horizontally scrollable news feed with current financial news. Each news card shows:
- **Title**: The headline of the news article
- **Category**: General, Forex, Crypto, M&A (mergers & acquisitions), Earnings, or Economy
- **Source and time**: E.g. "Reuters -- 2 hours ago"

The news comes from two sources: GermanNewsService for German-language news and FinnhubService for international news.

**Why are news important?** News can strongly influence prices. For example, when Apple publishes new quarterly results, the price can rise or fall by several percent in a single day. With the news feed, you stay informed without leaving the app.

### Earnings This Week (Premium)

**What are Earnings?** "Earnings" (quarterly results) are the quarterly financial reports of publicly traded companies. On the days when companies release their earnings, prices often move particularly strongly.

This section shows you which companies are publishing their quarterly results **this week**:
- **Symbol**: The stock ticker (e.g. AAPL for Apple)
- **Date**: When the report is released
- **Recommendation**: What analysts expect (Strong Buy, Buy, Hold, Sell)

**Why is this useful?** If a company in your portfolio has earnings this week, you should pay attention. After good numbers the price can rise sharply, after bad numbers it can fall sharply.
