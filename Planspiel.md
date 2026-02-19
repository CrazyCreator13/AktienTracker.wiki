# Planspiel — KI-Investment-Simulation / AI Investment Simulation

## Deutsch

Das **Planspiel** ist eine KI-gesteuerte Investment-Simulation, in der zwei virtuelle Portfolios gegen Ihr echtes [[Portfolio|Depot]] antreten. Beide starten als exakter Klon Ihres realen Portfolios — danach uebernimmt die KI und schlaegt eigenstaendig Trades vor.

**Ziel:** Herausfinden, ob eine KI-Strategie Ihr manuelles Trading schlagen kann — ohne echtes Geld zu riskieren.

---

### Zwei Modi

#### KI-Modus (Aggressiv)
- **Ziel:** Maximale Rendite, Risiko akzeptabel
- Fokus auf Momentum-Aktien, Tech-Werte, aggressive Umschichtung
- Konzentration auf wenige High-Conviction-Picks
- 1-5 Trades pro Zug

#### Gewinn-Modus (Konservativ)
- **Ziel:** Stabile 2-4% monatliche Rendite
- Fokus auf [[Dividenden|Dividenden-Aktien]], Blue Chips, defensive Sektoren
- Schrittweise Umstrukturierung (max 3-5 Trades pro Zug)
- Ueberschuesse werden aggressiv reinvestiert

---

### Funktionsweise

1. **Planspiel starten** — Klont Ihr echtes [[Portfolio]] (alle Positionen und Werte)
2. **Zug anfordern** — Die KI (Opus 4.6) analysiert Ihr virtuelles Portfolio, den Marktkontext und recherchiert aktuelle Marktdaten via Web-Search
3. **Vorschlag pruefen** — Sie sehen konkrete Kauf-/Verkaufsvorschlaege mit Begruendung
4. **Bestaetigen oder Ablehnen** — Der Vorschlag wird nur bei Bestaetigung ausgefuehrt
5. **Vergleichen** — Performance-Chart zeigt Echtes Depot vs. KI-Portfolio vs. Gewinn-Portfolio

---

### Cash-System

Jedes virtuelle Portfolio hat ein eigenes Cash-Konto:
- **Verkaeufe** erhoehen das Cash
- **Kaeufe** benoetigen ausreichend Cash
- Beim Start ist Cash = 0 (alle Mittel sind in Positionen gebunden)
- Um Kaeufe zu taetigen, muss erst verkauft werden

---

### Teilaktien (Fractional Shares)

Die KI kann auch Bruchteile von Aktien handeln. Wenn z.B. eine Aktie 500 EUR kostet, aber nur 250 EUR Cash verfuegbar sind, kann die KI 0.5 Anteile kaufen. Dies ermoeglicht praeziseres Portfolio-Management auch mit kleinen Cash-Bestaenden.

---

### Transaktionsgebuehren

Jeder Trade (Kauf oder Verkauf) wird mit einer pauschalen Gebuehr von **1 EUR** belastet. Die Gebuehr wird automatisch vom Cash-Konto abgezogen. Bei Kaeufen erhoehen die Gebuehren den effektiven Kaufpreis.

---

### Cash-Editor

Ueber den Bearbeiten-Button (Stift-Icon) im Cash-Bereich kann das virtuelle Cash-Guthaben manuell angepasst werden. Dies ist nuetzlich um:
- Virtuelle Einzahlungen zu simulieren
- Startbudget festzulegen
- Szenarien mit unterschiedlichem Kapital zu testen

---

### KI-Modell-Auswahl

Beim Anfordern eines Zuges kann zwischen drei KI-Modellen gewaehlt werden:
- **Haiku** — Schnell, guenstig, fuer einfache Entscheidungen
- **Sonnet** — Ausgewogen, gutes Preis-Leistungs-Verhaeltnis
- **Opus** — Premium, tiefste Analyse, beste Ergebnisse

Das Modell wird nur fuer den aktuellen Zug verwendet — jeder Zug kann ein anderes Modell nutzen.

---

### Budget-Validierung

Die KI beruecksichtigt das verfuegbare Cash bei der Erstellung von Trade-Vorschlaegen. Kaeufe, die das verfuegbare Cash uebersteigen wuerden, werden automatisch auf die maximal moegliche Menge reduziert oder uebersprungen.

---

### Rate-Limiting

