### Schritt 1: Ein Säule 3a Konto strukturieren und erfassen

Die korrekte Erfassung eines Vermögenswerts beginnt in FinBundle PRO immer mit der Anlage der entsprechenden Hierarchie im Strukturbaum (Zone 2)[cite: 1]. Dies sorgt für eine saubere, automatisierte Konsolidierung der Salden und eine korrekte Zuordnung in der Reporting-Suite[cite: 1].

#### 1.1 Bank und Kategorien anlegen
1. **Neue Bank anlegen:** Klicken Sie im linken Strukturbaum auf **Neu** (oder das `+` Symbol für Banken) und geben Sie den Namen des Finanzinstituts ein (z. B. *VIAC / finpension*)[cite: 8].
2. **Kategorie "Vorsorge" erstellen:** Klicken Sie neben der neu erstellten Bank auf das **+**, wählen Sie *Neue Kategorie* und nennen Sie diese "Vorsorge"[cite: 8].
3. **Unterkategorie "Konten" hinzufügen:** Um die Struktur weiter zu verfeinern, klicken Sie auf das **+** neben "Vorsorge" und erstellen Sie eine weitere Kategorie namens "Konten" oder "Depots"[cite: 8].

`<svg viewBox="0 0 600 220" width="100%" xmlns="http://www.w3.org/2000/svg">
  <rect width="600" height="220" rx="8" fill="#0f172a" stroke="#1e293b" stroke-width="2"/>
  <rect x="0" y="0" width="600" height="40" rx="8" fill="#1e293b"/>
  <text x="20" y="25" font-family="sans-serif" font-size="12" font-weight="bold" fill="#94a3b8">STRUKTURBAUM (ZONE 2)</text>
  
  <g transform="translate(20, 60)">
    <circle cx="10" cy="10" r="10" fill="#3b82f6"/>
    <text x="30" y="14" font-family="sans-serif" font-size="14" font-weight="bold" fill="#f8fafc">VIAC / finpension</text>
    <rect x="170" y="2" width="24" height="24" rx="4" fill="#334155" stroke="#475569"/>
    <text x="177" y="17" font-family="sans-serif" font-size="16" font-weight="bold" fill="#10b981">+</text>
  </g>

  <g transform="translate(40, 100)">
    <path d="M 0 0 L 10 0" stroke="#475569" stroke-width="2"/>
    <rect x="15" y="0" width="16" height="12" rx="2" fill="#f59e0b"/>
    <text x="40" y="10" font-family="sans-serif" font-size="13" font-weight="bold" fill="#cbd5e1">Vorsorge</text>
    <rect x="120" y="-5" width="20" height="20" rx="4" fill="#334155" stroke="#475569"/>
    <text x="125.5" y="10" font-family="sans-serif" font-size="14" font-weight="bold" fill="#10b981">+</text>
  </g>

  <g transform="translate(60, 140)">
    <path d="M 0 0 L 10 0" stroke="#475569" stroke-width="2"/>
    <rect x="15" y="0" width="16" height="12" rx="2" fill="#f59e0b"/>
    <text x="40" y="10" font-family="sans-serif" font-size="13" font-weight="bold" fill="#cbd5e1">Konten</text>
    
    <rect x="110" y="-8" width="130" height="26" rx="6" fill="#10b981"/>
    <text x="120" y="9" font-family="sans-serif" font-size="12" font-weight="bold" fill="#ffffff">+ Neues Asset</text>
  </g>
</svg>
`


#### 1.2 Das 3a Asset erfassen (FormModal)
Sobald die Ordnerstruktur steht, legen wir das eigentliche Finanzobjekt (Asset) an.
1. Klicken Sie neben Ihrer neuen Unterkategorie "Konten" auf das **+** und wählen Sie **Neues Asset**[cite: 8].
2. Im erscheinenden Dialogfenster geben Sie den Namen Ihres 3a-Kontos ein (z. B. *VIAC Global 100*)[cite: 8].
3. Wählen Sie die exakte Anlageklasse (*Asset-Klasse*)[cite: 8]:
   * Wählen Sie **3a Cash** (`pension_3a_cash`), wenn es sich um ein reines, verzinstes Sparkonto handelt[cite: 8, 10].
   * Wählen Sie **3a Fonds** (`pension_3a_fund`), wenn die Gelder in ein Wertschriften- oder ETF-Portfolio investiert sind[cite: 8, 10]. Diese Klassifizierung ist zwingend, damit das System später Kursgewinne korrekt berechnen kann[cite: 17].
4. Klicken Sie auf **Speichern**[cite: 8].

![Asset Formular](mockup-asset-form.svg)

#### 1.3 Feinschliff im Eigenschaften-Editor (PropertyEditor)
Nach der Erstellung ist das neue Asset im Strukturbaum markiert und die rechte Seitenleiste (Zone 4) öffnet sich automatisch[cite: 1, 10].
1. Kontrollieren Sie die **Währung** (für Schweizer Vorsorgekonten standardmäßig `CHF`)[cite: 10].
2. Prüfen Sie die Checkbox **Liquides Mittel**[cite: 10]. Bei der Zuweisung einer 3a-Klasse (`pension_3a_cash` oder `pension_3a_fund`) deaktiviert FinBundle PRO diese Box automatisch im Hintergrund, da Vorsorgegelder rechtlich gebunden sind und nicht in der Berechnung der kurzfristigen Liquiditätsreichweite (Notgroschen) auftauchen dürfen[cite: 10, 17].
3. Optional: Handelt es sich um einen 3a-Fonds, der an an einer Börse gehandelt wird, können Sie im Feld **Ticker (API)** das entsprechende Symbol eintragen, um die Wertanpassungen später über den LiveEditor via EODHD zu synchronisieren[cite: 6, 10].
4. Alle Anpassungen im PropertyEditor werden durch die **Auto-Save** Funktion verzugsfrei in den Tresor geschrieben[cite: 1, 10].

![Property Editor](mockup-property-editor.svg)

#### 1.4 Das finale Resultat
Der Strukturbaum aggregiert nun automatisch alle Ebenen. Wenn Sie weitere Banken und Assets (z.B. Ihr UBS Girokonto oder ein Aktien-Depot) hinzufügen, verdichtet FinBundle PRO die Werte in Echtzeit nach oben, während das neu erstellte 3a-Konto sauber in seiner Kategorie liegt.

![Strukturbaum Final](mockup-tree-final.svg)