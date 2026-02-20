# Hintergrund-Dienst & Menüleisten-App

## Deutsch

AktienTracker läuft als **Menüleisten-App** im Hintergrund und führt automatisch wichtige Aufgaben aus, ohne dass Sie die App offen haben müssen. Der Hintergrund-Dienst aktualisiert Marktdaten, wertet Alerts aus und führt sogar automatische Planspiel-Züge durch.

### Menüleisten-App (NSStatusItem)

In der macOS-Menüleiste (oben rechts) sehen Sie ein kleines Chart-Icon. Darüber steuern Sie die App:

**Was zeigt das Icon?**
- **Chart-Symbol** (`chart.line.uptrend.xyaxis`) — zeigt, dass die App läuft
- **Menü-Klick** öffnet:
  - **Tagesperformance** — Wie viel hat Ihr Portfolio heute gewonnen/verloren?
  - **Letzter Hintergrund-Lauf** — Wann wurde der Hintergrund-Dienst zuletzt ausgeführt?
  - **"Beenden"** — Beendet die App komplett

**Wichtig:** Wenn Sie `Cmd+Q` drücken, wird das Hauptfenster nur versteckt, die App läuft weiter im Hintergrund. Um die App wirklich zu beenden, klicken Sie auf "Beenden" im Menüleisten-Menü.

**Warum ist das nützlich?** Sie können die App schließen und trotzdem werden Ihre Marktdaten aktualisiert, Alerts überprüft und Planspiel-Züge ausgeführt — alles automatisch.

---

### BackgroundSchedulerService — Der zentrale Planer

Der **BackgroundSchedulerService** ist das Herzstück des Hintergrund-Dienstes. Er koordiniert alle automatischen Aufgaben.

**Wie funktioniert er?**

| Feature | Beschreibung |
|---------|--------------|
| **60-Sekunden-Timer** | Jede Minute prüft der Dienst, ob eine konfigurierte Zeit erreicht ist (Vergleich HH:mm) |
| **5 Wake-Zeiten** | Sie können bis zu 5 Zeiten festlegen, zu denen Ihr Mac automatisch aufwacht und Aufgaben ausführt |
| **Handelstage-Check** | Aufgaben werden nur an Handelstagen ausgeführt (Wochenenden + deutsche Börsenfeiertage werden übersprungen) |
| **Doppel-Ausführung verhindern** | Jeder Slot wird max. 1x pro Tag ausgeführt (`executedSlotsToday`) |
| **Session-Kompatibilität** | Vor jeder Task-Ausführung wird `recordUserActivity()` aufgerufen, sodass der Session-Timeout zurückgesetzt wird. Während der Ausführung (`isRunning`) wird der Session-Timeout pausiert — keine Race Condition möglich. |

**Beispiel:** Sie setzen eine Wake-Zeit auf 09:00 Uhr. Jeden Werktag wacht Ihr Mac um 09:00 auf (falls er schläft) und führt die konfigurierten Aufgaben aus. Am Wochenende und an Feiertagen passiert nichts.

**Wichtig:** Auch wenn der [[Login-Authentifizierung|Session-Timeout]] abgelaufen ist, laufen Background-Tasks weiter. Die Session-Sperre sperrt nur die UI — der Firebase-Token bleibt aktiv für alle Hintergrund-Aufgaben.

---

### 5 Hintergrund-Aufgaben (sequentiell)

Wenn eine konfigurierte Zeit erreicht wird, führt der Dienst diese Aufgaben **nacheinander** (sequentiell) aus:

