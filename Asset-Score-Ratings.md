# Asset Score & Ratings

## Deutsch

### Was ist der Asset Score?

Der Asset Score ist eine Gesamtbewertung von 0 bis 100 Punkten fuer jedes Wertpapier in Ihrem Portfolio. Stellen Sie sich den Score wie eine Schulnote vor: 100 ist Bestnote, 0 ist Durchgefallen. Der Score kombiniert fuenf verschiedene Bewertungskategorien zu einer einzigen Zahl, die Ihnen sagt, ob ein Asset gut oder schlecht dasteht.

**Warum ist das nuetzlich?** Anstatt sich durch dutzende Kennzahlen zu wuehlen, sehen Sie auf einen Blick: "Apple hat 78 Punkte -- das ist gut!" oder "Alibaba hat 35 Punkte -- Vorsicht!" Der Score fasst alles zusammen, was wichtig ist: Ist das Unternehmen gesund? Ist die Aktie fair bewertet? Geht der Trend nach oben? Ist das Risiko akzeptabel? Was sagen die Profis?

**Erklaerungskarte:** Oben in der Ansicht befindet sich eine hellblaue "Was ist der Asset Score?"-Karte, die das 0-100-Punktesystem kurz und verstaendlich erklaert. Alle ProFeatures-Tabs haben solche hellblauen "Was ist X?"-Erklaerungskarten, die Einsteigern den Einstieg erleichtern.

### Layout -- Sidebar mit Asset-Karten

Die Asset-Score-Ansicht ist als zweispaltiges Layout aufgebaut:

- **Linke Seite (~20% Breite):** Eine scrollbare Liste von Asset-Karten. Jede Karte zeigt den Asset-Namen mit Symbol (z.B. "Apple (AAPL)"), ein farbiges Score-Badge und die Empfehlung (Kaufen, Halten, Verkaufen etc.).
- **Rechte Seite (~80% Breite):** Die detaillierte Score-Aufschluesselung des ausgewaehlten Assets mit allen 5 Bewertungskategorien.
- **Navigation:** Klicken Sie auf eine Asset-Karte links, um rechts die Details dieses Assets zu sehen.

**Tipp:** Im Portfolio koennen Sie in der Asset-Score-Sektion auf "Details anzeigen" klicken -- die App navigiert dann direkt zum ProFeatures Asset-Score-Tab mit dem jeweiligen Asset vorausgewaehlt.

### Empfehlungen nach Score-Bereich

| Score | Empfehlung | Farbe | Was bedeutet das? |
|-------|------------|-------|-------------------|
| **75-100** | Kaufen | Dunkelgruen | Das Asset zeigt starke Signale in fast allen Bereichen: gute Fundamentaldaten, faire Bewertung, positiver Trend, geringes Risiko, positive Analystenmeinungen. Ein rundum ueberzeugendes Investment. |
| **60-74** | Kauf bei Ruecksetzer | Hellgruen | Gute Qualitaet, aber vielleicht gerade etwas teuer. Warten Sie auf einen guenstigeren Einstiegspreis (einen "Dip"). Wenn der Kurs 5-10% zurueckkommt, koennte das ein guter Zeitpunkt sein. |
| **50-59** | Halten | Gelb | Neutral -- weder besonders gut noch schlecht. Wenn Sie die Aktie schon besitzen, behalten Sie sie. Aber kaufen Sie nicht nach und investieren Sie neues Geld lieber in besser bewertete Assets. |
| **45-49** | Beobachten | Orange | Es gibt Schwaeche-Signale. Behalten Sie die Aktie eng im Auge und seien Sie bereit zu verkaufen, wenn es schlechter wird. Setzen Sie ggf. einen [[Position-Sizing|Stop-Loss]]. |
| **0-44** | Verkaufen | Rot | Mehrere negative Signale. Ueberpruefen Sie ernsthaft, ob Sie die Position noch halten sollten. In vielen Faellen ist es besser, Verluste zu begrenzen. |

**Datenvollstaendigkeit:** Nicht fuer jedes Asset sind alle Daten verfuegbar (z.B. haben ETFs keine Forward P/E oder Analysten-Ratings). Die App zeigt an, wie vollstaendig die Datenbasis ist:
- Ab 50% Vollstaendigkeit gilt der Score als zuverlaessig
- Unter 30% ist der Score wenig aussagekraeftig -- zu wenige Datenpunkte fuer eine fundierte Bewertung

---

### Entdeckungspool (Discovery Pool)

