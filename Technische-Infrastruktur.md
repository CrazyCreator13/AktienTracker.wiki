# Technische Infrastruktur

## Deutsch

AktienTracker basiert auf einer robusten technischen Infrastruktur mit 311 Tests, umfassenden Sicherheitsmaßnahmen und Integration mehrerer externer APIs. Die App nutzt moderne Swift-Patterns und Firebase als Backend.

### 311 Tests — Vollständige Test-Abdeckung

AktienTracker hat eine **umfassende Test-Suite** mit 311 Tests (308 passed, 3 skipped).

**Test-Statistiken:**

| Kategorie | Anzahl Tests | Dateien |
|-----------|--------------|---------|
| **Utilities & Models** | 97 Tests | `MathUtilitiesTests`, `PortfolioCalculatorTests`, `ScoreCalculatorTests`, `RateLimiterTests`, `UsernameValidatorTests` |
| **ViewModels** | 211 Tests | 25 ViewModel-Test-Dateien (Attribution, Correlation, Rebalancing, Performance, etc.) |
| **Gesamt** | **311 Tests** | **30 Test-Dateien** |

**Beispiele:**
- `MathUtilitiesTests`: 36 Tests für mathematische Funktionen (Standardabweichung, Beta, Sharpe Ratio, etc.)
- `PortfolioCalculatorTests`: 22 Tests für Portfolio-Berechnungen (Gesamtwert, Gewinn/Verlust, Asset-Breakdown)
- `AttributionViewModelTests`: 16 Tests für Attribution-Analyse
- `CorrelationViewModelTests`: 13 Tests für Korrelations-Berechnungen

**Warum so viele Tests?** Tests sichern die Korrektheit kritischer Berechnungen (z.B. Portfolio-Wert, Risiko-Metriken). Bei Änderungen am Code schlagen Tests sofort an, wenn etwas kaputt geht.

---

### Test-Infrastruktur — Protocol-basierte DI

Die Tests nutzen **Dependency Injection (DI)** via Protocols und Mocks:

**7 Protocols** in `Core/Protocols/`:
- `DataServiceProviding` (Firestore CRUD)
- `AuthServiceProviding` (Auth)
- `ChartDataProviding` (Chart-Daten)
- `YahooServiceProviding` (Yahoo Finance API)
- `CurrencyServiceProviding` (Währungsumrechnung)
- `PortfolioCalculatorProviding` (Portfolio-Berechnungen)
- `AlertServiceProviding` (Price Alerts)

**7 Mocks** in `AktienTrackerTests/Mocks/`:
- `MockDataService`
- `MockAuthService`
- `MockChartDataService`
- `MockYahooService`
- `MockCurrencyService`
- `MockPortfolioCalculator`
- `MockAlertService`

**TestFactory** in `Helpers/TestFactory.swift`:
- `makeAsset()` — Erstellt Test-Assets mit konfigurierbaren Werten
- `makeTransaction()` — Erstellt Test-Transaktionen
- `makeChartPoints()` — Erstellt Chart-Datenpunkte
- `makePriceAlert()` — Erstellt Price Alerts

**Pattern:** ViewModels nutzen DI via Init-Parameter mit **Defaults** (Production-Code unverändert):

```swift
@MainActor
class PortfolioViewModel: ObservableObject {
    private let dataService: DataServiceProviding

    init(dataService: DataServiceProviding = FirebaseDataService.shared) {
        self.dataService = dataService
    }
}

// Production: Nutzt FirebaseDataService.shared (Default)
let viewModel = PortfolioViewModel()

// Tests: Nutzt MockDataService
let viewModel = PortfolioViewModel(dataService: MockDataService())
```

**Vorteil:** Kein Production-Code-Overhead. Tests können isoliert laufen ohne echte Firebase-Verbindung.

---

### Sicherheit — 7 Härtungs-Maßnahmen

AktienTracker implementiert **7 kritische Sicherheitsmaßnahmen**:

#### 1. CSV-Sanitization gegen Formel-Injection

