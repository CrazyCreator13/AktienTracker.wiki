# Soziale Funktionen / Social Features

## Deutsch

AktienTracker ist nicht nur ein Portfolio-Manager — es ist auch eine Investment-Community. Tauschen Sie sich mit anderen Anlegern aus, teilen Sie Analysen und Trades, und lernen Sie von der Community.

---

### Community-Timeline

Die Timeline ist das Herzstück der sozialen Funktionen. Hier sehen Sie Beitraege von Nutzern, denen Sie folgen, sowie beliebte Beitraege aus der Community.

#### 5 Post-Typen

| Typ | Icon | Beschreibung | Beispiel |
|-----|------|-------------|----------|
| **Analyse** | Diagramm | Detaillierte Wertpapier-Analyse | "NVDA: Starke Quartalszahlen, KI-Boom treibt Wachstum" |
| **Trade** | Pfeil | Kauf- oder Verkaufsmitteilung | "AAPL gekauft zu 185 EUR — langfristiger Hold" |
| **Frage** | Fragezeichen | Frage an die Community | "Was haltet ihr von Emerging Markets ETFs?" |
| **News** | Zeitung | Relevante Finanznachrichten teilen | "EZB senkt Leitzins auf 3,5%" |
| **Allgemein** | Sprechblase | Alles andere | "Mein Portfolio hat heute die 50k-Marke geknackt!" |

#### Funktionen

- **Asset-Referenz** (optional): Posts koennen ein Wertpapier verlinken — Leser sehen dann direkt den aktuellen Kurs. Das Symbol wird als klickbarer Link dargestellt, der zum Asset-Detail navigiert.
- **Like**: Beitraege mit einem Herz markieren
- **Kommentar**: Unter jedem Beitrag koennen Kommentare verfasst werden (max. 2000 Zeichen)
- **Follow-System**: Folgen Sie interessanten Nutzern, um deren Beitraege in Ihrer Timeline zu sehen
- **Pinning**: Admins koennen wichtige Beitraege oben anpinnen (z.B. Ankuendigungen, wichtige Analysen)
- **Soft-Delete**: Geloeschte Beitraege und Kommentare werden mit `isDeleted: true` markiert, nicht physisch entfernt. Sie werden als "GELÖSCHT"-Badge angezeigt. Dies ermoeglicht Moderations-Nachvollziehbarkeit und verhindert Thread-Luecken.

**Moderation-Workflow:**
1. **Report**: Nutzer melden einen Beitrag oder Kommentar ueber das Melde-System
2. **Review**: Moderator oder Admin prueft die Meldung in der [[Admin-Moderation|Moderation-View]]
3. **Action**: Entscheidung treffen — Inhalt loeschen, Nutzer warnen, oder Nutzer bannen
4. **Log**: Jede Aktion wird in Firestore `moderationLog` Collection protokolliert mit Timestamp, Moderator-ID, Aktion und Begruendung

---

### Direktnachrichten (Plus-Feature)

Plus- und Premium-Nutzer koennen private 1:1-Nachrichten mit anderen Nutzern austauschen.

**Funktionen:**
- **Konversationen**: Uebersicht aller laufenden Chats
- **Ungelesen-Zaehler**: Badge zeigt die Anzahl ungelesener Nachrichten
- **Nutzersuche**: Andere Nutzer ueber Benutzername oder Anzeigename finden
- **Rate-Limiting**: Schutz vor Spam — begrenzte Nachrichten pro Zeitraum

**Warum nur fuer Plus/Premium?** Direktnachrichten erfordern Server-Ressourcen und die Einschraenkung auf zahlende Nutzer hilft, Spam und Missbrauch zu reduzieren.

---

### Oeffentliche Profile

Jeder Nutzer hat ein oeffentliches Profil, das von anderen eingesehen werden kann.

**Profil-Informationen:**
- **Anzeigename**: Frei waehlbarer Name (nicht der Benutzername)
- **Avatar**: Profilbild
- **Rolle**: Nutzer, Moderator oder Admin
- **Bio**: Kurze Selbstbeschreibung (max. 200 Zeichen)
- **Follower-Zaehler**: Wie viele Nutzer Ihnen folgen
- **Following-Zaehler**: Wie vielen Nutzern Sie folgen
- **Post-Zaehler**: Anzahl Ihrer veroeffentlichten Beitraege
- **Verifizierungs-Badge**: Blaues Haekchen fuer verifizierte Nutzer (von Admins vergeben)