| Nr. | Aufgabe | Was passiert? | Service |
|-----|---------|---------------|---------|
| **1** | **Marktdaten-Update** | Aktualisiert alle Kurse, Dividenden, Fundamentaldaten | `MarketDataUpdateService.forceUpdateAll()` |
| **2** | **Rebalancing-Alert-Auswertung** | Prüft alle [[Rebalancing-Attribution\|Rebalancing-Alerts]] und sendet Benachrichtigungen | `AlertService.evaluateAllocationAlerts()` |
| **3** | **Risiko-Snapshot** | Speichert einen Snapshot Ihrer aktuellen Risiko-Allokation | `RiskSnapshotService.saveBackgroundSnapshot()` |
| **4** | **Planspiel-Performance-Snapshot** | Speichert die Performance der virtuellen [[Planspiel\|Planspiel]]-Portfolios | `PlanspielService.savePerformanceSnapshot()` |
| **5** | **Planspiel Auto-Play** | Führt automatische KI-Züge aus (wenn aktiviert) | `PlanspielAutoPlayService.executeAutoMoves()` |

**Warum sequentiell?** Jede Aufgabe baut auf der vorherigen auf. Zum Beispiel brauchen die Alerts aktuelle Marktdaten, also wird erst das Update durchgeführt.

---

### Planspiel Auto-Play — Automatische KI-Züge

Das [[Planspiel]] hat ein **3-Züge-pro-Tag-Limit**. Der Auto-Play-Dienst kann diese Züge automatisch für Sie ausführen.

**Wie funktioniert Auto-Play?**

1. **3 Auto-Play-Zeiten** — Sie konfigurieren bis zu 3 Zeiten (z.B. 09:00, 12:00, 18:00)
2. **Modi separat aktivierbar** — KI-Modus und Gewinn-Modus können einzeln aktiviert werden
3. **Ablauf:**
   - Portfolio laden (aktueller Stand des virtuellen Portfolios)
   - KI-Vorschlag generieren (Opus 4.6 analysiert und schlägt Trades vor)
   - Alle Trades automatisch selektieren
   - Trades ausführen (mit `.automatic` Flag statt `.manual`)
4. **60-Sekunden-Countdown-Overlay** — Wenn Sie die App gerade offen haben, erscheint oben rechts ein Banner mit:
   - **Countdown** — 60 Sekunden bis zur Ausführung
   - **"Überspringen"-Button** — Bricht den Auto-Zug ab
   - **"Jetzt ausführen"-Button** — Führt sofort aus ohne Countdown
   - **Automatische Ausführung** — Bei 0 Sekunden wird ausgeführt, wenn Sie nicht eingreifen

**Beispiel:** Sie aktivieren KI-Modus Auto-Play für 09:00, 13:00 und 18:00 Uhr. Jeden Handelstag führt die KI zu diesen Zeiten einen Zug aus — Sie müssen nichts tun. Wenn Sie gerade am Mac sind, können Sie im Countdown eingreifen.

---

### TradingDayChecker — Handelstage erkennen

Der **TradingDayChecker** entscheidet, ob heute ein Handelstag ist und ob die Märkte gerade offen sind.

**Zwei wichtige Funktionen:**

| Funktion | Was prüft sie? | Beispiel |
|----------|----------------|----------|
| `isTradingDay()` | Ist heute ein Werktag (Mo-Fr) OHNE deutsche Börsenfeiertage? | Montag 09:00 → ✅ Ja; Samstag → ❌ Nein; Karfreitag → ❌ Nein |
| `isMarketOpen()` | Sind die Märkte **jetzt** offen (08:00–22:30 CET)? | Dienstag 10:00 → ✅ Ja; Dienstag 23:00 → ❌ Nein |

**Deutsche Börsenfeiertage:**
- Neujahr (1. Januar)
- Karfreitag (berechnet mit Oster-Algorithmus)
- Ostermontag (berechnet mit Oster-Algorithmus)
- Tag der Arbeit (1. Mai)
- 1. Weihnachtstag (25. Dezember)
- 2. Weihnachtstag (26. Dezember)

**Warum ist das wichtig?** An Wochenenden und Feiertagen ändern sich die Kurse nicht. Der Dienst spart Energie und API-Anfragen, indem er an diesen Tagen nichts tut.