**Problem:** CSV-Exporte können von Excel als Formeln interpretiert werden. Ein bösartiger Nutzer könnte einen Asset-Namen wie `=cmd|'/c calc'!A1` erstellen → Beim Öffnen der CSV in Excel würde der Taschenrechner geöffnet (Code-Execution!).

**Lösung:** `sanitizeCSVField()` Funktion:

```swift
func sanitizeCSVField(_ field: String) -> String {
    let dangerousPrefixes = ["=", "+", "-", "@"]
    guard let firstChar = field.first,
          dangerousPrefixes.contains(String(firstChar)) else {
        return field
    }
    return "'" + field  // Führendes Apostroph macht es zu Text
}
```

**Wo verwendet?** Alle CSV-Exporte (Portfolio, Transaktionen, Alerts).

#### 2. API-Keys in HTTP-Headers (nicht URL-Parameter)

**Problem:** API-Keys in URLs können in Logs, Browser-Historie oder Analytics-Tools auftauchen.

**Lösung:** Keys werden als HTTP-Header gesendet:

```swift
// ❌ Falsch (Key in URL)
let url = "https://finnhub.io/api/v1/news?token=\(apiKey)"

// ✅ Richtig (Key im Header)
var request = URLRequest(url: url)
request.setValue(apiKey, forHTTPHeaderField: "X-Finnhub-Token")
```

**Beispiel:** Finnhub API nutzt `X-Finnhub-Token` Header.

#### 3. Content-Limits (Posts & Kommentare)

**Problem:** Extrem lange Posts/Kommentare könnten Firestore-Quota sprengen oder UI-Performance zerstören.

**Lösung:** Limits werden **Client-seitig UND in Firestore Rules** durchgesetzt:

| Content | Limit | Wo geprüft? |
|---------|-------|-------------|
| **Posts** | 5000 Zeichen | Client (`SocialService`) + Firestore Rules |
| **Kommentare** | 2000 Zeichen | Client (`SocialService`) + Firestore Rules |

**Firestore Rule:**
```javascript
match /posts/{postId} {
  allow create: if request.resource.data.content.size() <= 5000;
}
```

**Client-Validierung:**
```swift
guard post.content.count <= 5000 else {
    throw AppError.invalidData("Post zu lang (max 5000 Zeichen)")
}
```

#### 4. Admin-Guards für destruktive Operationen

**Problem:** Ein Bug könnte versehentlich allen Nutzern Admin-Rechte geben → Jemand könnte die Datenbank löschen.

**Lösung:** Alle destruktiven Admin-Funktionen prüfen die Rolle **vor** Ausführung:

```swift
func deleteAllTestData() async throws {
    guard AuthManager.isAdmin else {
        throw AppError.unauthorized("Nur Admins können Testdaten löschen")
    }
    // Löschung ausführen...
}
```

**Wo verwendet?** Admin Panel, Moderation Panel, Debug Center.

#### 5. Keychain für API-Keys

**Problem:** API-Keys in UserDefaults sind unverschlüsselt und könnten von anderen Apps ausgelesen werden.

**Lösung:** Sensitive Keys (Anthropic, OpenAI) werden im **macOS Keychain** gespeichert:

```swift
let query: [String: Any] = [
    kSecClass as String: kSecClassGenericPassword,
    kSecAttrAccount as String: "anthropic_api_key",
    kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlockedThisDeviceOnly,
    kSecValueData as String: key.data(using: .utf8)!
]
SecItemAdd(query as CFDictionary, nil)
```

**`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`** bedeutet:
- Key ist nur zugänglich, wenn Mac entsperrt ist
- Key wird NICHT in iCloud/Backup synchronisiert
- Maximale Sicherheit

#### 6. Firestore `/usernames` Anti-Enumeration

**Problem:** Wenn jeder alle Usernames listen kann, könnte ein Angreifer die gesamte Nutzerbasis abgrasen.

**Lösung:** `/usernames` Collection hat spezielle Rules:

```javascript
match /usernames/{username} {
  allow get: if true;           // Einzelne Usernames lesbar
  allow list: if isSignedIn();  // Liste NUR für eingeloggte Nutzer
}
```

**Effekt:** Anonyme Nutzer können prüfen, ob ein bestimmter Username existiert (nötig für Login), aber nicht alle Usernames auflisten.