Neben Ihren eigenen Portfolio-Assets bewertet der Empfehlungs-Algorithmus automatisch einen Pool von 25 internationalen Blue-Chip-Aktien:

AAPL, MSFT, GOOGL, AMZN, NVDA, META, TSLA, V, JNJ, WMT, JPM, PG, UNH, HD, MA (US) sowie SAP.DE, SIE.DE, ALV.DE, DTE.DE, MBG.DE, BAS.DE, MUV2.DE (DE), AIR.PA (FR), ASML.AS (NL), NOVO-B.CO (DK).

Die **Top 5 Kaufempfehlungen** aus diesem Pool werden angezeigt — allerdings nur Assets, die noch nicht in Ihrem Portfolio sind.

### Datenquellen-Kaskade (Data Source Cascade)

Die Bewertungsdaten werden aus bis zu 6 Quellen zusammengetragen, wobei jede Quelle spezifische Daten liefert:

| Prioritaet | Quelle | Tageslimit | Daten |
|-------------|--------|-----------|-------|
| 1 | Yahoo Finance | Unbegrenzt | Kurs, KGV, Analysten, Charts |
| 2 | FMP | 250/Tag | Beta, Sektor, Branche, Marktkapitalisierung |
| 3 | EODHD | 20/Tag | PEG, Margen, ROE, Wachstum |
| 4 | Alpha Vantage | 25/Tag | Fundamentaldaten-Lueckenfuellung |
| 5 | Finnhub | 60/Min | Analysten-Empfehlungen |
| 6 | Technisch (berechnet) | N/A | MA50/200, RSI, ATR, Support/Resistance |

Bei Erreichen des Tageslimits einer Quelle wird automatisch die naechste Quelle verwendet.

---

### Die 5 Bewertungs-Kategorien

#### Kategorie 1: Fundamental (40% Gewichtung) -- Ist das Unternehmen gesund?

Die wichtigste Kategorie mit der groessten Gewichtung. Sie prueft, ob das Unternehmen hinter der Aktie finanziell solide ist. Denn langfristig folgt der Aktienkurs immer den Fundamentaldaten.

| Kennzahl | Was wird geprueft? | Gut (10 Punkte) | Mittel (5 Punkte) | Schlecht (0 Punkte) | Beispiel |
|----------|-------------------|:----------------:|:------------------:|:-------------------:|----------|
| **Umsatzwachstum** | Waechst das Unternehmen? Ein wachsendes Unternehmen verdient jedes Jahr mehr. | >15% | 5-15% | <5% | Apple waechst um 8% = 5 Punkte |
| **Profitabilitaet** | Verdient das Unternehmen wirklich Geld? Die Nettomarge zeigt, wie viel vom Umsatz als Gewinn uebrig bleibt. | >20% | 10-20% | <10% | Apple hat 25% Marge = 10 Punkte (von 100 EUR Umsatz bleiben 25 EUR Gewinn) |
| **Stabilitaet** | Ist das Unternehmen finanziell stabil? Die Eigenkapitalquote zeigt, wie viel des Unternehmens mit eigenem Geld (statt Schulden) finanziert ist. | >40% | 25-40% | <25% | Apple hat 35% = 5 Punkte |
| **Cashflow** | Fliesst tatsaechlich Geld ins Unternehmen? Gewinn auf dem Papier ist gut, aber echter Geldzufluss ist besser. | Positiv & wachsend | Positiv & stabil | Negativ | Apple hat wachsenden Cashflow = 10 Punkte |

**Maximal 40 Punkte** (4 Kennzahlen x 10 Punkte x 40% Gewichtung = 16 gewichtete Punkte). In der Praxis wird der Rohwert (0-40) auf den gewichteten Anteil am Gesamtscore umgerechnet.

#### Kategorie 2: Bewertung (20% Gewichtung) -- Ist die Aktie fair bepreist?

Prueft, ob Sie fuer die Aktie einen angemessenen Preis zahlen. Eine grossartige Firma kann trotzdem ein schlechtes Investment sein, wenn der Preis zu hoch ist.

