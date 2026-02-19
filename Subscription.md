# Subscription & Paywall

## Deutsch

AktienTracker nutzt ein **5-Tier-Rollen-System** mit kostenpflichtigen Abonnements für erweiterte Features. Die App bietet grundlegende Funktionen kostenlos (Tier "user"), während Plus und Premium zusätzliche Features freischalten.

### 4 Abo-Pläne

Es gibt **4 kostenpflichtige Abo-Pläne**:

| Plan | Preis | Jährliche Kosten | Ersparnis | Tier |
|------|-------|------------------|-----------|------|
| **Plus Monatlich** | 4,99€/Monat | 59,88€ | — | `plus` |
| **Plus Jährlich** | 49,99€/Jahr | 49,99€ | **9,89€** (16,5%) | `plus` |
| **Premium Monatlich** | 9,99€/Monat | 119,88€ | — | `premium` |
| **Premium Jährlich** | 99,99€/Jahr | 99,99€ | **19,89€** (16,5%) | `premium` |

**Warum jährlich?** Die jährlichen Pläne bieten eine Ersparnis von ca. 16,5% gegenüber monatlicher Zahlung.

---

### 5-Tier-Rollen-System

Jeder Nutzer hat eine **Rolle** (Tier), die bestimmt, welche Features zugänglich sind:

| Rolle | Assets | Realtime-Daten | KI-Analyse | Besonderheiten | Preis |
|-------|--------|----------------|------------|----------------|-------|
| **user** | Max 10 | ❌ | ❌ | Basis-Features | Kostenlos |
| **plus** | Max 50 | ✅ | ❌ | Export, Nachrichten, erweiterte Charts | 4,99€/Monat |
| **premium** | Unbegrenzt | ✅ | ✅ | Alle Features inkl. KI-Analyse | 9,99€/Monat |
| **moderator** | Unbegrenzt | ✅ | ✅ | Content-Moderation | — |
| **admin** | Unbegrenzt | ✅ | ✅ | Voller System-Zugriff | — |

**Hinweis:** Moderator und Admin sind spezielle Rollen, die von Admins manuell vergeben werden. Sie sind nicht käuflich.

---

### Feature-Vergleich pro Tier

**Was bietet jedes Tier?**

#### User (Kostenlos)
- ✅ [[Dashboard]]
- ✅ [[Portfolio]] (max 10 Assets)
- ✅ [[Transaktionen]] hinzufügen/bearbeiten
- ✅ [[Watchlist]] (max 10 Einträge)
- ✅ Basis-Charts (ohne technische Indikatoren)
- ❌ Keine Realtime-Daten (60s Cache)
- ❌ Keine KI-Features
- ❌ Kein Export
- ❌ Keine Nachrichten

**Beispiel:** Sie möchten AktienTracker ausprobieren. Mit dem kostenlosen Tier können Sie bis zu 10 Aktien tracken, Transaktionen erfassen und das Portfolio analysieren — perfekt für Einsteiger.

#### Plus (4,99€/Monat)
- ✅ Alles aus "User"
- ✅ **Bis zu 50 Assets**
- ✅ **Realtime-Daten** (60s Auto-Refresh während Handelszeiten)
- ✅ **CSV/PDF-Export** ([[Import-Export]])
- ✅ **Direct Messages** ([[Soziale-Funktionen]])
- ✅ **Advanced Charts** mit technischen Indikatoren
- ✅ **Markt-News** im Dashboard
- ✅ **Earnings-Kalender**
- ❌ Keine KI-Features

**Beispiel:** Sie haben ein diversifiziertes Portfolio mit 30 Positionen und möchten Ihre Daten exportieren sowie mit anderen Nutzern chatten.

#### Premium (9,99€/Monat)
- ✅ Alles aus "Plus"
- ✅ **Unbegrenzte Assets**
- ✅ **[[KI-Investment-Report]]** (Magic Badge)
- ✅ **[[KI-Assistent]]** (Chat mit Claude/GPT)
- ✅ **[[Planspiel]]** (KI-Investment-Simulation)
- ✅ **9 Super-Badges** (alle Profi-Features)
  - [[Dashboard|Marktkalender]]: Marktübersicht + Dividenden-Kalender
  - [[Portfolio|Portfolio-Struktur]]: Asset-Aufteilung + Sektoren-Regionen + Marktkapitalisierung
  - [[Dashboard|Performance]]: Zeitreihe + Monte Carlo + Backtest
  - [[Risiko-Analyse|Risiko-Center]]: Kennzahlen + Risikobudget + Historische Korrelation
  - [[Asset-Score-Ratings|Asset-Bewertung]]: Asset-Score + Screening
  - [[Rebalancing-Attribution|Trading-Assistent]]: Rebalancing + Attribution + Position Sizing
  - [[Korrelation|Korrelations-Heatmap]]
  - [[Dashboard|Backtest]]
  - [[KI-Investment-Report|Magic]]