#### 7. Keine PII in Logs

**Problem:** Email-Adressen in Logs könnten Nutzer identifizieren → Datenschutz-Verstoß.

**Lösung:** Logs verwenden **nur UIDs**, keine Emails/Namen:

```swift
// ❌ Falsch
ErrorLogger.shared.logInfo("User max@mustermann.de logged in")

// ✅ Richtig
ErrorLogger.shared.logInfo("User \(uid) logged in")
```

**Wo durchgesetzt?** `ErrorLogger` prüft Logs auf `@`-Zeichen und warnt Entwickler.

---

### APIs — 5 externe Dienste

AktienTracker integriert **5 externe APIs** für Marktdaten und KI:

#### 1. Yahoo Finance (Primäre Datenquelle)

**Was liefert Yahoo Finance?**

| Daten-Typ | Beispiel | Verwendung |
|-----------|----------|------------|
| **Aktueller Kurs** | AAPL: 185,23 USD | [[Dashboard]], [[Portfolio]] |
| **Historische Kurse** | AAPL 2020-2025 (täglich) | Charts, Backtest |
| **Dividenden** | AAPL: 0,24 USD/Quartal | [[Dividenden]] |
| **News** | "Apple releases new iPhone" | Dashboard News-Feed |
| **Analysten-Ratings** | "Strong Buy" (5 Analysten) | [[Asset-Score-Ratings]] |

**Rate Limit:** ~2000 Anfragen/Stunde (inoffiziell, kann sich ändern)

**Besonderheit:** Yahoo Finance ist eine **inoffizielle API** (keine offizielle Dokumentation). Die App nutzt reverse-engineered Endpoints. Daher kann die API jederzeit ändern.

#### 2. FMP (Financial Modeling Prep)

**Was liefert FMP?**

| Daten-Typ | Beispiel | Verwendung |
|-----------|----------|------------|
| **Fundamentaldaten** | Market Cap, P/E, Debt/Equity | [[Asset-Score-Ratings|Asset-Score]] |
| **Earnings** | Q4 2025: 2,34 USD EPS | Dashboard "Earnings This Week" |
| **Ratings** | Upgrade von "Hold" zu "Buy" | [[Asset-Score-Ratings]] |

**Rate Limit:** 250 Anfragen/Tag (Free-Tier), 10.000+/Tag (Paid)

**Kosten:** Free für Basis-Daten, Paid-Pläne ab 14 USD/Monat

#### 3. EODHD (EOD Historical Data)

**Was liefert EODHD?**

| Daten-Typ | Beispiel | Verwendung |
|-----------|----------|------------|
| **Historische Daten** | AAPL 1980-2025 (täglich) | Backtest, Charts |
| **Splits** | AAPL 4:1 Split am 31.08.2020 | Korrekte historische Kurse |
| **Dividenden** | Vollständige Dividenden-Historie | [[Dividenden|Dividenden-Prognosen]] |

**Rate Limit:** 20 Anfragen/Tag (Free), 100.000+/Tag (Paid)

**Kosten:** Free für Basis-Daten, Paid ab 19,99 USD/Monat

#### 4. OpenAI (KI-Analyse)

**Was liefert OpenAI?**

| Feature | Modell | Verwendung |
|---------|--------|------------|
| **KI-Assistent** | `gpt-4o-mini` | [[KI-Assistent|Chat]] |
| **KI-Analyse** | `gpt-4o` | [[KI-Investment-Report|Magic Badge]] |

**Rate Limit:** Abhängig vom Account-Tier (typisch 10.000 Tokens/Minute)

**Kosten:** Pay-per-use (z.B. 0,03 USD per 1K Tokens für GPT-4o)

#### 5. Anthropic (KI-Analyse & Planspiel)

**Was liefert Anthropic?**

| Feature | Modell | Verwendung |
|---------|--------|------------|
| **KI-Assistent** | `claude-3-haiku` | [[KI-Assistent|Chat]] |
| **KI-Analyse** | `claude-sonnet-4` | [[KI-Investment-Report|Magic Badge]] |
| **Planspiel** | `claude-opus-4.6` | [[Planspiel|KI-Investment-Simulation]] |

