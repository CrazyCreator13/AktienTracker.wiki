# Rebalancing & Attribution

## Deutsch

### Rebalancing -- Ihr Portfolio ins Gleichgewicht bringen

> **Was ist Rebalancing?** Eine hellblaue Erklaerungskarte am oberen Rand der Ansicht fasst das Konzept zusammen: Rebalancing bedeutet, Ihr Portfolio wieder an Ihre Ziel-Allokation anzupassen -- uebergewichtete Positionen werden reduziert, untergewichtete aufgestockt, damit die gewuenschte Verteilung wiederhergestellt wird.

**Warum ist das wichtig?** Ohne Rebalancing kann Ihr Portfolio "aus dem Ruder laufen". Wenn ein Sektor stark waechst, dominiert er irgendwann Ihr gesamtes Portfolio. Faellt dieser Sektor dann, verlieren Sie ueberproportional viel Geld. Rebalancing schuetzt Sie vor diesem Klumpenrisiko. Die [[Korrelation|Korrelationsanalyse]] hilft dabei, Klumpenrisiken fruehzeitig zu erkennen.

### Die 3 Allokations-Modi

Sie koennen Ihr Portfolio nach drei verschiedenen Kriterien gruppieren und rebalancen:

| Modus | Was wird gruppiert? | Beispiel |
|-------|--------------------:|----------|
| **Sektor** | Nach Branchen-Zugehoerigkeit (S&P-Klassifikation). | Technologie: 35%, Finanzen: 20%, Gesundheit: 15%, ... |
| **Region** | Nach Laendern/Regionen basierend auf dem Firmensitz. | Nordamerika: 60%, Europa: 25%, Asien: 15% |
| **Asset-Typ** | Nach Art der Anlage. | Aktien: 70%, ETFs: 25%, Krypto: 5% |

**Hinweis:** Ein frueherer Datenrotations-Bug wurde behoben. Beim Wechsel zwischen Sektor/Region/Asset-Typ werden jetzt immer die korrekten Daten angezeigt (zuvor konnte es durch ein Combine-Timing-Problem zu vertauschten Daten kommen).

### Vergleichstabelle -- Ist vs. Soll

Die Tabelle ist das Herzstueck des Rebalancing. Sie zeigt fuer jede Gruppe den Vergleich zwischen Ist-Zustand und Ziel:

| Spalte | Was bedeutet das? | Beispiel |
|--------|-------------------|----------|
| **Name** | Die Gruppe (z.B. Sektorname) | Technologie |
| **Ist %** | Wie viel Prozent Ihres Portfolios diese Gruppe aktuell ausmacht | 42% (Ihre Tech-Aktien machen 42% des Portfolios aus) |
| **Soll %** | Ihr gewuenschter Zielwert fuer diese Gruppe | 30% (Sie moechten maximal 30% in Technologie) |
| **Abweichung** | Die Differenz zwischen Ist und Soll. Positiv = uebergewichtet, Negativ = untergewichtet. Ab +/-0,5% wird die Abweichung farblich hervorgehoben. | +12% (Sie haben 12% zu viel in Technologie!) |
| **Aktueller Wert** | Der Gesamtwert aller Assets in dieser Gruppe in EUR | 21.000 EUR |
| **Zielwert** | Der berechnete Zielwert basierend auf Ihrem Soll-Prozentsatz | 15.000 EUR (50.000 x 30%) |
| **Anzahl Assets** | Wie viele einzelne Wertpapiere in dieser Gruppe sind | 5 Stueck |

### Ziel-Allokation festlegen

Im Editor koennen Sie fuer jede Gruppe einen Ziel-Prozentsatz festlegen. Das Sheet hat einen Gradient-Header im primaeren App-Stil fuer visuelle Konsistenz.

- **Auto-Gleichverteilung:** Wenn Sie Rebalancing zum ersten Mal oeffnen und noch keine Zielwerte gesetzt sind, wird automatisch eine Gleichverteilung ueber alle Gruppen angewendet. Sie muessen keine initialen Ziele manuell eingeben.
- **Prozent-Felder:** Bearbeitbare Eingabefelder fuer jeden Sektor/Region/Typ
- **Gleichverteilung:** Ein Button verteilt automatisch gleichmaessig (100% / Anzahl Gruppen). Bei 5 Sektoren erhaelt jeder 20%.
- **Summen-Validierung:** Die Summe muss genau 100% ergeben. Ist das nicht der Fall, zeigt die App eine Fehlermeldung.
- **Speicherung:** Ihre Zielwerte werden dauerhaft gespeichert.

