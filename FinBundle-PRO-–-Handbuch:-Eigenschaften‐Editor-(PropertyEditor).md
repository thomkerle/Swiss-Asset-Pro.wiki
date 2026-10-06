Der PropertyEditor (Zone 4) am rechten Bildschirmrand ist die Steuerzentrale für die finanzmathematische DNA jedes einzelnen Assets. Sobald Sie ein Konto oder Wertpapier im Strukturbaum anklicken, öffnet sich dieses Panel automatisch. Alle Änderungen hier werden durch die integrierte Auto-Save-Funktion verzugsfrei im Tresor (Vault) gespeichert.

### 1. Verfügbare Standard-Felder

Je nach gewählter Anlageklasse (z. B. Girokonto vs. Aktie) passt sich der PropertyEditor dynamisch an und zeigt unterschiedliche Felder. Die wichtigsten Basis-Felder umfassen:

*   **Name:** Der frei wählbare Anzeigename des Assets (z. B. "UBS Privatkonto" oder "Apple Inc.").
*   **Anlageklasse (Asset-Klasse):** Bestimmt das buchhalterische Verhalten (z. B. `stock` für Aktien, `pension_3a_cash` für Vorsorgegelder). Diese Klassifizierung steuert, welche Reports das Asset berücksichtigen.
*   **Währung (Currency):** Die Originalwährung, in der das Asset geführt wird (z. B. CHF, USD, EUR). Fremdwährungen werden für das globale Reporting automatisch in die Basiswährung umgerechnet.
*   **Liquides Mittel (Checkbox):** Legt fest, ob dieses Asset Teil Ihres "Notgroschens" ist. Ist das Häkchen gesetzt, fließt der Saldo in den Report zur Liquiditätsreichweite ein. Bei gebundenen Geldern (wie Säule 3a) ist diese Box systemseitig gesperrt.

### 2. Ticker für Aktien und ETFs eintragen

Für börsengehandelte Assets (Aktien, ETFs, Krypto) ist das Feld **Ticker (API)** von zentraler Bedeutung. Es verknüpft Ihr lokales Asset mit den globalen Marktdaten der APIs (EODHD oder Alpha Vantage).

*   **Formatierung beachten:** Tragen Sie hier das offizielle Börsensymbol inklusive der Länder- bzw. Börsen-Endung ein.
    *   *Beispiel US-Markt:* Für Apple tragen Sie `AAPL.US` ein.
    *   *Beispiel Schweizer Markt:* Für Novartis tragen Sie `NOVN.SW` ein.
    *   *Beispiel Krypto:* Für Bitcoin tragen Sie `BTC-USD.CC` ein.
*   **Auswirkung:** Sobald ein gültiger Ticker hinterlegt ist, kann FinBundle PRO im *API LiveEditor* historische EOD-Kurse, Intraday-Livedaten und Fundamentaldaten (wie KGV oder EPS) für dieses Asset abrufen.

### 3. Forward Yield & Auswirkungen auf den Dividenden-Kalender

Eine der mächtigsten Funktionen für Einkommensinvestoren (Dividend Growth Investing) ist die Zukunfts-Projektion im PropertyEditor. Für Wertpapiere stehen Ihnen hier zwei spezifische Felder zur Verfügung:

1.  **Forward Yield (Dividendenrendite in %):** Hier tragen Sie die erwartete, zukünftige jährliche Dividendenrendite ein (z. B. `3.5`).
2.  **Zahlmonate (Ausschüttungsmonate):** Über eine Multiple-Choice-Auswahl (Januar bis Dezember) markieren Sie exakt die Monate, in denen das Unternehmen historisch seine Dividenden auszahlt (z. B. März, Juni, September, Dezember bei typischen US-Quartalszahlern).

**Auswirkung auf den Dividenden-Kalender (Zukunftsreport):**
Während der Report *Passives Einkommen* nur die strikte Vergangenheit (bereits gebuchte Dividenden) anzeigt, blickt der **Dividenden-Kalender** in die Zukunft. 