| Kennzahl | Was wird geprueft? | Bedeutung fuer Einsteiger |
|----------|-------------------|--------------------------|
| **KGV (Forward P/E)** | Preis geteilt durch erwarteten Gewinn naechstes Jahr. Je niedriger, desto guenstiger. | Unter 15: guenstig (Schnaeppchen moeglich). 15-30: fair (normaler Bereich). Ueber 30: teuer (hohe Erwartungen eingepreist). |
| **PEG Ratio** | KGV geteilt durch Wachstumsrate. Beruecksichtigt, ob ein hohes KGV durch schnelles Wachstum gerechtfertigt ist. | Unter 1: unterbewertet (Wachstum ist hoeher als der Preis vermuten laesst). 1-2: fair. Ueber 2: ueberbewertet. |
| **Sektor-Vergleich** | Ist die Aktie teurer oder billiger als ihre Konkurrenten im gleichen Sektor? | Unter dem Sektor-Durchschnitt: gut (relativ guenstig). Darueber: teuer (relativ teuer im Vergleich zu Wettbewerbern). |

**Einfaches Beispiel:** Apple hat ein KGV von 28 (fair) und ein PEG von 1,5 (fair). Der Tech-Sektor hat ein durchschnittliches KGV von 32, also ist Apple relativ guenstig im Vergleich. Bewertungs-Score: gut.

#### Kategorie 3: Technik (20% Gewichtung) -- Was sagt der Chart?

Analysiert den Kursverlauf und technische Signale. Waehrend die Fundamentaldaten das "Was" zeigen (Unternehmensqualitaet), zeigt die Technik das "Wann" (ist jetzt ein guter Zeitpunkt?).

| Kennzahl | Was wird geprueft? | Einfach erklaert |
|----------|-------------------|-----------------|
| **MA50 / MA200** | Liegt der Kurs ueber oder unter dem 50-Tage- und 200-Tage-Durchschnitt? | Ueber beiden = Aufwaertstrend (bullisch). Unter beiden = Abwaertstrend (baerisch). Dazwischen = unklar. |
| **RSI** | Ist die Aktie ueberkauft oder ueberverkauft? Der Relative Strength Index misst die Staerke der letzten Kursbewegungen. | RSI >70: ueberkauft -- der Kurs ist moeglicherweise zu schnell gestiegen und ein Ruecksetzer droht. RSI <30: ueberverkauft -- die Aktie koennte zu billig sein (Kaufgelegenheit?). |
| **Golden/Death Cross** | Kreuzen sich die 50-Tage- und 200-Tage-Durchschnitte? | Golden Cross (MA50 kreuzt MA200 von unten nach oben): Ein sehr positives Signal, das oft den Beginn eines laengeren Aufwaertstrends anzeigt (+5 Bonuspunkte). Death Cross (MA50 kreuzt MA200 von oben nach unten): Ein sehr negatives Signal (-5 Punkte). |

#### Kategorie 4: Risiko (10% Gewichtung) -- Wie riskant ist die Aktie?

| Kennzahl | Was wird geprueft? | Einfach erklaert |
|----------|-------------------|-----------------|
| **[[Berechnungsformeln|Volatilitaet]] (ATR)** | Wie stark schwankt der Kurs taeglich? ATR = Average True Range, die durchschnittliche taegliche Schwankungsbreite. | Unter 2%: ruhig (langweilig, aber sicher). 2-5%: normal fuer die meisten Aktien. Ueber 5%: sehr volatil (aufregend, aber riskant). |
| **[[Berechnungsformeln|Beta]]** | Schwankt die Aktie mehr oder weniger als der Gesamtmarkt? | Beta <1: ruhiger als der Markt (defensiv). Beta 1,0: bewegt sich genau wie der Markt. Beta >1,5: deutlich volatiler als der Markt (aggressiv). |

**Beta-Beispiel fuer Einsteiger:** Beta 0,8 bedeutet: Wenn der S&P 500 um 10% faellt, faellt diese Aktie nur um ca. 8%. Beta 1,5 bedeutet: Wenn der Markt um 10% faellt, faellt die Aktie um ca. 15%. In Crashs verlieren Sie mit einer Beta-1,5-Aktie also 50% mehr als der Markt.

#### Kategorie 5: Stimmung (10% Gewichtung) -- Was denken die Profis?

| Kennzahl | Was wird geprueft? |
|----------|--------------------|
| **Analysten-Rating** | Der Durchschnitt aller professionellen Analysten-Empfehlungen auf einer Skala von 1 (Strong Buy) bis 5 (Strong Sell). Je naeher an 1, desto positiver die Expertenmeinung. |
| **Marktstimmung** | Allgemeine Marktstimmung basierend auf dem VIX (Angst-Index, siehe [[Risiko-Analyse|Sektor-Rotation]]) und weiteren Sentiment-Indikatoren. Zeigt, ob der Gesamtmarkt gerade optimistisch oder pessimistisch ist. |

---

### Analysten-Ratings

