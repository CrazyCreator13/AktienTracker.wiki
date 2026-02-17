# Risiko-Analyse / Risk Analysis

## Deutsch

Die Risiko-Analyse ist die umfassendste Analyse-Suite in AktienTracker. Sie besteht aus sechs Modulen: Monte-Carlo-Simulation, Risikobudget, Backtest, Sektor-Backtest, Sektor-Rotation und Historische Risiko-Allokation. Alle sind **Premium-Features**.

**Warum brauchen Sie Risiko-Analyse?** Viele Anleger schauen nur auf die Rendite: "Mein Portfolio hat 12% gemacht -- toll!" Aber das ist nur die halbe Wahrheit. Die andere Haelfte ist das Risiko: Wie wahrscheinlich ist es, dass Ihr Portfolio 20% oder mehr verliert? Koennte ein Crash Ihren Ruhestand gefaehrden? Die Risiko-Analyse beantwortet genau diese Fragen -- mit wissenschaftlichen Methoden, die auch professionelle Fondsmanager verwenden.

**Layout der Risiko-Analyse:**
- **Obere Reihe:** Links ein Gauge-Diagramm mit Breakdown-Balken (Risikoverteilung), rechts ein Scatter-Chart "Risiko nach Positionen" (jede Position als Punkt nach Volatilitaet und Gewichtung)
- **Kennzahlen-Reihe:** Darunter 6 Kernkennzahlen in einer einzigen Reihe (LazyVGrid, 6 Spalten) -- kompakt und auf einen Blick erfassbar
- **Asset-Liste:** Zeigt jetzt **Name + (Symbol)** statt nur dem Symbol, fuer bessere Lesbarkeit
- Klare **Divider** trennen die einzelnen Abschnitte visuell voneinander

**Erklaerungskarten:** Alle Risiko-Module enthalten eine hellblaue "Was ist X?"-Erklaerungskarte am Anfang, die das jeweilige Konzept kurz und verstaendlich erklaert:
- Risiko-Analyse: *"Was zeigt die Risiko-Analyse?"*
- Risikosimulation (Monte Carlo): *"Was ist die Risikosimulation?"*
- Backtesting: *"Was ist Backtesting?"*
- Sektor-Rotation: *"Was ist Sektor-Rotation?"*

---

### Monte-Carlo-Simulation -- 1.000 moegliche Zukunftsszenarien

**Was ist eine Monte-Carlo-Simulation?** Stellen Sie sich vor, Sie wuerden 1.000 Paralleluniversen simulieren, in denen Ihr Portfolio unterschiedliche Wege nimmt. In manchen Universen laeuft alles gut, in anderen gibt es Crashs, und in den meisten passiert etwas dazwischen. Die Monte-Carlo-Simulation zeigt Ihnen, wie wahrscheinlich verschiedene Ergebnisse sind.

**Wie funktioniert das technisch?** Die App nimmt die historische [[Berechnungsformeln|Volatilitaet]] Ihrer groessten Assets (Top 15 nach Wert) und generiert 1.000 zufaellige Rendite-Pfade mit der [[Berechnungsformeln|Box-Muller-Methode]]. Jeder Pfad simuliert einen moeglichen Kursverlauf. 20 dieser Pfade werden als Linien im Chart angezeigt, damit Sie die Bandbreite visuell sehen koennen.

**Kernkennzahlen:**

| Kennzahl | Was bedeutet das? | Beispiel |
|----------|-------------------|----------|
| **Median Drawdown** | Der "typische" maximale Verlust, den Sie erwarten koennten. Die Haelfte aller 1.000 Szenarien war besser, die Haelfte schlechter. | -8,5% bedeutet: In einem typischen Szenario wuerde Ihr Portfolio maximal 8,5% vom Hoechststand fallen |
| **Median-Rendite** | Die mittlere Endrendite ueber alle 1.000 Szenarien. | +4,2% bedeutet: In einem typischen Szenario waechst Ihr Portfolio um 4,2% |
| **95. Perzentil** | Der Verlust, der in 95% der Szenarien NICHT ueberschritten wird. Nur in 5% der Faelle geht es schlechter. | -18% bedeutet: In 95 von 100 Szenarien verlieren Sie nicht mehr als 18% |
| **99. Perzentil** | Das extreme Tail-Risiko. Nur in 1% der Faelle schlimmer. | -28% bedeutet: Fast nie schlimmer, aber im absoluten Worst Case -28% |
| **[[Berechnungsformeln|Value at Risk (VaR)]]** | Entspricht dem 95. Perzentil. DER Standard fuer Risikomessung bei Banken weltweit. | VaR 95% = -18% |

