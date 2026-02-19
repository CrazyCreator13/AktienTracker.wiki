# Berechnungsformeln / Calculation Formulas

Zentrale Referenz aller mathematischen Formeln, die in AktienTracker verwendet werden. Diese Seite erklaert jede Formel so, dass auch Einsteiger ohne Mathematik-Studium verstehen, was hinter den Zahlen steckt.

Central reference of all mathematical formulas used in AktienTracker. This page explains each formula so that even beginners without a math degree can understand what the numbers mean.

---

## Deutsch

### Vorwort fuer Einsteiger

Keine Sorge -- Sie muessen diese Formeln nicht selbst berechnen. AktienTracker erledigt alle Berechnungen automatisch im Hintergrund. Diese Seite ist fuer Nutzer gedacht, die verstehen moechten, WAS die App genau berechnet und WARUM. Fuer jede Formel finden Sie:

- **Die mathematische Formel** (fuer Fortgeschrittene)
- **Eine einfache Erklaerung** (was die Formel in Alltagssprache tut)
- **Ein konkretes Zahlenbeispiel** (damit Sie die Berechnung nachvollziehen koennen)
- **Wo in der App** Sie das Ergebnis sehen

---

### 1. Pearson-Korrelation

**Einfach erklaert:** Misst, wie stark sich zwei Wertpapiere gleichzeitig bewegen. Stellen Sie sich zwei Kinder auf einer Wippe vor: Wenn Kind A hochgeht und Kind B runtergeht, ist das negative Korrelation (-1). Wenn beide immer gemeinsam hochgehen, ist das positive Korrelation (+1). Wenn ihre Bewegungen nichts miteinander zu tun haben, ist die Korrelation nahe 0.

**Formel:**
```
r = Summe[(xi - Mittelwert_x)(yi - Mittelwert_y)] / Wurzel[Summe(xi - Mittelwert_x)^2 x Summe(yi - Mittelwert_y)^2]
```

**Parameter:**
- `xi`, `yi` = Taegliche Renditen der Assets x und y (nicht die Rohpreise, sondern die prozentualen Veraenderungen von Tag zu Tag)
- `Mittelwert_x`, `Mittelwert_y` = Durchschnittliche taegliche Renditen
- Mindestens 20 gemeinsame Datenpunkte sind erforderlich (weniger waere statistisch unzuverlaessig)

**Wertebereich:** -1 (perfekt negativ korreliert) bis +1 (perfekt positiv korreliert)

**Interpretation:**
- **r > 0,7:** Starke positive Korrelation -- die Assets bewegen sich fast immer zusammen. WARNUNG: Klumpenrisiko! Wenn einer faellt, faellt wahrscheinlich auch der andere.
- **r 0,3 bis 0,7:** Moderate positive Korrelation -- die Assets bewegen sich oft, aber nicht immer zusammen.
- **r -0,3 bis 0,3:** Schwache oder keine Korrelation -- die Assets bewegen sich unabhaengig voneinander. Das ist IDEAL fuer Diversifikation.
- **r -0,7 bis -0,3:** Moderate negative Korrelation -- wenn einer steigt, faellt der andere oft. Guter Absicherungseffekt.
- **r < -0,7:** Starke negative Korrelation -- die Assets bewegen sich fast immer entgegengesetzt.

**Zahlenbeispiel:**

Angenommen, Sie haben 5 Tage mit folgenden taeglichen Renditen:

| Tag | Apple | Microsoft |
|-----|------:|----------:|
| Mo  | +1,2% | +0,9%     |
| Di  | -0,8% | -0,5%     |
| Mi  | +2,0% | +1,5%     |
| Do  | -1,5% | -1,2%     |
| Fr  | +0,5% | +0,8%     |

Beide steigen und fallen fast immer gleichzeitig. Die Korrelation hier waere etwa r = 0,95 -- sehr hoch. Das bedeutet: Wenn Sie sowohl Apple als auch Microsoft besitzen, haben Sie kaum Diversifikationsnutzen, weil beide Tech-Aktien fast identisch auf Marktereignisse reagieren.

**Warum taegliche Renditen statt Rohpreise?** Zwei Aktien koennten beide seit Jahren steigen (steigende Rohpreise), aber an verschiedenen Tagen steigen und fallen (geringe Korrelation der taeglichen Renditen). Die Renditen zeigen die tatsaechliche Beziehung im Tagesverhalten.

**Wo in der App:**
- [[Korrelation|Korrelations-Analyse]] (Korrelationsmatrix zwischen Ihren Assets)
- Portfolio-Korrelation (einzelnes Asset vs. gewichteter Portfolio-Return)
- Diversifikations-Score-Berechnung (basiert auf dem Durchschnitt aller Paarkorrelationen)
- Historische Korrelation (Rolling-Window-Analyse ueber die Zeit)

---

### 2. Kelly-Kriterium

**Einfach erklaert:** Stellen Sie sich vor, Sie spielen ein Muenzwurfspiel. Die Muenze faellt in 60% der Faelle auf Kopf (Sie gewinnen), und in 40% auf Zahl (Sie verlieren). Bei Gewinn bekommen Sie das Doppelte Ihres Einsatzes, bei Verlust verlieren Sie den Einsatz. Wie viel Ihres Geldes sollten Sie pro Runde setzen? Zu wenig, und Sie verdienen kaum. Zu viel, und ein paar Pechstraehnen ruinieren Sie. Die Kelly-Formel berechnet den mathematisch optimalen Einsatz.

**Formel:**
```
f* = (p x (b + 1) - 1) / b
```

**Parameter:**
- `p` = Gewinnrate (profitable Trades geteilt durch Gesamt-Trades). Beispiel: 62% Ihrer bisherigen Trades waren profitabel, also p = 0,62.
- `b` = Payoff-Ratio (durchschnittlicher Gewinn geteilt durch durchschnittlichen Verlust). Beispiel: Ihre Gewinntrades brachten im Schnitt 180 EUR und Ihre Verlusttrades kosteten im Schnitt 100 EUR, also b = 1,8.
- `f*` = Optimaler Anteil des Portfolios, den Sie in diesen Trade investieren sollten.

**Risikoprofil-Anpassung (warum und wie):**

Die reine Kelly-Formel ist in der Praxis oft zu aggressiv. Wenn Ihre Schaetzungen von p und b auch nur leicht falsch sind, koennen Sie viel verlieren. Deshalb reduziert die App die Kelly-Groesse mit einem Faktor:

- **Konservativ:** `f_angepasst = f* x 0,25` (nur ein Viertel der Kelly-Empfehlung)
- **Moderat:** `f_angepasst = f* x 0,50` (die Haelfte -- Standard-Einstellung)
- **Aggressiv:** `f_angepasst = f* x 0,75` (drei Viertel)

**Positionsgroessen-Berechnung:**
```
Anteile = (Portfoliowert x f_angepasst) / Aktienkurs
```

**Zahlenbeispiel:**

Maria hat ein Portfolio von 50.000 EUR. Ihre bisherigen Trades zeigen: 62% waren profitabel (p = 0,62), und der durchschnittliche Gewinn war 1,8x so gross wie der durchschnittliche Verlust (b = 1,8). Sie moechte Apple-Aktien kaufen (Kurs: 185 EUR) und nutzt das Moderat-Profil.

Schritt 1 -- Kelly-Anteil berechnen:
```
f* = (0,62 x (1,8 + 1) - 1) / 1,8
   = (0,62 x 2,8 - 1) / 1,8
   = (1,736 - 1) / 1,8
   = 0,736 / 1,8
   = 0,409 (40,9%)
```

Schritt 2 -- Risikoprofil anwenden (Moderat = 50%):
```
f_angepasst = 0,409 x 0,50 = 0,204 (20,4%)
```

Schritt 3 -- Aktienanzahl berechnen:
```
Anteile = (50.000 x 0,204) / 185 = 10.200 / 185 = 55 Stueck
```

Kelly allein wuerde also 55 Apple-Aktien empfehlen. Das ist aber nur EINE der drei Methoden -- das Endergebnis ist das Minimum aller drei (siehe Position Sizing).

**Fallback bei wenigen Trades:** Wenn Sie weniger als 5 Trades in Ihrer Historie haben, nutzt die App konservative Marktwerte: p = 0,55 (55% Gewinnrate) und b = 1,5 (Gewinne 50% groesser als Verluste). Diese Werte basieren auf historischen Durchschnitten des Aktienmarkts.

**Wo in der App:**
- [[Position-Sizing]] (Kelly-Methode)
- [[Risiko-Analyse|Backtest]]-Strategie (wird als Vergleichsstrategie verwendet)

---

### 3. Volatilitaet (Annualisiert)

**Einfach erklaert:** Volatilitaet misst, wie stark eine Aktie von Tag zu Tag schwankt. Eine Aktie, die taeglich zwischen +3% und -3% springt, ist deutlich volatiler als eine, die sich nur um +/- 0,5% bewegt. Hohe Volatilitaet bedeutet mehr Chance (grosse Kursgewinne moeglich), aber auch mehr Risiko (grosse Verluste moeglich).

