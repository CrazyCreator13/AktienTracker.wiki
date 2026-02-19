# Admin & Moderation

## Deutsch

AktienTracker hat ein umfassendes **Admin- und Moderations-System**, das sicherstellt, dass die App reibungslos läuft und die Community sicher bleibt. Admins haben vollen Systemzugriff, Moderatoren kümmern sich um gemeldete Inhalte.

### Admin Panel (Admin-only)

Das **Admin Panel** ist nur für Nutzer mit der Admin-Rolle sichtbar. Es ist die Zentrale für System-Verwaltung.

**Navigation:** Sidebar → "Admin-Panel" (Schlüssel-Icon)

**Was können Admins tun?**

#### Nutzer-Verwaltung
- **Rollen-Zuweisung:** User auf plus/premium/moderator/admin hochstufen oder zurückstufen
- **Ban/Unban:** Nutzer sperren oder entsperren (gebannte Nutzer werden automatisch ausgeloggt)
- **Suche:** Nutzer finden per UID, Email oder Username
- **Nutzer-Details:** Alle Informationen zu einem Nutzer anzeigen (Registrierungsdatum, Abo-Status, Rolle)

**Beispiel:** Ein Nutzer meldet, dass sein Premium-Abo nicht funktioniert. Sie suchen ihn per Email, sehen dass seine Rolle auf "user" steht, und ändern sie auf "premium".

#### Datenbank-Management
- **Testdaten löschen:** Alle Test-Transaktionen, Assets und Posts entfernen
- **Collections zurücksetzen:** Einzelne Firestore-Collections komplett leeren
- **Firestore-Stats:** Anzahl Dokumente pro Collection anzeigen
- **Export:** Datenbank-Dumps erstellen

**Warnung:** Datenbank-Operationen sind irreversibel. Immer mit Bestätigung-Dialog.

#### PayPal-Konfiguration
- **Sandbox-Toggle:** Zwischen Test- und Produktiv-Umgebung wechseln
- **Client ID / Secret:** PayPal API-Credentials hinterlegen
- **Test-Zahlung:** Sandbox-Zahlungen testen

**Wie funktioniert PayPal?** Die Credentials werden verschlüsselt in Firestore (`adminSettings/paypalConfig`) gespeichert, nicht in UserDefaults. So sind sie zentral und sicher.

#### Abo-Verwaltung
- **Ausstehende Abos anzeigen:** Liste aller Nutzer mit Status "pending"
- **Genehmigen:** Status auf "active" setzen, Rolle vergeben
- **Ablehnen:** Status auf "cancelled" setzen, Nutzer informieren

**Ablauf:**
1. Nutzer kauft Plus-Monatlich über PayPal → Status "pending"
2. PayPal-Zahlung kommt an (außerhalb der App)
3. Admin prüft Zahlungseingang
4. Admin klickt "Genehmigen" → Rolle wird auf "plus" gesetzt, Status "active"
5. Nutzer hat sofort Zugriff auf Plus-Features

#### 2-Spalten-Grid-Layout

Das Admin Panel nutzt ein **2-Spalten-Layout** für optimale Übersicht:
- **Linke Spalte:** Nutzer-Verwaltung, Datenbank-Management
- **Rechte Spalte:** PayPal-Konfiguration, Abo-Verwaltung
- **Reihe 3 (volle Breite):** Datenbank-Management-Karte (größte Karte)

Jede Karte folgt dem Pattern: Header (Icon-Kreis + Titel + Untertitel + Badge) → Divider → Inhalt → `.padding(.paddingXXL).applyCardStyle()`.

---

### Moderation (Moderator/Admin)

Das **Moderations-Panel** ist für Moderatoren und Admins zugänglich. Hier werden gemeldete Inhalte bearbeitet.

**Navigation:** Sidebar → "Moderation" (Schild-Icon)

**Was können Moderatoren tun?**

#### Gemeldete Inhalte (3 Tabs)

| Tab | Was wird gezeigt? | Quelle |
|-----|-------------------|--------|
| **Posts** | Gemeldete Timeline-Posts | Firestore: `posts/{id}/reports` Subcollection |
| **Kommentare** | Gemeldete Kommentare | Firestore: `collectionGroup("comments")` mit Reports |
| **Nachrichten** | Gemeldete Direct Messages | Firestore: `conversations/{id}/messages/{id}` mit `isReported: true` |

**Wie funktioniert Reporting?**
1. Nutzer klickt "Melden" auf einem Post/Kommentar/Nachricht
2. Firestore: Dokument in `reports` Subcollection wird erstellt mit `reason`, `reportedBy`, `reportedAt`
3. Post/Kommentar bekommt `reportCount: +1`
4. Moderations-Panel zeigt den gemeldeten Inhalt

