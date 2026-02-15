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

AktienTracker meldet Sie automatisch ab, wenn Sie die App laengere Zeit nicht benutzen.

**Konfigurierbare Zeitraeume:**

| Timeout | Empfohlen fuer |
|---------|---------------|
| **15 Minuten** | Hoechtste Sicherheit, oeffentliche Geraete |
| **30 Minuten** | Erhoehte Sicherheit |
| **60 Minuten** | Standard-Einstellung |
| **120 Minuten** | Bequemlichkeit bei laengeren Sitzungen |
| **180 Minuten** | Maximale Bequemlichkeit |

- **Timer-Reset**: Jede Mausbewegung, Tastatureingabe oder Klick setzt den Timer zurueck
- **Automatischer Logout**: Nach Ablauf der eingestellten Zeit werden Sie zur Login-Seite weitergeleitet
- **Admin-konfigurierbar**: Admins koennen den Standard-Timeout im Admin-Panel festlegen
- **Deaktivierbar**: Der Session-Timeout kann komplett ausgeschaltet werden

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

AktienTracker automatically logs you out when the app has been inactive for a set period.

**Configurable time periods:**

| Timeout | Recommended for |
|---------|----------------|
| **15 minutes** | Highest security, public devices |
| **30 minutes** | Increased security |
| **60 minutes** | Default setting |
| **120 minutes** | Convenience for longer sessions |
| **180 minutes** | Maximum convenience |

- **Timer reset**: Every mouse movement, keystroke, or click resets the timer
- **Automatic logout**: After the configured time expires, you are redirected to the login page
- **Admin-configurable**: Admins can set the default timeout in the Admin Panel
- **Can be disabled**: The session timeout can be turned off completely

---

### Related Pages

- [[KI-Assistent|AI Assistant]] — Chat interface and portfolio analysis with AI
- [[Planspiel|AI Simulation]] — AI investment simulation (requires API key)
- [[Benutzerprofil|User Profile]] — Manage profile, password, and account