**Warum "annualisiert"?** Die taegliche Schwankung wird auf ein Jahr hochgerechnet, damit Sie Aktien besser vergleichen koennen. Eine Aktie mit 20% annualisierter Volatilitaet schwankt "normal", eine mit 60% ist extrem unruhig.

**Formel (3 Schritte):**
```
Schritt 1: Taegliche Rendite = (Preis_heute - Preis_gestern) / Preis_gestern
Schritt 2: Taegliche Volatilitaet = Standardabweichung aller taeglichen Renditen
Schritt 3: Jahresvolatilitaet = Taegliche Volatilitaet x Wurzel(252)
```

**Parameter:**
- `Preis_heute` und `Preis_gestern` = Schlusskurse an aufeinanderfolgenden Tagen
- `Standardabweichung` = Statistisches Mass, wie weit die Werte vom Durchschnitt abweichen
- `252` = Ungefaehre Anzahl Handelstage pro Jahr (Wochenenden und Feiertage abgezogen)
- `Wurzel(252)` = ca. 15,87 -- das ist der Umrechnungsfaktor von taeglich auf jaehrlich

**Datenquelle:** 3 Monate (ca. 63 Handelstage) historische Kursdaten.

**Clamping (Begrenzung):** Die App begrenzt die Volatilitaet auf den Bereich 5% bis 80%. Werte unter 5% (unrealistisch stabil) oder ueber 80% (extrem volatile Penny Stocks) werden auf diese Grenzen gesetzt, um sinnvolle Positionsgroessen zu gewaehrleisten.

**Zahlenbeispiel:**

Apple-Aktie, letzte 5 Tage (vereinfacht):

| Tag | Kurs (EUR) | Rendite |
|-----|:----------:|:-------:|
| Mo  | 185,00     | --      |
| Di  | 187,22     | +1,2%   |
| Mi  | 185,73     | -0,8%   |
| Do  | 188,44     | +1,5%   |
| Fr  | 186,56     | -1,0%   |

Durchschnittliche Rendite: (1,2 - 0,8 + 1,5 - 1,0) / 4 = 0,225%

Abweichungen vom Durchschnitt: 0,975%, -1,025%, 1,275%, -1,225%

Standardabweichung (taeglich): ca. 1,14%

Annualisiert: 1,14% x 15,87 = ca. 18,1%

Apple hat also eine annualisierte Volatilitaet von etwa 18% -- das ist im normalen Bereich fuer eine grosse Aktie.

**Interpretation:**
- **< 15%:** Geringe Volatilitaet (stabil, typisch fuer grosse Versorger oder Basiskonsumgueter)
- **15-30%:** Moderate Volatilitaet (normal fuer die meisten Aktien)
- **30-50%:** Hohe Volatilitaet (typisch fuer kleinere oder spekulative Aktien)
- **> 50%:** Sehr hohe Volatilitaet (Krypto, Biotech-Startups, Penny Stocks)

**Wo in der App:**
- [[Position-Sizing]] (volatilitaetsbasierte Positionsgroesse)
- [[Risiko-Analyse|Risk Budget]] (Inverse Volatility Gewichtung)
- [[Asset-Score-Ratings|Asset Score]] (Risiko-Kategorie)
- [[Risiko-Analyse|Monte-Carlo-Simulation]] (Grundlage fuer die Rendite-Pfade)

---

### 4. Value at Risk (VaR)

**Einfach erklaert:** VaR beantwortet die Frage: "Was ist der schlimmste Verlust, den ich mit einer bestimmten Wahrscheinlichkeit erwarten muss?" Banken und Fondsmanager weltweit nutzen VaR als DEN Standard fuer Risikomessung.

**Formel:**
```
VaR_95 = 95. Perzentil aller maximalen Drawdowns
Maximaler Drawdown = max((Hoechststand - Tiefststand) / Hoechststand) pro simuliertem Pfad
```

**Parameter:**
- `maximale Drawdowns` = Fuer jeden der 1.000 simulierten Pfade wird der groesste Verlust vom Hoechstpunkt zum Tiefstpunkt gemessen
- `95. Perzentil` = Der Wert, den 95% der Ergebnisse NICHT ueberschreiten

**Zahlenbeispiel:**

Die Monte-Carlo-Simulation erzeugt 1.000 moegliche Zukunftsszenarien fuer Ihr Portfolio. In jedem Szenario wird der groesste "Drawdown" (Verlust vom Hoechststand) gemessen:

- Szenario 1: Maximaler Drawdown -5%
- Szenario 2: Maximaler Drawdown -12%
- Szenario 3: Maximaler Drawdown -3%
- ... (insgesamt 1.000 Szenarien)
- Szenario 999: Maximaler Drawdown -22%
- Szenario 1000: Maximaler Drawdown -35%

Sortiert man alle 1.000 Drawdowns und nimmt den Wert, bei dem 95% der Szenarien besser waren:

VaR 95% = -18% bedeutet: "In 95 von 100 moeglichen Zukunftsszenarien verliert Ihr Portfolio maximal 18%. Nur in 5 von 100 Faellen koennte es schlimmer kommen."

Fuer ein Portfolio von 50.000 EUR heisst das: Der maximale erwartete Verlust liegt bei 9.000 EUR (in 95% der Faelle).

**Interpretation:**
- **VaR 95% besser als -15%:** Niedriges Risiko -- Ihr Portfolio ist gut aufgestellt
- **VaR 95% zwischen -15% und -30%:** Mittleres Risiko -- pruefenswert
- **VaR 95% schlechter als -30%:** Hohes Risiko -- Risikoreduktion empfohlen

**Wo in der App:**
- [[Risiko-Analyse|Monte-Carlo-Simulation]] (Hauptrisikokennzahl)

---

### 5. Box-Muller-Transformation

**Einfach erklaert:** Computer koennen leicht "gleichverteilte" Zufallszahlen erzeugen (jede Zahl zwischen 0 und 1 ist gleich wahrscheinlich, wie ein perfekter Wuerfel). Aber Aktienrenditen sind nicht gleichverteilt -- sie folgen ungefaehr einer "Normalverteilung" (Glockenkurve): Kleine Aenderungen sind haeufig, grosse Aenderungen sind selten. Die Box-Muller-Formel wandelt die gleichverteilten Zufallszahlen in normalverteilte um.

**Formel:**
```
z1 = Wurzel(-2 x ln(u1)) x cos(2 x Pi x u2)
z2 = Wurzel(-2 x ln(u1)) x sin(2 x Pi x u2)
```

**Parameter:**
- `u1`, `u2` = Gleichverteilte Zufallszahlen im Bereich [0, 1] (der Computer wuerfelt zweimal)
- `z1`, `z2` = Standardnormalverteilte Zufallszahlen (Mittelwert 0, Standardabweichung 1)
- `ln` = Natuerlicher Logarithmus
- `cos`, `sin` = Trigonometrische Funktionen
- `Pi` = 3,14159...

**Skalierung fuer Asset-Renditen:**

Die normalverteilte Zufallszahl z wird dann an die tatsaechliche Volatilitaet des Assets angepasst:
```
Simulierte Rendite = Erwartete Rendite + (z x Volatilitaet x Wurzel(Zeithorizont / 252))
```

**Zahlenbeispiel:**

Der Computer erzeugt u1 = 0,73 und u2 = 0,44:
```
z1 = Wurzel(-2 x ln(0,73)) x cos(2 x 3,14159 x 0,44)
   = Wurzel(-2 x (-0,3147)) x cos(2,7646)
   = Wurzel(0,6294) x (-0,9298)
   = 0,7934 x (-0,9298)
   = -0,738
```

Das ergibt z1 = -0,738, also eine leicht unterdurchschnittliche Rendite. Fuer Apple (Volatilitaet 25%, Zeithorizont 1 Monat = 21 Tage):
```
Simulierte Monatsrendite = 0% + (-0,738 x 0,25 x Wurzel(21/252))
                        = -0,738 x 0,25 x 0,289
                        = -5,3%
```

In diesem simulierten Szenario wuerde Apple also in einem Monat um 5,3% fallen.

**Wo in der App:**
- [[Risiko-Analyse|Monte-Carlo-Simulation]] (erzeugt die 1.000 zufaelligen Rendite-Pfade)

---

### 6. Diversifikations-Score

**Einfach erklaert:** Eine einfache Zahl von 0 bis 100, die sagt, wie gut Ihr Portfolio diversifiziert (gestreut) ist. 100 = perfekt gestreut (Ihre Assets bewegen sich voellig unabhaengig), 0 = gar nicht gestreut (alle bewegen sich identisch).