*   **Die Berechnung:** Die Engine nimmt den *aktuellen Marktwert* Ihrer gehaltenen Stücke, multipliziert diesen mit dem im PropertyEditor hinterlegten *Forward Yield* und teilt die zu erwartende Jahressumme automatisch auf die ausgewählten *Zahlmonate* auf.
*   **Das Resultat:** Sie erhalten im Report ein detailliertes Balkendiagramm für die kommenden 12 Monate, das exakt prognostiziert, in welchem Monat mit wie viel passivem Netto-Cashflow (aufgeschlüsselt nach Einzeltiteln) zu rechnen ist. 
*   **Dynamik:** Kaufen Sie neue Aktien nach oder ändert sich der Börsenkurs im LiveEditor, passt sich die Dividendenvorschau in Echtzeit an.

---

### ⚠️ Troubleshooting: PropertyEditor & Projektionen

| Symptom | Ursache & Lösung |
| :--- | :--- |
| **"Ich habe einen Ticker eingetragen, aber der API-Abruf schlägt fehl."** | **Ursache:** Häufig fehlt das korrekte Börsen-Suffix (z. B. `.US` oder `.SW`).<br>**Lösung:** Suchen Sie das Symbol direkt auf der EODHD-Website oder bei Yahoo Finance, um das korrekte Kürzel inklusive Punkt und Börsenplatz zu ermitteln. |
| **"Mein ETF schüttet monatlich aus, die Prognose ist aber leer."** | **Ursache:** Sie haben den Forward Yield eingetragen, aber keine Zahlmonate markiert.<br>**Lösung:** Klicken Sie im PropertyEditor bei den Zahlmonaten auf alle 12 Monate (Jan-Dez). Nur wenn mindestens ein Monat markiert ist, kann die Engine die Jahressumme verteilen. |
| **"Die Checkbox 'Liquides Mittel' ist ausgegraut und lässt sich nicht anklicken."** | **Ursache:** Die gewählte Anlageklasse erlaubt systemseitig keine kurzfristige Liquidität (z. B. Vorsorgegelder, Immobilien oder Hypotheken).<br>**Lösung:** Das Verhalten ist by Design korrekt (Säule 3a Gelder können nicht für die monatliche Miete verwendet werden). Ändern Sie die Anlageklasse auf z.B. `cash` oder `stock`, falls es sich um einen Fehler bei der Anlage handelte. |
| **"Die Dividendenvorschau zeigt viel niedrigere Werte als erwartet."** | **Ursache:** Der Forward Yield bezieht sich auf den *aktuellen Marktwert*, nicht auf Ihr initial investiertes Kapital. Wenn der Kurs einer Aktie stark gefallen ist, sinkt auch die absolute Ausschüttungsprognose (bei gleichbleibendem %-Yield).<br>**Lösung:** Aktualisieren Sie den Yield-Prozentsatz, falls das Unternehmen die absolute Dividende pro Aktie (Tupel) beibehalten, der prozentuale Yield sich durch Kursverluste aber rechnerisch erhöht hat. |


### 4. Steuerthematik & Quellensteuer (US & CH)

Internationale Dividendenerträge unterliegen in der Regel einem Steuerabzug an der Quelle (z. B. der US-Quellensteuer oder der Schweizer Verrechnungssteuer). Wenn diese Steuern in der Prognose und Buchhaltung nicht korrekt getrennt werden, verfälscht dies das tatsächlich verfügbare "Passive Einkommen" sowie die Budgetplanung erheblich.

FinBundle PRO löst dieses Problem durch eine automatisierte Brutto-Netto-Trennung direkt im Eigenschaften-Editor (PropertyEditor).

#### Das Feld "Steuer-Total (%)"
In der Sektion *Dividenden Prognose* des PropertyEditors finden Sie das Feld **Steuer-Total (%)**. Hier definieren Sie den prozentualen Steuerabzug, der vor der eigentlichen Konto-Gutschrift durch die Bank oder den ausländischen Staat einbehalten wird.

