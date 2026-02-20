# Login & Authentifizierung

## Deutsch

AktienTracker nutzt **Firebase Authentication** für die Nutzer-Verwaltung. Das System bietet Email/Passwort-Login, Passwort-Zurücksetzen und ein ausgeklügeltes 5-Tier-Rollen-System.

### Email/Passwort-Login

**Wie funktioniert der Login?**

1. **Registrierung:**
   - Email-Adresse eingeben (muss gültig sein, z.B. `user@example.com`)
   - Passwort erstellen (mindestens 6 Zeichen)
   - Optional: Username festlegen (3-20 Zeichen, siehe unten)
   - Firebase erstellt einen Account mit UID (Unique User ID)
   - Rolle wird automatisch auf `user` gesetzt

2. **Login:**
   - Email und Passwort eingeben
   - Firebase prüft die Credentials
   - Bei Erfolg: `FirebaseAuthService.shared.currentUser` wird gesetzt
   - `isBanned`-Check: Gebannte Nutzer werden sofort ausgeloggt (siehe unten)
   - App navigiert zum [[Dashboard]]

3. **Passwort-Zurücksetzen:**
   - Auf "Passwort vergessen?" klicken
   - Email-Adresse eingeben
   - Firebase sendet eine Email mit Reset-Link
   - Link klicken → neues Passwort festlegen
   - Mit neuem Passwort einloggen

**Beispiel:** Sie registrieren sich mit `max@mustermann.de`. Firebase erstellt eine UID wie `abc123xyz` und speichert Ihr Profil in Firestore unter `users/abc123xyz`. Ihre Rolle ist `user` — Sie können bis zu 10 Assets tracken.

---

### Username-Validierung

Jeder Nutzer kann einen **optionalen Username** festlegen. Der Username wird in den [[Soziale-Funktionen|Sozialen Funktionen]] angezeigt (Posts, Kommentare, Messages).

**Regeln für Usernames:**

| Regel | Beschreibung | Beispiel |
|-------|--------------|----------|
| **Länge** | 3-20 Zeichen | ✅ `max_trader` (11 Zeichen) ❌ `ab` (zu kurz) ❌ `diesisteinzulangername` (zu lang) |
| **Zeichen** | Nur Alphanumerisch (a-z, A-Z, 0-9) + Unterstrich (`_`) | ✅ `Max_123` ❌ `Max.Mustermann` (Punkt nicht erlaubt) ❌ `Max Müller` (Leerzeichen + Umlaut) |
| **Einzigartig** | Jeder Username kann nur einmal vergeben werden | ✅ `trader_one` (noch frei) ❌ `trader_one` (schon vergeben) |
| **Keine Änderung** | Einmal gesetzt, kann der Username nicht mehr geändert werden | — |

**Wie funktioniert der Einzigartigkeits-Check?**

Firestore hat eine spezielle Collection `/usernames`:

```
usernames/{username}
  - uid: String (UID des Nutzers)
  - createdAt: Timestamp
```

**Ablauf:**
1. Nutzer gibt Username ein (z.B. `max_trader`)
2. App prüft: Existiert `/usernames/max_trader`?
   - **Ja** → "Username bereits vergeben" Fehlermeldung
   - **Nein** → Username ist frei
3. Bei Registrierung: Dokument `/usernames/max_trader` wird erstellt mit `uid` des Nutzers
4. Gleichzeitig: `users/{uid}` bekommt Feld `username: "max_trader"`

**Wichtig:** Die `/usernames` Collection ist **öffentlich lesbar** (`get` erlaubt für alle), aber **nicht listbar** (`list` nur für authentifizierte Nutzer). Das verhindert Username-Enumeration (jemand könnte sonst alle Usernames abgrasen).

---

### 5-Tier-Rollen-System

Jeder Nutzer hat eine **Rolle** (auch "Tier" genannt), die bestimmt, welche Features zugänglich sind:

| Rolle | Assets | Realtime-Daten | KI-Analyse | Besonderheiten | Preis |
|-------|--------|----------------|------------|----------------|-------|
| **user** | Max 10 | ❌ | ❌ | Basis-Features | Kostenlos |
| **plus** | Max 50 | ✅ | ❌ | Export, Nachrichten, erweiterte Charts | 4,99€/Monat |
| **premium** | Unbegrenzt | ✅ | ✅ | Alle Features inkl. KI | 9,99€/Monat |
| **moderator** | Unbegrenzt | ✅ | ✅ | Content-Moderation | — |
| **admin** | Unbegrenzt | ✅ | ✅ | Voller System-Zugriff | — |