**Formel:**
```
Score = (1 - Durchschnittliche Korrelation) x 100
Durchschnittliche Korrelation = Mittelwert aller paarweisen Pearson-Korrelationen
```

**Zahlenbeispiel:**

Sie haben 3 Assets im Portfolio: Apple, Microsoft und ein Gold-ETF. Die paarweisen Korrelationen sind:
- Apple vs. Microsoft: 0,82 (stark positiv -- beide Tech)
- Apple vs. Gold: 0,05 (kaum Zusammenhang)
- Microsoft vs. Gold: 0,10 (kaum Zusammenhang)

Durchschnittliche Korrelation = (0,82 + 0,05 + 0,10) / 3 = 0,323

Diversifikations-Score = (1 - 0,323) x 100 = **67,7 Punkte**

Das ist ein guter Wert -- hauptsaechlich weil Gold als Diversifizierer wirkt. Ohne Gold (nur Apple und Microsoft) waere der Score nur (1 - 0,82) x 100 = 18 Punkte -- sehr schlecht.

**Interpretation:**
- **> 70:** Ausgezeichnete Diversifikation -- Ihr Portfolio ist gut gestreut
- **50-70:** Gute Diversifikation -- solide Basis, aber Verbesserungspotenzial
- **30-50:** Moderate Diversifikation -- pruefen Sie auf Klumpenrisiken
- **< 30:** Schwache Diversifikation -- hohes Klumpenrisiko, die meisten Assets bewegen sich zusammen

**Wo in der App:**
- [[Risiko-Analyse]] (Korrelations-Score-Karte)
- Portfolio-Qualitaets-Bewertung

---

### 7. Herfindahl-Hirschman-Index (HHI)

**Einfach erklaert:** Der HHI misst, wie konzentriert Ihr Portfolio ist -- also ob Ihr Geld gleichmaessig verteilt ist oder ob wenige grosse Positionen dominieren. Stellen Sie sich einen Kuchen vor: Gleichmaessig in 10 Stuecke geschnitten (HHI = 0,1) vs. ein Stueck hat die halbe Torte (HHI = 0,3).

**Formel:**
```
HHI = Summe(Gewichtung_i zum Quadrat)
```

**Parameter:**
- `Gewichtung_i` = Anteil des Assets i am Gesamtportfolio (als Dezimalzahl, z.B. 0,15 fuer 15%)

**Wertebereich:** 1/N (perfekte Gleichverteilung, N = Anzahl Assets) bis 1,0 (alles in einem einzigen Asset)

**Zahlenbeispiel 1 -- Gleichmaessig verteilt:**
```
10 Assets mit je 10% Gewichtung:
HHI = 10 x (0,10)^2 = 10 x 0,01 = 0,10
```
Das ist gut diversifiziert.

**Zahlenbeispiel 2 -- Konzentriert:**
```
1 Asset mit 50%, 5 Assets mit je 10%:
HHI = (0,50)^2 + 5 x (0,10)^2
    = 0,25 + 5 x 0,01
    = 0,25 + 0,05
    = 0,30
```
Das zeigt hohe Konzentration -- die Haelfte des Portfolios steckt in einem einzigen Asset.

**Zahlenbeispiel 3 -- Extremfall:**
```
1 Asset mit 100%:
HHI = (1,00)^2 = 1,00
```
Maximale Konzentration -- alles auf eine Karte.

**Interpretation:**
- **< 0,1:** Gut diversifiziert (viele kleine Positionen)
- **0,1-0,2:** Moderate Konzentration
- **0,2-0,4:** Hohe Konzentration (wenige grosse Positionen)
- **> 0,4:** Sehr hohe Konzentration -- hohes Klumpenrisiko

**Wo in der App:**
- [[Risiko-Analyse|Risk Budget]] (Konzentrations-Metrik)

---

### 8. Sharpe Ratio

**Einfach erklaert:** Die Sharpe Ratio beantwortet die Frage: "Bekomme ich genug Rendite fuer das Risiko, das ich eingehe?" Stellen Sie sich zwei Portfolios vor: Beide haben 10% Rendite, aber Portfolio A schwankt kaum (ruhige Nacht), waehrend Portfolio B wild hin und her springt (schlaflose Naechte). Die Sharpe Ratio sagt Ihnen, dass Portfolio A besser ist, weil es die gleiche Rendite mit weniger Stress liefert.

**Formel:**
```
Sharpe = (Rp - Rf) / Volatilitaet_p
```

**Parameter:**
- `Rp` = Portfolio-Rendite (annualisiert, also auf ein Jahr hochgerechnet)
- `Rf` = Risikofreier Zinssatz (was Sie ohne jedes Risiko bekommen koennten, z.B. Tagesgeld oder Bundesanleihen, aktuell ca. 3-4% pro Jahr)
- `Volatilitaet_p` = Portfolio-Standardabweichung (annualisiert, wie stark das Portfolio schwankt)

**Warum "Rp minus Rf"?** Man zieht den risikofreien Zins ab, weil nur die Rendite UEBER dem risikofreien Zins eine "Belohnung" fuer das eingegangene Risiko ist. Wenn Tagesgeld 4% bringt und Ihr Portfolio 5%, dann haben Sie fuer all das Risiko nur 1% extra verdient.

**Zahlenbeispiel:**

Portfolio A:
- Rendite: 12% pro Jahr
- Volatilitaet: 15%
- Risikofreier Zins: 4%
- Sharpe = (12% - 4%) / 15% = 8% / 15% = **0,53**

Portfolio B:
- Rendite: 18% pro Jahr
- Volatilitaet: 40%
- Risikofreier Zins: 4%
- Sharpe = (18% - 4%) / 40% = 14% / 40% = **0,35**

Obwohl Portfolio B mehr Rendite hat (18% vs. 12%), ist Portfolio A risikoadjustiert BESSER (Sharpe 0,53 vs. 0,35). Portfolio B ist zu volatil fuer die Mehrrendite.

**Interpretation:**
- **> 2,0:** Ausgezeichnet (selten, eher bei Hedge Funds)
- **1,0-2,0:** Gut (starke risikoadjustierte Performance)
- **0,5-1,0:** Akzeptabel (solide, aber Verbesserungspotenzial)
- **< 0,5:** Suboptimal (das Risiko wird nicht ausreichend belohnt)
- **< 0:** Negativ (Sie verlieren Geld -- Tagesgeld waere besser gewesen)

**Wo in der App:**
- [[Position-Sizing]] (Composite Score fuer optimale Verteilung -- 30% Gewichtung)
- Konzeptionell relevant fuer die Portfolio-Performance-Bewertung

---

### 9. EUR-Konvertierung

**Einfach erklaert:** Viele Assets werden in Fremdwaehrungen gehandelt (z.B. US-Dollar fuer Apple, Britisches Pfund fuer Shell). Die App rechnet automatisch alles in Euro um, damit Sie Ihre Positionen direkt vergleichen koennen.

**Formel:**
```
Wert_in_EUR = CurrencyService.convert(Betrag, Quellwaehrung)
```

**Datenquelle:** Echtzeit-Wechselkurse von der Europaeischen Zentralbank (EZB). Die Kurse werden gecacht und regelmaessig aktualisiert.

**Zahlenbeispiel:**

Sie besitzen 10 Apple-Aktien zu je 200 USD.

- Wechselkurs: 1 EUR = 1,083 USD (also 1 USD = 0,923 EUR)
- Wert in USD: 10 x 200 = 2.000 USD
- Wert in EUR: 2.000 / 1,083 = **1.847 EUR**

**Wichtig:** Waehrungsschwankungen beeinflussen Ihre Rendite! Wenn der Dollar faellt, sinkt der EUR-Wert Ihrer US-Aktien, selbst wenn der USD-Kurs gleichgeblieben ist. Umgekehrt profitieren Sie bei einem steigenden Dollar.

**Wo in der App:**
- Preisanzeige (alle Assets werden in EUR angezeigt)
- Dividenden-Konvertierung (Dividenden in Fremdwaehrung werden in EUR umgerechnet)
- Gebuehren-Konvertierung
- Gewinn/Verlust-Berechnung (alles in EUR fuer konsistente Vergleiche)

---

### 10. Gewinn/Verlust-Berechnung

**Einfach erklaert:** Wie viel haben Sie mit einem Investment verdient oder verloren? Die App vergleicht, was Sie bezahlt haben (Einkaufswert) mit dem aktuellen Marktwert.

**Formeln:**
```
Aktueller Wert = Aktueller Kurs in EUR x Anzahl Anteile
Investierter Betrag = Durchschnittlicher Kaufpreis in EUR x Anzahl Anteile

G/V in EUR = Aktueller Wert - Investierter Betrag
G/V in % = (G/V in EUR / Investierter Betrag) x 100
```

**Zahlenbeispiel:**

