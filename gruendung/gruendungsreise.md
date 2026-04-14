# Die Gruendungsreise: CMG UG (haftungsbeschraenkt)

> Dieses Dokument visualisiert den gesamten Gruendungsprozess einer UG (haftungsbeschraenkt)
> in Deutschland -- von der ersten Idee bis zur laufenden Compliance. Alle Diagramme nutzen
> Mermaid-Syntax und koennen in GitHub, GitLab oder jedem Mermaid-faehigen Viewer gerendert werden.

---

## Gesamtueberblick: Der Weg zur eigenen UG

Die Gruendung einer UG durchlaeuft acht Phasen, die teils aufeinander aufbauen, teils parallel
laufen koennen. Der zentrale Entscheidungspunkt ist die Wahl zwischen Musterprotokoll und
individuellem Gesellschaftsvertrag -- dieser bestimmt Aufwand, Kosten und Flexibilitaet.

```mermaid
graph TD
    START([Gruendungsentschluss]) --> P1[Phase 1: Planung<br/>Name, Zweck, Sitz]
    P1 --> DECIDE{Musterprotokoll<br/>oder individueller<br/>Vertrag?}

    DECIDE -->|Musterprotokoll<br/>max. 3 Gesellschafter<br/>1 Geschaeftsfuehrer| MP[Phase 2a: Musterprotokoll<br/>erstellen]
    DECIDE -->|Individuell<br/>flexible Regelungen| IV[Phase 2b: Gesellschaftsvertrag<br/>individuell entwerfen]

    MP --> NOTAR[Phase 3: Notartermin<br/>Beurkundung & Beglaubigung]
    IV --> NOTAR

    NOTAR --> BANK[Phase 4: Geschaeftskonto<br/>eroeffnen]
    NOTAR --> HR[Phase 5: Handelsregister-<br/>anmeldung durch Notar]

    BANK --> EINZAHL[Stammkapital<br/>einzahlen]
    EINZAHL --> HR

    HR --> WAIT((Wartezeit<br/>2-4 Wochen))
    WAIT --> HRB[HRB-Nummer<br/>erhalten]

    HRB --> P6A[Phase 6: Steuerliche<br/>Erfassung via ELSTER]
    HRB --> P6B[Phase 6: Gewerbeanmeldung<br/>beim Gewerbeamt]
    HRB --> P6C[Phase 6: Transparenz-<br/>register Meldung]

    P6A --> P7[Phase 7: Geschaeftsbetrieb<br/>aufnehmen]
    P6B --> P7
    P6C --> P7

    P7 --> P8[Phase 8: Laufende<br/>Compliance & Buchhaltung]

    style START fill:#2d6a4f,color:#fff
    style DECIDE fill:#e76f51,color:#fff
    style MP fill:#264653,color:#fff
    style IV fill:#264653,color:#fff
    style NOTAR fill:#2a9d8f,color:#fff
    style HRB fill:#e9c46a,color:#000
    style P7 fill:#2d6a4f,color:#fff
    style P8 fill:#264653,color:#fff
    style WAIT fill:#e76f51,color:#fff
```

---

## Entscheidungsbaum: Gruendungspfad

Die Wahl des Gruendungspfads haengt von drei Faktoren ab: Anzahl der Gesellschafter,
Bedarf an individuellen Regelungen und Budget. Das Musterprotokoll spart Kosten, ist
aber nur fuer einfache Konstellationen geeignet.

```mermaid
graph TD
    Q1{Wie viele<br/>Gesellschafter?}

    Q1 -->|4 oder mehr| IND_DIRECT[Individueller<br/>Gesellschaftsvertrag<br/>zwingend erforderlich]

    Q1 -->|1 bis 3| Q2{Benoetigen Sie<br/>individuelle Regelungen?<br/>z.B. Vesting, Nachfolge,<br/>besondere Stimmrechte}

    Q2 -->|Ja| IND[Individueller<br/>Gesellschaftsvertrag]

    Q2 -->|Nein| Q3{Budget-<br/>sensitiv?}

    Q3 -->|Ja, moeglichst<br/>guenstig| MUSTER[Musterprotokoll<br/>geringere Notarkosten]

    Q3 -->|Nein, Flexibilitaet<br/>ist wichtiger| IND2[Individueller<br/>Gesellschaftsvertrag<br/>empfohlen]

    IND_DIRECT --> RESULT_IND[/Ergebnis: Individuell\]
    IND --> RESULT_IND
    IND2 --> RESULT_IND

    MUSTER --> RESULT_MP[/Ergebnis: Musterprotokoll\]

    RESULT_IND --> COST_IND[Notarkosten ca. 500-800 EUR<br/>ggf. Anwaltskosten 500-1500 EUR<br/>Mehr Flexibilitaet]

    RESULT_MP --> COST_MP[Notarkosten ca. 190-250 EUR<br/>Keine Anwaltskosten noetig<br/>Eingeschraenkte Regelungen]

    style Q1 fill:#e76f51,color:#fff
    style Q2 fill:#e76f51,color:#fff
    style Q3 fill:#e76f51,color:#fff
    style RESULT_IND fill:#264653,color:#fff
    style RESULT_MP fill:#2a9d8f,color:#fff
    style COST_IND fill:#e9c46a,color:#000
    style COST_MP fill:#e9c46a,color:#000
```

