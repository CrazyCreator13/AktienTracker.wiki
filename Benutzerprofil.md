# Benutzerprofil / User Profile

## Deutsch

Im **Benutzerprofil** verwalten Sie Ihre persoenlichen Daten, Ihr Abonnement und Ihren Account. Hier finden Sie auch DSGVO-konforme Optionen fuer Datenexport und Kontoloeschung.

---

### Profil-Anzeige

Das Profil zeigt Ihnen auf einen Blick alle wichtigen Konto-Informationen:

| Feld | Beschreibung | Beispiel |
|------|-------------|----------|
| **Benutzername** | Ihr eindeutiger Name in der Community | `investor_max` |
| **E-Mail** | Ihre registrierte E-Mail-Adresse | `max@example.com` |
| **User-ID** | Ihre eindeutige Benutzer-ID (nicht aenderbar) | `abc123xyz` |
| **Mitgliedschafts-Tier** | Ihr aktuelles Abonnement | Free / Plus / Premium |
| **Asset-Limit** | Maximale Anzahl verwaltbarer Wertpapiere | 10 / 50 / Unbegrenzt |

---

### Avatar-Verwaltung

Personalisieren Sie Ihr Profil mit einem eigenen Avatar-Bild.

**Anforderungen:**
- **Maximale Dateigroesse**: 5 MB
- **Unterstuetzte Formate**: JPEG, PNG
- **Automatische Skalierung**: Das Bild wird auf 800 x 800 Pixel skaliert
- **Zuschnitt**: Quadratischer Ausschnitt (wird als runder Avatar angezeigt)

Um Ihren Avatar zu aendern, klicken Sie auf das aktuelle Profilbild und waehlen ein neues Bild aus. Das alte Bild wird sofort ersetzt.

---

### Benutzername aendern

Ihr Benutzername ist Ihre Identitaet in der Community (siehe [[Soziale-Funktionen]]).

**Regeln fuer Benutzernamen:**
- **Laenge**: 3-20 Zeichen
- **Erlaubte Zeichen**: Buchstaben (a-z, A-Z), Ziffern (0-9), Unterstrich (`_`) und Punkt (`.`)
- **Eindeutigkeit**: Der Name darf nicht bereits von einem anderen Nutzer verwendet werden
- **Pruefung**: Die Verfuegbarkeit wird in Echtzeit geprueft

---

### Passwort zuruecksetzen

Wenn Sie Ihr Passwort vergessen haben oder es aendern moechten:

1. Klicken Sie auf "Passwort zuruecksetzen"
2. Eine E-Mail mit einem Zuruecksetzungslink wird an Ihre registrierte Adresse gesendet
3. Folgen Sie dem Link in der E-Mail
4. Legen Sie ein neues Passwort fest

> **Hinweis:** Der Zuruecksetzungslink ist zeitlich begrenzt gueltig. Pruefen Sie auch Ihren Spam-Ordner, falls die E-Mail nicht ankommt.

---

### Portfolio zuruecksetzen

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

### Konto loeschen

Die **permanente Loeschung** Ihres gesamten Kontos — konform mit **DSGVO Art. 17** (Recht auf Loeschung).

**Was wird geloescht?**
- Alle persoenlichen Daten (Name, E-Mail, Avatar)
- Alle Portfolio-Daten (Assets, Transaktionen, Watchlist)
- Alle Community-Daten (Posts, Kommentare, Likes, Follower)
- Alle Nachrichten und Konversationen
- Alle Einstellungen und Praeferenzen
- Der API-Key aus dem macOS Keychain

**Ablauf:**
1. Bestaetigen Sie die Loeschung mit Ihrem Passwort
2. Die Loeschung wird sofort durchgefuehrt
3. Sie werden automatisch abgemeldet
4. Eine Wiederherstellung ist **nicht moeglich**

> **Wichtig:** Erstellen Sie vor der Kontoloeschung einen Datenexport, wenn Sie Ihre Daten aufbewahren moechten.

---

### Datenexport (DSGVO Art. 15)

Konform mit **DSGVO Art. 15** (Recht auf Auskunft) koennen Sie eine vollstaendige Kopie aller Ihrer gespeicherten Daten anfordern.

**Der Export enthaelt:**
- Persoenliche Daten (Profil, E-Mail)
- Alle Assets und Transaktionen
- Watchlist und Kursalarme
- Community-Daten (Posts, Kommentare, Follower)
- Nachrichten
- Einstellungen

Die Daten werden als JSON-Datei exportiert und koennen auf Ihrem Mac gespeichert werden.

---

### Abonnement-Info

Hier sehen Sie Details zu Ihrem aktuellen Abonnement:
- **Aktueller Tier**: Free, Plus oder Premium
- **Ablaufdatum**: Wann Ihr Abonnement endet (bei Plus/Premium)
- **Verlaengerungsoptionen**: Upgrade oder Verlaengerung Ihres Tiers

---

### Abo-Tiers im Ueberblick