Sie haben 20 Apple-Aktien zu verschiedenen Zeiten gekauft:
- Kauf 1: 10 Stueck zu 150 EUR = 1.500 EUR
- Kauf 2: 10 Stueck zu 170 EUR = 1.700 EUR
- Durchschnittlicher Kaufpreis: (1.500 + 1.700) / 20 = 160 EUR
- Investierter Betrag: 20 x 160 = 3.200 EUR

Aktueller Kurs: 185 EUR
- Aktueller Wert: 20 x 185 = 3.700 EUR
- G/V in EUR: 3.700 - 3.200 = **+500 EUR**
- G/V in %: (500 / 3.200) x 100 = **+15,6%**

**Realisiert vs. Unrealisiert:**
- **Unrealisierter G/V:** Basiert auf Ihren aktuellen Positionen (Buchgewinn/-verlust). Diesen Betrag haben Sie noch nicht "wirklich" -- er aendert sich taeglich mit dem Kurs.
- **Realisierter G/V:** Basiert auf tatsaechlich durchgefuehrten Verkaeufen. Dieses Geld ist "sicher" auf Ihrem Konto.

**Wo in der App:**
- [[Portfolio|Portfolio-Uebersicht]] (G/V EUR und G/V % Spalten)
- Asset-Details
- [[Dashboard]] (Gesamtperformance)
- [[Rebalancing-Attribution|Attribution]] (Gewinnbeitraege pro Asset/Sektor/Region)

---

### 11. Durchschnittspreis (BuyIn)

**Einfach erklaert:** Wenn Sie eine Aktie mehrfach zu verschiedenen Preisen kaufen, was ist dann Ihr "durchschnittlicher Einkaufspreis"? Der Durchschnittspreis (auch "BuyIn" genannt) beruecksichtigt sowohl die Menge als auch den Preis jeder einzelnen Transaktion.

**Formel:**
```
Durchschnittspreis = Summe(Menge_i x Preis_i) / Summe(Menge_i)
```

**Parameter:**
- `Menge_i` = Anzahl gekaufter Aktien in Transaktion i
- `Preis_i` = Preis pro Aktie in Transaktion i

**Zahlenbeispiel:**
```
Kauf 1: 10 Aktien zu 100 EUR = 1.000 EUR
Kauf 2: 20 Aktien zu 110 EUR = 2.200 EUR
Kauf 3: 15 Aktien zu  90 EUR = 1.350 EUR

Durchschnittspreis = (1.000 + 2.200 + 1.350) / (10 + 20 + 15)
                   = 4.550 / 45
                   = 101,11 EUR
```

Beachten Sie: Der Durchschnittspreis (101,11 EUR) ist NICHT einfach (100 + 110 + 90) / 3 = 100 EUR. Weil Sie mehr Stueck zum hoeheren Preis (110 EUR) gekauft haben, zieht das den Durchschnitt nach oben. Der groessere Kauf hat mehr "Gewicht".

**Gebuehren-Einfluss:** In AktienTracker werden Kaufgebuehren zum BuyIn addiert. Wenn Sie die 10 Aktien zu 100 EUR kaufen und 5 EUR Gebuehr zahlen, wird der effektive Preis: (1.000 + 5) / 10 = 100,50 EUR pro Aktie. So sehen Sie den "wahren" Einstiegspreis inklusive aller Kosten.

**Anpassung bei Verkaeufen:**
- **Average Cost Basis** (Standard in der App): Der Durchschnittspreis bleibt bei Teilverkaeufen unveraendert. Nur die Stueckzahl reduziert sich.

**Wo in der App:**
- [[Portfolio|Portfolio-Tabelle]] (BUYIN-Spalte)
- G/V-Berechnung (Grundlage fuer Gewinn/Verlust)
- Asset-Details

---

### 12. 52-Wochen-Position

**Einfach erklaert:** Wo steht der aktuelle Kurs im Vergleich zum hoechsten und niedrigsten Kurs der letzten 12 Monate? Wenn die Aktie in den letzten 52 Wochen zwischen 120 EUR (Tief) und 200 EUR (Hoch) gehandelt wurde und aktuell bei 180 EUR steht, dann ist sie naeher am Hoch -- also relativ teuer im historischen Vergleich.

**Formel:**
```
Position = (Aktueller Kurs - 52-Wochen-Tief) / (52-Wochen-Hoch - 52-Wochen-Tief)
Position in % = Position x 100
```

**Zahlenbeispiel:**
```
Aktueller Kurs: 180 EUR
52-Wochen-Tief: 120 EUR
52-Wochen-Hoch: 200 EUR

Position = (180 - 120) / (200 - 120)
         = 60 / 80
         = 0,75 = 75%
```

Die Aktie steht bei 75% ihres 52-Wochen-Bereichs -- also naeher am Hoch als am Tief.

**Interpretation:**
- **0-20%:** Nahe dem 52-Wochen-Tief. Moeglicherweise guenstig (Kaufgelegenheit?), aber auch moeglicherweise aus gutem Grund gefallen (schlechte Nachrichten).
- **40-60%:** Mittleres Niveau -- weder besonders teuer noch guenstig.
- **80-100%:** Nahe dem 52-Wochen-Hoch. Die Aktie laeuft gut, aber koennte auch "ueberkauft" sein.

**Wo in der App:**
- Portfolio-Detail-Ansicht (technische Indikatoren)
- [[Asset-Score-Ratings|Asset Score]] (wird in der Support/Resistance-Analyse beruecksichtigt)

---

### 13. Relative Staerke (Sektor)

**Einfach erklaert:** Performt ein Sektor besser oder schlechter als der Gesamtmarkt? Wenn der Technologie-Sektor um 15% gestiegen ist, waehrend der S&P 500 nur um 8% gestiegen ist, dann ist Technologie "relativ stark" -- er performt besser als der Durchschnitt.

**Formel:**
```
RS = (1 + Sektor-Rendite) / (1 + Index-Rendite)
```

**Parameter:**
- `Sektor-Rendite` = Rendite des Sektors ueber einen Zeitraum (z.B. 3 Monate)
- `Index-Rendite` = Rendite des Referenz-Index (S&P 500) ueber den gleichen Zeitraum

**Zahlenbeispiel:**
```
Technologie-Rendite (3 Monate): +15%
S&P 500-Rendite (3 Monate): +8%

RS = (1 + 0,15) / (1 + 0,08)
   = 1,15 / 1,08
   = 1,065
```

RS = 1,065 bedeutet: Technologie hat den Markt um 6,5% geschlagen.

**Interpretation:**
- **RS > 1,05:** Stark (gruen) -- der Sektor outperformt den Markt deutlich
- **RS 0,95 bis 1,05:** Neutral (gelb) -- der Sektor bewegt sich ungefaehr wie der Markt
- **RS < 0,95:** Schwach (rot) -- der Sektor hinkt dem Markt hinterher

**Wo in der App:**
- [[Risiko-Analyse|Sektor-Rotation]] (Ranking der 11 Sektoren nach relativer Staerke)

---

### 14. Dividendenrendite

**Einfach erklaert:** Wie viel "Zinsen" erhalten Sie auf Ihre Aktie? Wenn eine Aktie 150 EUR kostet und 4,50 EUR Dividende pro Jahr zahlt, erhalten Sie 3% Rendite -- aehnlich wie Zinsen auf einem Sparkonto, nur dass der "Zinssatz" hier Dividendenrendite heisst.

**Formel:**
```
Dividendenrendite = (Jaehrliche Dividende / Aktueller Kurs) x 100
```

**Zahlenbeispiel:**
```
Jaehrliche Dividende: 4,50 EUR pro Aktie
Aktueller Kurs: 150,00 EUR

Dividendenrendite = (4,50 / 150,00) x 100
                  = 3,0%
```

Fuer 100 Aktien (Wert: 15.000 EUR) erhalten Sie also 450 EUR Dividende pro Jahr.

**Achtung:** Eine hohe Dividendenrendite ist nicht immer gut! Wenn der Kurs einer Aktie um 50% gefallen ist (von 300 EUR auf 150 EUR), waehrend die Dividende gleich geblieben ist, verdoppelt sich rechnerisch die Rendite. Aber der Kursverfall koennte bedeuten, dass das Unternehmen in Schwierigkeiten ist und die Dividende bald gekuerzt wird.

**Interpretation:**
- **> 5%:** Hohe Dividendenrendite -- pruefe, ob nachhaltig (manche "Dividendenfallen" zahlen viel, kuerzen dann ploetzlich)
- **2-5%:** Moderate Dividendenrendite -- typisch fuer etablierte Unternehmen (Allianz, Deutsche Telekom, Coca-Cola)
- **< 2%:** Niedrige Dividendenrendite -- typisch fuer Wachstumsaktien, die lieber reinvestieren (Apple, Amazon, Google)
- **0%:** Keine Dividende -- das Unternehmen schuettet nicht aus (Reinvestition in Wachstum)

**Wo in der App:**
- [[Dividenden|Dividenden-Kalender]]
- [[Portfolio|Portfolio-Tabelle]] (DIV-Spalte)
- Asset-Details