---

### Preis-Frische-Policy — Wie aktuell sind die Kurse?

Die **Preis-Frische-Policy** bestimmt, wie oft Kurse aktualisiert werden.

**Regeln:**

| Situation | Verhalten | Cache-Dauer |
|-----------|-----------|-------------|
| **Während Handelszeiten** (Mo-Fr 08:00–22:30) | Automatischer Refresh-Timer | Max. 60 Sekunden Staleness |
| **Außerhalb Handelszeiten** (Abends, Nacht, Wochenende) | Keine Auto-Updates | Letzte bekannte Werte |

**Beispiel:** Es ist Dienstag, 14:30 Uhr (Handelszeit). Der Kurs wurde vor 45 Sekunden geladen. Beim Öffnen einer Asset-Detailseite wird der Kurs noch aus dem Cache genommen (< 60s). Nach 70 Sekunden wird automatisch ein neuer Kurs geholt.

**Am Samstag um 14:00 Uhr:** Die Kurse vom Freitag-Abend werden angezeigt. Kein Update, da kein Handel stattfindet.

**Warum diese Policy?** Spart API-Anfragen (Rate Limits!) und zeigt trotzdem fast echtzeitnahe Kurse während der Handelszeiten.

---

### Einstellungen (BackgroundSettingsCard)

In den [[Einstellungen]] finden Sie die **Hintergrund-Einstellungen-Karte**. Hier konfigurieren Sie alle Aspekte des Hintergrund-Dienstes.

**Was können Sie einstellen?**

| Einstellung | Beschreibung | UserDefaults-Key |
|-------------|--------------|------------------|
| **Login-Item Toggle** | App startet automatisch beim Systemstart (SMAppService) | `BG_AUTOSTART_ENABLED` |
| **Marktdaten-Update** | Aktiviert/Deaktiviert automatische Marktdaten-Updates | `BG_MARKET_DATA_UPDATE_ENABLED` |
| **Rebalancing-Alerts** | Aktiviert/Deaktiviert Rebalancing-Alert-Auswertung | `BG_REBALANCING_ALERTS_ENABLED` |
| **Risiko-Snapshots** | Aktiviert/Deaktiviert Risiko-Snapshots | `BG_RISK_SNAPSHOTS_ENABLED` |
| **Planspiel-Snapshots** | Aktiviert/Deaktiviert Planspiel-Performance-Snapshots | `BG_PLANSPIEL_SNAPSHOTS_ENABLED` |
| **5 Wake-Zeit-Picker** | HH:mm für jede der 5 Wake-Slots | `BG_WAKE_TIME_1` bis `BG_WAKE_TIME_5` |
| **Nur Handelstage** | Führt Aufgaben nur an Handelstagen aus | `BG_TRADING_DAYS_ONLY` |
| **Auto-Play KI-Modus** | Aktiviert Auto-Play für KI-Modus | `BG_AUTOPLAY_KI_ENABLED` |
| **Auto-Play Gewinn-Modus** | Aktiviert Auto-Play für Gewinn-Modus | `BG_AUTOPLAY_GEWINN_ENABLED` |
| **Auto-Play Zeit 1-3** | HH:mm für die 3 Auto-Play-Slots | `BG_AUTOPLAY_TIME_1` bis `BG_AUTOPLAY_TIME_3` |

**Status-Anzeige:**
- **Letzter Lauf** — Wann wurde der Hintergrund-Dienst zuletzt ausgeführt?
- **Status** — Läuft gerade / Wartet auf nächsten Slot / Fehler

Alle Einstellungen werden in **UserDefaults** gespeichert (18 Keys mit `BG_*` Präfix). Die Einstellungen bleiben auch nach App-Neustart erhalten.

---

## English

AktienTracker runs as a **menu bar app** in the background and automatically performs important tasks without you needing to keep the app open. The background service updates market data, evaluates alerts, and even executes automatic Planspiel moves.

