# Einstellungen / Settings

## Deutsch

In den **Einstellungen** konfigurieren Sie AktienTracker nach Ihren Wuenschen — von Benachrichtigungen ueber das Erscheinungsbild bis hin zur KI-Konfiguration.

---

### Benachrichtigungen

Push-Notifications informieren Sie ueber wichtige Portfolio-Events, ohne dass Sie die App staendig geoeffnet haben muessen.

**Konfigurierbare Benachrichtigungen:**
- Kursalarme (siehe [[Asset-Score-Ratings]])
- Dividenden-Zahlungen
- Earnings-Termine fuer Ihre Portfolio-Assets
- Neue Kommentare und Likes auf Ihre Posts (siehe [[Soziale-Funktionen]])
- Neue Direktnachrichten

Jede Benachrichtigungskategorie kann einzeln ein- oder ausgeschaltet werden.

---

### Ton

Akustische Signale fuer bestimmte Events:
- **Kursaenderungs-Ton**: Kurzer Ton bei signifikanten Kursbewegungen
- **Benachrichtigungs-Ton**: Ton bei eingehenden Benachrichtigungen

Beide Toene koennen unabhaengig voneinander aktiviert oder deaktiviert werden.

---

### Analyse-Daten

AktienTracker kann **anonyme Nutzungsdaten** sammeln, um die App zu verbessern. Diese Daten enthalten keinerlei persoenliche oder finanzielle Informationen — es wird lediglich erfasst, welche Features genutzt werden und wie die App-Performance ist.

- **Ein**: Anonyme Nutzungsstatistiken werden gesendet
- **Aus**: Keine Daten werden uebertragen

Sie koennen diese Einstellung jederzeit aendern.

---

### Absturzberichte

Automatische Crash-Reports helfen bei der Fehlerbehebung:
- **Ein**: Bei einem App-Absturz wird automatisch ein anonymer Bericht mit technischen Details gesendet
- **Aus**: Keine Absturzberichte

Die Berichte enthalten ausschliesslich technische Informationen (Fehlertyp, Stack Trace, Geraetemodell) — keine persoenlichen Daten oder Portfolio-Informationen.

---

### KI-Einstellungen

Hier verwalten Sie Ihren **Anthropic API-Key**, der fuer alle KI-Features benoetigt wird:

**API-Key Verwaltung:**
- **Eingabefeld**: SecureField (Passwort-Stil) zur Eingabe des Keys
- **Speichern**: Der Key wird sicher im **macOS Keychain** abgelegt — niemals in Dateien oder im Quellcode
- **Loeschen**: Entfernt den Key vollstaendig aus dem Keychain
- **Status-Anzeige**: Gruenes Schild-Icon wenn ein Key hinterlegt ist, graues Schild wenn nicht

**Features, die den API-Key benoetigen:**
- [[KI-Assistent]] — Chat-Interface und Portfolio-Analyse
- [[KI-Investment-Report]] — Taeglicher KI-Report (KI-Modus und Hybrid-KI-Teil)
- [[Planspiel]] — KI-gesteuerte Investment-Simulation

> **Hinweis:** Der Hybrid-Modus des KI-Investment-Reports funktioniert auch ohne API-Key (rein algorithmisch). Die KI-Begruendung wird dann uebersprungen.

---

### Erscheinungsbild

Passen Sie das visuelle Erscheinungsbild der App an:
- **Hell-Modus**: Helles Farbschema
- **Dunkel-Modus**: Dunkles Farbschema
- **System**: Folgt der macOS-Systemeinstellung (Standard)

Der Modus wird sofort angewendet — kein Neustart erforderlich.

---

### Gefahrenzone

In dieser Sektion finden Sie destruktive Aktionen, die mit Vorsicht verwendet werden sollten.

#### Einstellungen zuruecksetzen

Setzen Sie alle Einstellungen auf ihre Standardwerte zurueck. Dies betrifft:
- Benachrichtigungs-Praeferenzen
- Ton-Einstellungen
- Analyse-Daten und Absturzberichte
- Erscheinungsbild

> **Hinweis:** Der API-Key und Ihre Portfolio-Daten werden durch das Zuruecksetzen der Einstellungen **nicht** geloescht.

#### Portfolio zuruecksetzen

Diese Option loescht **alle Assets und Transaktionen** aus Ihrem Portfolio. Ihr Benutzerkonto, Ihre Einstellungen und Ihre Community-Daten (Posts, Follower) bleiben erhalten.

**Was wird geloescht?**
- Alle Assets (Aktien, ETFs, Krypto)
- Alle Transaktionen (Kaeufe, Verkaeufe, Dividenden, Boni)
- Watchlist-Eintraege
- Kursalarme