---

### 15. Frequenzerkennung (Dividenden)

**Einfach erklaert:** Wie oft zahlt ein Unternehmen Dividende? Monatlich, vierteljaehrlich, halbjaehrlich oder jaehrlich? Die App analysiert die zeitlichen Abstaende zwischen vergangenen Zahlungen und erkennt automatisch das Muster.

**Formel:**
```
Durchschnittlicher Abstand = Mittelwert aller Zeitabstaende zwischen aufeinanderfolgenden Zahlungen
```

**Klassifizierung:**

| Durchschnittlicher Abstand | Erkannte Frequenz | Typische Beispiele |
|:--------------------------:|:-----------------:|-------------------|
| < 45 Tage | Monatlich | Realty Income (REIT), einige Anleihen-ETFs |
| 45-99 Tage | Vierteljaehrlich | Apple, Microsoft, Johnson & Johnson (US-Standard) |
| 100-199 Tage | Halbjaehrlich | Viele europaeische Aktien |
| 200-399 Tage | Jaehrlich | Viele deutsche Aktien (Allianz, Siemens, BMW) |
| >= 400 Tage | Unregelmaessig | Sonderdividenden, unregel. Ausschuettungen |

**Zahlenbeispiel:**

Microsoft zahlt Dividende am: 01.01.2025, 01.04.2025, 01.07.2025, 01.10.2025

Abstaende: 90 Tage, 91 Tage, 92 Tage

Durchschnitt: (90 + 91 + 92) / 3 = 91 Tage

91 Tage liegt im Bereich 45-99 --> Erkannt als: **Vierteljaehrlich**

**Wo in der App:**
- [[Dividenden|Dividenden-Kalender]] (Frequenz-Anzeige und Prognose zukuenftiger Zahlungen)

---

### 16. Portfolio-Korrelation

**Einfach erklaert:** Wie stark bewegt sich eine einzelne Aktie im Gleichtakt mit Ihrem gesamten Portfolio? Eine Aktie, die hoch korreliert mit Ihrem Portfolio ist, bringt wenig Diversifikation. Eine Aktie mit niedriger Korrelation schwaecht Risiken ab.

**Formel:**
```
Portfolio-Rendite = Summe(Gewicht_i x Rendite_i) fuer alle Assets
Korrelation = Pearson(Renditen_Asset, Renditen_Portfolio)
```

**Parameter:**
- `Gewicht_i` = Anteil des Assets i am Gesamtportfolio (z.B. Apple macht 15% aus = 0,15)
- `Rendite_i` = Taegliche Rendite des Assets i
- `Portfolio-Rendite` = Die gewichtete Summe aller Asset-Renditen an einem Tag

**Zahlenbeispiel (vereinfacht):**

Ihr Portfolio besteht aus 60% Apple und 40% Microsoft. An einem Tag:
- Apple-Rendite: +1,5%
- Microsoft-Rendite: +0,8%
- Portfolio-Rendite: 0,60 x 1,5% + 0,40 x 0,8% = 0,90% + 0,32% = **1,22%**

Wenn Sie nun ein neues Asset (z.B. Gold) hinzufuegen moechten, berechnet die App die Pearson-Korrelation zwischen den taeglichen Gold-Renditen und den taeglichen Portfolio-Renditen. Ergebnis z.B. r = 0,12 -- Gold bewegt sich fast unabhaengig von Ihrem Tech-lastigen Portfolio. Das waere ein sehr guter Diversifizierer!

**Interpretation:**
- **Hoch (> 0,7):** Das Asset bewegt sich fast identisch mit Ihrem Portfolio -- wenig Diversifikationsnutzen
- **Mittel (0,3-0,7):** Moderate Uebereinstimmung -- akzeptabler Diversifikationsnutzen
- **Niedrig (< 0,3):** Fast unabhaengig von Ihrem Portfolio -- hervorragender Diversifizierer

**Wo in der App:**
- [[Position-Sizing]] (Diversifikations-Bewertung und Warnung bei >0,7)
- [[Risiko-Analyse]]

---

### 17. Marginaler Risikobeitrag (Marginal Risk Contribution)

**Einfach erklaert:** Wie viel traegt ein einzelnes Asset zum Gesamtrisiko Ihres Portfolios bei? Ein kleiner, aber extrem volatiler Posten (z.B. eine Kryptowahreung) kann mehr zum Risiko beitragen als eine grosse, stabile Position (z.B. ein Anleihen-ETF).

**Formel:**
```
MRC_i = (Gewicht_i x Volatilitaet_i x Summe(Gewicht_j x Korrelation_ij x Volatilitaet_j)) / Portfolio-Volatilitaet
```

**Parameter:**
- `Gewicht_i` = Anteil des Assets i im Portfolio
- `Volatilitaet_i` = Annualisierte Volatilitaet des Assets i
- `Korrelation_ij` = Korrelation zwischen Asset i und Asset j
- `Portfolio-Volatilitaet` = Gesamtvolatilitaet des Portfolios

**Zahlenbeispiel (vereinfacht, 2 Assets):**

Portfolio: 70% Apple (Vol. 25%) und 30% Bitcoin (Vol. 70%). Korrelation Apple/Bitcoin = 0,30.

MRC fuer Bitcoin:
```
MRC_Bitcoin = (0,30 x 0,70 x (0,30 x 0,30 x 0,70 + 0,70 x 1,0 x 0,25)) / Portfolio-Vol
```

Obwohl Bitcoin nur 30% des Portfolios ausmacht, koennte es ueber 60% des Risikos beitragen, weil die Volatilitaet so viel hoeher ist.

**Wo in der App:**
- [[Risiko-Analyse|Risk Budget]] (Risikobeitrags-Tabelle -- zeigt fuer jedes Asset den prozentualen Beitrag zum Gesamtrisiko)

---

### 18. Optimale Gewichte: Risk Parity

**Einfach erklaert:** "Risk Parity" bedeutet: Jedes Asset soll gleich viel zum Gesamtrisiko beitragen. In der Praxis bedeutet das: Volatile Assets bekommen weniger Gewicht, stabile Assets mehr. So traegt keine einzelne Position ueberproportional zum Risiko bei.

**Ziel:**
```
Marginaler Risikobeitrag_i = Konstant fuer alle Assets
```

**Naeherungsformel:**
```
Gewicht_i ist proportional zu 1 / Volatilitaet_i
Gewicht_i (normalisiert) = (1 / Volatilitaet_i) / Summe(1 / Volatilitaet_j)
```

**Zahlenbeispiel:**
```
Apple:    Volatilitaet 25% --> 1/0,25 = 4,0
Gold-ETF: Volatilitaet 15% --> 1/0,15 = 6,67
Bitcoin:  Volatilitaet 70% --> 1/0,70 = 1,43
Summe: 4,0 + 6,67 + 1,43 = 12,1

Optimale Gewichte:
Apple:    4,0  / 12,1 = 33,1%
Gold-ETF: 6,67 / 12,1 = 55,1%
Bitcoin:  1,43 / 12,1 = 11,8%
```

Bitcoin bekommt nur 11,8% Gewicht (obwohl der "Bauchgefuehl"-Investor vielleicht 30% geben wuerde), weil es so viel volatiler ist. Der ruhige Gold-ETF bekommt die groesste Gewichtung.

**Wo in der App:**
- [[Risiko-Analyse|Risk Budget]] (Risk-Parity-Methode -- zeigt optimale Gewichtung in der Delta-Spalte)

---

### 19. Optimale Gewichte: Inverse Volatilitaet

**Einfach erklaert:** Sehr aehnlich wie Risk Parity -- weniger volatile Assets bekommen mehr Gewicht. Der Unterschied ist subtil und liegt in der mathematischen Herleitung, aber in der Praxis sind die Ergebnisse oft fast identisch.

**Formel:**
```
Gewicht_i = (1 / Volatilitaet_i) / Summe(1 / Volatilitaet_j)
```

**Zahlenbeispiel:**
```
Asset A: Volatilitaet = 20% --> 1/0,20 = 5,0
Asset B: Volatilitaet = 40% --> 1/0,40 = 2,5
Summe: 5,0 + 2,5 = 7,5

Optimales Gewicht A: 5,0 / 7,5 = 66,7%
Optimales Gewicht B: 2,5 / 7,5 = 33,3%
```

Asset A (halb so volatil wie B) bekommt doppelt so viel Gewicht. Die Logik: Bei gleicher Gewichtung wuerde Asset B das Portfolio-Risiko dominieren. Durch die umgekehrt proportionale Gewichtung wird das ausgeglichen.

**Wo in der App:**
- [[Risiko-Analyse|Risk Budget]] (Inverse-Volatility-Methode)

---

### 20. Diversifikationsverhaeltnis (Max Diversification)

