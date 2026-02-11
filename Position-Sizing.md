# Position Sizing

## Deutsch

### Was ist Position Sizing?

Position Sizing beantwortet die Frage: **"Wie viele Aktien sollte ich kaufen?"** Viele Anleger kaufen "aus dem Bauch heraus" -- 10 Stueck hier, 50 Stueck dort. Professionelle Investoren berechnen die optimale Anzahl dagegen systematisch, basierend auf Risikotoleranaz und Portfoliogroesse.

**Einfaches Beispiel:** Sie haben 50.000 EUR im Portfolio und moechten Apple-Aktien kaufen (Kurs: 185 EUR). Sollten Sie 5 Stueck (925 EUR = 1,9%) oder 50 Stueck (9.250 EUR = 18,5%) kaufen? Die Antwort haengt von Ihrem Risikoprofil, der Volatilitaet der Aktie und Ihrer bestehenden Portfolio-Zusammensetzung ab.

### Risikoprofile

Waehlen Sie ein Profil basierend auf Ihrer Risikobereitschaft:

| Profil | Risiko pro Trade | Max. Positionsgroesse | Kelly-Faktor | Fuer wen? |
|--------|:----------------:|:---------------------:|:------------:|-----------|
| **Konservativ** | 1% des Portfolios | 5% des Portfolios | 0,25 | Sicherheitsorientierte Anleger, Anfaenger, Rentner |
| **Moderat** | 2% des Portfolios | 10% des Portfolios | 0,50 | Ausgewogene Anleger (Standard-Einstellung) |
| **Aggressiv** | 3% des Portfolios | 15% des Portfolios | 0,75 | Risikobereite Anleger mit langem Zeithorizont |

**Was bedeuten die Parameter?**
- **Risiko pro Trade:** Der maximale Betrag, den Sie mit EINEM Trade riskieren. Bei 50.000 EUR Portfolio und 2% Risiko riskieren Sie maximal 1.000 EUR pro Trade.
- **Max. Positionsgroesse:** Eine einzelne Position darf nicht groesser werden als dieser Prozentsatz. Verhindert Klumpenrisiko.
- **Kelly-Faktor:** Reduziert die mathematisch optimale Groesse auf ein praxistaugliches Mass (weil die Kelly-Formel oft zu aggressiv ist).

### Die 3 Methoden

Die App berechnet drei verschiedene Positionsgroessen und empfiehlt dann das **Minimum** aller drei -- die sicherste Variante.

#### Methode 1: Kelly-Kriterium

**Was ist das?** Eine mathematische Formel aus der Spieltheorie, die die optimale "Wettgroesse" berechnet, basierend auf Ihren bisherigen Erfolgen.

Die App analysiert Ihre **Transaktionshistorie** und berechnet:
- **Gewinnquote (p):** Wie viel Prozent Ihrer bisherigen Trades waren profitabel? (z.B. 62% = 0,62)
- **Payoff Ratio (b):** Wie viel haben Sie im Schnitt bei Gewinntrades verdient im Verhaeltnis zu Verlusttrades? (z.B. 1,8 = Gewinne waren 80% groesser als Verluste)

**Formel:** f* = [(p x (b + 1) - 1) / b] x Kelly-Faktor

**Beispiel:** Gewinnquote 62%, Payoff 1,8x, Portfolio 50.000 EUR, Apple-Kurs 185 EUR, Moderat-Profil (Kelly-Faktor 0,50):
- f* = [(0,62 x 2,8 - 1) / 1,8] x 0,50 = [(1,736 - 1) / 1,8] x 0,50 = 0,204 x 0,50 = 0,102
- Empfohlene Anteile: (50.000 x 0,102) / 185 = **27 Stueck**

Falls Sie weniger als 5 Trades haben, nutzt die App Marktwerte (p=0,55, b=1,5).

#### Methode 2: Volatilitaetsbasiert

**Was ist das?** Volatile (stark schwankende) Aktien bekommen eine kleinere Position als stabile Aktien. Logik: Bei einer Aktie, die taeglich 5% schwankt, brauchen Sie weniger Stueck als bei einer, die nur 1% schwankt.

**Formel:** Anteile = (Risikobudget x Portfoliowert) / (Volatilitaet x Preis)

**Beispiel (Moderat):** Portfolio 50.000 EUR, Risikobudget 2% = 1.000 EUR, Apple-Volatilitaet 25% (0,25), Kurs 185 EUR:
- Anteile = 1.000 / (0,25 x 185) = 1.000 / 46,25 = **21 Stueck**

#### Methode 3: Max-Risiko (Konzentrationslimit)

**Was ist das?** Eine einfache Obergrenze: Keine einzelne Position darf mehr als X% des Portfolios ausmachen.

