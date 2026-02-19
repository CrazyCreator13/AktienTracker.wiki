# Transaktionen / Transactions

## Deutsch

### Was sind Transaktionen?

Transaktionen sind das Fundament Ihres [[Portfolio|Portfolios]] in AktienTracker. Jedes Mal, wenn Sie in der echten Welt eine Aktie kaufen, verkaufen, eine [[Dividenden|Dividende]] erhalten oder Bonusaktien zugeteilt bekommen, tragen Sie dies als Transaktion in die App ein. AktienTracker berechnet dann automatisch alle Kennzahlen wie Gewinn/Verlust, [[Berechnungsformeln|Durchschnittspreis]], Portfoliowert und mehr.

Stellen Sie sich Transaktionen wie ein Haushaltsbuch vor: Sie notieren jeden Ein- und Ausgang, und die App macht den Rest.

### Die 5 Transaktionstypen

AktienTracker kennt fuenf verschiedene Transaktionstypen:

| Typ | Farbe | Icon | Was bedeutet das? | Beeinflusst Portfolio? | Beispiel |
|-----|-------|------|-------------------|----------------------|----------|
| **Kauf** | Gruen | Pfeil nach unten | Sie kaufen Anteile eines Wertpapiers. Das Geld fliesst von Ihrem Konto zum Broker, dafuer erhalten Sie Aktien. | Ja | Sie kaufen 10 Apple-Aktien fuer je 180 EUR. |
| **Verkauf** | Rot | Pfeil nach oben | Sie verkaufen Anteile, die Sie bereits besitzen. Aktien gehen an den Kaeufer, Geld kommt auf Ihr Konto zurueck. | Ja | Sie verkaufen 5 Ihrer 10 Apple-Aktien fuer je 200 EUR. |
| **Dividende** | Blau | Banknote | Das Unternehmen schuettet einen Teil seines Gewinns an Sie als Aktionaer aus. Das Geld landet auf Ihrem Konto, ohne dass Sie Aktien verkaufen muessen. | Nein | Apple zahlt 0,96 USD pro Aktie. Bei 10 Aktien erhalten Sie 9,60 USD. |
| **Bonus** | Lila | Geschenk | Sie erhalten zusaetzliche Aktien oder eine Sonderzahlung, z.B. durch eine Aktiensplit-Korrektur, eine Werbeaktion Ihres Brokers oder eine Sachausschuettung. | Nein | Ihr Broker schenkt Ihnen 2 Gratisaktien als Neukundenbonus. |
| **Watchlist** | Cyan | Auge | Sie beobachten ein Wertpapier, ohne es zu besitzen. Die Transaktion dient nur zur Dokumentation des Zeitpunkts und des Preises. | Nein | Sie fuegen Apple zur Watchlist hinzu, um die Performance zu tracken. |

**Wichtig:** Nur **Kauf** und **Verkauf** aendern Ihr Portfolio. Dividenden, Boni und Watchlist-Eintraege werden separat getrackt.

### Das Bearbeitungsformular -- 3 verknuepfte Felder

Wenn Sie eine Transaktion erstellen oder bearbeiten, sehen Sie drei miteinander verknuepfte Eingabefelder. Das Besondere: **Wenn Sie zwei der drei Felder eingeben, berechnet die App das dritte automatisch.**

| Feld | Beschreibung | Zusammenspiel |
|------|-------------|---------------|
| **Menge** | Wie viele Anteile Sie kaufen/verkaufen | Menge = Volumen / Preis |
| **Preis** (pro Stueck) | Der Kurs pro Anteil | Preis = Volumen / Menge |
| **Volumen** | Der Gesamtbetrag (Menge x Preis) | Volumen = Menge x Preis |

**Beispiel:** Sie wollen Apple-Aktien kaufen.
- Sie geben **Menge: 10** und **Preis: 180** ein. Die App berechnet automatisch **Volumen: 1.800 EUR**.
- Oder: Sie geben **Volumen: 1.800** und **Preis: 180** ein. Die App berechnet **Menge: 10**.
- Oder: Sie geben **Menge: 10** und **Volumen: 1.800** ein. Die App berechnet **Preis: 180**.