**Rate Limit:** Abhängig vom Account-Tier (typisch 50 Anfragen/Minute)

**Kosten:** Pay-per-use (z.B. 0,015 USD per 1K Tokens für Claude Sonnet 4)

**Besonderheit:** Das [[Planspiel]] nutzt Anthropic's **Web-Search-Tool** (max 3 Suchen pro Zug) für aktuelle Marktdaten.

---

### Architektur — MVVM + Singleton Services

AktienTracker folgt dem **MVVM-Pattern** mit **Singleton Services**:

**Struktur:**

```
View (SwiftUI)
  ↓
ViewModel (@MainActor ObservableObject)
  ↓
Service Singletons (.shared)
  ↓
Firebase / APIs
```

**Beispiel: Portfolio-View**

1. `PortfolioView` bindet an `@StateObject var viewModel: PortfolioViewModel`
2. `PortfolioViewModel` ruft `FirebaseDataService.shared.fetchAssets()`
3. `FirebaseDataService` holt Daten aus Firestore
4. ViewModel setzt `@Published var assets: [Asset]`
5. View re-rendert automatisch (SwiftUI Binding)

**Singleton Services (12 wichtigste):**

| Service | Alias | Zweck |
|---------|-------|-------|
| `FirebaseAuthService.shared` | `AuthManager` | Auth, Rollen, Usernames |
| `FirebaseDataService.shared` | `FirebaseManager` | CRUD für Assets/Transactions |
| `AnalyticsService.shared` | — | Firebase Analytics |
| `ErrorLogger.shared` | — | Logging (Crashlytics + OSLog) |
| `CurrencyService.shared` | — | EUR-Umrechnung |
| `YahooService.shared` | — | Marktdaten, Dividenden |
| `AlertService.shared` | — | Price Alerts |
| `SystemNotificationManager.shared` | — | macOS-Benachrichtigungen |
| `BackgroundSchedulerService.shared` | — | [[Hintergrund-Dienst]] |
| `WakeScheduler.shared` | — | IOKit Wake-Events |
| `RiskSnapshotService.shared` | — | Risiko-Snapshots |
| `PlanspielAutoPlayService.shared` | — | [[Planspiel|Auto-Play]] |

**Warum Singletons?** Vermeidet Doppel-Initialisierung von Services, zentraler Zugriffspunkt, geteilter State (z.B. Cache).

---

### Projekt-Statistiken — 261 Dateien, ~86.300 Zeilen

**Codebase-Größe:**

| Kategorie | Dateien | Zeilen | Anteil |
|-----------|---------|--------|--------|
| **Swift-Code** | ~180 | ~65.000 | 75% |
| **SwiftUI Views** | ~50 | ~15.000 | 17% |
| **Tests** | 30 | ~6.000 | 7% |
| **Dokumentation** | 1 | ~300 | <1% |
| **Gesamt** | **~261** | **~86.300** | 100% |

**Größte Dateien:**

| Datei | Zeilen | Zweck |
|-------|--------|-------|
| `HelpStrings.swift` | ~2860 | UI-Texte, Tooltips |
| `PlanspielView.swift` | ~880 | [[Planspiel|Planspiel]] UI |
| `ProFeaturesView.swift` | ~750 | 9 Super-Badges |
| `FirebaseDataService.swift` | ~720 | Firestore CRUD |
| `PortfolioCalculator.swift` | ~650 | Portfolio-Berechnungen |

**SwiftLint-Limits:**
- `file_length`: Warning 2900, Error 3050 (HelpStrings ist Grenzfall)
- `type_body_length`: Warning 900, Error 1050 (PlanspielView ist Grenzfall)
- `line_length`: Warning 200 (lange Strings werden mit `+` aufgeteilt)

---

### Firebase-Integration — 5 Services

AktienTracker nutzt **5 Firebase-Services**:

| Service | Zweck | Verwendung |
|---------|-------|------------|
| **Firebase Auth** | Nutzer-Authentifizierung | [[Login-Authentifizierung|Login]], Rollen |
| **Firestore** | NoSQL-Datenbank | Assets, Transactions, Posts, Alerts, etc. |
| **Firebase Storage** | Datei-Speicher | Avatare, PDF-Uploads |
| **Firebase Analytics** | Nutzungs-Tracking | Anonymisierte Event-Logs |
| **Firebase Crashlytics** | Crash-Reports | Fehler-Tracking, Stack-Traces |

**Firestore-Struktur (Top-Level Collections):**

```
users/{uid}/                      — Nutzer-Profile
  ├── assets/{symbol}             — Holdings
  ├── transactions/{id}           — Buy/Sell/Dividend
  ├── priceAlerts/{id}            — Price Alerts
  ├── planspiel/{mode}            — Virtuelle Portfolios
  ├── planspielMoves/{id}         — Trade-Historie
  ├── planspielPerformance/{date} — Performance-Snapshots
  └── riskAllocationHistory/{date}— Risiko-Snapshots

assets/{symbol}                   — Globale Marktdaten
posts/{id}/                       — Timeline-Posts
  ├── comments/{id}               — Kommentare (Subcollection)
  ├── likes/{id}                  — Likes (Subcollection)
  └── reports/{id}                — Reports (Subcollection)
follows/{id}                      — Follow-Beziehungen
conversations/{id}/messages/{id}  — Direct Messages
adminSettings/{doc}               — Admin-Config
```

**Warum Subcollections?** Kommentare/Likes/Reports sind 1:N Beziehungen. Subcollections vermeiden große Arrays in einem Dokument (Firestore-Limit: 1 MB pro Dokument).

---

## English

AktienTracker is based on a robust technical infrastructure with 311 tests, comprehensive security measures, and integration of multiple external APIs. The app uses modern Swift patterns and Firebase as backend.

### 311 Tests — Complete Test Coverage

AktienTracker has a **comprehensive test suite** with 311 tests (308 passed, 3 skipped).

**Test statistics:**

| Category | Number of tests | Files |
|----------|----------------|-------|
| **Utilities & Models** | 97 tests | `MathUtilitiesTests`, `PortfolioCalculatorTests`, `ScoreCalculatorTests`, `RateLimiterTests`, `UsernameValidatorTests` |
| **ViewModels** | 211 tests | 25 ViewModel test files (Attribution, Correlation, Rebalancing, Performance, etc.) |
| **Total** | **311 tests** | **30 test files** |

**Examples:**
- `MathUtilitiesTests`: 36 tests for mathematical functions (standard deviation, beta, Sharpe ratio, etc.)
- `PortfolioCalculatorTests`: 22 tests for portfolio calculations (total value, P&L, asset breakdown)
- `AttributionViewModelTests`: 16 tests for attribution analysis
- `CorrelationViewModelTests`: 13 tests for correlation calculations

**Why so many tests?** Tests ensure correctness of critical calculations (e.g., portfolio value, risk metrics). When code changes, tests immediately alert if something breaks.

---

### Test Infrastructure — Protocol-based DI

Tests use **Dependency Injection (DI)** via protocols and mocks:

**7 Protocols** in `Core/Protocols/`:
- `DataServiceProviding` (Firestore CRUD)
- `AuthServiceProviding` (Auth)
- `ChartDataProviding` (Chart data)
- `YahooServiceProviding` (Yahoo Finance API)
- `CurrencyServiceProviding` (Currency conversion)
- `PortfolioCalculatorProviding` (Portfolio calculations)
- `AlertServiceProviding` (Price alerts)

**7 Mocks** in `AktienTrackerTests/Mocks/`:
- `MockDataService`
- `MockAuthService`
- `MockChartDataService`
- `MockYahooService`
- `MockCurrencyService`
- `MockPortfolioCalculator`
- `MockAlertService`

**TestFactory** in `Helpers/TestFactory.swift`:
- `makeAsset()` — Creates test assets with configurable values
- `makeTransaction()` — Creates test transactions
- `makeChartPoints()` — Creates chart data points
- `makePriceAlert()` — Creates price alerts

**Pattern:** ViewModels use DI via init parameters with **defaults** (production code unchanged):