---

## Dokumentenfluss

Dokumente werden von den Gruendern erstellt, vom Notar beglaubigt und dann an verschiedene
Behoerden weitergeleitet. Jede Behoerde sendet ein eigenes Ergebnis zurueck. Die folgende
Uebersicht zeigt, welches Dokument wohin geht und was zurueckkommt.

```mermaid
graph LR
    subgraph GRUENDER [Gruender]
        GV[Gesellschaftsvertrag<br/>oder Musterprotokoll]
        GL[Gesellschafterliste]
        GF[Geschaeftsfuehrer-<br/>bestellung]
        SE[Steuerliche<br/>Erfassung]
        GA[Gewerbeanmeldung]
        TR[Transparenzregister-<br/>meldung]
    end

    subgraph NOTAR [Notar]
        BEURK[Beurkundung]
        BEGL[Beglaubigung<br/>der Anmeldung]
    end

    subgraph BEHOERDEN [Behoerden]
        AG[Amtsgericht<br/>Handelsregister]
        FA[Finanzamt<br/>via ELSTER]
        GW[Gewerbeamt]
        TRG[Transparenz-<br/>register]
    end

    subgraph ERGEBNIS [Ergebnisse]
        HRB[HRB-Nummer]
        STN[Steuernummer<br/>+ USt-IdNr.]
        GWS[Gewerbeschein]
        TRE[Transparenzregister-<br/>eintrag bestaetigt]
    end

    GV --> BEURK
    GL --> BEGL
    GF --> BEGL

    BEURK --> AG
    BEGL --> AG
    SE --> FA
    GA --> GW
    TR --> TRG

    AG --> HRB
    FA --> STN
    GW --> GWS
    TRG --> TRE

    style GRUENDER fill:#f4f1de,color:#000
    style NOTAR fill:#e07a5f,color:#fff
    style BEHOERDEN fill:#3d405b,color:#fff
    style ERGEBNIS fill:#81b29a,color:#000
```

---

## Zeitstrahl: Woche fuer Woche

Der typische Gruendungsprozess dauert sechs bis acht Wochen. Die laengste Wartezeit entsteht
bei der Handelsregistereintragung. Einige Aufgaben koennen parallel erledigt werden, was den
Gesamtprozess beschleunigt.

```mermaid
gantt
    title Gruendungszeitstrahl CMG UG
    dateFormat YYYY-MM-DD
    axisFormat %d.%m.

    section Vorbereitung
    Namenspruefung IHK + Handelsregister  :v1, 2026-04-13, 5d
    Gesellschafter & Anteile festlegen     :v2, 2026-04-13, 5d
    Vertragsentwurf erstellen              :v3, 2026-04-15, 7d
    Geschaeftskonto recherchieren          :v4, 2026-04-17, 5d

    section Notartermin
    Notartermin vereinbaren                :n1, 2026-04-22, 3d
    Beurkundung beim Notar                 :milestone, n2, 2026-04-27, 0d
    Notar reicht HR-Anmeldung ein          :n3, after n2, 2d

    section Konto & Kapital
    Geschaeftskonto eroeffnen              :k1, after n2, 5d
    Stammkapital einzahlen                 :k2, after k1, 2d
    Einzahlungsbeleg an Notar              :k3, after k2, 1d

    section Handelsregister
    Pruefung durch Amtsgericht             :crit, hr1, after n3, 21d
    HRB-Nummer erhalten                   :milestone, hr2, after hr1, 0d

    section Behoerdenmeldungen
    Steuerliche Erfassung ELSTER           :b1, after hr2, 7d
    Gewerbeanmeldung                       :b2, after hr2, 3d
    Transparenzregister                    :b3, after hr2, 5d
    Steuernummer erhalten                  :b4, after b1, 14d

    section Geschaeftsbetrieb
    Impressum & Geschaeftsbriefe           :g1, after hr2, 3d
    Geschaeftsbetrieb aufnehmen            :milestone, g2, after b2, 0d
```