#### Aktionen

Für jeden gemeldeten Inhalt stehen 3 Aktionen zur Verfügung:

| Aktion | Was passiert? | Firestore-Operation |
|--------|---------------|---------------------|
| **Inhalt löschen** | Post/Kommentar wird als gelöscht markiert (nicht komplett entfernt) | `isDeleted: true`, `deletedAt: Timestamp` |
| **Nutzer warnen** | Eintrag im Moderations-Log, Nutzer bekommt Warnung angezeigt | Dokument in `moderationLog` Collection |
| **Nutzer bannen** | Nutzer wird gesperrt, automatisch ausgeloggt | `users/{uid}`: `isBanned: true`, `bannedAt: Timestamp` |

**Beispiel:** Ein Post enthält Spam. Sie klicken "Inhalt löschen" → Post verschwindet aus der Timeline, aber bleibt in Firestore (für Audit-Trail). Sie warnen den Nutzer → Er bekommt beim nächsten Login eine Warnung. Wiederholt er das Verhalten → Sie bannen ihn.

#### Status-Badges

Jeder gemeldete Inhalt hat einen Status:

| Status | Bedeutung | Badge-Farbe |
|--------|-----------|-------------|
| **Ausstehend** | Noch nicht bearbeitet | Gelb (`statusWarning`) |
| **Erledigt** | Aktion wurde durchgeführt | Grün (`statusSuccess`) |

**Status ändert sich automatisch:** Sobald Sie eine der 3 Aktionen ausführen, springt der Status auf "Erledigt".

#### Moderations-Log

Alle Moderations-Aktionen werden protokolliert in Firestore `moderationLog` Collection:

```
moderationLog/{id}
  - moderatorUID: String (wer hat moderiert?)
  - action: String (delete / warn / ban)
  - targetUID: String (betroffener Nutzer)
  - contentType: String (post / comment / message)
  - contentID: String
  - reason: String
  - timestamp: Timestamp
```

**Warum ein Log?** Transparenz und Nachvollziehbarkeit. Admins können sehen, wer wann was moderiert hat.

---

### Debug Center (Admin-only)

Das **Debug Center** ist das Entwickler-Werkzeug für Admins. Hier sehen Sie System-Informationen und Logs.

**Navigation:** Sidebar → "Debug Center" (Käfer-Icon)

**Was ist im Debug Center?**

#### System-Info
- **macOS-Version:** z.B. "macOS 26.2 Tahoe"
- **Speicher:** Verwendeter/Verfügbarer RAM
- **Festplatte:** Freier Speicherplatz
- **CPU:** Prozessorauslastung

**Warum wichtig?** Bei Performance-Problemen können Sie sehen, ob der Mac überlastet ist.

#### Firebase-Status
- **Auth-Status:** Verbunden / Getrennt / Fehler
- **Firestore-Verbindung:** Latenz, letzte Anfrage
- **Storage-Status:** Verfügbarer Speicher, genutzte Quota

**Beispiel:** Nutzer meldet: "Meine Daten synchronisieren nicht." Sie prüfen Firestore-Status → "Getrennt" → Firewall-Problem.

#### Log-Viewer

Zeigt alle Logs aus `ErrorLogger` in Echtzeit:

| Severity | Farbe | Wann wird es geloggt? |
|----------|-------|----------------------|
| **Info** | Blau | Normale Operationen (z.B. "User logged in") |
| **Warning** | Gelb | Potenzielle Probleme (z.B. "API rate limit near") |
| **Error** | Rot | Fehler (z.B. "Failed to fetch asset data") |
| **Critical** | Dunkelrot | Kritische Fehler (z.B. "Firestore connection lost") |

**Filter:** Nach Severity, Zeitraum oder Suchbegriff filtern.

**Export:** Logs als `.txt` Datei exportieren für Support-Anfragen.

#### Cache-Management
- **Anzahl gecachter Einträge** anzeigen (Marktdaten, Chart-Daten, News)
- **Cache leeren** (einzeln oder alle)
- **Cache-Größe** in MB

**Wann Cache leeren?** Wenn veraltete Daten angezeigt werden oder die App langsam läuft.

#### Testdaten-Generator

Erstellt automatisch Dummy-Daten zum Testen:
- 10 zufällige Assets
- 50 zufällige Transaktionen
- 5 Timeline-Posts
- 3 Kommentare pro Post

**Nützlich für:** Screenshots, Demos, Feature-Tests.

---

### API Inspector (Admin-only)

Der **API Inspector** ist ein Debugging-Tool für externe APIs.

**Navigation:** Sidebar → "API Inspector" (Netzwerk-Icon)

**Was kann der API Inspector?**