**Wie werden Rollen geprüft?**

Der Code nutzt **Helper-Properties** auf `FirebaseAuthService.shared`:

```swift
// Admin-only
if AuthManager.isAdmin {
    // Admin-Panel anzeigen
}

// Moderator ODER Admin
if AuthManager.isModerator {
    // Moderations-Panel anzeigen
}

// Premium, Moderator ODER Admin
if AuthManager.hasPremiumFeatures {
    // KI-Analyse freischalten
}

// Plus, Premium, Moderator ODER Admin
if AuthManager.hasBasicPlusFeatures {
    // CSV-Export freischalten
}
```

**Beispiel:** Sie sind `plus`. `AuthManager.hasPremiumFeatures` → `false` (KI gesperrt). `AuthManager.hasBasicPlusFeatures` → `true` (Export freigegeben).

**Rollen-Vergabe:**
- `user` → Automatisch bei Registrierung
- `plus` / `premium` → Nach Abo-Kauf via [[Subscription|PayPal]] durch Admin
- `moderator` / `admin` → Manuell durch Admin im [[Admin-Moderation|Admin-Panel]]

**Firestore-Struktur:**
```
users/{uid}
  - email: String
  - username: String? (optional)
  - role: String (user / plus / premium / moderator / admin)
  - isBanned: Bool (default: false)
  - createdAt: Timestamp
  - subscription: { plan, status, startDate, endDate } (siehe Subscription)
```

---

### Gebannte Nutzer — Automatischer Sign-Out

Wenn ein Nutzer gegen die Nutzungsbedingungen verstößt, kann ein [[Admin-Moderation|Moderator oder Admin]] ihn **bannen**.

**Was passiert beim Ban?**

1. Admin/Moderator setzt `users/{uid}: isBanned: true` + `bannedAt: Timestamp`
2. Beim nächsten Login prüft `FirebaseAuthService.fetchUserData()`:
   ```swift
   if isBanned {
       await signOut()  // Sofortiger Sign-Out
       throw AppError.authError("Account gesperrt")
   }
   ```
3. Nutzer wird ausgeloggt und kann sich nicht mehr einloggen
4. Fehlermeldung: "Ihr Account wurde gesperrt. Kontaktieren Sie den Support."

**Warum sofortiger Sign-Out?** Gebannte Nutzer sollen keinen Zugriff auf die App haben, auch wenn sie schon eingeloggt waren.

**Wie entsperrt man einen gebannten Nutzer?**
- Admin geht ins [[Admin-Moderation|Admin-Panel]]
- Nutzer suchen (per Email/UID/Username)
- Auf "Unban" klicken → `isBanned: false`
- Nutzer kann sich wieder einloggen

---

### Sicherheit — Keine PII in Logs

**PII** (Personally Identifiable Information) sind persönliche Daten wie Email-Adressen, Namen, Telefonnummern.

**Regel:** Logs dürfen **niemals** PII enthalten. Stattdessen wird die **UID** verwendet.

**Beispiel:**

❌ **Falsch:**
```swift
ErrorLogger.shared.logInfo("User max@mustermann.de logged in")
```

✅ **Richtig:**
```swift
ErrorLogger.shared.logInfo("User \(uid) logged in")
// z.B. "User abc123xyz logged in"
```

**Warum?** Logs können von Admins eingesehen werden (im [[Admin-Moderation|Debug Center]]). Wenn Logs Emails enthalten, könnten Admins Nutzer identifizieren und missbrauchen. UIDs sind anonym.

**Weitere Sicherheitsmaßnahmen:**
- **Keychain:** API-Keys (Anthropic, OpenAI) werden im macOS Keychain gespeichert mit `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` (nur zugänglich, wenn Mac entsperrt)
- **Firestore Rules:** Nutzer können nur ihre eigenen Daten lesen/schreiben (außer Admin)
- **Admin-Guards:** Alle destruktiven Admin-Funktionen prüfen `guard isAdmin` / `guard isModerator` vor Ausführung