*   **US-Aktien (Standard):** Tragen Sie hier `30` ein (30% reguläre US-Quellensteuer). 
*   **US-Aktien (mit W-8BEN):** Wenn Sie das Formular W-8BEN bei Ihrem Broker hinterlegt haben, reduziert sich der Satz. Tragen Sie hier `15` ein.
*   **Schweizer Aktien:** Tragen Sie hier `35` ein (35% eidgenössische Verrechnungssteuer).

![alt](https://github.com/thomkerle/Swiss-Asset-Pro/blob/789c8e430b8bfa0a5b69cdc3a5f3c986d960fb2f/wiki-images/mockup-dividend-tax-setup.svg)

#### Die Auswirkungen auf Reports und Buchhaltung

Sobald Sie das Steuer-Total definiert haben, ändert FinBundle PRO die interne Berechnungslogik für dieses Asset:

1.  **Netto-Cashflow (Gutschrift aufs Konto):** Der *Dividenden-Kalender* und der *Cashflow-Report* weisen fortan nur noch den **Netto-Betrag** aus. Wenn eine US-Aktie 100 CHF Brutto-Dividende ausschüttet und 30% Steuern hinterlegt sind, rechnet das System strikt mit 70 CHF, die effektiv als Liquidität auf Ihrem Girokonto landen. Das verhindert, dass Sie Geld verplanen, das Sie (noch) nicht haben.
2.  **Rückforderbare Steuern (Steuer-Schattenkonto):** Die abgezogenen 30 CHF verschwinden jedoch nicht. Die Applikation transferiert diesen Betrag im Hintergrund auf ein virtuelles "Steuer-Schattenkonto" (Kategorie: *Rückforderbare Steuern*). 
3.  **Jahresende (DA-1 Formular):** Per 31. Dezember generiert die Reporting-Suite aus diesem Schattenkonto eine exakte Aufstellung aller einbehaltenen US-Quellensteuern (DA-1) und Schweizer Verrechnungssteuern. Diese Liste können Sie 1:1 für Ihre Steuererklärung nutzen, um die Beträge zurückzufordern.

![alt](https://github.com/thomkerle/Swiss-Asset-Pro/blob/789c8e430b8bfa0a5b69cdc3a5f3c986d960fb2f/wiki-images/mockup-tax-split-logic.svg)

---

### ⚠️ Troubleshooting: Steuern & Dividenden

| Symptom | Ursache & Lösung |
| :--- | :--- |
| **"Die Dividenden-Prognose ist höher als das, was ich effektiv auf mein Bankkonto bekomme."** | **Ursache:** Das Feld *Steuer-Total (%)* steht auf 0, wodurch FinBundle PRO mit der Brutto-Dividende rechnet.<br>**Lösung:** Tragen Sie den korrekten Quellensteuersatz (z.B. 15, 30 oder 35) in den Eigenschaften des Assets ein. |
| **"Wie verbuche ich eine Dividende manuell, damit der Steuer-Split stimmt?"** | **Ursache:** Unsicherheit bei der Erfassung im `FormModal`.<br>**Lösung:** Wenn Sie eine Dividende erfassen, geben Sie immer den **Brutto-Betrag** ein und füllen Sie das Steuerfeld im Buchungsdialog aus. FinBundle splittet die Buchung (Gegenbuchung Bank vs. Gegenbuchung Steuerguthaben) dann automatisch anhand Ihrer Vorgaben auf. |
| **"Rückforderbare Steuern tauchen plötzlich als Einnahmen im Budget auf!"** | **Ursache:** Die Kategorie für das Steuerguthaben wurde im Strukturbaum versehentlich in den operativen Cashflow-Bereich verschoben.<br>**Lösung:** Stellen Sie sicher, dass die Kategorie *Rückforderbare Steuern* in den Einstellungen als "Steuer-/Transfer-Kategorie" (Neutral) und nicht als "Einnahme" deklariert ist. |