**Beispiel:** Sie haben 5 Sektoren und moechten: Technologie 25%, Finanzen 20%, Gesundheit 20%, Energie 15%, Sonstige 20% = 100%.

### Trade-Vorschlaege -- Was sollten Sie kaufen/verkaufen?

Basierend auf den Abweichungen generiert die App konkrete Handelsvorschlaege:

| Feld | Was bedeutet das? | Beispiel |
|------|-------------------|----------|
| **Aktion** | Kaufen oder Verkaufen | "Kaufen" |
| **Symbol** | Welches Asset | MSFT (Microsoft) |
| **Anteile** | Wie viele Stueck | 3 Anteile |
| **Preis** | Aktueller Preis | 380 EUR |
| **Gesamtbetrag** | Kosten des Trades | 1.140 EUR |
| **Grund** | Warum dieser Trade vorgeschlagen wird | "Gesundheit untergewichtet" |

Die App waehlt: Bei **untergewichteten** Gruppen das guenstigste Asset zum Kaufen. Bei **uebergewichteten** Gruppen das groesste Asset zum Verkaufen.

**Mindest-Handelsgroesse:** Sie koennen eine Mindest-Handelsgroesse einstellen (25, 50, 100, 250 oder 500 EUR), damit keine Kleinstorders generiert werden.

Vorgeschlagene Trades koennen direkt als [[Transaktionen|Transaktion]] ausgefuehrt werden.

#### Sektor-Rotation-Export

Die optimalen Sektorgewichte aus der [[Risiko-Analyse]] (Sektor-Rotation) koennen direkt als Rebalancing-Ziele uebernommen werden. Ueber den "Exportieren"-Button in der Sektor-Rotation werden die phasenoptimalen Gewichte als Soll-Allokation im Sektor-Modus gesetzt.

### Automatische Rebalancing-Alerts

Wenn sich Kurse aendern, verschiebt sich die Portfolio-Allokation. Die App kann Sie automatisch benachrichtigen, wenn die Abweichung einen Schwellwert ueberschreitet.

**So aktivieren Sie Alerts:**

1. Setzen Sie zuerst Ziel-Allokationen (siehe oben)
2. Sobald Ziele gesetzt sind, erscheint in der Aktionsleiste ein **Abweichungsalert-Toggle** (Glocken-Symbol)
3. Aktivieren Sie den Toggle — ein Alert wird fuer den aktuellen Modus (Sektor/Region/Asset-Typ) erstellt
4. Waehlen Sie den **Schwellwert** ueber den Picker: ±5%, ±10%, ±15% oder ±20%

**Wie funktioniert es?**

| Aspekt | Details |
|--------|---------|
| **Pruefzeitpunkt** | Nach jedem Marktdaten-Refresh (automatisch bei App-Nutzung) |
| **Berechnung** | Groesste absolute Abweichung zwischen Ist- und Soll-Allokation wird ermittelt |
| **Schwellwert** | Abweichung muss den gewaehlten Wert (in Prozentpunkten) ueberschreiten |
| **Benachrichtigung** | macOS System-Notification + In-App-Toast mit Details |
| **Cooldown** | Maximal 1 Benachrichtigung pro 24 Stunden (verhindert Spam bei dauerhafter Drift) |
| **Wiederholend** | Der Alert bleibt aktiv und prueft bei jedem Update erneut |

**Beispiel-Benachrichtigung:** "Sektor: Technology +8.3% — Ziel: 25%, Aktuell: 33.3%"

**Pro Modus ein Alert:** Sie koennen fuer Sektor, Region und Asset-Typ jeweils einen eigenen Alert mit individuellem Schwellwert setzen. Beim Wechsel des Modus zeigt der Toggle den Status des jeweiligen Alerts.

---

### Attribution -- Wer hat wie viel zum Gewinn beigetragen?

> **Was ist Performance-Attribution?** Eine hellblaue Erklaerungskarte am oberen Rand der Ansicht fasst das Konzept zusammen: Die Attribution-Analyse zeigt Ihnen, woher Ihr Gewinn oder Verlust stammt -- aufgeschluesselt nach einzelnen Assets, Sektoren oder Regionen.

Die detaillierte Analyse zeigt, welche Teile Ihres Portfolios am meisten zu Ihrem Gesamtgewinn (oder -verlust) beigetragen haben. Es ist wie eine "Leistungsbeurteilung" fuer Ihre Investments.

### Die 3 Gruppen-Modi

| Modus | Was wird analysiert? | Beispiel |
|-------|---------------------|----------|
| **Asset** | Gewinn/Verlust pro einzelnem Wertpapier | Apple: +500 EUR, NVIDIA: +1.200 EUR, Alibaba: -300 EUR |
| **Sektor** | Gewinn/Verlust zusammengefasst nach Branche | Technologie: +1.700 EUR, Finanzen: -200 EUR |
| **Region** | Gewinn/Verlust zusammengefasst nach Region | Nordamerika: +2.000 EUR, Europa: +300 EUR, Asien: -500 EUR |