**Beispiel:** Sie sind aktiver Trader mit 100+ Positionen und möchten KI-gestützte Analysen, Backtests und automatische Portfolio-Optimierung.

#### Moderator / Admin
- ✅ Alles aus "Premium"
- ✅ **[[Admin-Moderation|Moderations-Panel]]** (nur Moderator/Admin)
- ✅ **[[Admin-Moderation|Admin-Panel]]** (nur Admin)
- ✅ **[[Admin-Moderation|Debug Center]]** (nur Admin)
- ✅ **[[Admin-Moderation|API Inspector]]** (nur Admin)

---

### PayPal-Integration (manueller Ablauf)

AktienTracker nutzt **PayPal** als Zahlungsanbieter. Da es keine vollautomatische Integration gibt, läuft der Prozess manuell ab:

**4 Schritte zum Abo:**

| Schritt | Was passiert? | Wer macht was? |
|---------|---------------|----------------|
| **1. Kauf initiieren** | Nutzer wählt einen Abo-Plan und klickt "Kaufen" | Nutzer |
| **2. PayPal-Link öffnen** | Ein Browser-Fenster öffnet sich mit PayPal-Checkout | Automatisch |
| **3. Zahlung bestätigen** | Nutzer zahlt via PayPal → PayPal-Transaction-ID wird generiert | Nutzer + PayPal |
| **4. Admin-Genehmigung** | Admin sieht ausstehende Abos, prüft Zahlungseingang, genehmigt | Admin |

**Nach Genehmigung:**
- Status wird von `pending` auf `active` gesetzt
- Rolle wird auf `plus` oder `premium` hochgestuft
- Nutzer hat sofort Zugriff auf alle Features des Tiers
- Startdatum wird gesetzt (für monatliche/jährliche Laufzeit)

**Beispiel:** Sie kaufen Premium Jährlich. Nach Zahlung via PayPal sehen Sie "Abo ausstehend". Der Admin prüft die Zahlung (außerhalb der App) und genehmigt. Innerhalb von Minuten haben Sie Zugriff auf alle Premium-Features.

---

### Status-Lifecycle

Jedes Abo durchläuft verschiedene **Status**:

| Status | Bedeutung | Was passiert? |
|--------|-----------|---------------|
| **none** | Kein Abo | Standard bei Registrierung, Nutzer ist "user" |
| **pending** | Zahlung ausstehend | Nach PayPal-Checkout, wartet auf Admin-Genehmigung |
| **active** | Abo aktiv | Features sind freigeschaltet, Rolle = plus/premium |
| **expired** | Abo abgelaufen | Laufzeit ist vorbei, Rolle zurück auf "user" |
| **cancelled** | Abo storniert | Nutzer oder Admin hat storniert, Rolle zurück auf "user" |

**Automatische Ablauf-Prüfung:** Ein Hintergrund-Job prüft täglich, ob Abos abgelaufen sind (Enddatum < heute). Falls ja: Status → `expired`, Rolle → `user`.

**Firestore-Struktur:**
```
users/{uid}/subscription
  - plan: String (plusMonthly / plusYearly / premiumMonthly / premiumYearly)
  - status: String (none / pending / active / expired / cancelled)
  - startDate: Timestamp
  - endDate: Timestamp (startDate + 1 Monat/Jahr)
  - paypalTransactionID: String (für Rückerstattungen)
```

---

### Feature-spezifische Paywalls

In der App werden **Paywalls** angezeigt, wenn Sie ein Feature nutzen möchten, das Ihr aktuelles Tier nicht unterstützt.

**Wo erscheinen Paywalls?**

| Feature | Benötigtes Tier | Paywall-Text |
|---------|----------------|--------------|
| **KI-Analyse** (Magic Badge) | `premium` | "KI-Analyse ist ein Premium-Feature. Upgrade auf Premium für unbegrenzte KI-Reports." |
| **CSV/PDF-Export** | `plus` | "Export ist ab dem Plus-Tier verfügbar. Upgrade auf Plus für nur 4,99€/Monat." |
| **Direct Messages** | `plus` | "Nachrichten sind ab Plus verfügbar." |
| **Planspiel** | API-Key + Assets | "Planspiel benötigt einen Anthropic API-Key. Konfigurieren Sie ihn in den [[Einstellungen]]." |
| **Asset hinzufügen** (Limit erreicht) | Höheres Tier | "Sie haben das Limit von 10 Assets erreicht. Upgrade auf Plus für bis zu 50 Assets." |