#### API-Tester (3 Tabs)

| Tab | API | Was wird getestet? |
|-----|-----|--------------------|
| **Yahoo Finance** | Yahoo Finance | Kurse, Dividenden, News, Analystenmeinungen |
| **FMP** | Financial Modeling Prep | Fundamentaldaten, Earnings, Ratings |
| **EODHD** | EOD Historical Data | Historische Daten, Splits, Dividenden |

**Ablauf:**
1. Symbol eingeben (z.B. "AAPL")
2. Endpoint auswählen (z.B. "Quote", "Dividends", "News")
3. Auf "Testen" klicken
4. JSON-Response wird angezeigt

#### JSON-Response-Viewer (prettified)

Die API-Antwort wird formatiert dargestellt:
- **Syntax-Highlighting:** Keys grün, Strings blau, Zahlen orange
- **Einrückung:** Hierarchie klar erkennbar
- **Scrollbar:** Für lange Responses

**Beispiel:**
```json
{
  "symbol": "AAPL",
  "currentPrice": 185.23,
  "currency": "USD",
  "change": +2.34,
  "changePercent": +1.28
}
```

#### Fehler-Anzeige

Wenn die API einen Fehler zurückgibt, wird er klar angezeigt:
- **HTTP-Status:** z.B. "429 Too Many Requests" (Rate Limit)
- **Fehlermeldung:** z.B. "API key invalid"
- **Stack-Trace:** Für technische Details

#### In-Zwischenablage-Kopieren

Mit einem Klick die komplette JSON-Response in die Zwischenablage kopieren → Einfügen in Support-Ticket oder Dokumentation.

---

## English

AktienTracker has a comprehensive **admin and moderation system** that ensures the app runs smoothly and the community stays safe. Admins have full system access, moderators handle reported content.

### Admin Panel (Admin-only)

The **Admin Panel** is only visible to users with the admin role. It is the central hub for system administration.

**Navigation:** Sidebar → "Admin Panel" (key icon)

**What can admins do?**

#### User Management
- **Role assignment:** Promote users to plus/premium/moderator/admin or demote them
- **Ban/Unban:** Block or unblock users (banned users are automatically logged out)
- **Search:** Find users by UID, email, or username
- **User details:** Show all information about a user (registration date, subscription status, role)

**Example:** A user reports that their premium subscription isn't working. You search by email, see their role is "user", and change it to "premium".

#### Database Management
- **Delete test data:** Remove all test transactions, assets, and posts
- **Reset collections:** Completely empty individual Firestore collections
- **Firestore stats:** Show document count per collection
- **Export:** Create database dumps

**Warning:** Database operations are irreversible. Always with confirmation dialog.

#### PayPal Configuration
- **Sandbox toggle:** Switch between test and production environment
- **Client ID / Secret:** Store PayPal API credentials
- **Test payment:** Test sandbox payments

**How does PayPal work?** Credentials are encrypted and stored in Firestore (`adminSettings/paypalConfig`), not in UserDefaults. This makes them centralized and secure.

#### Subscription Management
- **Show pending subscriptions:** List all users with "pending" status
- **Approve:** Set status to "active", assign role
- **Reject:** Set status to "cancelled", notify user

**Process:**
1. User buys Plus Monthly via PayPal → status "pending"
2. PayPal payment arrives (outside the app)
3. Admin checks payment receipt
4. Admin clicks "Approve" → role is set to "plus", status "active"
5. User immediately has access to Plus features

#### 2-Column Grid Layout

The Admin Panel uses a **2-column layout** for optimal overview:
- **Left column:** User management, database management
- **Right column:** PayPal configuration, subscription management
- **Row 3 (full width):** Database management card (largest card)

Each card follows the pattern: Header (icon circle + title + subtitle + badge) → Divider → Content → `.padding(.paddingXXL).applyCardStyle()`.

---

### Moderation (Moderator/Admin)

The **Moderation Panel** is accessible to moderators and admins. This is where reported content is handled.

**Navigation:** Sidebar → "Moderation" (shield icon)

**What can moderators do?**

#### Reported Content (3 Tabs)

| Tab | What is shown? | Source |
|-----|----------------|--------|
| **Posts** | Reported timeline posts | Firestore: `posts/{id}/reports` subcollection |
| **Comments** | Reported comments | Firestore: `collectionGroup("comments")` with reports |
| **Messages** | Reported direct messages | Firestore: `conversations/{id}/messages/{id}` with `isReported: true` |

**How does reporting work?**
1. User clicks "Report" on a post/comment/message
2. Firestore: Document is created in `reports` subcollection with `reason`, `reportedBy`, `reportedAt`
3. Post/comment gets `reportCount: +1`
4. Moderation panel shows the reported content