**Beispiel (Moderat, Max 10%):** Portfolio 50.000 EUR, Apple-Kurs 185 EUR:
- Anteile = (50.000 x 0,10) / 185 = 5.000 / 185 = **27 Stueck**

#### Endergebnis

Die App nimmt das **Minimum** aller drei: min(27, 21, 27) = **21 Stueck** (4.085 EUR = 7,0% des Portfolios).

### Stop-Loss Vorschlaege

Ein Stop-Loss ist ein vorher festgelegter Kurs, bei dem Sie automatisch verkaufen, um Verluste zu begrenzen. Die App berechnet drei Varianten:

| Methode | Beschreibung | Beispiel (Apple 185 EUR, Moderat) |
|---------|-------------|-----------------------------------|
| **Volatilitaetsbasiert** | Basierend auf der taeglichen Volatilitaet der Aktie mit Multiplikator (1,5/2,0/2,5) | Stop bei 177,60 EUR (-4,0%) |
| **ATR-basiert** | Basierend auf der geschaetzten Average True Range mit Multiplikator (2,0/2,5/3,0) | Stop bei 171,88 EUR (-7,1%) |
| **Prozentbasiert** | Fester Prozentsatz unter dem Einstieg (5%/8%/12%) | Stop bei 170,20 EUR (-8,0%) |

### What-If Szenarien

Zeigt potenzielle Gewinne/Verluste bei verschiedenen Kursentwicklungen (basierend auf der empfohlenen Position):

| Szenario | Kursaenderung | G/V bei 21 Stueck a 185 EUR |
|----------|:------------:|------------------------------|
| Sehr pessimistisch | -20% | -777 EUR |
| Pessimistisch | -10% | -389 EUR |
| Leicht negativ | -5% | -194 EUR |
| Optimistisch | +10% | +389 EUR |
| Sehr optimistisch | +20% | +777 EUR |

### Dual Pie Charts -- Aktuelle vs. Optimale Verteilung

Zwei Tortendiagramme zeigen nebeneinander:
- **Links (Aktuell):** Wie Ihr Portfolio derzeit verteilt ist
- **Rechts (Optimal):** Wie die optimale Verteilung basierend auf einem Composite Score aussehen wuerde

Der Composite Score besteht aus: Asset-Qualitaet (40%), Sharpe Ratio (30%), Momentum (20%) und Stabilitaet (10%).

### Warnungen

Die App warnt automatisch bei:
- **Hohe Volatilitaet (>40%):** "Kleinere Position empfohlen" -- die Aktie schwankt sehr stark
- **Hohe Portfolio-Korrelation (>0,7):** "Redundanzrisiko" -- das neue Asset bewegt sich sehr aehnlich wie Ihr bestehendes Portfolio

---

## English

### What Is Position Sizing?

Position Sizing answers the question: **"How many shares should I buy?"** Many investors buy "by gut feeling" -- 10 here, 50 there. Professional investors calculate the optimal number systematically, based on risk tolerance and portfolio size.

The tool combines three scientific methods and recommends the **minimum** of all three -- the safest option.

### Risk Profiles

| Profile | Risk/Trade | Max Position | Kelly Factor | For whom? |
|---------|:----------:|:------------:|:------------:|-----------|
| **Conservative** | 1% | 5% | 0.25 | Safety-oriented investors, beginners, retirees |
| **Moderate** | 2% | 10% | 0.50 | Balanced investors (default) |
| **Aggressive** | 3% | 15% | 0.75 | Risk-tolerant investors with long time horizon |

### The 3 Methods

**Kelly Criterion:** Uses your trade history (win rate and payoff ratio) to calculate the mathematically optimal position. Formula: f* = [(p x (b+1) - 1) / b] x Kelly Factor. Falls back to market averages if fewer than 5 trades exist.

**Volatility-Based:** Higher volatility = smaller position. Formula: Shares = (Risk Budget x Portfolio Value) / (Volatility x Price).

**Max-Risk (Concentration Limit):** No single position may exceed X% of the portfolio. Formula: Shares = (Portfolio Value x Max Concentration) / Price.

**Final result:** Minimum of all three methods.

### Stop-Loss Suggestions

Three variants: volatility-based, ATR-based, and percentage-based. Each adjusted by risk profile.

### What-If Scenarios

Shows potential profits/losses at -20%, -10%, -5%, +10%, +20% price changes.

### Dual Pie Charts

Current vs. optimal portfolio distribution based on a composite score (Asset Quality 40%, Sharpe Ratio 30%, Momentum 20%, Stability 10%).

### Warnings

Automatic warnings for high volatility (>40%) and high portfolio correlation (>0.7).

---

*Dieses Feature ist Teil des Premium-Abonnements. / This feature is part of the Premium subscription.*