```swift
@MainActor
class PortfolioViewModel: ObservableObject {
    private let dataService: DataServiceProviding

    init(dataService: DataServiceProviding = FirebaseDataService.shared) {
        self.dataService = dataService
    }
}

// Production: Uses FirebaseDataService.shared (default)
let viewModel = PortfolioViewModel()

// Tests: Uses MockDataService
let viewModel = PortfolioViewModel(dataService: MockDataService())
```

**Advantage:** No production code overhead. Tests can run isolated without real Firebase connection.

---

### Security — 7 Hardening Measures

AktienTracker implements **7 critical security measures**:

#### 1. CSV Sanitization Against Formula Injection

**Problem:** CSV exports can be interpreted as formulas by Excel. A malicious user could create an asset name like `=cmd|'/c calc'!A1` → When opening the CSV in Excel, calculator would launch (code execution!).

**Solution:** `sanitizeCSVField()` function:

```swift
func sanitizeCSVField(_ field: String) -> String {
    let dangerousPrefixes = ["=", "+", "-", "@"]
    guard let firstChar = field.first,
          dangerousPrefixes.contains(String(firstChar)) else {
        return field
    }
    return "'" + field  // Leading apostrophe makes it text
}
```

**Where used?** All CSV exports (portfolio, transactions, alerts).

#### 2. API Keys in HTTP Headers (Not URL Parameters)

**Problem:** API keys in URLs can appear in logs, browser history, or analytics tools.

**Solution:** Keys are sent as HTTP headers:

```swift
// ❌ Wrong (key in URL)
let url = "https://finnhub.io/api/v1/news?token=\(apiKey)"

// ✅ Correct (key in header)
var request = URLRequest(url: url)
request.setValue(apiKey, forHTTPHeaderField: "X-Finnhub-Token")
```

**Example:** Finnhub API uses `X-Finnhub-Token` header.

#### 3. Content Limits (Posts & Comments)

**Problem:** Extremely long posts/comments could exceed Firestore quota or destroy UI performance.

**Solution:** Limits are enforced **client-side AND in Firestore Rules**:

| Content | Limit | Where checked? |
|---------|-------|----------------|
| **Posts** | 5000 characters | Client (`SocialService`) + Firestore Rules |
| **Comments** | 2000 characters | Client (`SocialService`) + Firestore Rules |

**Firestore Rule:**
```javascript
match /posts/{postId} {
  allow create: if request.resource.data.content.size() <= 5000;
}
```

**Client validation:**
```swift
guard post.content.count <= 5000 else {
    throw AppError.invalidData("Post too long (max 5000 chars)")
}
```

#### 4. Admin Guards for Destructive Operations

**Problem:** A bug could accidentally give all users admin rights → Someone could delete the database.

**Solution:** All destructive admin functions check role **before** execution:

```swift
func deleteAllTestData() async throws {
    guard AuthManager.isAdmin else {
        throw AppError.unauthorized("Only admins can delete test data")
    }
    // Execute deletion...
}
```

**Where used?** Admin panel, moderation panel, debug center.

#### 5. Keychain for API Keys

**Problem:** API keys in UserDefaults are unencrypted and could be read by other apps.

**Solution:** Sensitive keys (Anthropic, OpenAI) are stored in **macOS Keychain**:

```swift
let query: [String: Any] = [
    kSecClass as String: kSecClassGenericPassword,
    kSecAttrAccount as String: "anthropic_api_key",
    kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlockedThisDeviceOnly,
    kSecValueData as String: key.data(using: .utf8)!
]
SecItemAdd(query as CFDictionary, nil)
```

**`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`** means:
- Key is only accessible when Mac is unlocked
- Key is NOT synced to iCloud/backup
- Maximum security

#### 6. Firestore `/usernames` Anti-Enumeration

**Problem:** If everyone can list all usernames, an attacker could scrape the entire user base.

**Solution:** `/usernames` collection has special rules:

```javascript
match /usernames/{username} {
  allow get: if true;           // Individual usernames readable
  allow list: if isSignedIn();  // List ONLY for logged-in users
}
```

**Effect:** Anonymous users can check if a specific username exists (needed for login), but cannot list all usernames.

#### 7. No PII in Logs