**Was sind Analysten?** Analysten sind professionelle Finanzexperten bei Banken und Forschungsfirmen (wie Goldman Sachs, Morgan Stanley, Deutsche Bank, UBS), die Unternehmen detailliert analysieren. Sie lesen Quartalsberichte, sprechen mit dem Management, vergleichen mit der Konkurrenz und sprechen dann eine Empfehlung aus.

**Rating-Skala:**

| Rating | Wert | Erwartung | Was der Analyst damit sagt |
|--------|:----:|-----------|---------------------------|
| **Strong Buy** | 1,0 | Kurs soll >20% steigen | "Ich bin ueberzeugt: Diese Aktie ist massiv unterbewertet und wird deutlich steigen." |
| **Buy** | 2,0 | Kurs soll 10-20% steigen | "Gute Kaufgelegenheit. Ich erwarte solide Kursgewinne." |
| **Hold** | 3,0 | Kurs bleibt etwa gleich (-5% bis +10%) | "Abwarten. Nicht kaufen, aber auch nicht verkaufen." |
| **Sell** | 4,0 | Kurs koennte 10-20% fallen | "Ich sehe Probleme. Besser jetzt verkaufen." |
| **Strong Sell** | 5,0 | Kurs koennte >20% fallen | "Dringend verkaufen! Grosse Verluste drohen." |

**Konsensus-Rating:** Der Durchschnitt aller Analysten. Beispiel: Wenn 20 Analysten Apple bewerten und der Durchschnitt 1,8 ist, liegt das zwischen Strong Buy und Buy -- ein sehr positives Signal.

**Was zeigt die App?**
- Empfehlung (z.B. "Strong Buy")
- Anzahl der Analysten, die bewertet haben
- Durchschnittliches Kursziel in EUR
- Aufwaertspotenzial in % (Differenz zwischen Kursziel und aktuellem Kurs)
- Ob sich das Rating kuerzlich geaendert hat (Upgrade/Downgrade)

**Balkenvisualisierung:** Ein horizontales Balkendiagramm zeigt die Verteilung der Meinungen: Wie viele Analysten sagen Strong Buy, wie viele Buy, Hold, Sell, Strong Sell. So sehen Sie auf einen Blick, ob die Meinungen einheitlich oder gespalten sind.

**Filter-Optionen:**
- **Alle Assets:** Zeigt Ratings fuer alle Assets in Ihrem Portfolio und Watchlist
- **Nur Portfolio:** Nur Assets, die Sie tatsaechlich besitzen
- **Nur [[Watchlist]]:** Nur Assets auf Ihrer Beobachtungsliste
- **Kuerzlich geaendert:** Nur Assets, deren Rating sich kuerzlich geaendert hat (besonders interessant!)

---

### Preis-Alarme -- Nie eine Gelegenheit verpassen

**Erklaerungskarte:** Oben in der Ansicht befindet sich eine hellblaue "Was sind Kursziele?"-Karte, die das Konzept von Preis-Alarmen einfach erklaert.

Preis-Alarme benachrichtigen Sie automatisch, wenn bestimmte Bedingungen erfuellt sind. Sie muessen nicht den ganzen Tag auf die Kurse schauen -- die App ueberwacht fuer Sie und meldet sich, wenn es soweit ist.

**Score-basierte Kursziel-Vorschlaege:** Die App zeigt bis zu 3 intelligente Kursziel-Vorschlaege, basierend auf den Assets mit dem hoechsten Asset Score. Fuer Assets, die noch keinen aktiven Alarm haben, schlaegt die App automatisch Kursziele vor. Mit dem Button "Kursziel anlegen" wird das Alarm-Formular mit den vorgeschlagenen Werten vorausgefuellt, sodass Sie den Alarm mit einem Klick erstellen koennen.

**Zweifache Zustellung:** Jeder Alarm wird doppelt zugestellt:
1. Als **macOS-System-Benachrichtigung** (erscheint oben rechts auf Ihrem Bildschirm, auch wenn die App im Hintergrund laeuft)
2. Als **In-App-Toast** (eine animierte Benachrichtigung innerhalb der App)

**Die 7 Alarm-Typen:**