---

## Kostenfluss

Die Gruendungskosten unterscheiden sich je nach Pfad erheblich. Beim Musterprotokoll liegen
die Gesamtkosten typischerweise bei 400-600 EUR, beim individuellen Vertrag bei 1.200-2.500 EUR.
Die Verteilung zeigt, wo das Geld hinfliess.

**Musterprotokoll (guenstigster Pfad):**

```mermaid
pie title Kostenverteilung Musterprotokoll (ca. 500 EUR)
    "Notarkosten: ~190 EUR" : 190
    "Handelsregister: ~150 EUR" : 150
    "Gewerbeanmeldung: ~30 EUR" : 30
    "Transparenzregister: ~5 EUR" : 5
    "Geschaeftskonto Eroeffnung: ~0 EUR" : 1
    "Stammkapital (mind. 1 EUR): variabel" : 100
```

**Individueller Gesellschaftsvertrag:**

```mermaid
pie title Kostenverteilung Individuell (ca. 1.800 EUR)
    "Notarkosten: ~600 EUR" : 600
    "Anwaltskosten Vertrag: ~700 EUR" : 700
    "Handelsregister: ~150 EUR" : 150
    "Gewerbeanmeldung: ~30 EUR" : 30
    "Transparenzregister: ~5 EUR" : 5
    "Geschaeftskonto Eroeffnung: ~0 EUR" : 1
    "Stammkapital (variabel)" : 300
```

---

## Der Weg zur GmbH

Die UG ist als Einstiegsform gedacht -- per Gesetz muss ein Viertel des Jahresueberschusses
in die Ruecklage fliessen, bis 25.000 EUR erreicht sind. Dann kann die UG zur vollwertigen
GmbH umgewandelt werden, was mehr Ansehen und Vertrauen im Geschaeftsverkehr bringt.

```mermaid
graph TD
    UG([UG gegruendet<br/>Stammkapital: z.B. 500 EUR]) --> JAHR1[Jahr 1: Gewinn erwirtschaften]

    JAHR1 --> RUECKL{Jahresueberschuss<br/>vorhanden?}

    RUECKL -->|Nein / Verlust| WEITER1[Weiter wirtschaften<br/>keine Ruecklage noetig]
    WEITER1 --> JAHR1

    RUECKL -->|Ja| SPAR[25% des Jahresueberschusses<br/>in gesetzliche Ruecklage]

    SPAR --> CHECK{Ruecklage +<br/>Stammkapital<br/>>= 25.000 EUR?}

    CHECK -->|Nein| JAHRNEXT[Naechstes Geschaeftsjahr]
    JAHRNEXT --> JAHR1

    CHECK -->|Ja| ENTSCHEID{Umwandlung<br/>zur GmbH?}

    ENTSCHEID -->|Nein| BLEIB[Als UG weiterfuehren<br/>Ansparflicht entfaellt<br/>bei 25.000 EUR]

    ENTSCHEID -->|Ja| SCHRITT1[Kapitalerhoehungsbeschluss<br/>durch Gesellschafter]

    SCHRITT1 --> SCHRITT2[Notarielle Beurkundung<br/>der Satzungsaenderung]
    SCHRITT2 --> SCHRITT3[Stammkapital auf<br/>mind. 25.000 EUR erhoehen]
    SCHRITT3 --> SCHRITT4[Handelsregister-<br/>aenderung eintragen]
    SCHRITT4 --> GMBH([CMG GmbH<br/>eingetragen])

    style UG fill:#264653,color:#fff
    style GMBH fill:#2d6a4f,color:#fff
    style ENTSCHEID fill:#e76f51,color:#fff
    style CHECK fill:#e76f51,color:#fff
    style RUECKL fill:#e76f51,color:#fff
    style SPAR fill:#e9c46a,color:#000
    style SCHRITT1 fill:#2a9d8f,color:#fff
    style SCHRITT2 fill:#2a9d8f,color:#fff
    style SCHRITT3 fill:#2a9d8f,color:#fff
    style SCHRITT4 fill:#2a9d8f,color:#fff
```

---

## Behoerden-Netzwerk

In Deutschland loest eine Meldung bei einer Behoerde oft automatische Benachrichtigungen
an weitere Stellen aus. Nach der Gewerbeanmeldung werden z.B. Finanzamt, IHK und
Berufsgenossenschaft automatisch informiert -- man muss sich dort nicht selbst melden.