**Einfach erklaert:** Das Diversifikationsverhaeltnis misst, wie viel "Diversifikationsbonus" Ihr Portfolio hat. Wenn Assets nicht perfekt korreliert sind, ist das Gesamtrisiko des Portfolios KLEINER als der Durchschnitt der Einzelrisiken -- das ist der mathematische Kern der Diversifikation. Diese Formel quantifiziert diesen Bonus.

**Formel:**
```
DR = Summe(Gewicht_i x Volatilitaet_i) / Portfolio-Volatilitaet
```

**Parameter:**
- Zaehler: Gewichteter Durchschnitt der Einzelvolatilitaeten (was das Risiko waere, wenn alles perfekt korreliert waere)
- Nenner: Tatsaechliche Portfolio-Volatilitaet (die dank Diversifikation kleiner ist)

**Zahlenbeispiel:**
```
Apple (50%):    Volatilitaet 25%
Gold-ETF (50%): Volatilitaet 15%
Korrelation: 0,05 (fast unkorreliert)

Gewichteter Durchschnitt: 0,50 x 25% + 0,50 x 15% = 20%

Portfolio-Volatilitaet (beruecksichtigt Korrelation):
= Wurzel(0,50^2 x 0,25^2 + 0,50^2 x 0,15^2 + 2 x 0,50 x 0,50 x 0,25 x 0,15 x 0,05)
= Wurzel(0,015625 + 0,005625 + 0,000938)
= Wurzel(0,022188)
= 14,9%

DR = 20% / 14,9% = 1,34
```

Ein DR von 1,34 bedeutet: Dank Diversifikation ist Ihr tatsaechliches Risiko (14,9%) deutlich niedriger als es ohne Diversifikation waere (20%). Der Bonus betraegt 34%.

**Interpretation:**
- **DR = 1,0:** Keine Diversifikation (alle Assets perfekt korreliert -- kein Bonus)
- **DR > 1,0:** Diversifikationseffekt vorhanden (je hoeher, desto besser)
- **DR nahe N:** Nahe der perfekten Diversifikation (N = Anzahl Assets -- theoretisches Maximum)

**Ziel der Max-Diversification-Methode:** Die Gewichte so optimieren, dass DR maximiert wird -- also den groesst moeglichen Diversifikationsbonus herausholen.

**Wo in der App:**
- [[Risiko-Analyse|Risk Budget]] (Max-Diversification-Methode)

---

## English

### Foreword for Beginners

Do not worry -- you never need to calculate these formulas yourself. AktienTracker handles all calculations automatically in the background. This page is for users who want to understand WHAT the app calculates and WHY. For each formula you will find the mathematical notation, a plain-language explanation, a worked numerical example, and where the result appears in the app.

---

### 1. Pearson Correlation

**Plain English:** Measures how strongly two securities move together. Think of two children on a seesaw: when one goes up and the other goes down, that is negative correlation (-1). When both always go up together, that is positive correlation (+1). When their movements are unrelated, the correlation is near 0.

**Formula:**
```
r = Sum[(xi - mean_x)(yi - mean_y)] / sqrt[Sum(xi - mean_x)^2 x Sum(yi - mean_y)^2]
```

**Parameters:**
- `xi`, `yi` = Daily returns of assets x and y (percentage changes from day to day, not raw prices)
- `mean_x`, `mean_y` = Average daily returns
- Minimum 20 shared data points required (fewer would be statistically unreliable)

**Range:** -1 (perfectly negatively correlated) to +1 (perfectly positively correlated)

**Interpretation:**
- **r > 0.7:** Strong positive correlation -- assets nearly always move together. WARNING: cluster risk!
- **r 0.3 to 0.7:** Moderate positive correlation -- often move together, but not always
- **r -0.3 to 0.3:** Weak or no correlation -- assets move independently. IDEAL for diversification.
- **r -0.7 to -0.3:** Moderate negative correlation -- good hedging effect
- **r < -0.7:** Strong negative correlation -- assets nearly always move in opposite directions

**Example:** If Apple and Microsoft both rise on Monday, both fall on Tuesday, and both rise on Wednesday, their correlation is very high (around 0.95). This means owning both provides little diversification since both react similarly to market events.

**Why daily returns, not raw prices?** Two stocks could both be trending upward over years (rising raw prices) but rise and fall on different days (low return correlation). Returns reveal the actual day-to-day relationship.

**Used in:** [[Korrelation|Correlation Analysis]] (matrix), Portfolio Correlation, Diversification Score, Historical Correlation (rolling window)

---

### 2. Kelly Criterion

**Plain English:** Imagine a coin-flip game where the coin lands on heads 60% of the time (you win) and tails 40% (you lose). When you win, you get double your bet; when you lose, you lose your bet. How much of your money should you wager per round? Too little and you barely earn. Too much and a losing streak ruins you. The Kelly formula calculates the mathematically optimal bet size.

**Formula:**
```
f* = (p x (b + 1) - 1) / b
```

**Parameters:**
- `p` = Win rate (profitable trades / total trades). Example: 62% of your past trades were profitable, so p = 0.62.
- `b` = Payoff ratio (average win / average loss). Example: wins average 180 EUR and losses average 100 EUR, so b = 1.8.
- `f*` = Optimal fraction of portfolio for this trade.

**Risk Profile Adjustment:**

The pure Kelly formula is often too aggressive in practice. If your estimates of p and b are even slightly wrong, you can lose heavily. The app therefore reduces the Kelly size:

- **Conservative:** `f_adjusted = f* x 0.25` (one quarter of full Kelly)
- **Moderate:** `f_adjusted = f* x 0.50` (half Kelly -- default)
- **Aggressive:** `f_adjusted = f* x 0.75` (three quarters)

**Position Size Calculation:**
```
Shares = (Portfolio Value x f_adjusted) / Share Price
```

**Example:** Maria has a 50,000 EUR portfolio. Her trade history shows 62% win rate (p = 0.62) and 1.8x payoff ratio (b = 1.8). She wants to buy Apple shares at 185 EUR using the Moderate profile.

Step 1 -- Calculate Kelly fraction:
```
f* = (0.62 x (1.8 + 1) - 1) / 1.8 = (0.62 x 2.8 - 1) / 1.8 = 0.736 / 1.8 = 0.409 (40.9%)
```

Step 2 -- Apply risk profile (Moderate = 50%):
```
f_adjusted = 0.409 x 0.50 = 0.204 (20.4%)
```

Step 3 -- Calculate shares:
```
Shares = (50,000 x 0.204) / 185 = 10,200 / 185 = 55 shares
```

Kelly alone would suggest 55 shares. But this is only ONE of three methods -- the final recommendation is the minimum of all three.

**Fallback:** If you have fewer than 5 trades in your history, the app uses conservative market averages: p = 0.55, b = 1.5.

**Used in:** [[Position-Sizing]] (Kelly method), [[Risiko-Analyse|Backtest]] strategy

---

### 3. Volatility (Annualized)

**Plain English:** Volatility measures how much a stock price swings from day to day. A stock bouncing between +3% and -3% daily is far more volatile than one moving only +/- 0.5%. High volatility means more opportunity (big gains possible) but also more risk (big losses possible). The daily swing is scaled up to a yearly figure so you can compare different stocks.

**Formula (3 steps):**
```
Step 1: Daily Return = (Price_today - Price_yesterday) / Price_yesterday
Step 2: Daily Volatility = Standard Deviation of all daily returns
Step 3: Annual Volatility = Daily Volatility x sqrt(252)
```

**Parameters:**
- `Price_today` and `Price_yesterday` = Closing prices on consecutive days
- `Standard Deviation` = Statistical measure of how far values spread from the average
- `252` = Approximate number of trading days per year (weekends and holidays excluded)
- `sqrt(252)` = approximately 15.87 -- the conversion factor from daily to annual

**Data Source:** 3 months (approximately 63 trading days) of historical data.

**Clamping:** The app limits volatility to the 5%-80% range. Values below 5% (unrealistically stable) or above 80% (extremely volatile penny stocks) are clipped to ensure sensible position sizes.

**Example:** If Apple's daily standard deviation is 1.14%, then annual volatility = 1.14% x 15.87 = approximately 18.1%. This is normal for a large-cap stock.

**Interpretation:**
- **< 15%:** Low volatility (stable, typical for large utilities or consumer staples)
- **15-30%:** Moderate volatility (normal for most stocks)
- **30-50%:** High volatility (typical for smaller or speculative stocks)
- **> 50%:** Very high volatility (crypto, biotech startups, penny stocks)

**Used in:** [[Position-Sizing|Volatility-based position sizing]], [[Risiko-Analyse|Risk Budget]] (Inverse Volatility), [[Asset-Score-Ratings|Asset Score]] (risk category), [[Risiko-Analyse|Monte Carlo Simulation]]

---

### 4. Value at Risk (VaR)