**Was bleibt erhalten?**
- Ihr Benutzerkonto
- Einstellungen und Praeferenzen
- Community-Beitraege und Follower
- Abonnement-Status

> **Warnung:** Diese Aktion kann nicht rueckgaengig gemacht werden. Erstellen Sie vorher ein [[Import-Export|JSON-Backup]].

---

### Session-Timeout

AktienTracker **sperrt die UI** automatisch, wenn Sie die App laengere Zeit nicht benutzen. Wichtig: Sie werden dabei **nicht** ausgeloggt — der Firebase-Token bleibt aktiv, damit [[Hintergrund-Dienst|Hintergrund-Aufgaben]] (Auto-Play, Kurs-Updates, Alerts) weiterlaufen koennen.

**Konfigurierbare Zeitraeume:**

| Timeout | Empfohlen fuer |
|---------|---------------|
| **15 Minuten** | Hoechtste Sicherheit, oeffentliche Geraete |
| **30 Minuten** | Erhoehte Sicherheit |
| **60 Minuten** | Standard-Einstellung |
| **120 Minuten** | Bequemlichkeit bei laengeren Sitzungen |
| **180 Minuten** | Maximale Bequemlichkeit |

- **Timer-Reset**: Jede Mausbewegung, Tastatureingabe oder Klick setzt den Timer zurueck
- **UI-Sperre**: Nach Ablauf der eingestellten Zeit wird ein Sperr-Screen mit Passwort-Feld angezeigt
- **Entsperren**: Passwort eingeben → Firebase re-authentifiziert → UI wird entsperrt
- **Vollstaendig abmelden**: Auf dem Sperr-Screen koennen Sie sich auch komplett ausloggen (Firebase-Token wird dann geloescht)
- **Background-kompatibel**: Waehrend der UI-Sperre laufen alle Hintergrund-Aufgaben normal weiter
- **Admin-konfigurierbar**: Admins koennen den Standard-Timeout im Admin-Panel festlegen
- **Deaktivierbar**: Der Session-Timeout kann komplett ausgeschaltet werden

Weitere Details zum Session-Management: [[Login-Authentifizierung]]

---

### Hintergrund-Dienste

AktienTracker kann als Menueleisten-App im Hintergrund laufen und automatisch Portfolio-Optimierungen und Updates durchfuehren.

#### Login-Item (Autostart)

Aktivieren Sie diese Option, um AktienTracker automatisch bei der Anmeldung zu starten. Die App erscheint dann als Icon in der Menueleiste.

- **Toggle**: Ein/Aus
- **Technologie**: macOS SMAppService
- **Icon**: `chart.line.uptrend.xyaxis`
- **Menueleiste zeigt**: Tagesperformance + Zeitpunkt des letzten Hintergrund-Laufs

#### Hintergrund-Aufgaben

Vier verschiedene Aufgaben koennen automatisch ausgefuehrt werden:

| Aufgabe | Was passiert? | Zweck |
|---------|--------------|-------|
| **Marktdaten-Updates** | Aktualisiert alle Kurse und Preise | Echtzeit-Portfolio-Werte |
| **Rebalancing-Alert-Auswertung** | Prueft Allokations-Abweichungen | Benachrichtigung bei Drift |
| **Risiko-Snapshots** | Speichert taegliche Risiko-Verteilung | Historische Analyse |
| **Planspiel-Performance-Snapshots** | Speichert taegliche Planspiel-Performance | Vergleich Real vs. KI vs. Gewinn |

Jede Aufgabe kann einzeln aktiviert oder deaktiviert werden.

#### Wake-Zeiten (IOKit)

Bis zu 5 konfigurierbare Zeiten, zu denen Ihr Mac automatisch aus dem Ruhezustand geweckt wird, um Hintergrund-Aufgaben auszufuehren:

- **Format**: HH:mm (z.B. 08:00, 12:30, 18:00)
- **Technologie**: IOKit IOPMSchedulePowerEvent (macOS System-API)
- **One-Shot Events**: Werden vor jedem Sleep-Event neu geplant
- **Nur an Handelstagen**: Optional nur an Werktagen (ohne Wochenenden und deutsche Boersenfeiertage)

**Beispiel**: Wake-Zeiten um 08:00, 12:00, 16:00 — Mac wacht auf, fuehrt Updates durch, geht wieder schlafen.

#### Nur an Handelstagen

Toggle, um Wake-Events und Auto-Play nur an Handelstagen auszufuehren:
- Ueberspringt Samstag und Sonntag
- Ueberspringt deutsche Boersenfeiertage (inkl. Karfreitag/Ostermontag via Easter-Algorithmus)
- Nutzt `TradingDayChecker.isTradingDay()`