#### Actions

For each reported content, 3 actions are available:

| Action | What happens? | Firestore operation |
|--------|---------------|---------------------|
| **Delete content** | Post/comment is marked as deleted (not completely removed) | `isDeleted: true`, `deletedAt: Timestamp` |
| **Warn user** | Entry in moderation log, user receives warning notification | Document in `moderationLog` collection |
| **Ban user** | User is blocked, automatically logged out | `users/{uid}`: `isBanned: true`, `bannedAt: Timestamp` |

**Example:** A post contains spam. You click "Delete content" → post disappears from timeline, but remains in Firestore (for audit trail). You warn the user → they receive a warning at next login. If they repeat the behavior → you ban them.

#### Status Badges

Each reported content has a status:

| Status | Meaning | Badge color |
|--------|---------|-------------|
| **Pending** | Not yet handled | Yellow (`statusWarning`) |
| **Resolved** | Action was taken | Green (`statusSuccess`) |

**Status changes automatically:** As soon as you perform one of the 3 actions, the status switches to "Resolved".

#### Moderation Log

All moderation actions are logged in Firestore `moderationLog` collection:

```
moderationLog/{id}
  - moderatorUID: String (who moderated?)
  - action: String (delete / warn / ban)
  - targetUID: String (affected user)
  - contentType: String (post / comment / message)
  - contentID: String
  - reason: String
  - timestamp: Timestamp
```

**Why a log?** Transparency and traceability. Admins can see who moderated what when.

---

### Debug Center (Admin-only)

The **Debug Center** is the developer tool for admins. Here you see system information and logs.

**Navigation:** Sidebar → "Debug Center" (bug icon)

**What's in the Debug Center?**

#### System Info
- **macOS version:** e.g., "macOS 26.2 Tahoe"
- **Memory:** Used/available RAM
- **Disk:** Free disk space
- **CPU:** Processor utilization

**Why important?** For performance issues, you can see if the Mac is overloaded.

#### Firebase Status
- **Auth status:** Connected / Disconnected / Error
- **Firestore connection:** Latency, last request
- **Storage status:** Available storage, used quota

**Example:** User reports: "My data isn't syncing." You check Firestore status → "Disconnected" → firewall problem.

#### Log Viewer

Shows all logs from `ErrorLogger` in real-time:

| Severity | Color | When is it logged? |
|----------|-------|-------------------|
| **Info** | Blue | Normal operations (e.g., "User logged in") |
| **Warning** | Yellow | Potential issues (e.g., "API rate limit near") |
| **Error** | Red | Errors (e.g., "Failed to fetch asset data") |
| **Critical** | Dark red | Critical errors (e.g., "Firestore connection lost") |

**Filter:** By severity, time period, or search term.

**Export:** Export logs as `.txt` file for support requests.

#### Cache Management
- **Show number of cached entries** (market data, chart data, news)
- **Clear cache** (individually or all)
- **Cache size** in MB

**When to clear cache?** When outdated data is displayed or the app runs slowly.

#### Test Data Generator

Automatically creates dummy data for testing:
- 10 random assets
- 50 random transactions
- 5 timeline posts
- 3 comments per post

**Useful for:** Screenshots, demos, feature tests.

---

### API Inspector (Admin-only)

The **API Inspector** is a debugging tool for external APIs.

**Navigation:** Sidebar → "API Inspector" (network icon)

**What can the API Inspector do?**

#### API Tester (3 Tabs)

| Tab | API | What is tested? |
|-----|-----|-----------------|
| **Yahoo Finance** | Yahoo Finance | Prices, dividends, news, analyst opinions |
| **FMP** | Financial Modeling Prep | Fundamental data, earnings, ratings |
| **EODHD** | EOD Historical Data | Historical data, splits, dividends |

**Process:**
1. Enter symbol (e.g., "AAPL")
2. Select endpoint (e.g., "Quote", "Dividends", "News")
3. Click "Test"
4. JSON response is displayed

#### JSON Response Viewer (prettified)

The API response is displayed formatted:
- **Syntax highlighting:** Keys green, strings blue, numbers orange
- **Indentation:** Hierarchy clearly visible
- **Scrollbar:** For long responses

**Example:**
```json
{
  "symbol": "AAPL",
  "currentPrice": 185.23,
  "currency": "USD",
  "change": +2.34,
  "changePercent": +1.28
}
```

#### Error Display

If the API returns an error, it's clearly displayed:
- **HTTP status:** e.g., "429 Too Many Requests" (rate limit)
- **Error message:** e.g., "API key invalid"
- **Stack trace:** For technical details

#### Copy to Clipboard

Copy the complete JSON response to clipboard with one click → paste into support ticket or documentation.