### Gebuehren -- Wie sie funktionieren

Das Gebuehren-Feld zeigt eine dynamische Beschreibung, die vom Transaktionstyp abhaengt:

| Transaktionstyp | Gebuehren-Beschreibung | Was bedeutet das? | Beispiel |
|-----------------|------------------------|-------------------|----------|
| **Kauf** | "zzgl. zum Volumen (erhoeht BuyIn)" | Die Gebuehr wird zum Kaufpreis hinzugerechnet und erhoeht Ihren Durchschnittspreis (BuyIn). Sie haben also effektiv mehr bezahlt. | Kauf: 10 Aktien x 180 EUR = 1.800 EUR + 10 EUR Gebuehr. Ihr BuyIn ist (1.800 + 10) / 10 = 181 EUR pro Aktie. |
| **Verkauf** | "abzgl. vom Volumen" | Die Gebuehr wird vom Verkaufserloesss abgezogen. Sie erhalten weniger Geld als der reine Verkaufspreis. | Verkauf: 5 Aktien x 200 EUR = 1.000 EUR - 10 EUR Gebuehr. Sie erhalten 990 EUR. |

**Was ist der BuyIn?** Der BuyIn (auch Durchschnittspreis oder Average Price) ist der durchschnittliche Preis, den Sie pro Anteil bezahlt haben -- einschliesslich aller Gebuehren. Er ist wichtig, weil er bestimmt, ab welchem Kurs Sie im Gewinn sind.

### Alle Felder einer Transaktion

| Feld | Pflichtfeld | Beschreibung | Format |
|------|:-----------:|-------------|--------|
| **Symbol** | Ja | Der Boersenticker des Wertpapiers (z.B. AAPL, MSFT, BTC-USD) | Text |
| **Name** | Ja | Der vollstaendige Name (z.B. "Apple Inc.") | Text |
| **Transaktionstyp** | Ja | Kauf, Verkauf, Dividende oder Bonus | Dropdown |
| **Menge** | Ja | Anzahl der Anteile. Kann Dezimalzahlen sein (z.B. 0,5 fuer halbe Aktien oder 0,001 fuer Krypto) | Dezimalzahl |
| **Preis pro Stueck** | Ja | Der Kurs pro Anteil zum Zeitpunkt der Transaktion | EUR |
| **Volumen** | Auto | Automatisch berechnet (Menge x Preis). Kann auch manuell eingegeben werden. | EUR |
| **Gebuehren** | Nein | Broker-Gebuehren, Boersengebuehren, Spread-Kosten etc. Standard: 0 EUR. | EUR |
| **Datum** | Ja | Wann die Transaktion stattgefunden hat | dd.MM.yyyy |
| **Uhrzeit** | Nein | Optionale Uhrzeitangabe | HH:mm |
| **Notizen** | Nein | Freitextfeld fuer persoenliche Notizen (z.B. "Nachkauf wegen Kursrueckgang") | Text |

### Geoeffnet vom Portfolio vs. Aktivitaeten

Das Bearbeitungsformular verhaelt sich unterschiedlich, je nachdem, von wo es geoeffnet wird:

**Geoeffnet ueber Portfolio (Detail-Icon):**
- Unterhalb des Formulars erscheint eine **scrollbare Transaktionsliste** mit allen Transaktionen fuer dieses Asset
- Sie koennen auf eine Transaktion in der Liste klicken, um sie in das Formular zu laden
- Jede Transaktion hat einen **Loeschen-Button** mit Bestaetigungsdialog
- Ideal zum Ueberblick und zur Verwaltung aller Transaktionen eines Assets

**Geoeffnet ueber Aktivitaeten:**
- Zeigt nur die eine ausgewaehlte Transaktion (keine Liste)
- Standard-Bearbeitungsansicht