**Beispiel:** Sie sind "user" und klicken auf den Magic-Badge. Eine Paywall erscheint: "Dieses Feature benötigt Premium. Upgrade jetzt für 9,99€/Monat." Mit einem Klick landen Sie im Upgrade-Screen.

---

### Upgrade-Prompts in der App

Upgrade-Prompts erscheinen an strategischen Stellen:

1. **Beim Asset-Limit:** "Sie haben 10/10 Assets. [[Subscription|Upgrade auf Plus]] für 50 Assets."
2. **Bei KI-Features:** "KI-Analyse freischalten mit [[Subscription|Premium]]."
3. **In der Sidebar:** Badge "Upgrade" neben geschlossenen Features

**Design:** Prompts nutzen `AppTheme.Colors.primaryGradient` für visuelle Aufmerksamkeit, aber sind nicht aufdringlich. Kein Spam.

---

### Abo kündigen / Downgrade

**Wie kündigt man?**
- Nutzer kontaktiert Support oder Admin
- Admin setzt Status auf `cancelled`
- Rolle wird auf `user` zurückgestuft
- Abo bleibt bis Enddatum aktiv (keine sofortige Sperrung)

**Beispiel:** Sie haben Premium Jährlich am 1. Januar gekauft. Am 15. Juni kündigen Sie. Bis 31. Dezember haben Sie noch Premium-Zugriff, danach wird die Rolle auf "user" gesetzt.

---

## English

AktienTracker uses a **5-tier role system** with paid subscriptions for advanced features. The app offers basic functionality for free (tier "user"), while Plus and Premium unlock additional features.

### 4 Subscription Plans

There are **4 paid subscription plans**:

| Plan | Price | Annual cost | Savings | Tier |
|------|-------|-------------|---------|------|
| **Plus Monthly** | €4.99/month | €59.88 | — | `plus` |
| **Plus Yearly** | €49.99/year | €49.99 | **€9.89** (16.5%) | `plus` |
| **Premium Monthly** | €9.99/month | €119.88 | — | `premium` |
| **Premium Yearly** | €99.99/year | €99.99 | **€19.89** (16.5%) | `premium` |

**Why yearly?** Yearly plans offer savings of approximately 16.5% compared to monthly payment.

---

### 5-Tier Role System

Each user has a **role** (tier) that determines which features are accessible:

| Role | Assets | Realtime data | AI analysis | Special features | Price |
|------|--------|---------------|-------------|------------------|-------|
| **user** | Max 10 | ❌ | ❌ | Basic features | Free |
| **plus** | Max 50 | ✅ | ❌ | Export, messages, advanced charts | €4.99/month |
| **premium** | Unlimited | ✅ | ✅ | All features incl. AI analysis | €9.99/month |
| **moderator** | Unlimited | ✅ | ✅ | Content moderation | — |
| **admin** | Unlimited | ✅ | ✅ | Full system access | — |

**Note:** Moderator and admin are special roles manually assigned by admins. They are not purchasable.

---

### Feature Comparison by Tier

**What does each tier offer?**

#### User (Free)
- ✅ [[Dashboard]]
- ✅ [[Portfolio]] (max 10 assets)
- ✅ Add/edit [[Transaktionen|transactions]]
- ✅ [[Watchlist]] (max 10 entries)
- ✅ Basic charts (without technical indicators)
- ❌ No realtime data (60s cache)
- ❌ No AI features
- ❌ No export
- ❌ No messages

**Example:** You want to try AktienTracker. With the free tier, you can track up to 10 stocks, record transactions, and analyze your portfolio — perfect for beginners.

#### Plus (€4.99/month)
- ✅ Everything from "User"
- ✅ **Up to 50 assets**
- ✅ **Realtime data** (60s auto-refresh during trading hours)
- ✅ **CSV/PDF export** ([[Import-Export]])
- ✅ **Direct messages** ([[Soziale-Funktionen|Social features]])
- ✅ **Advanced charts** with technical indicators
- ✅ **Market news** in dashboard
- ✅ **Earnings calendar**
- ❌ No AI features

**Example:** You have a diversified portfolio with 30 positions and want to export your data and chat with other users.

#### Premium (€9.99/month)
- ✅ Everything from "Plus"
- ✅ **Unlimited assets**
- ✅ **[[KI-Investment-Report]]** (Magic Badge)
- ✅ **[[KI-Assistent]]** (Chat with Claude/GPT)
- ✅ **[[Planspiel]]** (AI investment simulation)
- ✅ **9 Super Badges** (all pro features)
  - [[Dashboard|Market Calendar]]: Market overview + dividend calendar
  - [[Portfolio|Portfolio Structure]]: Asset allocation + sectors-regions + market cap
  - [[Dashboard|Performance]]: Timeline + Monte Carlo + backtest
  - [[Risiko-Analyse|Risk Center]]: Metrics + risk budget + historical correlation
  - [[Asset-Score-Ratings|Asset Evaluation]]: Asset score + screening
  - [[Rebalancing-Attribution|Trading Assistant]]: Rebalancing + attribution + position sizing
  - [[Korrelation|Correlation heatmap]]
  - [[Dashboard|Backtest]]
  - [[KI-Investment-Report|Magic]]

