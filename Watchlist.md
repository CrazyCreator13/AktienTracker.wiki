# Watchlist

## 🇩🇪 Deutsch

### Übersicht

Die Watchlist ermöglicht es, Wertpapiere zu beobachten, ohne sie tatsächlich zu besitzen. Für jedes beobachtete Asset wird die Performance seit dem Hinzufügen zur Watchlist getrackt. Ideal für potenzielle Investitionen oder zur Marktbeobachtung.

### Watchlist-Karten (3-Spalten-Grid)

Jede Watchlist-Karte zeigt folgende Informationen:

| Kennzahl | Beschreibung | Berechnung | Einheit |
|----------|--------------|------------|---------|
| **Symbol** | Börsenticker | - | Text (Überschrift) |
| **Name** | Unternehmens-/Wertpapiername | - | Text (Untertitel) |
| **Aktueller Kurs** | Aktueller Marktpreis | Quelle: YahooService | EUR |
| **Heute** | Tagesänderung | Asset.changePercent | % (farbig grün/rot, mit Pfeil) |
| **Startkurs** | Preis beim Hinzufügen zur Watchlist | Watchlist-Transaktion priceInEUR | EUR |
| **Gesamt** | Performance seit Hinzufügen | ((currentPrice - startPrice) / startPrice) × 100 | EUR + % (farbig) |
| **Hinzugefügt** | Datum des Hinzufügens | Watchlist-Transaktion date | dd.MM.yyyy |
| **Notizen** | Benutzernotizen | Watchlist-Transaktion notes | Text (max. 2 Zeilen, Platzhalter: "Keine Notizen") |

### Asset hinzufügen

| Feld | Beschreibung | Quelle |
|------|--------------|--------|
| **Suchfeld** | Symbol-Suche | AssetDiscoveryService.findAsset |
| **Platzhalter** | "Symbol suchen (z.B. AAPL, MSFT)" | - |
| **Suchergebnisse** | Liste gefundener Assets | Symbol + Name + Exchange pro Treffer |
| **Notizen** | Optionales Textfeld | Platzhalter: "z.B. Warum beobachtest du diese Aktie? Kursziele?" |

### Notizen bearbeiten

| Element | Beschreibung | Details |
|---------|--------------|---------|
| **Symbol + Name** | Asset-Identifikation | Zeigt Symbol und vollständigen Namen |
| **Textfeld** | Notiz-Editor | Höhe: 120px |
| **Platzhalter** | Hilfetext | "z.B. Kaufgründe, Kursziele, wichtige Ereignisse..." |

### Header

| Kennzahl | Beschreibung | Einheit |
|----------|--------------|---------|
| **Anzahl-Badge** | Anzahl der beobachteten Assets | Zahl |

### Funktionen

- **Hinzufügen**: Asset über Symbol-Suche hinzufügen
- **Notizen bearbeiten**: Notizen zu beobachtetem Asset hinzufügen oder ändern
- **Entfernen**: Asset aus Watchlist entfernen
- **Performance-Tracking**: Automatische Berechnung der Performance seit Hinzufügen
- **Echtzeit-Kurse**: Live-Updates der aktuellen Kurse über YahooService

### Anwendungsfälle

- **Investitionsplanung**: Potenzielle Investments beobachten, bevor man kauft
- **Kursziele**: Notizen zu gewünschten Einstiegspreisen
- **Marktbeobachtung**: Sektortrends oder konkurrierende Unternehmen verfolgen
- **Recherche**: Langfristige Performance vor Kaufentscheidung analysieren

---

## 🇬🇧 English

### Overview

The Watchlist allows you to observe securities without actually owning them. For each watched asset, performance is tracked since it was added to the watchlist. Ideal for potential investments or market observation.

### Watchlist Cards (3-Column Grid)

Each watchlist card displays the following information:

| Metric | Description | Calculation | Unit |
|--------|-------------|-------------|------|
| **Symbol** | Stock ticker | - | Text (headline) |
| **Name** | Company/asset name | - | Text (caption) |
| **Current Price** | Latest market price | Source: YahooService | EUR |
| **Today** | Daily price change | Asset.changePercent | % (colored green/red, with arrow) |
| **Start Price** | Price when added to watchlist | Watchlist transaction priceInEUR | EUR |
| **Total** | Performance since added | ((currentPrice - startPrice) / startPrice) × 100 | EUR + % (colored) |
| **Added** | Date when asset was added | Watchlist transaction date | dd.MM.yyyy |
| **Notes** | User notes | Watchlist transaction notes | Text (max. 2 lines, placeholder: "Keine Notizen") |

### Add Asset

| Field | Description | Source |
|-------|-------------|--------|
| **Search Field** | Symbol search | AssetDiscoveryService.findAsset |
| **Placeholder** | "Symbol suchen (z.B. AAPL, MSFT)" | - |
| **Search Results** | List of found assets | Symbol + Name + Exchange per match |
| **Notes** | Optional text field | Placeholder: "z.B. Warum beobachtest du diese Aktie? Kursziele?" |

### Edit Notes

| Element | Description | Details |
|---------|-------------|---------|
| **Symbol + Name** | Asset identification | Shows symbol and full name |
| **Text Editor** | Notes editor | Height: 120px |
| **Placeholder** | Help text | "z.B. Kaufgründe, Kursziele, wichtige Ereignisse..." |

### Header

| Metric | Description | Unit |
|--------|-------------|------|
| **Count Badge** | Number of watched assets | Number |

### Features

- **Add**: Add asset via symbol search
- **Edit Notes**: Add or modify notes for watched asset
- **Remove**: Remove asset from watchlist
- **Performance Tracking**: Automatic calculation of performance since added
- **Real-time Quotes**: Live updates of current prices via YahooService

### Use Cases

- **Investment Planning**: Observe potential investments before buying
- **Price Targets**: Notes on desired entry prices
- **Market Observation**: Track sector trends or competing companies
- **Research**: Analyze long-term performance before purchase decision