### Symbol-Neuzuordnung

Wenn Sie das Symbol einer bestehenden Transaktion aendern (z.B. von `AAPL` zu `MSFT`), loest dies einen komplexen Ablauf aus:

**Was passiert beim Symbol-Wechsel?**

1. **Altes Asset-Holding neu berechnen**
   - Alle Transaktionen des alten Symbols werden neu durchgerechnet
   - Durchschnittspreis und Gesamtbestand werden aktualisiert
   - Falls der Bestand 0 wird, wird das Asset aus dem Portfolio entfernt

2. **Neues AssetMetadata anlegen**
   - Falls fuer das neue Symbol noch kein Metadaten-Dokument existiert, wird es angelegt
   - Firestore-Pfad: `users/{uid}/assetMetadata/{newSymbol}`

3. **Neues Asset-Holding berechnen**
   - Alle Transaktionen des neuen Symbols werden aggregiert
   - Durchschnittspreis und Gesamtbestand werden berechnet
   - Das neue Asset erscheint im Portfolio

4. **Leere Metadata aufraeumen**
   - Falls das alte Symbol keine Transaktionen mehr hat, wird das Metadaten-Dokument geloescht
   - Verhindert Datenmuell in Firestore

**Gelber Warnbanner**

Beim Oeffnen einer Transaktion im Bearbeitungsformular wird ein gelber Banner angezeigt, wenn Sie das Symbol aendern:

> **Achtung**: Das Aendern des Symbols loest eine Neuberechnung der Asset-Holdings aus. Ihr Portfolio wird automatisch aktualisiert.

**Best Practices:**
- Nur bei echten Fehlern verwenden (z.B. falsches Symbol beim Import)
- Besser eine neue Transaktion anlegen + alte loeschen
- Pruefen Sie nach der Aenderung beide Assets im Portfolio

### Filter und Suche

| Funktion | Beschreibung | Optionen |
|----------|-------------|----------|
| **Typ-Filter** | Zeigt nur Transaktionen eines bestimmten Typs | Alle Typen, Kauf, Verkauf, Dividende, Bonus, Watchlist |
| **Volltextsuche** | Durchsucht Symbol, Name und Notizen | Freitexteingabe |
| **Anzahl-Badge** | Zeigt die Gesamtanzahl der Transaktionen (ohne Watchlist-Eintraege) | Zahl im Header |
| **Sortierung** | Chronologische Reihenfolge | Neueste zuerst oder Aelteste zuerst |

### Funktionen

- **Hinzufuegen:** Neue Transaktion erstellen. Suchen Sie das Wertpapier ueber die Symbol-Suche (z.B. "AAPL") oder geben Sie die Daten manuell ein.
- **Bearbeiten:** Klicken Sie auf eine bestehende Transaktion, um alle Felder zu aendern.
- **Loeschen:** Entfernen Sie eine Transaktion dauerhaft (mit Bestaetigungsdialog).
- **Export:** Exportieren Sie alle Transaktionsdaten.
- **[[Import-Export|PDF-Import]]:** Importieren Sie Transaktionen aus Broker-Abrechnungen im PDF-Format.

### Beispiel: Einen Kauf eintragen

1. Klicken Sie auf "Neue Transaktion"
2. Suchen Sie "AAPL" im Suchfeld -- Apple Inc. erscheint
3. Waehlen Sie "Kauf" als Transaktionstyp
4. Geben Sie **Menge: 10** und **Preis: 180** ein
5. Das Volumen wird automatisch auf **1.800 EUR** berechnet
6. Optional: Geben Sie **Gebuehren: 5,99** ein (Ihre Broker-Gebuehr)
7. Waehlen Sie das Datum des Kaufs
8. Optional: Notiz "Erster Kauf Apple"
9. Speichern

Ergebnis: In Ihrem Portfolio erscheint jetzt Apple mit 10 Aktien, einem BuyIn von 180,60 EUR (inklusive Gebuehren) und einem investierten Betrag von 1.805,99 EUR.