**Zeithorizonte:** Sie koennen 4 verschiedene Zeitraeume simulieren: 1 Monat, 3 Monate, 6 Monate oder 1 Jahr. Laengere Zeithorizonte zeigen naturgemaeß groessere Schwankungsbreiten.

**Histogramm:** Unterhalb des Charts zeigt ein Balkendiagramm die Verteilung der Drawdowns. Die Balken sind farbcodiert:
- Gruen: Drawdown unter 10% (geringes Risiko)
- Gelb: Drawdown 10-20% (moderates Risiko)
- Orange: Drawdown 20-30% (hohes Risiko)
- Rot: Drawdown ueber 30% (sehr hohes Risiko)

**Risiko-Bewertung (automatisch):**
- 95%-Szenario > 30% Verlust = **Hohes Risiko** -- Ihr Portfolio ist stark gefaehrdet
- 95%-Szenario 15-30% Verlust = **Mittleres Risiko** -- akzeptabel, aber pruefenswert
- 95%-Szenario < 15% Verlust = **Niedriges Risiko** -- Ihr Portfolio ist gut aufgestellt

**Praxisbeispiel:** Maria hat ein Portfolio von 50.000 EUR. Die Monte-Carlo-Simulation zeigt: VaR 95% = -18% ueber 6 Monate. Das bedeutet: In 95 von 100 moeglichen Zukunftsszenarien wird Maria in den naechsten 6 Monaten nicht mehr als 9.000 EUR verlieren. Nur in 5 von 100 Faellen koennte es schlimmer kommen. Damit kann Maria einschaetzen, ob sie mit diesem Risiko leben kann.

---

### Risikobudget -- Wer traegt wie viel Risiko bei?

**Was ist Risikobudgetierung?** In einem Portfolio tragen verschiedene Assets unterschiedlich viel zum Gesamtrisiko bei. Eine volatile Krypto-Position mit nur 5% Gewichtung kann mehr Risiko beitragen als eine stabile Anleihen-Position mit 20% Gewichtung. Risikobudgetierung hilft Ihnen, dieses Ungleichgewicht zu erkennen und zu korrigieren.

**Einfache Analogie:** Stellen Sie sich ein Team vor: Ein Mitarbeiter, der staendig Fehler macht (hohe Volatilitaet), verursacht mehr Probleme als drei zuverlaessige Mitarbeiter zusammen, auch wenn er nur einer von zehn ist. Risikobudgetierung zeigt Ihnen, welcher "Mitarbeiter" in Ihrem Portfolio die meisten Probleme verursacht.

**Die 3 Optimierungs-Methoden:**

| Methode | Einfach erklaert | Fuer wen? |
|---------|-----------------|-----------|
| **[[Berechnungsformeln|Risk Parity]]** | Jedes Asset soll gleich viel zum Risiko beitragen. Volatile Assets bekommen weniger Gewicht, stabile mehr. | Anleger, die maximale Risiko-Diversifikation wollen |
| **Inverse Volatilitaet** | Gewichtung umgekehrt proportional zur Schwankung. Je ruhiger ein Asset, desto groesser seine Gewichtung. | Anleger, die ein moeglichst ruhiges Portfolio wollen |
| **Max Diversifikation** | Maximiert das Verhaeltnis zwischen Einzelvolatilitaeten und Portfoliovolatilitaet -- nutzt den Diversifikationseffekt optimal aus. | Anleger, die die bestmoegliche Streuung suchen |

