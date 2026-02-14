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

- **Anthropic API-Key** muss in den Einstellungen hinterlegt sein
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

### Web Research

The AI automatically uses Anthropic's **web search tool** to research current prices, news, and analyst opinions before each move. This ensures proposals are based not only on the provided snapshot data, but on **up-to-date market information**. Up to **3 web searches** per move (cost-efficient).

---

### Prerequisites

- **Anthropic API Key** must be configured in Settings
- **At least one asset** in your real portfolio
