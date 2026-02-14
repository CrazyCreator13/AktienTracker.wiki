# KI-Investment-Report / AI Investment Report

## Deutsch

Der **KI-Investment-Report** (Tab #18, Icon: Zauberstab) ist das Herzstück der Premium-Analyse. Er aggregiert **alle** Daten aus den 17 anderen Analyse-Modulen, Firestore, und externen Quellen zu einem täglichen Investment-Report — wie ein erfahrener Investmentstratege, der alle verfügbaren Informationen zu einer fundierten Handlungsempfehlung verdichtet.

**Warum brauchen Sie den KI-Report?** Jedes der 17 Analyse-Module liefert wertvolle Erkenntnisse — aber die Herausforderung liegt darin, alle zusammenzufuehren. Der KI-Report uebernimmt genau das: Er analysiert Ihr Portfolio, Risikokennzahlen, Marktdaten, Nachrichten und Bewertungen in einem einzigen, zusammenhängenden Report.

**Erklaerungskarte:** Am Anfang finden Sie eine hellblaue "Was ist X?"-Erklaerungskarte, die sich dynamisch an den gewählten Modus anpasst — KI-Analyse oder Hybrid.

---

### Konkrete Handlungsempfehlungen

Der Report liefert in **beiden Modi** namentlich benannte Buy/Sell/Reduce-Empfehlungen — keine allgemeine Analyse, sondern direkte Antworten:

- **Welches Asset jetzt kaufen?** — Name, Ticker, Begruendung, Zielgewichtung
- **Welches Asset jetzt verkaufen?** — Gewinnmitnahme oder Verlustbegrenzung
- **Welches Asset reduzieren?** — Uebergewichtete Positionen mit negativem Momentum

Jede Empfehlung zeigt: **Assetname (Symbol)**, Aktions-Badge (Kaufen/Verkaufen/Halten/Aufstocken/Reduzieren), Dringlichkeit (Hoch/Mittel/Niedrig), und eine praezise Begruendung.

---

### Zwei Modi

#### KI-Analyse (Nur mit KI)

Nutzt Anthropics **Opus 4.6** Modell fuer eine vollstaendige Analyse. Das Modell erhaelt einen kompakten Snapshot Ihres Portfolios mit:
- Portfoliowert, Gewinn/Verlust, Tagesveränderung
- Top 20 Assets mit Gewichtung, Sektor, Performance
- Risikokennzahlen ([[Berechnungsformeln|Volatilitaet, Beta, Sharpe, VaR]], Max Drawdown, [[Berechnungsformeln|HHI]])
- [[Risiko-Analyse|Marktphase]] (Bull/Bear/Seitwaerts via 50-SMA/200-SMA auf S&P 500)
- Algorithmische Empfehlungen und [[Asset-Score-Ratings|Asset Scores]]
- Kommende Earnings und aktive Kursziele
- Aktuelle Nachrichten (via Yahoo Finance)
- [[Watchlist]]-Assets

**Web-Recherche:** Das KI-Modell nutzt automatisch das Anthropic **Web-Search-Tool**, um waehrend der Analyse eigenstaendig im Internet zu recherchieren — aktuelle Nachrichten, Analystenmeinungen, Kursziele und geopolitische Entwicklungen. Die Ergebnisse fliessen nahtlos in den Report ein. Ein "Web-Recherche aktiv"-Badge in der View zeigt an, dass diese Funktion aktiv ist. Maximal **5 Web-Suchen** pro Analyse.

Das KI-Modell wird explizit angewiesen, **konkrete Ticker-Empfehlungen** mit Begruendung zu liefern — mindestens 1 Buy- und 1 Sell-Empfehlung, sortiert nach Dringlichkeit.

**Benötigt:** Anthropic API-Key (sicher im macOS-Schlüsselbund gespeichert, konfigurierbar in den [Einstellungen](#api-key--einstellungen))

#### Hybrid (Algorithmisch + KI)

Kombiniert einen **algorithmischen Composite-Score** (immer verfuegbar, kein API-Key noetig) mit einer optionalen KI-gestuetzten Begruendung.

Der algorithmische Score bewertet fuenf Dimensionen:

| Komponente | Gewicht | Quelle |
|------------|---------|--------|
| Risiko-Gesundheit | 25% | Invertierte Volatilitaet, Beta, Sharpe Ratio |
| Diversifikation | 20% | Durchschnittliche [[Korrelation]] und [[Berechnungsformeln|HHI]] |
| Momentum | 20% | Aktuelle Tagesperformance (Sigmoid-Mapping) |
| Bewertung | 20% | Durchschnittlicher Asset-Bewertungsscore |
| Fundamentaldaten | 15% | Durchschnittlicher Fundamental-Score |

**Ergebnis:** Score 0-100 mit Note (A+ bis F), regelbasierte Staerken/Schwaechen.

**Algorithmische Handlungsempfehlungen** (3 Strategien):

| Strategie | Kriterien | Aktion |
|-----------|-----------|--------|
| Gewinnmitnahme | >30% Gewinn + schwacher Score, oder >60% Gewinn | Verkaufen |
| Verlustbegrenzung | >20% Verlust + Score <40 | Verkaufen |
| Kaufkandidaten | Aus RecommendationService (Portfolio + Watchlist + Discovery) | Kaufen |
| Uebergewicht | >15% Portfolioanteil + negatives Momentum | Reduzieren |

Zusaetzlich: **Chancen** aus [[Watchlist]]-Momentum und Sektor-Diversifikation.

Ist ein API-Key vorhanden, ergaenzt die KI den Score mit detaillierter Begruendung. Ohne Key erhalten Sie den reinen algorithmischen Report mit konkreten Empfehlungen.

---

### Report-Sektionen

1. **Zusammenfassung** — Executive Summary: 3-5 Saetze Gesamteinschaetzung, beginnt mit der wichtigsten Empfehlung
2. **Handlungsempfehlungen** — Direkt nach der Zusammenfassung: Pro Asset "Name (Symbol)", Aktions-Badge, Dringlichkeit, Begruendung, Zielgewichtung
3. **Algorithmischer Score** (nur Hybrid) — Visueller Score mit 5 Balken fuer jede Dimension und Note
4. **Markteinschaetzung** — Sentiment (Bullisch/Baerisch/Neutral), wesentliche Treiber
5. **Portfolio-Gesundheit** — Score 0-100, Note A+..F, Staerken und Schwaechen
6. **Risikowarnungen** — Kritisch/Hoch/Mittel/Niedrig mit Beschreibung
7. **Chancen** — Titel, Beschreibung, Zeitrahmen (kurzfristig/mittelfristig/langfristig)
8. **Makro & Geopolitik** — Makro-Einschaetzung, Nachrichten-Highlights
9. **Disclaimer** — Hinweis, dass dies keine Anlageberatung ist

---

### Datenquellen

Der Report aggregiert Daten aus folgenden Quellen:
- **FirebaseDataService** — Assets, Transaktionen
- **PortfolioCalculator** — Portfoliowert, Sektor-/Laenderverteilung
- **RecommendationService** — 6-Signal-Analyse (Trend, Fundamental, Bewertung, Analyst, Momentum, Risiko)
- **AssetScoreService** — 5-Kategorien-Score (Fundamental, Bewertung, Technik, Risiko, Stimmung)
- **ChartDataService** — Historische Kurse fuer Risiko-Berechnung
- **EarningsService** — Kommende Earnings
- **AlertService** — Aktive Kursziele
- **YahooService** — Aktuelle Nachrichten
- **Anthropic Web Search** — Echtzeit-Web-Recherche waehrend der KI-Analyse (Nachrichten, Analystenmeinungen, Kursziele)

### Berechnete Risikokennzahlen

Frisch berechnet aus 3-Monats-Daten (Top 10 Assets):
- Portfolio-Volatilitaet (annualisiert)
- Beta vs. S&P 500
- Sharpe Ratio (risikofreier Zins: 4%)
- Value-at-Risk (95%)
- Max Drawdown
- Konzentrations-HHI
- Durchschnittliche Korrelation (Pearson)
- Diversifikations-Score

---

### API-Key & Einstellungen

- Der **API-Key** wird im macOS-Schlüsselbund (Keychain) gespeichert — **niemals** in Dateien oder Git
- Konfiguration ueber **Einstellungen → KI-Einstellungen** (SecureField mit Speichern/Loeschen)
- Bei fehlendem Key zeigt die View einen Hinweis mit direktem **"Einstellungen oeffnen"**-Button
- Status-Anzeige: Gruenes Schild-Icon wenn Key hinterlegt

### Caching & Kosten

- **Tages-Cache:** Ein Report pro Tag wird gecacht. Erneutes Oeffnen am selben Tag zeigt das gecachte Ergebnis.
- **Kein Auto-Run:** Die Analyse startet nur per Klick auf "Analyse starten" — keine unerwarteten API-Kosten.
- **Token-Budget:** ~3-5K Input-Token, ~8K Output-Token pro Analyse
- **7 Fortschrittsmeldungen** waehrend der Analyse (animiert, inkl. "Recherchiere aktuelle Marktdaten im Web...")

---

### Verwandte Seiten

- [Risiko-Analyse](Risiko-Analyse) — Monte Carlo, Risk Budget, Backtest
- [Asset Score & Ratings](Asset-Score-Ratings) — Die 5-Kategorien-Scores, die der Report nutzt
- [Korrelation](Korrelation) — Die Korrelationsdaten fliessen in den Diversifikations-Score ein
- [Position Sizing](Position-Sizing) — Ergaenzt die Handlungsempfehlungen um Positionsgroessen
- [Berechnungsformeln](Berechnungsformeln) — Alle verwendeten Formeln im Detail

---

## English

The **AI Investment Report** (Tab #18, Icon: wand) is the centerpiece of Premium analysis. It aggregates **all** data from the 17 other analysis modules, Firestore, and external sources into a daily investment report — like an experienced investment strategist who distills all available information into actionable recommendations.

**Why do you need the AI Report?** Each of the 17 analysis modules provides valuable insights — but the challenge is bringing them all together. The AI Report does exactly that: it analyzes your portfolio, risk metrics, market data, news, and valuations in a single, coherent report.

**Explanation card:** At the top you'll find a light-blue "What is X?" explanation card that dynamically adapts to the selected mode — AI Analysis or Hybrid.

---

### Concrete Action Recommendations

The report delivers named buy/sell/reduce recommendations in **both modes** — no generic analysis, but direct answers:

- **Which asset to buy now?** — Name, ticker, reasoning, target weight
- **Which asset to sell now?** — Profit-taking or loss-cutting
- **Which asset to reduce?** — Overweight positions with negative momentum

Each recommendation shows: **Asset Name (Symbol)**, action badge (Buy/Sell/Hold/Increase/Reduce), urgency (High/Medium/Low), and precise reasoning.

---

### Two Modes

#### AI Analysis (AI Only)

Uses Anthropic's **Opus 4.6** model for a comprehensive analysis. The model receives a compact snapshot of your portfolio including:
- Portfolio value, profit/loss, daily change
- Top 20 assets with weight, sector, performance
- Risk metrics ([[Berechnungsformeln|volatility, beta, Sharpe, VaR]], max drawdown, [[Berechnungsformeln|HHI]])
- [[Risiko-Analyse|Market phase]] (Bull/Bear/Sideways via 50-SMA/200-SMA on S&P 500)
- Algorithmic recommendations and [[Asset-Score-Ratings|asset scores]]
- Upcoming earnings and active price alerts
- Current news (via Yahoo Finance)
- [[Watchlist]] assets

**Web Research:** The AI model automatically uses Anthropic's **web search tool** to independently research the internet during analysis — current news, analyst opinions, price targets, and geopolitical developments. Results are seamlessly integrated into the report. A "Web-Recherche aktiv" badge in the view indicates this feature is active. Up to **5 web searches** per analysis.

The AI model is explicitly instructed to deliver **concrete ticker-level recommendations** with reasoning — at least 1 buy and 1 sell recommendation, sorted by urgency.

**Requires:** Anthropic API key (securely stored in macOS Keychain, configurable in [Settings](#api-key--settings))

#### Hybrid (Algorithmic + AI)

Combines an **algorithmic composite score** (always available, no API key needed) with optional AI-powered reasoning.

The algorithmic score evaluates five dimensions:

| Component | Weight | Source |
|-----------|--------|--------|
| Risk Health | 25% | Inverted volatility, beta, Sharpe ratio |
| Diversification | 20% | Average [[Korrelation|correlation]] and [[Berechnungsformeln|HHI]] |
| Momentum | 20% | Current daily performance (sigmoid mapping) |
| Valuation | 20% | Average asset valuation score |
| Fundamentals | 15% | Average fundamental score |

**Result:** Score 0-100 with grade (A+ to F), rule-based strengths/weaknesses.

**Algorithmic Action Recommendations** (3 strategies):

| Strategy | Criteria | Action |
|----------|----------|--------|
| Profit-taking | >30% gain + weak score, or >60% gain | Sell |
| Loss-cutting | >20% loss + score <40 | Sell |
| Buy candidates | From RecommendationService (portfolio + watchlist + discovery) | Buy |
| Overweight | >15% portfolio share + negative momentum | Reduce |

Additionally: **Opportunities** from [[Watchlist|watchlist]] momentum and sector diversification.

If an API key is available, the AI enhances the score with detailed reasoning. Without a key, you receive the pure algorithmic report with concrete recommendations.

---

### Report Sections

1. **Executive Summary** — 3-5 sentence overall assessment, starts with the top recommendation
2. **Asset Actions** — Directly after summary: per asset "Name (Symbol)", action badge, urgency, reasoning, target weight
3. **Algorithmic Score** (Hybrid only) — Visual score with 5 bars for each dimension and grade
4. **Market Outlook** — Sentiment (Bullish/Bearish/Neutral), key drivers
5. **Portfolio Health** — Score 0-100, grade A+..F, strengths and weaknesses
6. **Risk Warnings** — Critical/High/Medium/Low with description
7. **Opportunities** — Title, description, timeframe (short/medium/long-term)
8. **Macro & Geopolitics** — Macro assessment, news highlights
9. **Disclaimer** — Note that this is not investment advice

---

### Data Sources

The report aggregates data from the following sources:
- **FirebaseDataService** — Assets, transactions
- **PortfolioCalculator** — Portfolio value, sector/country distribution
- **RecommendationService** — 6-signal analysis (trend, fundamental, valuation, analyst, momentum, risk)
- **AssetScoreService** — 5-category score (fundamental, valuation, technical, risk, sentiment)
- **ChartDataService** — Historical prices for risk calculation
- **EarningsService** — Upcoming earnings
- **AlertService** — Active price alerts
- **YahooService** — Current news
- **Anthropic Web Search** — Real-time web research during AI analysis (news, analyst opinions, price targets)

### Computed Risk Metrics

Freshly computed from 3-month data (top 10 assets):
- Portfolio volatility (annualized)
- Beta vs. S&P 500
- Sharpe ratio (risk-free rate: 4%)
- Value-at-Risk (95%)
- Max drawdown
- Concentration HHI
- Average correlation (Pearson)
- Diversification score

---

### API Key & Settings

- The **API key** is stored in the macOS Keychain — **never** in files or Git
- Configuration via **Settings → AI Settings** (SecureField with save/delete)
- When no key is present, the view shows a hint with a direct **"Open Settings"** button
- Status display: green shield icon when key is stored

### Caching & Costs

- **Daily cache:** One report per day is cached. Reopening on the same day shows the cached result.
- **No auto-run:** Analysis only starts on click "Start Analysis" — no unexpected API costs.
- **Token budget:** ~3-5K input tokens, ~8K output tokens per analysis
- **7 progress messages** during analysis (animated, incl. "Recherchiere aktuelle Marktdaten im Web...")

---

### Related Pages

- [Risk Analysis](Risiko-Analyse) — Monte Carlo, risk budget, backtest
- [Asset Score & Ratings](Asset-Score-Ratings) — The 5-category scores used by the report
- [Correlation](Korrelation) — Correlation data feeds into the diversification score
- [Position Sizing](Position-Sizing) — Complements action recommendations with position sizes
- [Calculation Formulas](Berechnungsformeln) — All formulas used in detail