| Typ | Icon | Was passiert? | Eingabe | Beispiel |
|-----|------|-------------|---------|----------|
| **Kurs ueber X** | arrow.up.circle | Alarm wenn der Kurs ueber Ihren Zielwert steigt | EUR-Betrag | "Benachrichtige mich wenn Apple ueber 200 EUR steigt" -- z.B. weil Sie bei diesem Kurs verkaufen moechten |
| **Kurs unter X** | arrow.down.circle | Alarm wenn der Kurs unter Ihren Zielwert faellt | EUR-Betrag | "Benachrichtige mich wenn Apple unter 160 EUR faellt" -- z.B. weil das eine Kaufgelegenheit waere |
| **Portfolio-Verlust >X%** | exclamationmark.triangle | Alarm wenn Ihr Gesamtportfolio zu stark faellt | Prozent | "Warnung wenn mein Portfolio mehr als 10% im Minus ist" -- Schutz vor grossen Verlusten |
| **Portfolio-Gewinn >X%** | chart.line.uptrend.xyaxis | Alarm wenn Ihr Portfolio ein Gewinnziel erreicht | Prozent | "Benachrichtigung wenn mein Portfolio 20% im Plus ist" -- Zeit, Gewinne mitzunehmen? |
| **Earnings-Erinnerung** | calendar | Erinnerung vor dem Quartalsbericht eines Unternehmens | Tage vorher | "Erinnere mich 3 Tage vor den Apple-Earnings" -- damit Sie vorbereitet sind |
| **[[Dividenden|Dividenden]]-Erinnerung** | banknote | Erinnerung vor dem Dividenden-Ex-Tag | Tage vorher | "Erinnere mich 1 Tag vor dem Ex-Dividenden-Datum von Allianz" -- letzte Chance zum Kauf mit Dividendenanspruch |
| **Allokations-Abweichung** | slider.horizontal.3 | Alarm wenn Portfolio-Drift eine Schwelle ueberschreitet | Prozent | "Benachrichtige mich wenn meine Sektor-Allokation um ±10% vom Ziel abweicht" |

#### Allokations-Abweichungs-Alarm (Rebalancing-Integration)

Der **Allocation Deviation Alert** ist ein automatischer Alarm-Typ, der Portfolio-Drift ueberwacht. Er wird direkt in der [[Rebalancing-Attribution|Rebalancing]]-View konfiguriert.

**Wie funktioniert es?**
- **Allokations-Modi:** Sektor, Region oder Asset-Typ
- **Schwellen:** ±5%, ±10%, ±15%, ±20% vom Zielwert
- **Trigger:** Nach jedem Marktdaten-Refresh
- **Wiederholend:** 24h Cooldown zwischen Auslösungen
- **Benachrichtigung:** System-Benachrichtigung + In-App-Toast mit Details

**Beispiel-Benachrichtigung:**
> "Allokations-Abweichung: Technologie +8.3%
> Ziel: 25%, Aktuell: 33.3%
> [[Rebalancing-Attribution|Rebalancing empfohlen]]"

**Symbol-Feld:** Der Alert speichert den gewaehlten AllocationMode als `symbol`-Feld (z.B. "sector", "region", "assetType").

**Integration:** Toggle-Switch + Schwellen-Picker in der Rebalancing-View, direkt neben dem "Trade-Vorschlaege"-Button. So verbinden Sie automatische Ueberwachung mit manuellen Rebalancing-Aktionen.

**Was ist der Ex-Tag?** Der Ex-Dividenden-Tag ist der Tag, ab dem eine Aktie "ohne" (ex) Dividendenanspruch gehandelt wird. Wenn Sie die Aktie VOR dem Ex-Tag besitzen, erhalten Sie die Dividende. Wenn Sie sie am Ex-Tag oder danach kaufen, erhalten Sie die naechste Dividende NICHT.

**4 Alarm-Status:**
- **Aktiv:** Der Alarm ueberwacht aktiv die Bedingung
- **Pausiert:** Temporaer deaktiviert (Sie koennen ihn jederzeit wieder aktivieren)
- **Ausgeloest:** Die Bedingung wurde erfuellt und Sie wurden benachrichtigt
- **Abgelaufen:** Ein zeitbasierter Alarm (z.B. Earnings-Erinnerung) ist abgelaufen

**Zusaetzliche Optionen:**
- **Wiederholender Alarm:** Reaktiviert sich automatisch nach Ausloesung (nuetzlich z.B. fuer: "Benachrichtige mich JEDES Mal wenn Apple unter 160 EUR faellt")
- **Optionale Notiz:** Fuegen Sie eine persoenliche Notiz hinzu, damit Sie sich spaeter erinnern, WARUM Sie diesen Alarm gesetzt haben (z.B. "Kaufen wenn unter 160, weil dann P/E unter 20")

---

## English

### What Is the Asset Score?