**Problem:** Email addresses in logs could identify users → privacy violation.

**Solution:** Logs use **only UIDs**, no emails/names:

```swift
// ❌ Wrong
ErrorLogger.shared.logInfo("User max@mustermann.de logged in")

// ✅ Correct
ErrorLogger.shared.logInfo("User \(uid) logged in")
```

**Where enforced?** `ErrorLogger` checks logs for `@` characters and warns developers.

---

### APIs — 5 External Services

AktienTracker integrates **5 external APIs** for market data and AI:

#### 1. Yahoo Finance (Primary Data Source)

**What does Yahoo Finance provide?**

| Data type | Example | Usage |
|-----------|---------|-------|
| **Current price** | AAPL: $185.23 | [[Dashboard]], [[Portfolio]] |
| **Historical prices** | AAPL 2020-2025 (daily) | Charts, backtest |
| **Dividends** | AAPL: $0.24/quarter | [[Dividenden|Dividends]] |
| **News** | "Apple releases new iPhone" | Dashboard news feed |
| **Analyst ratings** | "Strong Buy" (5 analysts) | [[Asset-Score-Ratings]] |

**Rate limit:** ~2000 requests/hour (unofficial, may change)

**Special note:** Yahoo Finance is an **unofficial API** (no official documentation). The app uses reverse-engineered endpoints. Therefore, the API can change at any time.

#### 2. FMP (Financial Modeling Prep)

**What does FMP provide?**

| Data type | Example | Usage |
|-----------|---------|-------|
| **Fundamental data** | Market cap, P/E, debt/equity | [[Asset-Score-Ratings|Asset score]] |
| **Earnings** | Q4 2025: $2.34 EPS | Dashboard "Earnings This Week" |
| **Ratings** | Upgrade from "Hold" to "Buy" | [[Asset-Score-Ratings]] |

**Rate limit:** 250 requests/day (free tier), 10,000+/day (paid)

**Cost:** Free for basic data, paid plans from $14/month

#### 3. EODHD (EOD Historical Data)

**What does EODHD provide?**

| Data type | Example | Usage |
|-----------|---------|-------|
| **Historical data** | AAPL 1980-2025 (daily) | Backtest, charts |
| **Splits** | AAPL 4:1 split on 08/31/2020 | Correct historical prices |
| **Dividends** | Complete dividend history | [[Dividenden|Dividend forecasts]] |

**Rate limit:** 20 requests/day (free), 100,000+/day (paid)

**Cost:** Free for basic data, paid from $19.99/month

#### 4. OpenAI (AI Analysis)

**What does OpenAI provide?**

| Feature | Model | Usage |
|---------|-------|-------|
| **AI assistant** | `gpt-4o-mini` | [[KI-Assistent|Chat]] |
| **AI analysis** | `gpt-4o` | [[KI-Investment-Report|Magic badge]] |

**Rate limit:** Depends on account tier (typical 10,000 tokens/minute)

**Cost:** Pay-per-use (e.g., $0.03 per 1K tokens for GPT-4o)

#### 5. Anthropic (AI Analysis & Planspiel)

**What does Anthropic provide?**

| Feature | Model | Usage |
|---------|-------|-------|
| **AI assistant** | `claude-3-haiku` | [[KI-Assistent|Chat]] |
| **AI analysis** | `claude-sonnet-4` | [[KI-Investment-Report|Magic badge]] |
| **Planspiel** | `claude-opus-4.6` | [[Planspiel|AI investment simulation]] |

**Rate limit:** Depends on account tier (typical 50 requests/minute)

**Cost:** Pay-per-use (e.g., $0.015 per 1K tokens for Claude Sonnet 4)

**Special note:** The [[Planspiel]] uses Anthropic's **web search tool** (max 3 searches per move) for current market data.

---

### Architecture — MVVM + Singleton Services

AktienTracker follows the **MVVM pattern** with **singleton services**:

**Structure:**

```
View (SwiftUI)
  ↓
ViewModel (@MainActor ObservableObject)
  ↓
Service Singletons (.shared)
  ↓
Firebase / APIs
```

**Example: Portfolio view**