**Example:** You are an active trader with 100+ positions and want AI-powered analysis, backtests, and automatic portfolio optimization.

#### Moderator / Admin
- ✅ Everything from "Premium"
- ✅ **[[Admin-Moderation|Moderation panel]]** (moderator/admin only)
- ✅ **[[Admin-Moderation|Admin panel]]** (admin only)
- ✅ **[[Admin-Moderation|Debug center]]** (admin only)
- ✅ **[[Admin-Moderation|API inspector]]** (admin only)

---

### PayPal Integration (Manual Process)

AktienTracker uses **PayPal** as payment provider. Since there is no fully automatic integration, the process runs manually:

**4 Steps to Subscription:**

| Step | What happens? | Who does what? |
|------|---------------|----------------|
| **1. Initiate purchase** | User selects a subscription plan and clicks "Buy" | User |
| **2. Open PayPal link** | A browser window opens with PayPal checkout | Automatic |
| **3. Confirm payment** | User pays via PayPal → PayPal transaction ID is generated | User + PayPal |
| **4. Admin approval** | Admin sees pending subscriptions, verifies payment, approves | Admin |

**After approval:**
- Status is set from `pending` to `active`
- Role is upgraded to `plus` or `premium`
- User immediately has access to all tier features
- Start date is set (for monthly/yearly term)

**Example:** You buy Premium Yearly. After payment via PayPal, you see "Subscription pending". The admin verifies payment (outside the app) and approves. Within minutes, you have access to all Premium features.

---

### Status Lifecycle

Each subscription goes through different **statuses**:

| Status | Meaning | What happens? |
|--------|---------|---------------|
| **none** | No subscription | Default at registration, user is "user" |
| **pending** | Payment pending | After PayPal checkout, waiting for admin approval |
| **active** | Subscription active | Features are unlocked, role = plus/premium |
| **expired** | Subscription expired | Term is over, role back to "user" |
| **cancelled** | Subscription cancelled | User or admin cancelled, role back to "user" |

**Automatic expiration check:** A background job checks daily if subscriptions have expired (end date < today). If yes: status → `expired`, role → `user`.

**Firestore structure:**
```
users/{uid}/subscription
  - plan: String (plusMonthly / plusYearly / premiumMonthly / premiumYearly)
  - status: String (none / pending / active / expired / cancelled)
  - startDate: Timestamp
  - endDate: Timestamp (startDate + 1 month/year)
  - paypalTransactionID: String (for refunds)
```

---

### Feature-specific Paywalls

**Paywalls** are displayed in the app when you want to use a feature that your current tier doesn't support.

**Where do paywalls appear?**

| Feature | Required tier | Paywall text |
|---------|--------------|--------------|
| **AI analysis** (Magic Badge) | `premium` | "AI analysis is a Premium feature. Upgrade to Premium for unlimited AI reports." |
| **CSV/PDF export** | `plus` | "Export is available from Plus tier. Upgrade to Plus for only €4.99/month." |
| **Direct messages** | `plus` | "Messages are available from Plus." |
| **Planspiel** | API key + assets | "Planspiel requires an Anthropic API key. Configure it in [[Einstellungen|Settings]]." |
| **Add asset** (limit reached) | Higher tier | "You have reached the limit of 10 assets. Upgrade to Plus for up to 50 assets." |

**Example:** You are "user" and click on the Magic badge. A paywall appears: "This feature requires Premium. Upgrade now for €9.99/month." With one click, you land on the upgrade screen.

---

### Upgrade Prompts in the App

Upgrade prompts appear at strategic locations:

1. **At asset limit:** "You have 10/10 assets. [[Subscription|Upgrade to Plus]] for 50 assets."
2. **At AI features:** "Unlock AI analysis with [[Subscription|Premium]]."
3. **In sidebar:** "Upgrade" badge next to locked features

**Design:** Prompts use `AppTheme.Colors.primaryGradient` for visual attention but are not intrusive. No spam.

---

### Cancel Subscription / Downgrade

**How to cancel?**
- User contacts support or admin
- Admin sets status to `cancelled`
- Role is downgraded to `user`
- Subscription remains active until end date (no immediate lock)

**Example:** You bought Premium Yearly on January 1. On June 15, you cancel. Until December 31, you still have Premium access, then the role is set to "user".