### Die 5 Zeitraeume

| Zeitraum | Was wird verglichen? |
|----------|---------------------|
| **1M** | Performance des letzten Monats |
| **3M** | Performance der letzten 3 Monate |
| **6M** | Performance der letzten 6 Monate |
| **1J** | Performance des letzten Jahres |
| **Max** | Gesamte Performance seit Beginn (All-Time) |

### Zusammenfassung

| Kennzahl | Was bedeutet das? | Beispiel |
|----------|-------------------|----------|
| **G/V Gesamt** | Ihr gesamter Gewinn oder Verlust im gewaehlten Zeitraum | +1.800 EUR |
| **G/V Gesamt %** | Die prozentuale Rendite | +3,6% |
| **Gewinner** | Anzahl der profitablen Positionen | 8 Positionen im Plus |
| **Verlierer** | Anzahl der verlustbringenden Positionen | 3 Positionen im Minus |

### Detail-Tabelle mit Benchmark-Vergleich

Fuer jede Position sehen Sie:

| Spalte | Was bedeutet das? | Beispiel |
|--------|-------------------|----------|
| **Name** | Asset, Sektor oder Region | AAPL oder "Technologie" |
| **G/V** | Gewinn/Verlust in EUR | +500 EUR |
| **G/V %** | Prozentuale Rendite | +8,5% |
| **vs. Benchmark** | Vergleich mit einem Referenz-Index. Hat Ihre Position besser oder schlechter abgeschnitten als der Markt? | +3,2% (3,2% besser als der S&P 500) |
| **Beitrag** | Wie viel Prozent des Gesamtgewinns hat diese Position beigesteuert? | 27,8% (diese Position hat 27,8% Ihres Gesamtgewinns erzeugt) |
| **Gewichtung** | Wie gross ist diese Position im Portfolio? | 15% des Portfolios |

**Verfuegbare Benchmarks:** S&P 500, NASDAQ 100, DAX, FTSE 100, Nikkei 225 und weitere internationale Indizes. Der Benchmark-Return wird berechnet als: ((letzter Preis / erster Preis im Zeitraum) - 1) x 100. Fuer tiefere Risikoanalysen siehe [[Risiko-Analyse|Monte Carlo und Backtest]].

---

## English

### Rebalancing -- Bringing Your Portfolio Back to Balance

> **What is Rebalancing?** A light blue explanation card at the top of the view summarizes the concept: Rebalancing means adjusting your portfolio back to your target allocation -- overweight positions are reduced, underweight ones are increased, restoring your desired distribution.

**Why is this important?** Without rebalancing, your portfolio can "get out of hand". When one sector grows strongly, it eventually dominates your entire portfolio. If that sector then falls, you lose a disproportionate amount. Rebalancing protects you from this cluster risk. The [[Korrelation|correlation analysis]] helps identify cluster risks early.

### The 3 Allocation Modes

You can group and rebalance your portfolio by three different criteria:

| Mode | What is grouped? | Example |
|------|-----------------|---------|
| **Sector** | By industry (S&P classification) | Technology: 35%, Financials: 20%, Healthcare: 15%, ... |
| **Region** | By country/region based on company headquarters | North America: 60%, Europe: 25%, Asia: 15% |
| **Asset Type** | By investment type | Stocks: 70%, ETFs: 25%, Crypto: 5% |

**Note:** A previous data rotation bug has been fixed. When switching between Sector/Region/Asset Type tabs, the correct data is now always displayed (previously, a Combine timing issue could cause mismatched data).

### Comparison Table -- Current vs. Target

The table is the heart of rebalancing. It shows for each group the comparison between current state and target:

| Column | What does it mean? | Example |
|--------|-------------------|---------|
| **Name** | The group (e.g. sector name) | Technology |
| **Current %** | What percentage of your portfolio this group currently represents | 42% (your tech stocks make up 42% of the portfolio) |
| **Target %** | Your desired target for this group | 30% (you want max 30% in technology) |
| **Deviation** | Difference between current and target. Positive = overweight, Negative = underweight. Color-highlighted from +/-0.5%. | +12% (you have 12% too much in technology!) |
| **Current Value** | Total value of all assets in this group | 21,000 EUR |
| **Target Value** | Calculated target value based on your target percentage | 15,000 EUR (50,000 x 30%) |
| **Asset Count** | How many individual securities are in this group | 5 pieces |