The Asset Score is an overall rating from 0 to 100 points for each security in your portfolio. Think of the score like a school grade: 100 is best, 0 is failing. The score combines five different assessment categories into a single number that tells you whether an asset is doing well or poorly.

**Why is this useful?** Instead of wading through dozens of metrics, you see at a glance: "Apple has 78 points -- that is good!" or "Alibaba has 35 points -- be careful!" The score summarizes everything that matters: Is the company healthy? Is the stock fairly priced? Is the trend upward? Is the risk acceptable? What do the professionals think?

**Explanation Card:** At the top of the view there is a light blue "Was ist der Asset Score?" explanation card that briefly explains the 0-100 scoring system. All ProFeatures tabs have these light blue "Was ist X?" explanation cards to help beginners get started.

### Layout -- Sidebar with Asset Cards

The Asset Score view uses a two-column layout:

- **Left side (~20% width):** A scrollable list of asset cards. Each card shows the asset name with symbol (e.g., "Apple (AAPL)"), a colored score badge, and the recommendation (Buy, Hold, Sell, etc.).
- **Right side (~80% width):** The detailed score breakdown for the selected asset with all 5 assessment categories.
- **Navigation:** Click an asset card on the left to see its details on the right.

**Tip:** In the Portfolio view, you can click "Details anzeigen" in the Asset Score section -- the app navigates directly to the ProFeatures Asset Score tab with that asset preselected.

### Recommendations by Score Range

| Score | Recommendation | Color | What does it mean? |
|-------|---------------|-------|-------------------|
| **75-100** | Buy | Dark Green | Strong signals across almost all areas: good fundamentals, fair valuation, positive trend, low risk, positive analyst opinions. A thoroughly convincing investment. |
| **60-74** | Buy on Dip | Light Green | Good quality, but perhaps currently a bit expensive. Wait for a better entry price (a "dip"). When the price pulls back 5-10%, that could be a good time. |
| **50-59** | Hold | Yellow | Neutral -- neither particularly good nor bad. If you already own the stock, keep it. But do not add more and invest new money in better-rated assets instead. |
| **45-49** | Watch | Orange | There are weakness signals. Monitor the stock closely and be ready to sell if things deteriorate. Consider setting a [[Position-Sizing|stop-loss]]. |
| **0-44** | Sell | Red | Multiple negative signals. Seriously consider whether you should still hold this position. In many cases, it is better to cut losses. |

**Data Completeness:** Not all data is available for every asset (e.g., ETFs lack Forward P/E or analyst ratings). The app indicates how complete the data basis is: above 50% completeness the score is considered reliable; below 30% the score is not very meaningful.

### Discovery Pool

Beyond your own portfolio assets, the recommendation algorithm automatically evaluates a pool of 25 international blue-chip stocks:

AAPL, MSFT, GOOGL, AMZN, NVDA, META, TSLA, V, JNJ, WMT, JPM, PG, UNH, HD, MA (US) plus SAP.DE, SIE.DE, ALV.DE, DTE.DE, MBG.DE, BAS.DE, MUV2.DE (DE), AIR.PA (FR), ASML.AS (NL), NOVO-B.CO (DK).

The **Top 5 buy recommendations** from this pool are displayed — only assets not already in your portfolio.

### Data Source Cascade

Valuation data is gathered from up to 6 sources, each providing specific data:

| Priority | Source | Daily Limit | Data Provided |
|----------|--------|-------------|--------------|
| 1 | Yahoo Finance | Unlimited | Price, P/E, Analysts, Charts |
| 2 | FMP | 250/day | Beta, Sector, Industry, Market Cap |
| 3 | EODHD | 20/day | PEG, Margins, ROE, Growth |
| 4 | Alpha Vantage | 25/day | Fundamentals gap-fill |
| 5 | Finnhub | 60/min | Analyst recommendations |
| 6 | Technical (computed) | N/A | MA50/200, RSI, ATR, Support/Resistance |

When a source hits its daily limit, the next source is automatically used.

### The 5 Categories

#### Category 1: Fundamental (40% Weight) -- Is the Company Healthy?

The most important category with the largest weighting. It checks whether the company behind the stock is financially solid. Long-term, stock prices always follow fundamentals.