#### Planspiel Auto-Play

Automatische Ausfuehrung von KI-Trades zu konfigurierten Zeiten:

**KI-Modus / Gewinn-Modus:**
- Jeweils separater Toggle (beide koennen unabhaengig aktiviert werden)
- **3 konfigurierbare Zeitslots** (passend zum 3/Tag Rate-Limit)
- **Ablauf**: Portfolio laden → KI-Vorschlag → alle Trades selektieren → ausfuehren (`.automatic` Execution Type)
- **60-Sekunden-Countdown-Overlay**: Banner oben rechts vor Ausfuehrung
  - "Ueberspringen" Button (bricht ab)
  - "Jetzt ausfuehren" Button (sofortige Ausfuehrung)
  - Automatische Ausfuehrung bei 0s ohne Interaktion

#### Status-Anzeige

Im unteren Bereich der Einstellungs-Karte wird der Status des letzten Hintergrund-Laufs angezeigt:

- **Letzter Lauf**: Datum + Uhrzeit
- **Status**: Erfolgreich (gruen) / Fehler (rot) / Nie ausgefuehrt (grau)

#### UserDefaults-Keys

Alle 18 Hintergrund-Einstellungen werden persistent gespeichert:

| Key-Praefix | Anzahl | Beispiele |
|------------|--------|-----------|
| `BG_*` | 18 | `BG_TASK_MARKET_DATA`, `BG_WAKE_TIME_1`, `BG_AUTO_PLAY_KI_ENABLED`, `BG_AUTO_PLAY_SLOT_1` |

Siehe `Core/Services/Utilities/UserDefaultsKeys.swift` fuer die vollstaendige Liste.

---

### Verwandte Seiten

- [[KI-Assistent]] — Chat-Interface und Portfolio-Analyse mit KI
- [[Planspiel]] — KI-Investment-Simulation (benoetigt API-Key)
- [[Benutzerprofil]] — Profil, Passwort und Konto verwalten

---

## English

In **Settings** you configure AktienTracker to your preferences — from notifications and appearance to AI configuration.

---

### Notifications

Push notifications inform you about important portfolio events without having to keep the app open constantly.

**Configurable notifications:**
- Price alerts (see [[Asset-Score-Ratings]])
- Dividend payments
- Earnings dates for your portfolio assets
- New comments and likes on your posts (see [[Soziale-Funktionen|Social Features]])
- New direct messages

Each notification category can be toggled on or off individually.

---

### Sound

Audio signals for specific events:
- **Price change sound**: Short sound for significant price movements
- **Notification sound**: Sound for incoming notifications

Both sounds can be enabled or disabled independently.

---

### Analytics Data

AktienTracker can collect **anonymous usage data** to improve the app. This data contains no personal or financial information — it only tracks which features are used and app performance.

- **On**: Anonymous usage statistics are sent
- **Off**: No data is transmitted

You can change this setting at any time.

---

### Crash Reports

Automatic crash reports help with bug fixing:
- **On**: When the app crashes, an anonymous report with technical details is automatically sent
- **Off**: No crash reports

Reports contain exclusively technical information (error type, stack trace, device model) — no personal data or portfolio information.

---

### AI Settings

Here you manage your **Anthropic API key**, which is required for all AI features:

**API Key Management:**
- **Input field**: SecureField (password-style) for entering the key
- **Save**: The key is securely stored in the **macOS Keychain** — never in files or source code
- **Delete**: Completely removes the key from the Keychain
- **Status display**: Green shield icon when a key is stored, gray shield when not

**Features requiring the API key:**
- [[KI-Assistent|AI Assistant]] — Chat interface and portfolio analysis
- [[KI-Investment-Report|AI Investment Report]] — Daily AI report (AI mode and hybrid AI portion)
- [[Planspiel|AI Simulation]] — AI-powered investment simulation

> **Note:** The Hybrid mode of the AI Investment Report works without an API key (purely algorithmic). The AI reasoning is simply skipped.

---

### Appearance

Customize the visual appearance of the app:
- **Light mode**: Light color scheme
- **Dark mode**: Dark color scheme
- **System**: Follows macOS system setting (default)

The mode is applied immediately — no restart required.

---

### Danger Zone

This section contains destructive actions that should be used with caution.

#### Reset Settings

Reset all settings to their default values. This affects:
- Notification preferences
- Sound settings
- Analytics data and crash reports
- Appearance

> **Note:** The API key and your portfolio data are **not** deleted when resetting settings.

#### Reset Portfolio

This option deletes **all assets and transactions** from your portfolio. Your user account, settings, and community data (posts, followers) are preserved.