---

### Firestore Security Rules — `/usernames` Collection

Die `/usernames` Collection hat spezielle Rules:

```javascript
match /usernames/{username} {
  // Jeder kann einzelne Usernames lesen (für Login-Check)
  allow get: if true;

  // Nur authentifizierte Nutzer können listen (Anti-Enumeration)
  allow list: if request.auth != null;

  // Nur der Besitzer kann erstellen (bei Registrierung)
  allow create: if request.auth != null
                && request.resource.data.uid == request.auth.uid;

  // Keine Updates oder Deletes (Username ist permanent)
  allow update, delete: if false;
}
```

**Warum diese Rules?**
- **`get: if true`** → Jeder kann prüfen, ob ein Username existiert (nötig für Login mit Username)
- **`list: if request.auth != null`** → Nur eingeloggte Nutzer können alle Usernames auflisten. Das verhindert, dass anonyme Angreifer die gesamte Username-Liste abgrasen.
- **`create: if uid == request.auth.uid`** → Nur der eigene UID darf eingetragen werden (verhindert Impersonation)
- **`update/delete: if false`** → Einmal gesetzt, ist der Username permanent

---

### Session-Management

**Wie lange bleibt man eingeloggt?**
- Firebase Auth nutzt **Token-basierte Sessions** mit automatischer Erneuerung
- Token wird automatisch erneuert, solange die App läuft
- Bei App-Neustart: Automatischer Re-Login via gespeichertes Token

**Session-Timeout → UI-Sperre (nicht Logout)**

Wenn Sie die App längere Zeit nicht benutzen, wird die **UI gesperrt** — aber Sie werden **nicht** ausgeloggt. Das ist ein wichtiger Unterschied:

| Konzept | Auslöser | Was passiert? |
|---------|----------|---------------|
| **UI-Sperre** | Session-Timeout (z.B. 60 Min. Inaktivität) | Login-Screen mit Passwort-Feld wird angezeigt. Firebase-Token bleibt aktiv. [[Hintergrund-Dienst\|Background-Tasks]] (Auto-Play, Alerts, Snapshots) laufen weiter. |
| **Vollständiger Logout** | Manuelles Abmelden oder "Vollständig abmelden" auf dem Sperr-Screen | `Auth.auth().signOut()` wird aufgerufen. Firebase-Token wird gelöscht. Alle Background-Tasks stoppen. |

**Entsperren:**
1. Passwort eingeben → Firebase re-authentifiziert (`reauthenticate()`)
2. Bei Erfolg: UI wird entsperrt, Session-Timer wird zurückgesetzt
3. Alternativ: "Vollständig abmelden" → Voller Logout, zurück zur Login-Seite

**Warum UI-Sperre statt Logout?** Der [[Hintergrund-Dienst]] führt automatische Aufgaben aus (Kurs-Updates, Planspiel Auto-Play). Wenn der Session-Timeout einen vollständigen Logout durchführen würde, könnten diese Tasks nicht mehr laufen — der Mac würde aufwachen, feststellen dass kein User eingeloggt ist, und nichts tun.

**Was passiert bei Netzwerk-Unterbrechung?**
- Firebase hat **Offline-Persistenz** → Nutzer bleibt lokal eingeloggt
- Firestore-Daten werden aus dem Cache geladen
- Sobald Netzwerk zurück: Automatische Sync

**Wie loggt man sich vollständig aus?**
- Sidebar → "[[Einstellungen]]" → "Abmelden" Button
- Oder: Auf dem Sperr-Screen → "Vollständig abmelden"
- `FirebaseAuthService.shared.signOut()` wird aufgerufen
- Lokaler Cache wird gelöscht, Firebase-Token gelöscht
- App navigiert zurück zur Login-View

---

## English

AktienTracker uses **Firebase Authentication** for user management. The system offers email/password login, password reset, and a sophisticated 5-tier role system.

### Email/Password Login

**How does login work?**

1. **Registration:**
   - Enter email address (must be valid, e.g., `user@example.com`)
   - Create password (at least 6 characters)
   - Optional: Set username (3-20 characters, see below)
   - Firebase creates an account with UID (Unique User ID)
   - Role is automatically set to `user`