### Menu Bar App (NSStatusItem)

In the macOS menu bar (top right), you see a small chart icon. You control the app through this:

**What does the icon show?**
- **Chart symbol** (`chart.line.uptrend.xyaxis`) — indicates the app is running
- **Menu click** opens:
  - **Daily performance** — How much did your portfolio gain/lose today?
  - **Last background run** — When was the background service last executed?
  - **"Quit"** — Completely quits the app

**Important:** When you press `Cmd+Q`, the main window is only hidden, the app continues running in the background. To truly quit the app, click "Quit" in the menu bar menu.

**Why is this useful?** You can close the app and still have your market data updated, alerts checked, and Planspiel moves executed — all automatically.

---

### BackgroundSchedulerService — The Central Scheduler

The **BackgroundSchedulerService** is the heart of the background service. It coordinates all automatic tasks.

**How does it work?**

| Feature | Description |
|---------|-------------|
| **60-second timer** | Every minute, the service checks if a configured time is reached (HH:mm comparison) |
| **5 wake times** | You can set up to 5 times when your Mac automatically wakes up and executes tasks |
| **Trading days check** | Tasks are only executed on trading days (weekends + German stock exchange holidays are skipped) |
| **Prevent double execution** | Each slot is executed max. 1x per day (`executedSlotsToday`) |
| **Session compatibility** | Before each task execution, `recordUserActivity()` is called, resetting the session timeout. During execution (`isRunning`), the session timeout is paused — no race condition possible. |

**Example:** You set a wake time to 09:00. Every weekday, your Mac wakes up at 09:00 (if sleeping) and executes the configured tasks. On weekends and holidays, nothing happens.

**Important:** Even when the [[Login-Authentifizierung|session timeout]] has expired, background tasks continue running. The session lock only locks the UI — the Firebase token remains active for all background tasks.

---

### 5 Background Tasks (sequential)

When a configured time is reached, the service executes these tasks **one after another** (sequentially):

| No. | Task | What happens? | Service |
|-----|------|---------------|---------|
| **1** | **Market Data Update** | Updates all prices, dividends, fundamental data | `MarketDataUpdateService.forceUpdateAll()` |
| **2** | **Rebalancing Alert Evaluation** | Checks all [[Rebalancing-Attribution\|rebalancing alerts]] and sends notifications | `AlertService.evaluateAllocationAlerts()` |
| **3** | **Risk Snapshot** | Saves a snapshot of your current risk allocation | `RiskSnapshotService.saveBackgroundSnapshot()` |
| **4** | **Planspiel Performance Snapshot** | Saves the performance of virtual [[Planspiel\|Planspiel]] portfolios | `PlanspielService.savePerformanceSnapshot()` |
| **5** | **Planspiel Auto-Play** | Executes automatic AI moves (if enabled) | `PlanspielAutoPlayService.executeAutoMoves()` |

**Why sequential?** Each task builds on the previous one. For example, alerts need current market data, so the update is performed first.

---

### Planspiel Auto-Play — Automatic AI Moves

The [[Planspiel]] has a **3-moves-per-day limit**. The auto-play service can execute these moves automatically for you.

**How does auto-play work?**

1. **3 auto-play times** — You configure up to 3 times (e.g., 09:00, 12:00, 18:00)
2. **Modes separately activatable** — AI mode and Profit mode can be enabled individually
3. **Process:**
   - Load portfolio (current state of virtual portfolio)
   - Generate AI proposal (Opus 4.6 analyzes and proposes trades)
   - Automatically select all trades
   - Execute trades (with `.automatic` flag instead of `.manual`)
4. **60-second countdown overlay** — If you have the app open, a banner appears in the top right with:
   - **Countdown** — 60 seconds until execution
   - **"Skip" button** — Cancels the auto-move
   - **"Execute now" button** — Executes immediately without countdown
   - **Automatic execution** — At 0 seconds, executes if you don't intervene