**Portfolio-Metriken:**
- **Portfolio-Volatilitaet:** Wie stark Ihr Gesamtportfolio schwankt (annualisiert). Unter 15% ist ruhig, ueber 30% ist sehr volatil.
- **Sharpe Ratio** — Misst die risikobereinigte Rendite: Wie viel Rendite erhalten Sie pro Einheit eingegangenes Risiko? Ein hoeherer Wert ist besser. Ueber 1,0 gilt als gut, ueber 2,0 als sehr gut.
- **Sortino Ratio** — Wie die Sharpe Ratio, aber beruecksichtigt nur die Downside-Volatilitaet (negative Renditen). Ein hoeherer Wert bedeutet bessere risikobereinigte Rendite bei Betrachtung nur der Verlustrisiken.
- **Konzentration ([[Berechnungsformeln|HHI]]):** Herfindahl-Hirschman-Index -- misst, wie konzentriert Ihr Portfolio ist. 1/N = perfekt diversifiziert (N = Anzahl Assets), > 0,4 = hohes Klumpenrisiko. Details: Siehe [[Berechnungsformeln]].
- **Asset-Tabelle:** Zeigt fuer jedes Asset in einer uebersichtlichen Tabelle: Volatilitaet, aktuelle Gewichtung, tatsaechlicher Risikobeitrag in %, optimale Gewichtung laut Methode, und Delta (Differenz mit Farbcodierung: gruen = wenig anpassen, rot = stark anpassen)

**Praxisbeispiel:** Marias Portfolio (50.000 EUR): Apple 40%, Microsoft 30%, Bitcoin 10%, Gold-ETF 20%. Die Risk-Parity-Analyse zeigt: Bitcoin (10% Gewicht) traegt 45% des Gesamtrisikos bei! Die optimale Gewichtung waere nur 4% Bitcoin. Das Delta ist -6% (rot markiert).

---

### Backtest -- Haette eine Strategie besser funktioniert?

**Was ist ein Backtest?** Der Backtest nimmt Ihre tatsaechlichen [[Transaktionen]] und stellt die Frage: "Was waere passiert, wenn Sie statt 'nach Bauchgefuehl' eine systematische [[Position-Sizing|Positionsgroessen-Strategie]] verwendet haetten?" Er spielt Ihre echten Trades nochmal durch, aber mit volatilitaetsbasierter Positionsgroesse, und vergleicht das Ergebnis.

**Zusammenfassung:**

| Kennzahl | Was bedeutet das? | Beispiel |
|----------|-------------------|----------|
| **Tatsaechlich** | Ihr realer Gewinn/Verlust aus Ihren tatsaechlichen Transaktionen | +2.340 EUR |
| **Strategie** | Was die systematische Strategie gebracht haette | +3.100 EUR |
| **Differenz** | Strategie minus Tatsaechlich. Positiv = die Strategie waere besser gewesen. | +760 EUR -- die Strategie haette Ihnen 760 EUR mehr eingebracht |
| **Gewinnquote** | Prozent Ihrer realen Trades, die profitabel waren | 58% -- etwas mehr als die Haelfte Ihrer Trades waren Gewinner |
| **Strategie-Quote** | Prozent der Trades, die mit der Strategie profitabel gewesen waeren | 65% -- die Strategie haette oefter "richtig" gelegen |

**Equity Curve:** Ein Doppellinien-Chart zeigt visuell den Verlauf ueber die Zeit: Blaue Linie = Ihr tatsaechlicher Portfoliowert, Gruene Linie = was die Strategie gebracht haette. Wo die gruene Linie ueber der blauen liegt, haette die Strategie besser abgeschnitten.

**Automatische Ausfuehrung:** Der Backtest startet automatisch -- kein manueller Klick auf "Backtest starten" noetig:
- Beim Oeffnen der Ansicht wird der Backtest sofort ausgefuehrt
- Beim Wechsel zwischen den Modi (Portfolio / Sektoren) wird automatisch neu berechnet
- Beim Aendern des Risikoprofils (Konservativ / Moderat / Aggressiv) wird automatisch neu berechnet