**What is deleted?**
- All assets (stocks, ETFs, crypto)
- All transactions (buys, sells, dividends, bonuses)
- Watchlist entries
- Price alerts

**What is preserved?**
- Your user account
- Settings and preferences
- Community posts and followers
- Subscription status

> **Warning:** This action cannot be undone. Create a [[Import-Export|JSON backup]] first.

---

### Session Timeout

AktienTracker automatically **locks the UI** when the app has been inactive for a set period. Important: You are **not** logged out — the Firebase token remains active so that [[Hintergrund-Dienst|background tasks]] (auto-play, price updates, alerts) can continue running.

**Configurable time periods:**

| Timeout | Recommended for |
|---------|----------------|
| **15 minutes** | Highest security, public devices |
| **30 minutes** | Increased security |
| **60 minutes** | Default setting |
| **120 minutes** | Convenience for longer sessions |
| **180 minutes** | Maximum convenience |

- **Timer reset**: Every mouse movement, keystroke, or click resets the timer
- **UI lock**: After the configured time expires, a lock screen with password field is shown
- **Unlock**: Enter password → Firebase re-authenticates → UI is unlocked
- **Sign out completely**: On the lock screen, you can also fully log out (Firebase token is then deleted)
- **Background-compatible**: During UI lock, all background tasks continue running normally
- **Admin-configurable**: Admins can set the default timeout in the Admin Panel
- **Can be disabled**: The session timeout can be turned off completely

More details on session management: [[Login-Authentifizierung]]

---

### Background Services

AktienTracker can run as a menu bar app in the background and automatically perform portfolio optimizations and updates.

#### Login Item (Autostart)

Enable this option to automatically start AktienTracker on login. The app will appear as an icon in the menu bar.

- **Toggle**: On/Off
- **Technology**: macOS SMAppService
- **Icon**: `chart.line.uptrend.xyaxis`
- **Menu bar shows**: Daily performance + timestamp of last background run

#### Background Tasks

Four different tasks can be executed automatically:

| Task | What happens? | Purpose |
|------|--------------|---------|
| **Market Data Updates** | Updates all prices and quotes | Real-time portfolio values |
| **Rebalancing Alert Evaluation** | Checks allocation deviations | Notification on drift |
| **Risk Snapshots** | Saves daily risk distribution | Historical analysis |
| **Planspiel Performance Snapshots** | Saves daily simulation performance | Compare Real vs. AI vs. Profit |

Each task can be enabled or disabled individually.

#### Wake Times (IOKit)

Up to 5 configurable times when your Mac automatically wakes from sleep to execute background tasks:

- **Format**: HH:mm (e.g. 08:00, 12:30, 18:00)
- **Technology**: IOKit IOPMSchedulePowerEvent (macOS system API)
- **One-shot events**: Replanned before each sleep event
- **Trading days only**: Optionally only on weekdays (excluding weekends and German stock exchange holidays)

**Example**: Wake times at 08:00, 12:00, 16:00 — Mac wakes up, performs updates, goes back to sleep.

#### Trading Days Only

Toggle to execute wake events and auto-play only on trading days:
- Skips Saturday and Sunday
- Skips German stock exchange holidays (including Good Friday/Easter Monday via Easter algorithm)
- Uses `TradingDayChecker.isTradingDay()`

#### Planspiel Auto-Play

Automatic execution of AI trades at configured times:

**AI Mode / Profit Mode:**
- Each has a separate toggle (both can be enabled independently)
- **3 configurable time slots** (matching the 3/day rate limit)
- **Flow**: Load portfolio → AI proposal → select all trades → execute (`.automatic` Execution Type)
- **60-second countdown overlay**: Banner in top-right before execution
  - "Skip" button (cancels)
  - "Execute Now" button (immediate execution)
  - Automatic execution at 0s without interaction

#### Status Display

The lower section of the settings card shows the status of the last background run:

- **Last Run**: Date + Time
- **Status**: Successful (green) / Error (red) / Never executed (gray)

#### UserDefaults Keys

All 18 background settings are persisted:

| Key Prefix | Count | Examples |
|-----------|-------|----------|
| `BG_*` | 18 | `BG_TASK_MARKET_DATA`, `BG_WAKE_TIME_1`, `BG_AUTO_PLAY_KI_ENABLED`, `BG_AUTO_PLAY_SLOT_1` |

See `Core/Services/Utilities/UserDefaultsKeys.swift` for the complete list.

---

### Related Pages

- [[KI-Assistent|AI Assistant]] — Chat interface and portfolio analysis with AI
- [[Planspiel|AI Simulation]] — AI investment simulation (requires API key)
- [[Benutzerprofil|User Profile]] — Manage profile, password, and account