---

## English

### What Are Transactions?

Transactions are the foundation of your [[Portfolio]] in AktienTracker. Every time you buy or sell a stock in the real world, receive a [[Dividenden|dividend]], or get bonus shares, you enter this as a transaction in the app. AktienTracker then automatically calculates all metrics like profit/loss, [[Berechnungsformeln|average price]], portfolio value, and more.

Think of transactions like a financial diary: you note every in and out, and the app does the rest.

### The 5 Transaction Types

AktienTracker supports five different transaction types:

| Type | Color | Icon | What does it mean? | Affects Portfolio? | Example |
|------|-------|------|-------------------|-------------------|---------|
| **Buy** | Green | Arrow down | You purchase shares of a security. Money flows from your account to the broker, and you receive shares in return. | Yes | You buy 10 Apple shares at 180 EUR each. |
| **Sell** | Red | Arrow up | You sell shares you already own. Shares go to the buyer, money returns to your account. | Yes | You sell 5 of your 10 Apple shares at 200 EUR each. |
| **Dividend** | Blue | Banknote | The company distributes part of its profits to you as a shareholder. Money arrives in your account without you selling any shares. | No | Apple pays 0.96 USD per share. With 10 shares you receive 9.60 USD. |
| **Bonus** | Purple | Gift | You receive additional shares or a special payment, e.g. from a stock split correction, a broker promotion, or a special distribution. | No | Your broker gives you 2 free shares as a new customer bonus. |
| **Watchlist** | Cyan | Eye | You observe a security without owning it. The transaction only documents the time and price. | No | You add Apple to the watchlist to track performance. |

**Important:** Only **Buy** and **Sell** change your portfolio. Dividends, bonuses, and watchlist entries are tracked separately.

### The Edit Form -- 3 Interconnected Fields

When you create or edit a transaction, you see three interconnected input fields. The special feature: **When you enter two of the three fields, the app automatically calculates the third.**

| Field | Description | Interconnection |
|-------|------------|----------------|
| **Menge** (Quantity) | How many shares you buy/sell | Quantity = Volume / Price |
| **Preis** (Price per unit) | The price per share | Price = Volume / Quantity |
| **Volumen** (Volume) | The total amount (Quantity x Price) | Volume = Quantity x Price |

**Example:** You want to buy Apple shares.
- Enter **Quantity: 10** and **Price: 180**. The app calculates **Volume: 1,800 EUR** automatically.
- Or: Enter **Volume: 1,800** and **Price: 180**. The app calculates **Quantity: 10**.
- Or: Enter **Quantity: 10** and **Volume: 1,800**. The app calculates **Price: 180**.

### Fees -- How They Work

The fee field shows a dynamic description that depends on the transaction type:

| Transaction Type | Fee Description | What does it mean? | Example |
|-----------------|----------------|-------------------|---------|
| **Buy** | "zzgl. zum Volumen (erhoeht BuyIn)" (added to volume, increases BuyIn) | The fee is added to the purchase price and increases your average price (BuyIn). You effectively paid more. | Buy: 10 shares x 180 EUR = 1,800 EUR + 10 EUR fee. Your BuyIn is (1,800 + 10) / 10 = 181 EUR per share. |
| **Sell** | "abzgl. vom Volumen" (deducted from volume) | The fee is deducted from your sale proceeds. You receive less money than the pure selling price. | Sell: 5 shares x 200 EUR = 1,000 EUR - 10 EUR fee. You receive 990 EUR. |

**What is BuyIn?** The BuyIn (also called average price or average cost basis) is the average price you paid per share -- including all fees. It is important because it determines at what price you break even and start making a profit.

### All Transaction Fields