**Warum ist das nuetzlich?** Der Backtest zeigt Ihnen objektiv, ob Ihre bisherige Vorgehensweise gut war oder ob Sie mit einer systematischen Strategie besser gefahren waeren. Das hilft, emotionale Entscheidungen ("Ich kaufe jetzt ganz viel, weil ich ein gutes Gefuehl habe!") durch datenbasierte Entscheidungen zu ersetzen.

---

### Sektor-Backtest -- Sektorrotation simulieren

**Was ist der Sektor-Backtest?** Er simuliert eine Sektorrotationsstrategie ueber die letzten 12 Monate. Die Idee: Jeden Monat wird automatisch geprueft, in welcher Marktphase wir uns befinden (Bullen-, Baeren- oder Seiwaertsmarkt), und die 11 Sektor-ETFs werden entsprechend umgewichtet.

**Funktionsweise:**
- **Zeitraum:** 12 Monate zurueck, monatliche Neugewichtung (12 Checkpoints)
- **Sektoren:** Die 11 S&P-Sektor-ETFs (XLK, XLF, XLV, XLY, XLP, XLE, XLI, XLB, XLRE, XLU, XLC)
- **Benchmark:** Gleichgewichtet (jeder Sektor 9,09% = 100% / 11 Sektoren)
- **Strategie:** Gewichtung basierend auf der erkannten Marktphase (mehr in zyklische Sektoren im Bullenmarkt, mehr in defensive Sektoren im Baerenmarkt)

**Ergebnis:** Zeigt, ob die Rotationsstrategie den gleichgewichteten Ansatz geschlagen haette, inklusive Rendite-Chart und Performance-Tabelle pro Sektor.

---

### Sektor-Rotation -- Marktphasen erkennen

**Was ist Sektor-Rotation?** In verschiedenen Marktphasen performen verschiedene Sektoren unterschiedlich. Im Bullenmarkt laufen Technologie und Finanzen gut, im Baerenmarkt sind defensive Sektoren wie Gesundheit und Versorger gefragt. Die Sektor-Rotation hilft Ihnen, die aktuelle Phase zu erkennen und Ihr Portfolio entsprechend anzupassen.

**Marktphasen-Erkennung (basierend auf S&P 500):**

Die App analysiert den S&P 500 Index mit zwei gleitenden Durchschnitten (50-Tage und 200-Tage):

| Phase | Erkennung | Welche Sektoren bevorzugen? |
|-------|-----------|----------------------------|
| **Bullenmarkt** | Kurs > 50-SMA > 200-SMA (alles steigt, die kurzfristige Linie ist ueber der langfristigen) | Technologie (25%), Finanzen (20%), Industrie (15%), Zyklischer Konsum (15%) |
| **Baerenmarkt** | Kurs < 50-SMA < 200-SMA (alles faellt, die kurzfristige Linie ist unter der langfristigen) | Gesundheit (25%), Versorger (20%), Basiskonsumgueter (20%) |
| **Seiwaertsmarkt** | Gemischte Signale (die Durchschnitte widersprechen sich) | Gesundheit (20%), Technologie (20%), Finanzen (15%) -- eine Mischung aus defensiv und zyklisch |

**Relative Staerke der 11 Sektoren:**

Fuer jeden Sektor wird berechnet, ob er besser oder schlechter als der Gesamtmarkt laeuft:

RS = (1 + Sektor-Rendite) / (1 + Index-Rendite)

- RS > 1,05 = **Stark** (gruen) -- der Sektor schlaegt den Markt deutlich
- RS 0,95 bis 1,05 = **Neutral** (gelb) -- der Sektor bewegt sich mit dem Markt
- RS < 0,95 = **Schwach** (rot) -- der Sektor hinkt dem Markt hinterher

Die Sektoren werden nach Staerke sortiert angezeigt.

**VIX-Angst-Index:**

Der VIX (Volatility Index) misst die erwartete Marktschwankung der naechsten 30 Tage:

- **VIX < 20:** Ruhiger Markt -- Anleger sind entspannt, normales Handeln moeglich
- **VIX 20-30:** Erhoehte Unsicherheit -- Vorsicht geboten, defensive Beimischung erwaegen
- **VIX > 30:** Panik -- extreme Angst am Markt, stark defensive Positionierung empfohlen

**Allokationsvergleich:** Eine Tabelle zeigt Ihre aktuelle Sektor-Verteilung direkt neben der optimalen Verteilung fuer die aktuelle Marktphase. Abweichungen sind farbcodiert: gruen = gut positioniert, rot = stark abweichend. Nutzen Sie [[Rebalancing-Attribution|Rebalancing]], um Ihr Portfolio an die optimale Allokation anzupassen.

---

### Historische Risiko-Allokation -- Wie hat sich Ihr Risikoprofil entwickelt?

**Was ist die Historische Risiko-Allokation?** Die anderen Risiko-Module zeigen Ihnen eine Momentaufnahme -- wie Ihr Portfolio *jetzt* aussieht. Aber wie hat sich Ihre Risikoverteilung ueber die Zeit veraendert? Sind Sie schrittweise aggressiver geworden, ohne es zu merken? Oder haben Sie konsequent Ihr Ziel verfolgt? Die Historische Risiko-Allokation beantwortet diese Fragen.

**Wie funktioniert es?** Bei jeder Risikobudget-Berechnung (Tab "Uebersicht") wird automatisch ein Snapshot gespeichert. Dieser enthaelt die prozentuale Verteilung Ihres Portfolios auf die drei Risikokategorien (Konservativ, Moderat, Aggressiv). Pro Tag wird maximal ein Snapshot gespeichert (spaetere Berechnungen am selben Tag ueberschreiben den vorherigen).

**Multi-Line-Chart:** Das Herzwerk der Ansicht ist ein Liniendiagramm mit drei farbigen Linien:
- **Gruen:** Anteil konservativer Positionen (z.B. Anleihen-ETFs, Gold)
- **Gelb:** Anteil moderater Positionen (z.B. Blue-Chip-Aktien)
- **Rot:** Anteil aggressiver Positionen (z.B. Krypto, Growth-Aktien)

Zusaetzlich zeigen **gestrichelte Ziellinien** Ihre eingestellten Zielwerte fuer jede Kategorie. So sehen Sie sofort, ob Ihre tatsaechliche Verteilung vom Ziel abweicht und wie sich diese Abweichung ueber die Zeit entwickelt hat.

**Zeitraum-Filter:** Waehlen Sie den gewuenschten Zeitraum: 4 Wochen, 3 Monate, 6 Monate, 1 Jahr oder Max (alle verfuegbaren Daten).

**Zusammenfassungskarten:** Zwei KPI-Karten zeigen die Anzahl der gespeicherten Datenpunkte und das Datum des letzten Snapshots.

**Praxisbeispiel:** Peter hat vor 6 Monaten sein Risikoprofil auf 40% Konservativ / 35% Moderat / 25% Aggressiv eingestellt. Die Historische Risiko-Allokation zeigt: Durch Kursgewinne bei seinen Krypto-Positionen ist der aggressive Anteil auf 38% gestiegen, waehrend der konservative Anteil auf 28% geschrumpft ist. Die gestrichelten Ziellinien machen die Abweichung deutlich sichtbar -- Zeit fuer ein [[Rebalancing-Attribution|Rebalancing]].

---

## English

The Risk Analysis is the most comprehensive analysis suite in AktienTracker. It consists of six modules: Monte Carlo Simulation, Risk Budget, Backtest, Sector Backtest, Sector Rotation, and Historical Risk Allocation. All are **Premium features**.

**Why do you need Risk Analysis?** Many investors only look at returns: "My portfolio made 12% -- great!" But that is only half the story. The other half is risk: How likely is it that your portfolio loses 20% or more? Could a crash endanger your retirement? The Risk Analysis answers exactly these questions -- using scientific methods that professional fund managers also use.