```mermaid
graph TD
    subgraph EIGENINITIATIVE [Eigene Meldungen]
        NOTAR[Notar]
        GRUENDER[Gruender]
    end

    NOTAR -->|reicht ein| AG[Amtsgericht<br/>Handelsregister]
    GRUENDER -->|meldet Gewerbe an| GW[Gewerbeamt]
    GRUENDER -->|meldet ueber ELSTER| FA[Finanzamt]
    GRUENDER -->|meldet sich| TRG[Transparenzregister]

    AG -->|traegt ein| HRB[HRB-Eintragung<br/>oeffentlich einsehbar]

    GW -->|meldet automatisch| FA2[Finanzamt]
    GW -->|meldet automatisch| IHK[IHK / HWK]
    GW -->|meldet automatisch| BG[Berufsgenossenschaft]
    GW -->|meldet automatisch| STAT[Statistisches<br/>Landesamt]
    GW -->|meldet automatisch| ZOLL[Hauptzollamt<br/>falls relevant]

    FA2 -->|vergibt| STN[Steuernummer]
    FA2 -->|vergibt| UST[USt-IdNr.]

    IHK -->|Pflichtmitgliedschaft| BEITRAG[IHK-Beitrag<br/>faellig]

    BG -->|Pflichtmitgliedschaft| BGBEITR[BG-Beitrag<br/>nach Lohnsumme]

    style EIGENINITIATIVE fill:#f4f1de,color:#000
    style AG fill:#3d405b,color:#fff
    style GW fill:#3d405b,color:#fff
    style FA fill:#3d405b,color:#fff
    style TRG fill:#3d405b,color:#fff
    style FA2 fill:#3d405b,color:#fff
    style IHK fill:#81b29a,color:#000
    style BG fill:#81b29a,color:#000
    style STAT fill:#81b29a,color:#000
    style ZOLL fill:#81b29a,color:#000
    style HRB fill:#e9c46a,color:#000
    style STN fill:#e9c46a,color:#000
    style UST fill:#e9c46a,color:#000
```

---

## Compliance-Zyklus: Das Gruendungsjahr

Nach der Gruendung beginnen die laufenden Pflichten sofort. Der Compliance-Zyklus umfasst
monatliche, quartalsweise und jaehrliche Aufgaben. Besonders im ersten Jahr ist die
Umsatzsteuer-Voranmeldung monatlich faellig (spaeter ggf. quartalsweise).

```mermaid
graph TD
    subgraph MONATLICH [Monatliche Pflichten]
        M1[Laufende<br/>Buchhaltung]
        M2[USt-Voranmeldung<br/>bis 10. des Folgemonats]
        M3[Lohnsteuer-Anmeldung<br/>falls Mitarbeiter]
    end

    subgraph QUARTALSWEISE [Quartalspflichten -- falls zutreffend]
        Q1[Vorauszahlung<br/>Koerperschaftsteuer]
        Q2[Vorauszahlung<br/>Gewerbesteuer]
        Q3[IHK-Beitraege<br/>ggf. quartalsweise]
    end

    subgraph JAEHRLICH [Jaehrliche Pflichten]
        J1[Jahresabschluss<br/>erstellen]
        J2[Koerperschaftsteuer-<br/>erklaerung]
        J3[Gewerbesteuer-<br/>erklaerung]
        J4[Umsatzsteuer-<br/>erklaerung]
        J5[Gesellschafter-<br/>versammlung]
        J6[Jahresabschluss<br/>im Bundesanzeiger<br/>offenlegen]
        J7[25% Jahresueberschuss<br/>in Ruecklage]
    end

    M1 -->|aggregiert zu| J1
    M2 -->|Jahressumme| J4

    J1 --> J5
    J5 -->|Feststellung| J6
    J5 -->|Gewinnverwendung| J7

    START([Gruendungstag]) --> M1
    START --> M2

    J6 --> FRIST1[Frist: 12 Monate<br/>nach Geschaeftsjahresende]
    J2 --> FRIST2[Frist: 31. Juli<br/>des Folgejahres<br/>mit Steuerberater spaeter]
    J3 --> FRIST2

    style MONATLICH fill:#e76f51,color:#fff
    style QUARTALSWEISE fill:#e9c46a,color:#000
    style JAEHRLICH fill:#264653,color:#fff
    style START fill:#2d6a4f,color:#fff
    style FRIST1 fill:#81b29a,color:#000
    style FRIST2 fill:#81b29a,color:#000
```

---

> **Tipp:** Dieses Dokument ist eine Orientierungshilfe und ersetzt keine rechtliche oder
> steuerliche Beratung. Alle Angaben zu Kosten und Fristen sind Richtwerte, die je nach
> Standort, Notar und Komplexitaet variieren koennen.
