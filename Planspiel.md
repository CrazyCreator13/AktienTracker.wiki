# Planspiel — KI-Investment-Simulation / AI Investment Simulation

## Deutsch

Das **Planspiel** ist eine KI-gesteuerte Investment-Simulation, in der zwei virtuelle Portfolios gegen Ihr echtes Depot antreten. Beide starten als exakter Klon Ihres realen Portfolios — danach uebernimmt die KI und schlaegt eigenstaendig Trades vor.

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
- Fokus auf Dividenden-Aktien, Blue Chips, defensive Sektoren
- Schrittweise Umstrukturierung (max 3-5 Trades pro Zug)
- Ueberschuesse werden aggressiv reinvestiert

---

### Funktionsweise

1. **Planspiel starten** — Klont Ihr echtes Portfolio (alle Positionen und Werte)
2. **Zug anfordern** — Die KI (Opus 4.6) analysiert Ihr virtuelles Portfolio und den Marktkontext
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

### Voraussetzungen

- **Anthropic API-Key** muss in den Einstellungen hinterlegt sein
- **Mindestens ein Asset** im echten Portfolio

---

## English

The **Planspiel** (Game Plan) is an AI-powered investment simulation where two virtual portfolios compete against your real portfolio. Both start as exact clones of your actual holdings — then the AI takes over and proposes trades autonomously.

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
- Focus on dividend stocks, blue chips, defensive sectors
- Gradual restructuring (max 3-5 trades per move)
- Excess gains are aggressively reinvested

---

### How It Works

1. **Start Simulation** — Clones your real portfolio (all positions and values)
2. **Request Move** — AI (Opus 4.6) analyzes your virtual portfolio and market context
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

### Rate Limiting

- **3 moves per day** per mode (AI and Profit are independent)
- Minimum interval: 60 seconds between moves
- Daily limit resets at midnight
- Counter is persisted in UserDefaults

---

### Reset

The "Reset" button resets the virtual portfolio to the current state of your real portfolio. Move history is preserved for comparison.

---

### Prerequisites

- **Anthropic API Key** must be configured in Settings
- **At least one asset** in your real portfolio