**Risk Analysis Layout:**
- **Top row:** Gauge diagram with breakdown bars (risk distribution) on the left, scatter chart "Risk by Position" on the right (each position plotted by volatility and weight)
- **Metrics row:** Below that, 6 key metrics in a single row (LazyVGrid, 6 columns) -- compact and visible at a glance
- **Asset list:** Now shows **Name + (Symbol)** instead of just the symbol, for better readability
- Clear **dividers** visually separate the individual sections

**Explanation Cards:** All risk modules include a light blue "What is X?" explanation card at the top that briefly and clearly explains the respective concept:
- Risk Analysis: *"What does Risk Analysis show?"*
- Risk Simulation (Monte Carlo): *"What is Risk Simulation?"*
- Backtesting: *"What is Backtesting?"*
- Sector Rotation: *"What is Sector Rotation?"*

---

### Monte Carlo Simulation -- 1,000 Possible Future Scenarios

**What is a Monte Carlo Simulation?** Imagine you could simulate 1,000 parallel universes in which your portfolio takes different paths. In some universes everything goes well, in others there are crashes, and in most something in between happens. The Monte Carlo Simulation shows you how probable different outcomes are.

**How does it work technically?** The app takes the historical [[Berechnungsformeln|volatility]] of your largest assets (top 15 by value) and generates 1,000 random return paths using the [[Berechnungsformeln|Box-Muller method]]. Each path simulates one possible price trajectory. 20 of these paths are displayed as lines in the chart so you can visually see the range of outcomes.

**Key Metrics:**

| Metric | What does it mean? | Example |
|--------|-------------------|---------|
| **Median Drawdown** | The "typical" maximum loss you could expect. Half of all 1,000 scenarios were better, half worse. | -8.5% means: in a typical scenario, your portfolio would fall at most 8.5% from its peak |
| **Median Return** | The middle end-return across all 1,000 scenarios. | +4.2% means: in a typical scenario, your portfolio grows by 4.2% |
| **95th Percentile** | The loss that is NOT exceeded in 95% of scenarios. Only in 5% of cases is it worse. | -18% means: in 95 out of 100 scenarios, you lose no more than 18% |
| **99th Percentile** | The extreme tail risk. Only worse in 1% of cases. | -28% means: almost never worse, but in the absolute worst case -28% |
| **[[Berechnungsformeln|Value at Risk (VaR)]]** | Equals the 95th percentile. THE standard for risk measurement at banks worldwide. | VaR 95% = -18% |

**Time Horizons:** You can simulate 4 different time periods: 1 month, 3 months, 6 months, or 1 year. Longer time horizons naturally show wider fluctuation ranges.

**Histogram:** Below the chart, a bar diagram shows the distribution of drawdowns. The bars are color-coded: Green (under 10%), Yellow (10-20%), Orange (20-30%), Red (over 30%).

**Risk Assessment (automatic):**
- 95% scenario > 30% loss = **High Risk** -- your portfolio is significantly exposed
- 95% scenario 15-30% loss = **Medium Risk** -- acceptable but worth reviewing
- 95% scenario < 15% loss = **Low Risk** -- your portfolio is well positioned

**Practical Example:** Maria has a 50,000 EUR portfolio. The Monte Carlo Simulation shows: VaR 95% = -18% over 6 months. This means: in 95 out of 100 possible future scenarios, Maria will not lose more than 9,000 EUR over the next 6 months. Only in 5 out of 100 cases could it be worse. This helps Maria assess whether she can live with this level of risk.

---

### Risk Budget -- Who Contributes How Much Risk?

**What is Risk Budgeting?** In a portfolio, different assets contribute different amounts of total risk. A volatile crypto position with only 5% weight can contribute more risk than a stable bond position with 20% weight. Risk budgeting helps you identify and correct this imbalance.

**Simple analogy:** Imagine a team: one employee who constantly makes mistakes (high volatility) causes more problems than three reliable employees combined, even if he is only one of ten. Risk budgeting shows you which "employee" in your portfolio causes the most problems.

**The 3 Optimization Methods:**