| Metric | What is checked? | Good (10 pts) | Medium (5 pts) | Poor (0 pts) | Example |
|--------|-----------------|:-------------:|:--------------:|:------------:|---------|
| **Revenue Growth** | Is the company growing? | >15% | 5-15% | <5% | Apple grows 8% = 5 points |
| **Profitability** | Does the company actually make money? (Net margin) | >20% | 10-20% | <10% | Apple has 25% margin = 10 points |
| **Stability** | Is the company financially stable? (Equity ratio) | >40% | 25-40% | <25% | Apple has 35% = 5 points |
| **Cash Flow** | Is actual money flowing in? Paper profit is good, real cash inflow is better. | Positive & growing | Positive & stable | Negative | Apple has growing cash flow = 10 points |

#### Category 2: Valuation (20% Weight) -- Is the Stock Fairly Priced?

Checks whether you are paying a fair price. A great company can still be a bad investment if the price is too high.

| Metric | What is checked? | Beginner's guide |
|--------|-----------------|-----------------|
| **Forward P/E** | Price divided by expected earnings next year. Lower = cheaper. | Under 15: cheap. 15-30: fair. Over 30: expensive. |
| **PEG Ratio** | P/E divided by growth rate. Accounts for whether a high P/E is justified by fast growth. | Under 1: undervalued. 1-2: fair. Over 2: overvalued. |
| **Sector Comparison** | Is the stock more expensive or cheaper than its competitors in the same sector? | Below sector average: good. Above: expensive. |

#### Category 3: Technical (20% Weight) -- What Does the Chart Say?

Analyzes price trends and technical signals. While fundamentals show the "what" (company quality), technicals show the "when" (is now a good time?).

| Metric | What is checked? | Simply explained |
|--------|-----------------|-----------------|
| **MA50 / MA200** | Is the price above or below the 50-day and 200-day moving average? | Above both = uptrend (bullish). Below both = downtrend (bearish). |
| **RSI** | Is the stock overbought or oversold? | RSI >70: overbought (possible pullback ahead). RSI <30: oversold (possible buying opportunity). |
| **Golden/Death Cross** | Do the 50-day and 200-day averages cross? | Golden Cross (MA50 crosses above MA200): very positive signal, often starts a longer uptrend (+5 bonus points). Death Cross (opposite): very negative (-5 points). |

#### Category 4: Risk (10% Weight) -- How Risky Is the Stock?

| Metric | What is checked? | Simply explained |
|--------|-----------------|-----------------|
| **[[Berechnungsformeln|Volatility]] (ATR)** | How much does the price swing daily? | Under 2%: calm. 2-5%: normal. Over 5%: very volatile. |
| **[[Berechnungsformeln|Beta]]** | Does the stock fluctuate more or less than the overall market? | Beta <1: calmer than the market. Beta >1.5: significantly more volatile. |

**Beta example:** Beta 0.8 means: if the market falls 10%, this stock falls only about 8%. Beta 1.5 means: if the market falls 10%, this stock falls about 15%. In a crash, you lose 50% more with a beta-1.5 stock.

#### Category 5: Sentiment (10% Weight) -- What Do the Professionals Think?

| Metric | What is checked? |
|--------|-----------------|
| **Analyst Rating** | Average of all professional analyst recommendations on a scale from 1 (Strong Buy) to 5 (Strong Sell). |
| **Market Sentiment** | Overall market mood based on the VIX (fear index, see [[Risiko-Analyse|Sector Rotation]]) and other sentiment indicators. |

---

### Analyst Ratings

**What are analysts?** Analysts are professional financial experts at banks and research firms (like Goldman Sachs, Morgan Stanley, Deutsche Bank, UBS) who analyze companies in detail. They read quarterly reports, speak with management, compare with competitors, and then issue a recommendation.

**Rating Scale:**

| Rating | Value | Expectation | What the analyst is saying |
|--------|:-----:|-------------|---------------------------|
| **Strong Buy** | 1.0 | Price should rise >20% | "I am convinced: this stock is massively undervalued and will rise significantly." |
| **Buy** | 2.0 | Price should rise 10-20% | "Good buying opportunity. I expect solid price gains." |
| **Hold** | 3.0 | Price stays roughly the same (-5% to +10%) | "Wait and see. Do not buy, but do not sell either." |
| **Sell** | 4.0 | Price could fall 10-20% | "I see problems. Better to sell now." |
| **Strong Sell** | 5.0 | Price could fall >20% | "Sell urgently! Major losses ahead." |

**Consensus Rating:** The average of all analysts. Example: if 20 analysts rate Apple and the average is 1.8, that is between Strong Buy and Buy -- a very positive signal.

**What the app shows:** Recommendation, number of analysts, average price target in EUR, upside potential in %, whether the rating has recently changed (upgrade/downgrade).