2. **Login:**
   - Enter email and password
   - Firebase checks credentials
   - On success: `FirebaseAuthService.shared.currentUser` is set
   - `isBanned` check: Banned users are immediately logged out (see below)
   - App navigates to [[Dashboard]]

3. **Password Reset:**
   - Click "Forgot password?"
   - Enter email address
   - Firebase sends an email with reset link
   - Click link → set new password
   - Login with new password

**Example:** You register with `max@mustermann.de`. Firebase creates a UID like `abc123xyz` and stores your profile in Firestore under `users/abc123xyz`. Your role is `user` — you can track up to 10 assets.

---

### Username Validation

Each user can set an **optional username**. The username is displayed in [[Soziale-Funktionen|Social Features]] (posts, comments, messages).

**Rules for Usernames:**

| Rule | Description | Example |
|------|-------------|---------|
| **Length** | 3-20 characters | ✅ `max_trader` (11 characters) ❌ `ab` (too short) ❌ `thisistoolongusername` (too long) |
| **Characters** | Only alphanumeric (a-z, A-Z, 0-9) + underscore (`_`) | ✅ `Max_123` ❌ `Max.Mustermann` (period not allowed) ❌ `Max Müller` (space + umlaut) |
| **Unique** | Each username can only be assigned once | ✅ `trader_one` (still available) ❌ `trader_one` (already taken) |
| **No changes** | Once set, username cannot be changed | — |

**How does uniqueness check work?**

Firestore has a special collection `/usernames`:

```
usernames/{username}
  - uid: String (UID of the user)
  - createdAt: Timestamp
```

**Process:**
1. User enters username (e.g., `max_trader`)
2. App checks: Does `/usernames/max_trader` exist?
   - **Yes** → "Username already taken" error message
   - **No** → Username is available
3. On registration: Document `/usernames/max_trader` is created with user's `uid`
4. Simultaneously: `users/{uid}` gets field `username: "max_trader"`

**Important:** The `/usernames` collection is **publicly readable** (`get` allowed for all), but **not listable** (`list` only for authenticated users). This prevents username enumeration (someone could otherwise scrape all usernames).

---

### 5-Tier Role System

Each user has a **role** (also called "tier") that determines which features are accessible:

| Role | Assets | Realtime data | AI analysis | Special features | Price |
|------|--------|---------------|-------------|------------------|-------|
| **user** | Max 10 | ❌ | ❌ | Basic features | Free |
| **plus** | Max 50 | ✅ | ❌ | Export, messages, advanced charts | €4.99/month |
| **premium** | Unlimited | ✅ | ✅ | All features incl. AI | €9.99/month |
| **moderator** | Unlimited | ✅ | ✅ | Content moderation | — |
| **admin** | Unlimited | ✅ | ✅ | Full system access | — |

**How are roles checked?**

The code uses **helper properties** on `FirebaseAuthService.shared`:

```swift
// Admin-only
if AuthManager.isAdmin {
    // Show admin panel
}

// Moderator OR admin
if AuthManager.isModerator {
    // Show moderation panel
}

// Premium, moderator OR admin
if AuthManager.hasPremiumFeatures {
    // Unlock AI analysis
}

// Plus, premium, moderator OR admin
if AuthManager.hasBasicPlusFeatures {
    // Unlock CSV export
}
```

**Example:** You are `plus`. `AuthManager.hasPremiumFeatures` → `false` (AI locked). `AuthManager.hasBasicPlusFeatures` → `true` (export unlocked).

**Role assignment:**
- `user` → Automatically at registration
- `plus` / `premium` → After subscription purchase via [[Subscription|PayPal]] by admin
- `moderator` / `admin` → Manually by admin in [[Admin-Moderation|Admin Panel]]

**Firestore structure:**
```
users/{uid}
  - email: String
  - username: String? (optional)
  - role: String (user / plus / premium / moderator / admin)
  - isBanned: Bool (default: false)
  - createdAt: Timestamp
  - subscription: { plan, status, startDate, endDate } (see Subscription)
```

---

### Banned Users — Automatic Sign-Out

If a user violates the terms of service, a [[Admin-Moderation|moderator or admin]] can **ban** them.

**What happens on ban?**