- **3 Zuege pro Tag** je Modus (KI und Gewinn unabhaengig)
- Mindestabstand: 60 Sekunden zwischen Zuegen
- Tageslimit wird um Mitternacht zurueckgesetzt
- Zaehler wird persistent in UserDefaults gespeichert

---

### Zuruecksetzen

Ueber den "Zuruecksetzen"-Button wird das virtuelle Portfolio auf den aktuellen Stand des echten Depots zurueckgesetzt. Die bisherige Zughistorie bleibt erhalten und dient als Vergleichsbasis.

---

### Performance-Vergleich

Im oberen Bereich der Ansicht sehen Sie drei Mini-Performance-Cards nebeneinander:

| Card | Inhalt | Details |
|------|--------|---------|
| **Real-Portfolio** | Tagesperformance + Gesamt-Performance seit Start | EUR + % |
| **KI-Modus** | Virtuelles Portfolio Performance (aggressiv) | EUR + % |
| **Gewinn-Modus** | Virtuelles Portfolio Performance (konservativ) | EUR + % |

Jede Card zeigt zwei Zeilen:
- **Heute**: Aenderung EUR + Prozent
- **Gesamt**: Gesamtaenderung seit Planspiel-Start

---

### Move-History (Positionen / Handelshistorie)

Unterhalb der Performance-Cards gibt es einen Toggle zwischen zwei Ansichten:

**Positionen-Ansicht:**
- Zeigt die aktuellen virtuellen Holdings
- Spalten: Symbol, Anteile, Durchschnittspreis, Aktueller Wert, G/V
- **Real → Planspiel Delta-Spalte**: Zeigt den Unterschied zwischen echtem und virtuellem Portfolio (Anzahl Anteile)

**Handelshistorie-Ansicht:**
- Zeigt alle ausgefuehrten Trades chronologisch
- Spalten: Datum, Symbol, Aktion (Kauf/Verkauf), Anteile, Preis, Typ (M/A)
- **Execution Type Badge**: Manuell ("M", grau) vs. Automatisch ("A", blau)

---

### Ausfuehrungstypen (Execution Types)

Jeder Trade im Planspiel wird mit einem Execution Type markiert:

| Typ | Badge | Farbe | Bedeutung |
|-----|-------|-------|----------|
| **Manual (.manual)** | "M" | Grau | Manuell vom User bestaetigt |
| **Automatic (.automatic)** | "A" | Blau | Automatisch via Auto-Play ausgefuehrt |

Der Execution Type wird in der `PlanspielMove` Firestore-Struktur als `String` gespeichert (default: "manual" fuer Abwaertskompatibilitaet).

---

### Auto-Play (Automatische Ausfuehrung)