### Setting Target Allocation

In the editor you can set a target percentage for each group. The sheet features a gradient header matching the app's primary gradient style for visual consistency.

- **Auto equal distribution:** When opening Rebalancing for the first time with no targets set, the system automatically applies equal distribution across all groups. No need to manually set initial targets.
- **Percent fields:** Editable input fields for each sector/region/type
- **Equal distribution:** A button automatically distributes evenly (100% / number of groups). With 5 sectors, each gets 20%.
- **Sum validation:** The sum must equal exactly 100%. If not, the app shows an error message.
- **Persistence:** Your targets are permanently saved.

### Trade Suggestions -- What Should You Buy/Sell?

Based on deviations, the app generates concrete trade suggestions:

| Field | What does it mean? | Example |
|-------|-------------------|---------|
| **Action** | Buy or Sell | "Buy" |
| **Symbol** | Which asset | MSFT (Microsoft) |
| **Shares** | How many | 3 shares |
| **Price** | Current price | 380 EUR |
| **Total Amount** | Cost of the trade | 1,140 EUR |
| **Reason** | Why this trade is suggested | "Healthcare underweight" |

The app selects: For **underweight** groups, the cheapest asset to buy. For **overweight** groups, the largest asset to sell.

**Minimum trade size:** You can set a minimum trade size (25, 50, 100, 250, or 500 EUR) so no tiny orders are generated.

Suggested trades can be directly executed as [[Transaktionen|transactions]].

#### Sector Rotation Export

The optimal sector weights from [[Risiko-Analyse|Risk Analysis]] (Sector Rotation) can be directly imported as rebalancing targets. The "Export" button in Sector Rotation sets the phase-optimal weights as target allocation in sector mode.

### Automatic Rebalancing Alerts

When prices change, your portfolio allocation shifts. The app can automatically notify you when the deviation exceeds a threshold.

**How to activate alerts:**

1. First set target allocations (see above)
2. Once targets are set, a **deviation alert toggle** (bell icon) appears in the action bar
3. Activate the toggle — an alert is created for the current mode (sector/region/asset type)
4. Choose the **threshold** via the picker: ±5%, ±10%, ±15%, or ±20%

**How does it work?**

| Aspect | Details |
|--------|---------|
| **Check timing** | After every market data refresh (automatic during app usage) |
| **Calculation** | Largest absolute deviation between current and target allocation is determined |
| **Threshold** | Deviation must exceed the chosen value (in percentage points) |
| **Notification** | macOS system notification + in-app toast with details |
| **Cooldown** | Maximum 1 notification per 24 hours (prevents spam during persistent drift) |
| **Repeating** | The alert stays active and checks again on every update |

**Example notification:** "Sector: Technology +8.3% — Target: 25%, Current: 33.3%"

**One alert per mode:** You can set a separate alert with individual threshold for sector, region, and asset type. When switching modes, the toggle shows the status of the respective alert.

---

### Attribution -- Who Contributed How Much to Your Profit?

> **What is Performance Attribution?** A light blue explanation card at the top of the view summarizes the concept: Attribution analysis shows you where your profit or loss comes from -- broken down by individual assets, sectors, or regions.

The detailed analysis shows which parts of your portfolio contributed most to your total profit (or loss). It is like a "performance review" for your investments.

### The 3 Group Modes

| Mode | What is analyzed? | Example |
|------|------------------|---------|
| **Asset** | P&L per individual security | Apple: +500 EUR, NVIDIA: +1,200 EUR, Alibaba: -300 EUR |
| **Sector** | P&L summarized by industry | Technology: +1,700 EUR, Financials: -200 EUR |
| **Region** | P&L summarized by region | North America: +2,000 EUR, Europe: +300 EUR, Asia: -500 EUR |

### The 5 Time Ranges

| Range | What is compared? |
|-------|------------------|
| **1M** | Performance of the last month |
| **3M** | Performance of the last 3 months |
| **6M** | Performance of the last 6 months |
| **1Y** | Performance of the last year |
| **Max** | Total performance since beginning (all-time) |

### Summary and Detail Table with Benchmark Comparison

For each position you see: Name, P&L in EUR and %, comparison vs. benchmark (e.g. S&P 500), contribution to total P&L, and portfolio weight.

**Available Benchmarks:** S&P 500, NASDAQ 100, DAX, FTSE 100, Nikkei 225, and more international indices. Benchmark return is calculated as: ((last price / first price in period) - 1) x 100. For deeper risk analysis, see [[Risiko-Analyse|Monte Carlo and Backtest]].

---

*Diese Features sind Teil des Premium-Abonnements. / These features are part of the Premium subscription.*