| Method | Simply explained | For whom? |
|--------|-----------------|-----------|
| **[[Berechnungsformeln|Risk Parity]]** | Each asset should contribute equally to total risk. Volatile assets get less weight, stable ones more. | Investors seeking maximum risk diversification |
| **Inverse Volatility** | Weighting inversely proportional to fluctuation. The calmer an asset, the larger its weight. | Investors wanting the calmest possible portfolio |
| **Max Diversification** | Maximizes the ratio between individual volatilities and portfolio volatility -- optimally exploits the diversification effect. | Investors looking for the best possible spread |

**Portfolio Metrics:**
- **Portfolio Volatility:** How much your overall portfolio fluctuates (annualized). Under 15% is calm, over 30% is very volatile.
- **Sharpe Ratio** — Measures risk-adjusted return: how much return do you get per unit of risk taken? A higher value is better. Above 1.0 is considered good, above 2.0 very good.
- **Sortino Ratio** — Like the Sharpe Ratio but only considers downside volatility (negative returns). A higher value means better risk-adjusted return when considering only loss risks.
- **Concentration ([[Berechnungsformeln|HHI]]):** Herfindahl-Hirschman Index -- measures how concentrated your portfolio is. 1/N = perfectly diversified (N = number of assets), > 0.4 = high cluster risk.
- **Asset Table:** Shows for each asset: volatility, current weight, actual risk contribution in %, optimal weight per method, and delta (difference with color coding: green = little adjustment needed, red = significant adjustment needed)

**Practical Example:** Maria's portfolio (50,000 EUR): Apple 40%, Microsoft 30%, Bitcoin 10%, Gold ETF 20%. The Risk Parity analysis shows: Bitcoin (10% weight) contributes 45% of total risk! The optimal weight would be only 4% Bitcoin. The delta is -6% (marked in red).

---

### Backtest -- Would a Strategy Have Worked Better?

**What is a Backtest?** The backtest takes your actual [[Transaktionen|transactions]] and asks: "What would have happened if, instead of trading 'by gut feeling,' you had used a systematic [[Position-Sizing|position sizing]] strategy?" It replays your real trades, but with volatility-based position sizing, and compares the results.

**Summary:**

| Metric | What does it mean? | Example |
|--------|-------------------|---------|
| **Actual** | Your real profit/loss from your actual transactions | +2,340 EUR |
| **Strategy** | What the systematic strategy would have produced | +3,100 EUR |
| **Difference** | Strategy minus Actual. Positive = strategy would have been better. | +760 EUR -- the strategy would have earned you 760 EUR more |
| **Win Rate** | Percent of your real trades that were profitable | 58% -- slightly more than half of your trades were winners |
| **Strategy Rate** | Percent of trades that would have been profitable with the strategy | 65% -- the strategy would have been "right" more often |

**Equity Curve:** A dual-line chart visually shows the progression over time: Blue line = your actual portfolio value, Green line = what the strategy would have produced. Where the green line is above the blue, the strategy would have outperformed.

**Automatic Execution:** The backtest runs automatically -- no need to manually click "Start Backtest":
- On view load, the backtest executes immediately
- When switching between modes (Portfolio / Sectors), it automatically recalculates
- When changing the risk profile (Conservative / Moderate / Aggressive), it automatically recalculates

**Why is this useful?** The backtest objectively shows whether your approach has been good or whether you would have been better off with a systematic strategy. This helps replace emotional decisions with data-driven ones.

---

### Sector Backtest -- Simulating Sector Rotation

**What is the Sector Backtest?** It simulates a sector rotation strategy over the last 12 months. The idea: every month, it automatically checks which market phase we are in (bull, bear, or sideways) and reweights the 11 sector ETFs accordingly.

**How it works:**
- **Period:** 12 months back, monthly rebalancing (12 checkpoints)
- **Sectors:** The 11 S&P sector ETFs (XLK, XLF, XLV, XLY, XLP, XLE, XLI, XLB, XLRE, XLU, XLC)
- **Benchmark:** Equal-weighted (each sector 9.09% = 100% / 11 sectors)
- **Strategy:** Weighting based on detected market phase (more in cyclical sectors during bull markets, more in defensive sectors during bear markets)