| Tier | Preis | Max. Assets | Besonderheiten |
|------|-------|-------------|---------------|
| **Free** | Kostenlos | 10 | Basis-Portfolio-Verwaltung, verzoegerte Marktdaten, einfache Charts |
| **Plus** | 4,99 EUR/Monat | 50 | Echtzeit-Daten, PDF-Import, erweiterte Charts (SMA, EMA, RSI, MACD, Bollinger), Asset Score, Direktnachrichten |
| **Premium** | 9,99 EUR/Monat | Unbegrenzt | Alle Features: KI-Analyse, KI-Assistent, Dividenden-Kalender, Rebalancing, Korrelation, Position Sizing, Monte Carlo, Backtest, Sektor-Rotation, Preis-Alarme |

**Welches Tier passt zu mir?**

- **Free** ist perfekt zum Ausprobieren und fuer Einsteiger mit wenigen Positionen
- **Plus** eignet sich fuer aktive Anleger, die technische Analyse und mehr Assets benoetigen
- **Premium** ist fuer ernsthafte Investoren, die alle Analyse-Tools und KI-Features nutzen moechten

---

### Verwandte Seiten

- [[Soziale-Funktionen]] — Community-Timeline, Direktnachrichten und oeffentliche Profile
- [[Einstellungen]] — App-Konfiguration, KI-Einstellungen und Session-Timeout
- [[Import-Export]] — Daten-Backup und -Wiederherstellung

---

## English

In the **User Profile** you manage your personal data, subscription, and account. Here you also find GDPR-compliant options for data export and account deletion.

---

### Profile Display

The profile shows you all important account information at a glance:

| Field | Description | Example |
|-------|------------|---------|
| **Username** | Your unique name in the community | `investor_max` |
| **Email** | Your registered email address | `max@example.com` |
| **User ID** | Your unique user ID (not changeable) | `abc123xyz` |
| **Membership tier** | Your current subscription | Free / Plus / Premium |
| **Asset limit** | Maximum number of manageable securities | 10 / 50 / Unlimited |

---

### Avatar Management

Personalize your profile with a custom avatar image.

**Requirements:**
- **Maximum file size**: 5 MB
- **Supported formats**: JPEG, PNG
- **Automatic scaling**: The image is scaled to 800 x 800 pixels
- **Cropping**: Square crop (displayed as a round avatar)

To change your avatar, click on the current profile picture and select a new image. The old image is replaced immediately.

---

### Change Username

Your username is your identity in the community (see [[Soziale-Funktionen|Social Features]]).

**Username rules:**
- **Length**: 3-20 characters
- **Allowed characters**: Letters (a-z, A-Z), digits (0-9), underscore (`_`) and period (`.`)
- **Uniqueness**: The name must not already be used by another user
- **Validation**: Availability is checked in real-time

---

### Reset Password

If you have forgotten your password or want to change it:

1. Click "Reset Password"
2. An email with a reset link is sent to your registered address
3. Follow the link in the email
4. Set a new password

> **Note:** The reset link is valid for a limited time. Also check your spam folder if the email does not arrive.

---

### Reset Portfolio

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

### Delete Account

The **permanent deletion** of your entire account — compliant with **GDPR Art. 17** (Right to Erasure).

**What is deleted?**
- All personal data (name, email, avatar)
- All portfolio data (assets, transactions, watchlist)
- All community data (posts, comments, likes, followers)
- All messages and conversations
- All settings and preferences
- The API key from macOS Keychain

**Process:**
1. Confirm deletion with your password
2. Deletion is executed immediately
3. You are automatically logged out
4. Recovery is **not possible**

> **Important:** Create a data export before deleting your account if you want to keep your data.

---

### Data Export (GDPR Art. 15)

Compliant with **GDPR Art. 15** (Right of Access), you can request a complete copy of all your stored data.

**The export includes:**
- Personal data (profile, email)
- All assets and transactions
- Watchlist and price alerts
- Community data (posts, comments, followers)
- Messages
- Settings

Data is exported as a JSON file and can be saved to your Mac.

---

### Subscription Info

Here you see details about your current subscription:
- **Current tier**: Free, Plus, or Premium
- **Expiration date**: When your subscription ends (for Plus/Premium)
- **Renewal options**: Upgrade or extend your tier

---

### Subscription Tiers Overview

| Tier | Price | Max. Assets | Key Features |
|------|-------|-------------|-------------|
| **Free** | Free | 10 | Basic portfolio management, delayed market data, simple charts |
| **Plus** | 4.99 EUR/month | 50 | Real-time data, PDF import, advanced charts (SMA, EMA, RSI, MACD, Bollinger), Asset Score, direct messages |
| **Premium** | 9.99 EUR/month | Unlimited | All features: AI analysis, AI assistant, dividend calendar, rebalancing, correlation, position sizing, Monte Carlo, backtest, sector rotation, price alerts |

**Which tier is right for me?**

- **Free** is perfect for trying out the app and for beginners with few positions
- **Plus** is suitable for active investors who need technical analysis and more assets
- **Premium** is for serious investors who want to use all analysis tools and AI features

---

### Related Pages

- [[Soziale-Funktionen|Social Features]] — Community timeline, direct messages, and public profiles
- [[Einstellungen|Settings]] — App configuration, AI settings, and session timeout
- [[Import-Export]] — Data backup and restoration