1. `PortfolioView` binds to `@StateObject var viewModel: PortfolioViewModel`
2. `PortfolioViewModel` calls `FirebaseDataService.shared.fetchAssets()`
3. `FirebaseDataService` fetches data from Firestore
4. ViewModel sets `@Published var assets: [Asset]`
5. View re-renders automatically (SwiftUI binding)

**Singleton Services (12 most important):**

| Service | Alias | Purpose |
|---------|-------|---------|
| `FirebaseAuthService.shared` | `AuthManager` | Auth, roles, usernames |
| `FirebaseDataService.shared` | `FirebaseManager` | CRUD for assets/transactions |
| `AnalyticsService.shared` | — | Firebase Analytics |
| `ErrorLogger.shared` | — | Logging (Crashlytics + OSLog) |
| `CurrencyService.shared` | — | EUR conversion |
| `YahooService.shared` | — | Market data, dividends |
| `AlertService.shared` | — | Price alerts |
| `SystemNotificationManager.shared` | — | macOS notifications |
| `BackgroundSchedulerService.shared` | — | [[Hintergrund-Dienst|Background service]] |
| `WakeScheduler.shared` | — | IOKit wake events |
| `RiskSnapshotService.shared` | — | Risk snapshots |
| `PlanspielAutoPlayService.shared` | — | [[Planspiel|Auto-play]] |

**Why singletons?** Avoids double initialization of services, central access point, shared state (e.g., cache).

---

### Project Statistics — 261 Files, ~86,300 Lines

**Codebase size:**

| Category | Files | Lines | Share |
|----------|-------|-------|-------|
| **Swift code** | ~180 | ~65,000 | 75% |
| **SwiftUI views** | ~50 | ~15,000 | 17% |
| **Tests** | 30 | ~6,000 | 7% |
| **Documentation** | 1 | ~300 | <1% |
| **Total** | **~261** | **~86,300** | 100% |

**Largest files:**

| File | Lines | Purpose |
|------|-------|---------|
| `HelpStrings.swift` | ~2860 | UI texts, tooltips |
| `PlanspielView.swift` | ~880 | [[Planspiel]] UI |
| `ProFeaturesView.swift` | ~750 | 9 super badges |
| `FirebaseDataService.swift` | ~720 | Firestore CRUD |
| `PortfolioCalculator.swift` | ~650 | Portfolio calculations |

**SwiftLint limits:**
- `file_length`: Warning 2900, error 3050 (HelpStrings is borderline)
- `type_body_length`: Warning 900, error 1050 (PlanspielView is borderline)
- `line_length`: Warning 200 (long strings split with `+`)

---

### Firebase Integration — 5 Services

AktienTracker uses **5 Firebase services**:

| Service | Purpose | Usage |
|---------|---------|-------|
| **Firebase Auth** | User authentication | [[Login-Authentifizierung|Login]], roles |
| **Firestore** | NoSQL database | Assets, transactions, posts, alerts, etc. |
| **Firebase Storage** | File storage | Avatars, PDF uploads |
| **Firebase Analytics** | Usage tracking | Anonymized event logs |
| **Firebase Crashlytics** | Crash reports | Error tracking, stack traces |

**Firestore structure (top-level collections):**

```
users/{uid}/                      — User profiles
  ├── assets/{symbol}             — Holdings
  ├── transactions/{id}           — Buy/sell/dividend
  ├── priceAlerts/{id}            — Price alerts
  ├── planspiel/{mode}            — Virtual portfolios
  ├── planspielMoves/{id}         — Trade history
  ├── planspielPerformance/{date} — Performance snapshots
  └── riskAllocationHistory/{date}— Risk snapshots

assets/{symbol}                   — Global market data
posts/{id}/                       — Timeline posts
  ├── comments/{id}               — Comments (subcollection)
  ├── likes/{id}                  — Likes (subcollection)
  └── reports/{id}                — Reports (subcollection)
follows/{id}                      — Follow relationships
conversations/{id}/messages/{id}  — Direct messages
adminSettings/{doc}               — Admin config
```

**Why subcollections?** Comments/likes/reports are 1:N relationships. Subcollections avoid large arrays in one document (Firestore limit: 1 MB per document).