**Result:** Shows whether the rotation strategy would have beaten the equal-weight approach, including a return chart and per-sector performance table.

---

### Sector Rotation -- Recognizing Market Phases

**What is Sector Rotation?** In different market phases, different sectors perform differently. In a bull market, technology and financials do well; in a bear market, defensive sectors like healthcare and utilities are in demand. Sector Rotation helps you recognize the current phase and adjust your portfolio accordingly.

**Market Phase Detection (based on S&P 500):**

The app analyzes the S&P 500 index using two moving averages (50-day and 200-day):

| Phase | Detection | Which sectors to favor? |
|-------|-----------|------------------------|
| **Bull Market** | Price > 50-SMA > 200-SMA (everything rising, short-term line above long-term) | Technology (25%), Financials (20%), Industrials (15%), Consumer Discretionary (15%) |
| **Bear Market** | Price < 50-SMA < 200-SMA (everything falling, short-term line below long-term) | Healthcare (25%), Utilities (20%), Consumer Staples (20%) |
| **Sideways Market** | Mixed signals (the averages contradict each other) | Healthcare (20%), Technology (20%), Financials (15%) -- a mix of defensive and cyclical |

**Relative Strength of 11 Sectors:**

For each sector, it calculates whether it performs better or worse than the overall market:

RS = (1 + Sector Return) / (1 + Index Return)

- RS > 1.05 = **Strong** (green) -- sector clearly beats the market
- RS 0.95 to 1.05 = **Neutral** (yellow) -- sector moves with the market
- RS < 0.95 = **Weak** (red) -- sector lags behind the market

Sectors are displayed sorted by strength.

**VIX Fear Index:**

The VIX (Volatility Index) measures expected market fluctuation for the next 30 days:

- **VIX < 20:** Calm market -- investors are relaxed, normal trading possible
- **VIX 20-30:** Elevated uncertainty -- caution advised, consider defensive additions
- **VIX > 30:** Panic -- extreme fear in the market, strongly defensive positioning recommended

**Allocation Comparison:** A table shows your current sector distribution directly alongside the optimal distribution for the current market phase. Deviations are color-coded: green = well positioned, red = significantly deviating. Use [[Rebalancing-Attribution|Rebalancing]] to adjust your portfolio to the optimal allocation.

---

### Historical Risk Allocation -- How Has Your Risk Profile Evolved?

**What is the Historical Risk Allocation?** The other risk modules show you a snapshot -- what your portfolio looks like *right now*. But how has your risk distribution changed over time? Have you gradually become more aggressive without noticing? Or have you consistently pursued your target? The Historical Risk Allocation answers these questions.

**How does it work?** Every time a risk budget calculation is performed (tab "Uebersicht"), a snapshot is automatically saved. It contains the percentage distribution of your portfolio across the three risk categories (Conservative, Moderate, Aggressive). Only one snapshot per day is stored (later calculations on the same day overwrite the previous one).

**Multi-Line Chart:** The core of the view is a line chart with three colored lines:
- **Green:** Share of conservative positions (e.g., bond ETFs, gold)
- **Yellow:** Share of moderate positions (e.g., blue-chip stocks)
- **Red:** Share of aggressive positions (e.g., crypto, growth stocks)

Additionally, **dashed target lines** show your configured target values for each category. This lets you instantly see whether your actual distribution deviates from the target and how that deviation has developed over time.

**Time Range Filter:** Select your desired time period: 4 weeks, 3 months, 6 months, 1 year, or Max (all available data).

**Summary Cards:** Two KPI cards show the number of stored data points and the date of the last snapshot.

**Practical Example:** Peter set his risk profile to 40% Conservative / 35% Moderate / 25% Aggressive six months ago. The Historical Risk Allocation shows: due to price gains in his crypto positions, the aggressive share has risen to 38%, while the conservative share has shrunk to 28%. The dashed target lines make the deviation clearly visible -- time for [[Rebalancing-Attribution|Rebalancing]].

---

*Dieses Feature ist Teil des Premium-Abonnements. / This feature is part of the Premium subscription.*