**Example:** You enable AI mode auto-play for 09:00, 13:00, and 18:00. Every trading day, the AI executes a move at these times — you don't need to do anything. If you're at your Mac, you can intervene during the countdown.

---

### TradingDayChecker — Detecting Trading Days

The **TradingDayChecker** decides whether today is a trading day and whether the markets are currently open.

**Two important functions:**

| Function | What does it check? | Example |
|----------|---------------------|---------|
| `isTradingDay()` | Is today a weekday (Mon-Fri) WITHOUT German stock exchange holidays? | Monday 09:00 → ✅ Yes; Saturday → ❌ No; Good Friday → ❌ No |
| `isMarketOpen()` | Are the markets open **now** (08:00–22:30 CET)? | Tuesday 10:00 → ✅ Yes; Tuesday 23:00 → ❌ No |

**German Stock Exchange Holidays:**
- New Year's Day (January 1)
- Good Friday (calculated with Easter algorithm)
- Easter Monday (calculated with Easter algorithm)
- Labor Day (May 1)
- Christmas Day (December 25)
- Boxing Day (December 26)

**Why is this important?** On weekends and holidays, prices don't change. The service saves energy and API requests by doing nothing on these days.

---

### Price Freshness Policy — How Current Are Prices?

The **price freshness policy** determines how often prices are updated.

**Rules:**

| Situation | Behavior | Cache duration |
|-----------|----------|----------------|
| **During trading hours** (Mon-Fri 08:00–22:30) | Automatic refresh timer | Max. 60 seconds staleness |
| **Outside trading hours** (Evening, night, weekend) | No auto-updates | Last known values |

**Example:** It's Tuesday, 14:30 (trading hours). The price was loaded 45 seconds ago. When opening an asset detail page, the price is still taken from cache (< 60s). After 70 seconds, a new price is automatically fetched.

**On Saturday at 14:00:** Prices from Friday evening are displayed. No update, as no trading occurs.

**Why this policy?** Saves API requests (rate limits!) while still showing near-real-time prices during trading hours.

---

### Settings (BackgroundSettingsCard)

In [[Einstellungen|Settings]], you find the **background settings card**. Here you configure all aspects of the background service.

**What can you configure?**

| Setting | Description | UserDefaults Key |
|---------|-------------|------------------|
| **Login item toggle** | App starts automatically at system startup (SMAppService) | `BG_AUTOSTART_ENABLED` |
| **Market data update** | Enables/disables automatic market data updates | `BG_MARKET_DATA_UPDATE_ENABLED` |
| **Rebalancing alerts** | Enables/disables rebalancing alert evaluation | `BG_REBALANCING_ALERTS_ENABLED` |
| **Risk snapshots** | Enables/disables risk snapshots | `BG_RISK_SNAPSHOTS_ENABLED` |
| **Planspiel snapshots** | Enables/disables Planspiel performance snapshots | `BG_PLANSPIEL_SNAPSHOTS_ENABLED` |
| **5 wake time pickers** | HH:mm for each of the 5 wake slots | `BG_WAKE_TIME_1` to `BG_WAKE_TIME_5` |
| **Trading days only** | Executes tasks only on trading days | `BG_TRADING_DAYS_ONLY` |
| **Auto-play AI mode** | Enables auto-play for AI mode | `BG_AUTOPLAY_KI_ENABLED` |
| **Auto-play Profit mode** | Enables auto-play for Profit mode | `BG_AUTOPLAY_GEWINN_ENABLED` |
| **Auto-play time 1-3** | HH:mm for the 3 auto-play slots | `BG_AUTOPLAY_TIME_1` to `BG_AUTOPLAY_TIME_3` |

**Status display:**
- **Last run** — When was the background service last executed?
- **Status** — Currently running / Waiting for next slot / Error

All settings are stored in **UserDefaults** (18 keys with `BG_*` prefix). Settings persist after app restart.