1. Admin/moderator sets `users/{uid}: isBanned: true` + `bannedAt: Timestamp`
2. On next login, `FirebaseAuthService.fetchUserData()` checks:
   ```swift
   if isBanned {
       await signOut()  // Immediate sign-out
       throw AppError.authError("Account banned")
   }
   ```
3. User is logged out and cannot log back in
4. Error message: "Your account has been banned. Contact support."

**Why immediate sign-out?** Banned users should have no access to the app, even if they were already logged in.

**How to unban a banned user?**
- Admin goes to [[Admin-Moderation|Admin Panel]]
- Search for user (by email/UID/username)
- Click "Unban" → `isBanned: false`
- User can log in again

---

### Security — No PII in Logs

**PII** (Personally Identifiable Information) are personal data like email addresses, names, phone numbers.

**Rule:** Logs must **never** contain PII. Instead, the **UID** is used.

**Example:**

❌ **Wrong:**
```swift
ErrorLogger.shared.logInfo("User max@mustermann.de logged in")
```

✅ **Correct:**
```swift
ErrorLogger.shared.logInfo("User \(uid) logged in")
// e.g., "User abc123xyz logged in"
```

**Why?** Logs can be viewed by admins (in the [[Admin-Moderation|Debug Center]]). If logs contain emails, admins could identify and misuse users. UIDs are anonymous.

**Other security measures:**
- **Keychain:** API keys (Anthropic, OpenAI) are stored in macOS Keychain with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` (only accessible when Mac is unlocked)
- **Firestore Rules:** Users can only read/write their own data (except admin)
- **Admin guards:** All destructive admin functions check `guard isAdmin` / `guard isModerator` before execution

---

### Firestore Security Rules — `/usernames` Collection

The `/usernames` collection has special rules:

```javascript
match /usernames/{username} {
  // Anyone can read individual usernames (for login check)
  allow get: if true;

  // Only authenticated users can list (anti-enumeration)
  allow list: if request.auth != null;

  // Only the owner can create (at registration)
  allow create: if request.auth != null
                && request.resource.data.uid == request.auth.uid;

  // No updates or deletes (username is permanent)
  allow update, delete: if false;
}
```

**Why these rules?**
- **`get: if true`** → Anyone can check if a username exists (needed for login with username)
- **`list: if request.auth != null`** → Only logged-in users can list all usernames. This prevents anonymous attackers from scraping the entire username list.
- **`create: if uid == request.auth.uid`** → Only own UID may be entered (prevents impersonation)
- **`update/delete: if false`** → Once set, username is permanent

---

### Session Management

**How long does one stay logged in?**
- Firebase Auth uses **token-based sessions** with automatic renewal
- Token is automatically renewed as long as the app is running
- On app restart: Automatic re-login via stored token

**Session Timeout → UI Lock (not Logout)**

When you don't use the app for a while, the **UI is locked** — but you are **not** logged out. This is an important distinction:

| Concept | Trigger | What happens? |
|---------|---------|---------------|
| **UI Lock** | Session timeout (e.g., 60 min inactivity) | Lock screen with password field is shown. Firebase token remains active. [[Hintergrund-Dienst|Background tasks]] (auto-play, alerts, snapshots) continue running. |
| **Full Logout** | Manual sign-out or "Sign out completely" on lock screen | `Auth.auth().signOut()` is called. Firebase token is deleted. All background tasks stop. |

**Unlocking:**
1. Enter password → Firebase re-authenticates (`reauthenticate()`)
2. On success: UI is unlocked, session timer is reset
3. Alternatively: "Sign out completely" → Full logout, back to login page

**Why UI lock instead of logout?** The [[Hintergrund-Dienst|background service]] performs automatic tasks (price updates, Planspiel auto-play). If the session timeout performed a full logout, these tasks could no longer run — the Mac would wake up, find no user logged in, and do nothing.

**What happens on network interruption?**
- Firebase has **offline persistence** → user stays logged in locally
- Firestore data is loaded from cache
- Once network returns: Automatic sync

**How to fully log out?**
- Sidebar → "[[Einstellungen|Settings]]" → "Sign Out" button
- Or: On the lock screen → "Sign out completely"
- `FirebaseAuthService.shared.signOut()` is called
- Local cache is cleared, Firebase token deleted
- App navigates back to login view