| Field | Required | Description | Format |
|-------|:--------:|------------|--------|
| **Symbol** | Yes | The stock ticker of the security (e.g. AAPL, MSFT, BTC-USD) | Text |
| **Name** | Yes | The full name (e.g. "Apple Inc.") | Text |
| **Transaction Type** | Yes | Buy, Sell, Dividend, or Bonus | Dropdown |
| **Quantity** | Yes | Number of shares. Can be decimal (e.g. 0.5 for half shares or 0.001 for crypto) | Decimal |
| **Price per Unit** | Yes | The price per share at the time of the transaction | EUR |
| **Volume** | Auto | Automatically calculated (Quantity x Price). Can also be entered manually. | EUR |
| **Fees** | No | Broker fees, exchange fees, spread costs, etc. Default: 0 EUR. | EUR |
| **Date** | Yes | When the transaction took place | dd.MM.yyyy |
| **Time** | No | Optional time specification | HH:mm |
| **Notes** | No | Free text field for personal notes (e.g. "Bought more after price dip") | Text |

### Opened from Portfolio vs. Activities

The edit form behaves differently depending on where it is opened from:

**Opened via Portfolio (Detail Icon):**
- Below the form, a **scrollable transaction list** appears with all transactions for this asset
- You can click a transaction in the list to load it into the form
- Each transaction has a **delete button** with confirmation dialog
- Ideal for overview and management of all transactions for an asset

**Opened via Activities:**
- Shows only the one selected transaction (no list)
- Standard editing view

### Symbol Reassignment

When you change the symbol of an existing transaction (e.g. from `AAPL` to `MSFT`), it triggers a complex flow:

**What happens when changing the symbol?**

1. **Recalculate old asset holding**
   - All transactions of the old symbol are recalculated
   - Average price and total holdings are updated
   - If the balance becomes 0, the asset is removed from the portfolio

2. **Create new AssetMetadata**
   - If no metadata document exists for the new symbol, it is created
   - Firestore path: `users/{uid}/assetMetadata/{newSymbol}`

3. **Calculate new asset holding**
   - All transactions of the new symbol are aggregated
   - Average price and total holdings are calculated
   - The new asset appears in the portfolio

4. **Clean up empty metadata**
   - If the old symbol has no more transactions, the metadata document is deleted
   - Prevents data clutter in Firestore

**Yellow Warning Banner**

When opening a transaction in the edit form, a yellow banner is displayed if you change the symbol:

> **Warning**: Changing the symbol triggers a recalculation of asset holdings. Your portfolio will be automatically updated.

**Best Practices:**
- Only use for real errors (e.g. wrong symbol on import)
- Better to create a new transaction + delete the old one
- Check both assets in the portfolio after the change

### Filter and Search

| Function | Description | Options |
|----------|------------|---------|
| **Type Filter** | Shows only transactions of a specific type | All Types, Buy, Sell, Dividend, Bonus, Watchlist |
| **Full-Text Search** | Searches symbol, name, and notes | Free text input |
| **Count Badge** | Shows total number of transactions (excluding watchlist entries) | Number in header |
| **Sorting** | Chronological order | Newest first or Oldest first |

### Features

- **Add:** Create a new transaction. Search for the security via symbol search (e.g. "AAPL") or enter data manually.
- **Edit:** Click an existing transaction to change all fields.
- **Delete:** Permanently remove a transaction (with confirmation dialog).
- **Export:** Export all transaction data.
- **[[Import-Export|PDF Import]]:** Import transactions from broker statements in PDF format.

### Example: Entering a Purchase

1. Click "New Transaction"
2. Search for "AAPL" in the search field -- Apple Inc. appears
3. Select "Buy" as the transaction type
4. Enter **Quantity: 10** and **Price: 180**
5. Volume is automatically calculated to **1,800 EUR**
6. Optional: Enter **Fees: 5.99** (your broker fee)
7. Select the date of purchase
8. Optional: Note "First Apple purchase"
9. Save

Result: Apple now appears in your portfolio with 10 shares, a BuyIn of 180.60 EUR (including fees), and an invested amount of 1,805.99 EUR.