**Bar Visualization:** A horizontal bar chart shows the distribution of opinions: how many analysts say Strong Buy, Buy, Hold, Sell, Strong Sell. This lets you see at a glance whether opinions are unified or divided.

**Filter Options:** All assets, portfolio only, [[Watchlist|watchlist]] only, recently changed ratings.

---

### Price Alerts -- Never Miss an Opportunity

**Explanation Card:** At the top of the view there is a light blue "Was sind Kursziele?" explanation card that explains the concept of price alerts in simple terms.

Price Alerts notify you automatically when certain conditions are met. You do not need to watch prices all day -- the app monitors for you and alerts you when the time comes.

**Score-based Price Target Suggestions:** The app shows up to 3 intelligent price target suggestions based on the assets with the highest Asset Score. For assets that do not yet have an active alert, the app automatically suggests price targets. The "Kursziel anlegen" button prefills the alert form with the suggested values, so you can create the alert with a single click.

**Dual Delivery:** Every alert is delivered twice:
1. As a **macOS system notification** (appears in the top-right corner, even when the app is in the background)
2. As an **in-app toast** (an animated notification within the app)

**The 7 Alert Types:**

| Type | Icon | What happens? | Input | Example |
|------|------|-------------|-------|---------|
| **Price Above X** | arrow.up.circle | Alert when price rises above your target | EUR amount | "Notify me when Apple rises above 200 EUR" -- e.g., because you want to sell at that price |
| **Price Below X** | arrow.down.circle | Alert when price falls below your target | EUR amount | "Notify me when Apple falls below 160 EUR" -- e.g., because that would be a buying opportunity |
| **Portfolio Loss >X%** | exclamationmark.triangle | Alert when your total portfolio falls too much | Percent | "Warning when my portfolio is more than 10% in the red" -- protection against large losses |
| **Portfolio Gain >X%** | chart.line.uptrend.xyaxis | Alert when your portfolio reaches a profit target | Percent | "Notify me when my portfolio is 20% in profit" -- time to take some gains? |
| **Earnings Reminder** | calendar | Reminder before a company's quarterly report | Days before | "Remind me 3 days before Apple's earnings" -- so you are prepared |
| **[[Dividenden|Dividend]] Reminder** | banknote | Reminder before the dividend ex-date | Days before | "Remind me 1 day before Allianz's ex-dividend date" -- last chance to buy with dividend entitlement |
| **Allocation Deviation** | slider.horizontal.3 | Alert when portfolio drift exceeds a threshold | Percent | "Notify me when my sector allocation deviates ±10% from target" |

#### Allocation Deviation Alert (Rebalancing Integration)

The **Allocation Deviation Alert** is an automatic alert type that monitors portfolio drift. It is configured directly in the [[Rebalancing-Attribution|Rebalancing]] view.

**How does it work?**
- **Allocation modes:** Sector, Region, or Asset Type
- **Thresholds:** ±5%, ±10%, ±15%, ±20% from target
- **Trigger:** After every market data refresh
- **Repeating:** 24h cooldown between triggers
- **Notification:** System notification + in-app toast with details

**Example notification:**
> "Allocation Deviation: Technology +8.3%
> Target: 25%, Current: 33.3%
> [[Rebalancing-Attribution|Rebalancing recommended]]"

**Symbol field:** The alert stores the selected AllocationMode as the `symbol` field (e.g., "sector", "region", "assetType").

**Integration:** Toggle switch + threshold picker in the Rebalancing view, right next to the "Trade Suggestions" button. This connects automatic monitoring with manual rebalancing actions.

**What is the ex-date?** The ex-dividend date is the day from which a stock trades "without" (ex) the dividend entitlement. If you own the stock BEFORE the ex-date, you receive the dividend. If you buy on or after the ex-date, you do NOT receive the next dividend.

**4 Alert Statuses:**
- **Active:** The alert is actively monitoring the condition
- **Paused:** Temporarily deactivated (you can reactivate anytime)
- **Triggered:** The condition was met and you were notified
- **Expired:** A time-based alert (e.g., earnings reminder) has expired

**Additional Options:**
- **Repeating Alert:** Automatically reactivates after triggering (useful for: "Notify me EVERY time Apple falls below 160 EUR")
- **Optional Note:** Add a personal note so you remember later WHY you set this alert (e.g., "Buy if below 160 because P/E drops under 20")

---

*Dieses Feature ist Teil des Plus- und Premium-Abonnements. / This feature is part of the Plus and Premium subscription.*