Weitere Details zur Profilverwaltung finden Sie unter [[Benutzerprofil]].

---

### Melde-System

Wenn ein Beitrag oder Kommentar gegen die Community-Richtlinien verstoesst, koennen Sie ihn melden. Jede Meldung wird von Moderatoren geprueft.

**Meldungsgruende:**

| Grund | Beschreibung |
|-------|-------------|
| **Unangemessen** | Beleidigende, vulgaere oder anstößige Inhalte |
| **Spam** | Werbung, wiederholte Inhalte, Clickbait |
| **Belaestigung** | Gezieltes Mobbing oder Einschuechterung |
| **Falschinformation** | Bewusst falsche Finanzinformationen oder -behauptungen |
| **Sonstiges** | Andere Verstoesse mit Freitext-Beschreibung |

Nach einer Meldung wird der Beitrag von einem Moderator oder Admin geprueft und gegebenenfalls entfernt.

---

### Verwandte Seiten

- [[Benutzerprofil]] — Profil, Avatar und Benutzername verwalten

---

## English

AktienTracker is not just a portfolio manager — it is also an investment community. Exchange ideas with other investors, share analyses and trades, and learn from the community.

---

### Community Timeline

The timeline is the heart of the social features. Here you see posts from users you follow, as well as popular posts from the community.

#### 5 Post Types

| Type | Icon | Description | Example |
|------|------|------------|---------|
| **Analysis** | Chart | Detailed security analysis | "NVDA: Strong earnings, AI boom drives growth" |
| **Trade** | Arrow | Buy or sell announcement | "Bought AAPL at 185 EUR — long-term hold" |
| **Question** | Question mark | Question to the community | "What do you think about emerging markets ETFs?" |
| **News** | Newspaper | Share relevant financial news | "ECB lowers key rate to 3.5%" |
| **General** | Speech bubble | Everything else | "My portfolio crossed the 50k mark today!" |

#### Features

- **Asset reference** (optional): Posts can link a security — readers then see the current price directly. The symbol is displayed as a clickable link that navigates to the asset detail.
- **Like**: Mark posts with a heart
- **Comment**: Comments can be written under every post (max. 2000 characters)
- **Follow system**: Follow interesting users to see their posts in your timeline
- **Pinning**: Admins can pin important posts to the top (e.g., announcements, important analyses)
- **Soft-delete**: Deleted posts and comments are marked with `isDeleted: true`, not physically removed. They are displayed with a "DELETED" badge. This enables moderation traceability and prevents thread gaps.

**Moderation workflow:**
1. **Report**: Users report a post or comment via the reporting system
2. **Review**: Moderator or admin reviews the report in the [[Admin-Moderation|Moderation view]]
3. **Action**: Make a decision — delete content, warn user, or ban user
4. **Log**: Every action is logged in Firestore `moderationLog` collection with timestamp, moderator ID, action, and reasoning

---

### Direct Messages (Plus Feature)

Plus and Premium users can exchange private 1:1 messages with other users.

**Features:**
- **Conversations**: Overview of all active chats
- **Unread counter**: Badge shows the number of unread messages
- **User search**: Find other users by username or display name
- **Rate limiting**: Spam protection — limited messages per time period

**Why Plus/Premium only?** Direct messages require server resources and restricting them to paying users helps reduce spam and abuse.

---

### Public Profiles

Every user has a public profile that can be viewed by others.

**Profile information:**
- **Display name**: Freely chosen name (not the username)
- **Avatar**: Profile picture
- **Role**: User, Moderator, or Admin
- **Bio**: Short self-description (max. 200 characters)
- **Follower count**: How many users follow you
- **Following count**: How many users you follow
- **Post count**: Number of your published posts
- **Verification badge**: Blue checkmark for verified users (assigned by admins)

For more details on profile management, see [[Benutzerprofil|User Profile]].

---

### Reporting System

If a post or comment violates community guidelines, you can report it. Every report is reviewed by moderators.

**Report reasons:**

| Reason | Description |
|--------|------------|
| **Inappropriate** | Offensive, vulgar, or objectionable content |
| **Spam** | Advertising, repeated content, clickbait |
| **Harassment** | Targeted bullying or intimidation |
| **Misinformation** | Deliberately false financial information or claims |
| **Other** | Other violations with free-text description |

After a report, the post is reviewed by a moderator or admin and removed if necessary.

---

### Related Pages

- [[Benutzerprofil|User Profile]] — Manage profile, avatar, and username