**Plain English:** VaR answers the question: "What is the worst loss I should expect with a certain probability?" Banks and fund managers worldwide use VaR as THE standard for risk measurement. "VaR 95% = -18%" means: "In 95 out of 100 possible future scenarios, my portfolio will not lose more than 18%."

**Formula:**
```
VaR_95 = 95th percentile of all maximum drawdowns
Max Drawdown = max((peak - trough) / peak) per simulated path
```

**Example:** The Monte Carlo simulation generates 1,000 possible future scenarios. In each, the largest peak-to-trough loss is measured. Sorting all 1,000 drawdowns and finding the value where 95% of scenarios were better: if VaR 95% = -18%, then for a 50,000 EUR portfolio, the maximum expected loss is 9,000 EUR (in 95% of cases).

**Risk Assessment:**
- VaR 95% better than -15%: Low risk
- VaR 95% between -15% and -30%: Medium risk
- VaR 95% worse than -30%: High risk

**Used in:** [[Risiko-Analyse|Monte Carlo Simulation]] (primary risk metric)

---

### 5. Box-Muller Transform

**Plain English:** Computers can easily generate "uniformly distributed" random numbers (every number between 0 and 1 is equally likely, like a perfect die). But stock returns are not uniformly distributed -- they roughly follow a "normal distribution" (bell curve): small changes are common, large changes are rare. The Box-Muller formula converts uniform random numbers into normally distributed ones.

**Formula:**
```
z1 = sqrt(-2 x ln(u1)) x cos(2 x Pi x u2)
z2 = sqrt(-2 x ln(u1)) x sin(2 x Pi x u2)
```

**Parameters:**
- `u1`, `u2` = Uniformly distributed random numbers in [0, 1]
- `z1`, `z2` = Standard normal distributed random numbers (mean 0, standard deviation 1)

**Scaling for Asset Returns:**
```
Simulated Return = Expected Return + (z x Volatility x sqrt(Time Horizon / 252))
```

**Example:** For Apple with 25% volatility over a 1-month horizon (21 trading days), a random z = -0.738 yields a simulated monthly return of -0.738 x 0.25 x sqrt(21/252) = -5.3%. In this scenario, Apple would fall 5.3% in one month.

**Used in:** [[Risiko-Analyse|Monte Carlo Simulation]] (generates the 1,000 random return paths)

---

### 6. Diversification Score

**Plain English:** A simple number from 0 to 100 that tells you how well diversified your portfolio is. 100 = perfectly diversified (your assets move completely independently). 0 = not diversified at all (everything moves identically).

**Formula:**
```
Score = (1 - Average Correlation) x 100
Average Correlation = Mean of all pairwise Pearson correlations
```

**Example:** With 3 assets -- Apple, Microsoft, and a Gold ETF -- and pairwise correlations of 0.82 (AAPL/MSFT), 0.05 (AAPL/Gold), 0.10 (MSFT/Gold), the average correlation = (0.82 + 0.05 + 0.10) / 3 = 0.323. Score = (1 - 0.323) x 100 = **67.7 points**. Without Gold (only Apple and Microsoft), the score drops to (1 - 0.82) x 100 = 18 points.

**Interpretation:**
- **> 70:** Excellent diversification
- **50-70:** Good diversification
- **30-50:** Moderate diversification
- **< 30:** Weak diversification (cluster risk)

**Used in:** [[Risiko-Analyse|Risk Analysis]] (correlation score card), portfolio quality assessment

---

### 7. Herfindahl-Hirschman Index (HHI)

**Plain English:** Measures how concentrated your portfolio is -- whether your money is spread evenly or dominated by a few large positions. Think of a pie: evenly cut into 10 slices (HHI = 0.1) versus one slice being half the pie (HHI = 0.3).

**Formula:**
```
HHI = Sum(weight_i squared)
```

**Examples:**
- 10 assets at 10% each: HHI = 10 x (0.10)^2 = 0.10 (well diversified)
- 1 asset at 50%, 5 at 10%: HHI = (0.50)^2 + 5 x (0.10)^2 = 0.25 + 0.05 = 0.30 (high concentration)
- 1 asset at 100%: HHI = 1.0 (maximum concentration)

**Interpretation:**
- **< 0.1:** Well diversified
- **0.1-0.2:** Moderate concentration
- **0.2-0.4:** High concentration
- **> 0.4:** Very high concentration (cluster risk)

**Used in:** [[Risiko-Analyse|Risk Budget]] (concentration metric)

---

### 8. Sharpe Ratio

**Plain English:** Answers the question: "Am I getting enough return for the risk I am taking?" Imagine two portfolios: both return 10%, but Portfolio A barely moves (peaceful nights) while Portfolio B swings wildly (sleepless nights). The Sharpe Ratio tells you Portfolio A is better because it delivers the same return with less stress.

**Formula:**
```
Sharpe = (Rp - Rf) / sigma_p
```

**Parameters:**
- `Rp` = Portfolio return (annualized)
- `Rf` = Risk-free rate (what you could earn with zero risk, e.g., government bonds, currently about 3-4% per year)
- `sigma_p` = Portfolio standard deviation (annualized)

**Why subtract Rf?** Only the return ABOVE the risk-free rate is a "reward" for taking risk. If a savings account pays 4% and your portfolio returns 5%, you earned only 1% extra for all that risk.

**Example:**
- Portfolio A: Return 12%, Volatility 15%, Risk-free 4% --> Sharpe = (12-4)/15 = 0.53
- Portfolio B: Return 18%, Volatility 40%, Risk-free 4% --> Sharpe = (18-4)/40 = 0.35

Despite higher raw returns, Portfolio B has worse risk-adjusted performance.

**Interpretation:**
- **> 2.0:** Excellent (rare, typical of hedge funds)
- **1.0-2.0:** Good
- **0.5-1.0:** Acceptable
- **< 0.5:** Suboptimal
- **< 0:** Negative (you lost money -- savings account would have been better)

**Used in:** [[Position-Sizing]] (composite score for optimal distribution -- 30% weight)

---

### 9. EUR Conversion

**Plain English:** Many assets trade in foreign currencies (USD for Apple, GBP for Shell). The app automatically converts everything to EUR so you can directly compare your positions.

**Formula:**
```
Value_in_EUR = CurrencyService.convert(amount, from: currency)
```

**Data Source:** Real-time exchange rates from the European Central Bank (ECB), cached and periodically updated.

**Example:** 10 Apple shares at 200 USD each. Exchange rate: 1 EUR = 1.083 USD. Value = 2,000 / 1.083 = 1,847 EUR.

**Important:** Currency fluctuations affect your returns. If the dollar weakens, the EUR value of your US stocks falls even if the USD price is unchanged.

**Used in:** Price display, [[Dividenden|dividend]] conversion, fee conversion, profit/loss calculation

---

### 10. Profit/Loss Calculation

**Plain English:** How much have you earned or lost on an investment? The app compares what you paid (investment cost) with the current market value.

**Formulas:**
```
Current Value = Current Price in EUR x Number of Shares
Investment = Average Purchase Price in EUR x Number of Shares

P&L in EUR = Current Value - Investment
P&L in % = (P&L in EUR / Investment) x 100
```

**Example:** You bought 20 Apple shares (10 at 150 EUR = 1,500 EUR, 10 at 170 EUR = 1,700 EUR). Average price: 3,200 / 20 = 160 EUR. Current price: 185 EUR. Current value: 3,700 EUR. P&L: +500 EUR (+15.6%).

**Realized vs. Unrealized:**
- **Unrealized P&L:** Based on current holdings -- a "paper" gain/loss that changes daily
- **Realized P&L:** Based on completed sales -- money actually in your account

**Used in:** [[Portfolio]] overview (P&L columns), asset details, [[Dashboard]], [[Rebalancing-Attribution|attribution]]

---

### 11. Average Price (BuyIn)

**Plain English:** When you buy a stock multiple times at different prices, what is your "average purchase price"? The BuyIn accounts for both the quantity and price of each individual transaction.

**Formula:**
```
Average Price = Sum(Quantity_i x Price_i) / Sum(Quantity_i)
```

**Example:**
```
Purchase 1: 10 shares at 100 EUR = 1,000 EUR
Purchase 2: 20 shares at 110 EUR = 2,200 EUR
Purchase 3: 15 shares at  90 EUR = 1,350 EUR

Average = (1,000 + 2,200 + 1,350) / (10 + 20 + 15) = 4,550 / 45 = 101.11 EUR
```

Note: This is NOT simply (100 + 110 + 90) / 3 = 100. Because you bought more shares at the higher price (110 EUR), that purchase carries more "weight" in the average.

**Fee Impact:** In AktienTracker, buy fees are added to the BuyIn. If you buy 10 shares at 100 EUR with a 5 EUR fee, the effective price becomes (1,000 + 5) / 10 = 100.50 EUR per share.

**Used in:** [[Portfolio|Portfolio table]] (BUYIN column), P&L calculation, asset details

---

### 12. 52-Week Position