Das Planspiel kann zu konfigurierten Zeiten automatisch Trades ausfuehren (siehe [[Einstellungen#Hintergrund-Dienste]]).

**Ablauf:**
1. Zu einer konfigurierten Auto-Play-Zeit wird ein 60-Sekunden-Countdown gestartet
2. **Countdown-Overlay** (Banner oben rechts, im Stil des PDF-Import-Overlays):
   - Zeigt verbleibende Sekunden
   - "Ueberspringen" Button (bricht ab, kein Trade)
   - "Jetzt ausfuehren" Button (fuehrt sofort aus)
3. Bei 0 Sekunden: Automatische Ausfuehrung
   - KI generiert Vorschlag
   - Alle Trades werden automatisch selektiert
   - Ausfuehrung mit `.automatic` Execution Type

**Voraussetzungen:**
- Auto-Play muss in den Einstellungen aktiviert sein (KI/Gewinn separat)
- Mindestens ein Zeitslot konfiguriert
- Anthropic API-Key hinterlegt
- Rate-Limit nicht ueberschritten (3/Tag)

---

### Multi-Linien-Performance-Chart

Unterhalb der Move-History zeigt ein grosser Chart die Performance-Entwicklung aller drei Portfolios:

**3 Linien:**
- **Real-Portfolio** (gruen): Ihr echtes Depot
- **KI-Modus** (blau): Virtuelles aggressives Portfolio
- **Gewinn-Modus** (gelb): Virtuelles konservatives Portfolio

**X-Achse**: Datum (taegliche Snapshots)
**Y-Achse**: Portfolio-Wert in EUR

**Hover-Tooltips**: Zeigt alle 3 Werte fuer den entsprechenden Tag

---

### Stale-Symbol-Erkennung

Wenn ein Asset im virtuellen Portfolio einen Kurs von 0 EUR hat (`currentPriceEUR == 0`), wird eine orange Warnung angezeigt:

> **Warnung**: [Symbol] hat keinen aktuellen Kurs. Bitte pruefen Sie die Datenquelle.

Dies verhindert fehlerhafte Berechnungen durch veraltete oder fehlende Kursdaten.

---

### Real → Planspiel Delta-Spalte

In der Positionen-Ansicht zeigt die Delta-Spalte den Unterschied zwischen echtem und virtuellem Portfolio:

**Format:** `+5` (Planspiel hat 5 Anteile mehr) oder `-3` (Planspiel hat 3 Anteile weniger) oder `=` (identisch)

**Farbe:**
- Gruen: Planspiel hat mehr Anteile
- Rot: Planspiel hat weniger Anteile
- Grau: Gleiche Anzahl

Dies hilft beim schnellen Vergleich, wo die KI anders investiert hat als Sie.

---

### Firestore-Struktur

```
users/{uid}/planspiel/ki              — Virtuelles Portfolio (KI-Modus)
users/{uid}/planspiel/gewinn          — Virtuelles Portfolio (Gewinn-Modus)
users/{uid}/planspielMoves/{moveId}   — Einzelne Zuege (beide Modi)
users/{uid}/planspielPerformance/{date} — Taegliche Performance-Snapshots
```

---

### Navigation

Das Planspiel hat einen eigenen Sidebar-Eintrag (Icon: Gamecontroller) unterhalb der Profi-Features. Es ist fuer alle User sichtbar — der API-Key wird zur Laufzeit geprueft.

---

### Web-Recherche

Die KI nutzt automatisch das Anthropic **Web-Search-Tool**, um vor jedem Zug aktuelle Kurse, Nachrichten und Analystenmeinungen zu recherchieren. So basieren die Vorschlaege nicht nur auf den bereitgestellten Snapshot-Daten, sondern auf **aktuellen Marktinformationen**. Maximal **3 Web-Suchen** pro Zug (kosteneffizient).

---

### Voraussetzungen

- **Anthropic API-Key** muss in den [[Einstellungen]] hinterlegt sein
- **Mindestens ein Asset** im echten Portfolio

---

## English

The **Planspiel** (Game Plan) is an AI-powered investment simulation where two virtual portfolios compete against your real [[Portfolio|portfolio]]. Both start as exact clones of your actual holdings — then the AI takes over and proposes trades autonomously.

**Goal:** Find out if an AI strategy can beat your manual trading — without risking real money.

---

### Two Modes

#### AI Mode (Aggressive)
- **Goal:** Maximum returns, risk is acceptable
- Focus on momentum stocks, tech, aggressive rebalancing
- Concentration on few high-conviction picks
- 1-5 trades per move

#### Profit Mode (Conservative)
- **Goal:** Stable 2-4% monthly returns
- Focus on [[Dividenden|dividend stocks]], blue chips, defensive sectors
- Gradual restructuring (max 3-5 trades per move)
- Excess gains are aggressively reinvested

---

### How It Works

1. **Start Simulation** — Clones your real [[Portfolio|portfolio]] (all positions and values)
2. **Request Move** — AI (Opus 4.6) analyzes your virtual portfolio, market context, and researches current market data via web search
3. **Review Proposal** — View concrete buy/sell proposals with reasoning
4. **Confirm or Reject** — Proposal is only executed upon confirmation
5. **Compare** — Performance chart shows Real Portfolio vs. AI Portfolio vs. Profit Portfolio

---

### Cash System

Each virtual portfolio has its own cash account:
- **Sells** increase cash
- **Buys** require sufficient cash
- Cash starts at 0 (all funds are in positions)
- To buy, you must sell first

---

### Fractional Shares

The AI can trade fractional shares. For example, if a stock costs 500 EUR but only 250 EUR cash is available, the AI can buy 0.5 shares. This enables precise portfolio management even with small cash balances.

---

### Transaction Fees

Every trade (buy or sell) incurs a flat fee of **1 EUR**. The fee is automatically deducted from the cash account. For purchases, fees increase the effective buy price.

---

### Cash Editor

The edit button (pencil icon) in the cash section allows manual adjustment of the virtual cash balance. This is useful for:
- Simulating virtual deposits
- Setting a starting budget
- Testing scenarios with different capital amounts

---

### AI Model Selection

When requesting a move, you can choose between three AI models:
- **Haiku** — Fast, cost-effective, for simple decisions
- **Sonnet** — Balanced, good price-performance ratio
- **Opus** — Premium, deepest analysis, best results

The model is only used for the current move — each move can use a different model.

---

### Budget Validation

The AI considers available cash when creating trade proposals. Buys that would exceed available cash are automatically reduced to the maximum possible quantity or skipped.

---

### Rate Limiting

- **3 moves per day** per mode (AI and Profit are independent)
- Minimum interval: 60 seconds between moves
- Daily limit resets at midnight
- Counter is persisted in UserDefaults

---

### Reset

The "Reset" button resets the virtual portfolio to the current state of your real portfolio. Move history is preserved for comparison.

---

### Performance Comparison

At the top of the view you see three mini-performance cards side by side:

| Card | Content | Details |
|------|---------|---------|
| **Real Portfolio** | Daily performance + Total performance since start | EUR + % |
| **AI Mode** | Virtual portfolio performance (aggressive) | EUR + % |
| **Profit Mode** | Virtual portfolio performance (conservative) | EUR + % |

Each card shows two rows:
- **Today**: Change EUR + Percent
- **Total**: Total change since simulation start

---

### Move History (Positions / Trade History)

Below the performance cards there is a toggle between two views:

**Positions View:**
- Shows current virtual holdings
- Columns: Symbol, Shares, Average Price, Current Value, P&L
- **Real → Planspiel Delta Column**: Shows the difference between real and virtual portfolio (share count)

**Trade History View:**
- Shows all executed trades chronologically
- Columns: Date, Symbol, Action (Buy/Sell), Shares, Price, Type (M/A)
- **Execution Type Badge**: Manual ("M", gray) vs. Automatic ("A", blue)

---

### Execution Types

Each trade in the simulation is marked with an execution type:

| Type | Badge | Color | Meaning |
|------|-------|-------|---------|
| **Manual (.manual)** | "M" | Gray | Manually confirmed by user |
| **Automatic (.automatic)** | "A" | Blue | Automatically executed via auto-play |

The execution type is stored in the `PlanspielMove` Firestore structure as a `String` (default: "manual" for backward compatibility).

---

### Auto-Play (Automatic Execution)

The simulation can automatically execute trades at configured times (see [[Einstellungen#Background-Services|Settings#Background Services]]).

**Flow:**
1. At a configured auto-play time, a 60-second countdown is started
2. **Countdown Overlay** (banner in top-right, styled like PDF import overlay):
   - Shows remaining seconds
   - "Skip" button (cancels, no trade)
   - "Execute Now" button (executes immediately)
3. At 0 seconds: Automatic execution
   - AI generates proposal
   - All trades are automatically selected
   - Execution with `.automatic` Execution Type

**Requirements:**
- Auto-play must be enabled in Settings (AI/Profit separately)
- At least one time slot configured
- Anthropic API key configured
- Rate limit not exceeded (3/day)

---

### Multi-Line Performance Chart

Below the move history, a large chart shows the performance development of all three portfolios:

**3 Lines:**
- **Real Portfolio** (green): Your actual portfolio
- **AI Mode** (blue): Virtual aggressive portfolio
- **Profit Mode** (yellow): Virtual conservative portfolio

**X-Axis**: Date (daily snapshots)
**Y-Axis**: Portfolio value in EUR

**Hover Tooltips**: Shows all 3 values for the corresponding day

---

### Stale Symbol Detection

If an asset in the virtual portfolio has a price of 0 EUR (`currentPriceEUR == 0`), an orange warning is displayed:

> **Warning**: [Symbol] has no current price. Please check the data source.

This prevents erroneous calculations from outdated or missing price data.

---

### Real → Planspiel Delta Column

In the positions view, the delta column shows the difference between real and virtual portfolio:

**Format:** `+5` (simulation has 5 more shares) or `-3` (simulation has 3 fewer shares) or `=` (identical)

**Color:**
- Green: Simulation has more shares
- Red: Simulation has fewer shares
- Gray: Same count

This helps quickly compare where the AI invested differently than you.

---

### Web Research

The AI automatically uses Anthropic's **web search tool** to research current prices, news, and analyst opinions before each move. This ensures proposals are based not only on the provided snapshot data, but on **up-to-date market information**. Up to **3 web searches** per move (cost-efficient).

---

### Prerequisites

- **Anthropic API Key** must be configured in [[Einstellungen|Settings]]
- **At least one asset** in your real portfolio