**Plain English:** Where does the current price stand compared to its highest and lowest price in the past 12 months? If the stock traded between 120 EUR (low) and 200 EUR (high) over the past 52 weeks and currently sits at 180 EUR, it is closer to the high -- relatively expensive in historical terms.

**Formula:**
```
Position = (Current Price - 52-Week Low) / (52-Week High - 52-Week Low)
Position % = Position x 100
```

**Example:** Current 180 EUR, Low 120 EUR, High 200 EUR: Position = (180-120)/(200-120) = 60/80 = 75%. The stock is at 75% of its 52-week range.

**Interpretation:**
- **0-20%:** Near the 52-week low (potentially cheap, but possibly falling for good reason)
- **40-60%:** Mid-level
- **80-100%:** Near the 52-week high (performing well, but could be "overbought")

**Used in:** Asset details (technical indicators), [[Asset-Score-Ratings|Asset Score]] (support/resistance)

---

### 13. Relative Strength (Sector)

**Plain English:** Is a sector performing better or worse than the overall market? If technology rose 15% while the S&P 500 rose only 8%, technology is "relatively strong" -- it outperforms the average.

**Formula:**
```
RS = (1 + Sector Return) / (1 + Index Return)
```

**Example:** Technology return +15%, S&P 500 return +8%: RS = 1.15/1.08 = 1.065. Technology beat the market by 6.5%.

**Interpretation:**
- **RS > 1.05:** Strong (green) -- sector clearly outperforms
- **RS 0.95 to 1.05:** Neutral (yellow) -- moves roughly with the market
- **RS < 0.95:** Weak (red) -- sector lags behind the market

**Used in:** [[Risiko-Analyse|Sector Rotation]] (ranking the 11 sectors by relative strength)

---

### 14. Dividend Yield

**Plain English:** How much "interest" do you earn on your stock? If a stock costs 150 EUR and pays 4.50 EUR in dividends per year, you receive a 3% yield -- similar to interest on a savings account, except here it is called dividend yield.

**Formula:**
```
Yield = (Annual Dividend / Current Price) x 100
```

**Example:** Annual dividend 4.50 EUR, current price 150 EUR: Yield = (4.50/150) x 100 = 3.0%. For 100 shares (worth 15,000 EUR), you receive 450 EUR per year.

**Caution:** A high dividend yield is not always good. If a stock price has fallen 50%, the calculated yield doubles -- but the price drop may signal that the company is in trouble and could cut the dividend.

**Interpretation:**
- **> 5%:** High yield (check sustainability)
- **2-5%:** Moderate yield (typical for established companies)
- **< 2%:** Low yield (typical for growth stocks that reinvest profits)
- **0%:** No dividend

**Used in:** [[Dividenden|Dividend calendar]], [[Portfolio|portfolio table]] (DIV column), asset details

---

### 15. Frequency Detection (Dividends)

**Plain English:** How often does a company pay dividends? Monthly, quarterly, semi-annually, or annually? The app analyzes the time intervals between past payments and automatically detects the pattern.

**Formula:**
```
Average Interval = Mean of all time gaps between consecutive payments
```

**Classification:**

| Average Interval | Detected Frequency | Typical Examples |
|:----------------:|:------------------:|-----------------|
| < 45 days | Monthly | Realty Income (REIT), some bond ETFs |
| 45-99 days | Quarterly | Apple, Microsoft, Johnson & Johnson (US standard) |
| 100-199 days | Semi-annual | Many European stocks |
| 200-399 days | Annual | Many German stocks (Allianz, Siemens, BMW) |
| >= 400 days | Irregular | Special dividends |

**Example:** Microsoft pays on Jan 1, Apr 1, Jul 1, Oct 1. Intervals: 90, 91, 92 days. Average: 91 days. 91 falls in the 45-99 range --> Detected as **Quarterly**.

**Used in:** [[Dividenden|Dividend calendar]] (frequency display and future payment forecast)

---

### 16. Portfolio Correlation

**Plain English:** How strongly does a single stock move in lockstep with your entire portfolio? A stock highly correlated with your portfolio adds little diversification. A stock with low correlation dampens risks.

**Formula:**
```
Portfolio Return = Sum(Weight_i x Return_i) for all assets
Correlation = Pearson(Asset Returns, Portfolio Returns)
```

**Example:** Your portfolio is 60% Apple and 40% Microsoft. On a given day, Apple returns +1.5% and Microsoft +0.8%. Portfolio return = 0.60 x 1.5% + 0.40 x 0.8% = 1.22%. If you then calculate the Pearson correlation between Gold's daily returns and these portfolio returns and get r = 0.12, Gold moves almost independently from your tech-heavy portfolio -- an excellent diversifier.

**Interpretation:**
- **High (> 0.7):** Asset moves nearly identically with your portfolio -- little diversification benefit
- **Medium (0.3-0.7):** Moderate alignment -- acceptable diversification
- **Low (< 0.3):** Nearly independent -- outstanding diversifier

**Used in:** [[Position-Sizing]] (diversification assessment, warning at >0.7), [[Risiko-Analyse|Risk Analysis]]

---

### 17. Marginal Risk Contribution

**Plain English:** How much does a single asset contribute to your portfolio's total risk? A small but extremely volatile position (e.g., cryptocurrency) can contribute more risk than a large, stable position (e.g., bond ETF).

**Formula:**
```
MRC_i = (w_i x sigma_i x Sum(w_j x rho_ij x sigma_j)) / sigma_p
```

**Parameters:**
- `w_i` = Weight of asset i
- `sigma_i` = Volatility of asset i
- `rho_ij` = Correlation between assets i and j
- `sigma_p` = Portfolio volatility

**Example:** Portfolio: 70% Apple (vol 25%) and 30% Bitcoin (vol 70%). Despite making up only 30% of the portfolio, Bitcoin could contribute over 60% of total risk because its volatility is so much higher.

**Used in:** [[Risiko-Analyse|Risk Budget]] (risk contribution table)

---

### 18. Optimal Weights: Risk Parity

**Plain English:** "Risk Parity" means each asset should contribute equally to total risk. In practice: volatile assets get less weight, stable assets get more. No single position dominates the risk.

**Goal:**
```
Marginal Risk Contribution_i = Constant for all assets
```

**Approximation:**
```
w_i proportional to 1 / sigma_i
w_i (normalized) = (1 / sigma_i) / Sum(1 / sigma_j)
```

**Example:** Apple (vol 25%), Gold ETF (vol 15%), Bitcoin (vol 70%): Optimal weights are Apple 33.1%, Gold ETF 55.1%, Bitcoin 11.8%. Bitcoin gets only 11.8% because it is so much more volatile. The calm Gold ETF gets the largest allocation.

**Used in:** [[Risiko-Analyse|Risk Budget]] (Risk Parity method)

---

### 19. Optimal Weights: Inverse Volatility

**Plain English:** Very similar to Risk Parity -- less volatile assets get more weight. The difference is subtle and lies in the mathematical derivation, but results are often nearly identical in practice.

**Formula:**
```
w_i = (1 / sigma_i) / Sum(1 / sigma_j)
```

**Example:** Asset A (vol 20%) gets weight 66.7%, Asset B (vol 40%) gets weight 33.3%. Asset A is half as volatile, so it gets double the weight.

**Used in:** [[Risiko-Analyse|Risk Budget]] (Inverse Volatility method)

---

### 20. Diversification Ratio (Max Diversification)

**Plain English:** Measures how much "diversification bonus" your portfolio enjoys. When assets are not perfectly correlated, the total portfolio risk is SMALLER than the average of individual risks -- this is the mathematical core of diversification. This formula quantifies that bonus.

**Formula:**
```
DR = Sum(w_i x sigma_i) / sigma_p
```

**Parameters:**
- Numerator: Weighted average of individual volatilities (what risk would be if everything were perfectly correlated)
- Denominator: Actual portfolio volatility (which is smaller thanks to diversification)

**Example:** 50% Apple (vol 25%) and 50% Gold ETF (vol 15%), correlation 0.05. Weighted average volatility = 20%. Actual portfolio volatility (accounting for low correlation) = 14.9%. DR = 20% / 14.9% = 1.34. The diversification bonus is 34% -- your actual risk is 34% lower than it would be without diversification.

**Interpretation:**
- **DR = 1.0:** No diversification (all assets perfectly correlated)
- **DR > 1.0:** Diversification effect present (higher is better)
- **DR approaching N:** Near-perfect diversification (N = number of assets, theoretical maximum)

**Goal of Max Diversification method:** Optimize weights to maximize DR -- extract the largest possible diversification bonus.

**Used in:** [[Risiko-Analyse|Risk Budget]] (Max Diversification method)

---

*Alle Formeln werden von AktienTracker automatisch berechnet. Diese Seite dient als Referenz fuer interessierte Nutzer.*

*All formulas are calculated automatically by AktienTracker. This page serves as a reference for interested users.*
