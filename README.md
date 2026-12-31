# DATEV-Dashboard

Das DATEV-Dashboard zeigt Buchungen im [DATEV-Format](https://developer.datev.de/de/file-formats/details/datev-format/getting-started) als Kennzahlen, Diagramme und Tabellen. Du kannst Buchungen prüfen, korrigieren und wieder als DATEV-CSV herunterladen. Es besteht aus einer einzigen HTML-Datei und läuft ohne Installation im Browser.

![Leeres DATEV-Dashboard mit Monatsauswahl, drei Reitern, Kennzahlen und Diagrammen](Screenshot%201.png)

> [!NOTE]
> Diese Anleitung enthält keine echten Daten. Alle Namen, Beträge und Dateinamen sind Platzhalter.

## Inhalt

- [Das Wichtigste zuerst](#das-wichtigste-zuerst)
- [Erste Schritte](#erste-schritte)
- [Was du siehst](#was-du-siehst)
- [Bedienung](#bedienung)
- [Zielformat: DATEV-Format](#zielformat-datev-format)
- [Woher die Zahlen kommen](#woher-die-zahlen-kommen)
- [Bekannte Grenzen](#bekannte-grenzen)
- [Wechsel vom alten Dashboard](#wechsel-vom-alten-dashboard)
- [Was am Design geändert wurde](#was-am-design-geändert-wurde)

## Das Wichtigste zuerst

- Das Dashboard zeigt Buchungen, die aus einem Buchhaltungsprogramm (zum Beispiel Lexware Office) für DATEV exportiert wurden. **DATEV** ist die Software, mit der Steuerbüros arbeiten.
- Es zeigt die Buchungen so, wie sie in der Datei stehen. Fachliche Fehler, zum Beispiel ein falsches Konto, werden nicht erkannt oder korrigiert.
- Es hilft beim Ansehen und Prüfen. Das Buchhaltungsprogramm und die Prüfung durch das Steuerbüro ersetzt es nicht.

Die Anleitung gilt für beide Fassungen:

| Datei | Inhalt | Weitergeben? |
| --- | --- | --- |
| `DATEV-Dashboard_leer.html` | Leere Vorlage ohne Buchungen, Namen, Beträge und Firmennummern | Ja |
| `DATEV-Dashboard_neu.html` | Fassung mit eingebauten Buchungsdaten, nicht in diesem Repository | Nein |

> [!WARNING]
> Die Fassung mit Daten enthält echte Namen und Beträge. Gib nur die leere Vorlage weiter.

## Erste Schritte

Ein Doppelklick auf die Datei genügt. Sie öffnet sich im Browser, zum Beispiel in einer aktuellen Version von Chrome, Edge, Firefox oder Safari. Ein Konto oder Internet ist nicht nötig. Die Daten bleiben auf deinem Computer.

1. Öffne die leere Vorlage. Oben steht der laufende Monat, alle Werte sind 0,00 €.
2. Klicke auf **CSV importieren** und wähle die DATEV-Dateien des Monats aus, am besten alle drei auf einmal.
3. Das Dashboard springt zum importierten Monat und füllt Kennzahlen, Diagramme und Tabellen.

Für weitere Monate wiederholst du Schritt 2.

| Datei | Beispiel für den Dateinamen | Inhalt |
| --- | --- | --- |
| Buchungsstapel | `EXTF_Buchungsstapel_TTMMJJJJ_bis_TTMMJJJJ.csv` | Alle Buchungen |
| Stammdaten | `EXTF_Stammdaten_TTMMJJJJ_bis_TTMMJJJJ.csv` | Kunden und Lieferanten |
| Sachkonten | `EXTF_Sachkonten_TTMMJJJJ_bis_TTMMJJJJ.csv` | Namen der Konten |

> [!CAUTION]
> Importierst du einen Buchungsstapel für einen Monat noch einmal, fragt das Dashboard nach. Beim Ersetzen gehen deine Korrekturen und Löschungen dieses Monats verloren. Selbst angelegte Buchungen bleiben.

## Was du siehst

Oben wählst du den Monat. Darunter gibt es drei Reiter, einen je DATEV-Datei. Fehlen für einen Monat Stammdaten oder Sachkonten, zeigt das Dashboard die zeitlich nächste Datei und weist darauf hin.

### Buchungsstapel

Eine **Buchung** hält einen Vorgang fest: Datum, Betrag und zwei Konten. Ein **Buchungsstapel** ist die Datei mit allen Buchungen eines Zeitraums.

| Anzeige | Was es bedeutet | Wie es berechnet wird |
| --- | --- | --- |
| Geldeingang | Geld, das auf Bank, Kasse und Zahlungsdiensten ankam | Zahlungseingänge auf den Geldkonten 1000 bis 1299 |
| Geldausgang | Geld, das von dort abging | Zahlungsausgänge auf denselben Konten |
| Veränderung | Eingang minus Ausgang. **Das ist kein Kontostand** | Geldeingang − Geldausgang |
| Gebuchte Erlöse, brutto | Gebuchte Einnahmen einschließlich Umsatzsteuer, auch wenn noch nicht bezahlt | Haben − Soll auf allen vierstelligen Konten, die mit 8 beginnen |
| Gebuchter Aufwand, brutto | Gebuchte Kosten einschließlich Umsatzsteuer, soweit sie anfällt | Soll auf den Konten 2120, 3000 und allen vierstelligen Konten, die mit 4 beginnen. Erstattungen sind nicht abgezogen |
| Kundenbelege ohne Zahlung | Was laut Buchungen bei Kunden noch offen ist | Kundenbelege − zugeordnete Zahlungen, aus allen importierten Monaten bis zum angezeigten |
| Gebuchte Kautionen | Erhaltene Sicherheitsleistungen. Sie werden zurückgezahlt und sind keine Einnahme | Haben auf Konto 1734. Rückzahlungen sind nicht abgezogen |

Die Kontonummern in dieser Tabelle stammen aus dem **SKR03**, einem allgemeinen Standard-Kontenplan. Sie sind keine Bankverbindungen.

Darunter findest du:

- **Geldeingang und Geldausgang pro Tag:** Blau nach oben ist Eingang, Orange nach unten ist Ausgang. Fahre mit der Maus über einen Tag, um die Beträge zu sehen.
- **Aufwand nach Konto:** die Kosten, der größte Posten zuerst.
- **Kunden: bezahlt und offen:** Blau ist bezahlt, Grau ist offen. Beispiel: „Kunde A, 0,00 € offen“.
- **Alle Buchungen:** die vollständige Liste mit Suche, Filter und Sortierung.

### Stammdaten

**Stammdaten** sind die festen Angaben zu Geschäftspartnern. Kunden heißen in der Buchhaltung **Debitoren**, Lieferanten **Kreditoren**. Die Balken zeigen, bei wie vielen Partnern eine Angabe vorhanden ist. E-Mail-Adressen, USt-IDs und IBANs werden nur als „vorhanden“ oder „fehlt“ angezeigt.

### Sachkonten

Ein **Sachkonto** ist eine Schublade für eine Art von Vorgang, zum Beispiel für Miete oder Telefon. Fehlt der Name eines Kontos in der DATEV-Datei, ergänzt das Dashboard ihn aus einer hinterlegten Liste nach SKR03. Steht das Konto auch dort nicht, erscheint „Ohne Namen“.

## Bedienung

| Du möchtest | So geht es |
| --- | --- |
| Einen Monat laden | **CSV importieren** klicken oder die Dateien auf die Kopfleiste ziehen |
| Einen importierten Monat entfernen | **Import entfernen**. Das löscht auch alle Änderungen und selbst angelegten Buchungen dieses Monats und lässt sich nicht rückgängig machen |
| Den Monat wechseln | Auswahlfeld oder Pfeile oben |
| Eine Buchung suchen | Name, Text, Beleg, Konto oder Betrag in das Suchfeld eingeben |
| Eine Buchung ändern | **Korrigieren** in der Zeile, Werte ändern, **Speichern** |
| Eine Buchung ergänzen | **Neue Buchung** |
| Eine Änderung zurücknehmen | **Rückgängig** direkt danach oder **Original** in der geänderten Zeile |
| Eine gelöschte Buchung zurückholen | Filter **Gelöscht** wählen, dann **Wiederherstellen** |
| Das Ergebnis speichern | **DATEV-CSV herunterladen** |
| Drucken oder als PDF sichern | Druckfunktion des Browsers. Es werden alle drei Reiter gedruckt |

Geänderte Zeilen sind gelb, neue grün und gelöschte rot hinterlegt. Bei geänderten Zeilen steht der alte Wert in der Spalte „Vorher“.

### Begriffe in der Tabelle

- **Konto (Soll) und Gegenkonto (Haben):** die beiden Seiten einer Buchung. Bei einer Bankbuchung steht das Bankkonto im Soll, wenn Geld ankommt, und im Haben, wenn Geld abgeht.
- **BU:** Buchungsschlüssel. Er sagt DATEV vor allem, welche Umsatzsteuer gilt.
- **Beleg:** Nummer der Rechnung oder des Dokuments, zum Beispiel „RE-0000“.
- **Zeile:** Position in der DATEV-Datei. Die zwei Kopfzeilen zählen mit, die erste Buchung hat also Zeile 3.

## Zielformat: DATEV-Format

Das Dashboard wurde für das [DATEV-Format](https://developer.datev.de/de/file-formats/details/datev-format/getting-started) gebaut. Das ist eine CSV-Datei mit festem Aufbau, die mit einem Kürzel beginnt:

- **EXTF:** Die Datei stammt aus einem anderen Programm.
- **DTVF:** Die Datei stammt aus einem DATEV-Programm.

Das Dashboard liest beide. Sein Download behält das Kürzel der importierten Datei, der Dateiname beginnt immer mit `EXTF_`.

### Unterstützte Formate

| Reiter | Formatname in der Datei | Kategorie | Aktuelle Version laut DATEV | Import | Download |
| --- | --- | :---: | :---: | :---: | :---: |
| Buchungsstapel | `Buchungsstapel` | 21 | 13 | Ja | Ja |
| Stammdaten | `Debitoren/Kreditoren` | 16 | 5 | Ja | Nein |
| Sachkonten | `Kontenbeschriftungen` | 20 | 3 | Ja | Nein |

Andere Formate, zum Beispiel „Wiederkehrende Buchungen“ oder „Zahlungsbedingungen“, lehnt das Dashboard ab.

### Aufbau einer Datei

| Zeile | Inhalt |
| --- | --- |
| 1 | Kopfzeile (Header) mit Angaben zur Datei, zum Beispiel Format, Firma und Zeitraum |
| 2 | Spaltenüberschriften |
| ab 3 | Daten, eine Zeile je Buchung, Geschäftspartner oder Konto |

So arbeiten Datei und Dashboard zusammen:

```mermaid
flowchart LR
  subgraph datei["DATEV-Datei (CSV)"]
    direction TB
    z1["Zeile 1: Kopfzeile<br/>Format, Firma, Zeitraum"]
    z2["Zeile 2: Spaltenüberschriften"]
    z3["Ab Zeile 3: Daten"]
    z1 --> z2 --> z3
  end
  datei -->|"CSV importieren"| db["DATEV-Dashboard<br/>prüfen und korrigieren"]
  db -->|"DATEV-CSV herunterladen"| neu["Buchungsstapel<br/>mit deinen Änderungen"]
  neu --> stb["Steuerbüro"]
```

Gekürztes Beispiel für einen Buchungsstapel mit Platzhaltern:

```text
"EXTF";700;21;"Buchungsstapel";13;JJJJMMTTHHMMSSFFF;;"RE";"";"";BERATER;MANDANT;JJJJ0101;4;JJJJMM01;JJJJMMTT;…
Umsatz (ohne Soll/Haben-Kz);Soll/Haben-Kennzeichen;WKZ Umsatz;…;Konto;Gegenkonto (ohne BU-Schlüssel);…
99,99;"S";"EUR";…;1200;10000;…
```

### Technische Regeln

| Merkmal | Vorgabe von DATEV | Download des Dashboards |
| --- | --- | --- |
| Trennzeichen | Semikolon | Semikolon |
| Zeilenende | CR/LF | CR/LF |
| Textfelder | In Anführungszeichen, enthaltene Anführungszeichen verdoppelt | Gefüllte Textfelder ebenso. Leere Textfelder neuer Buchungen stehen ohne Anführungszeichen |
| Dezimalzeichen | Komma, zum Beispiel `99,99` | Komma |
| Größe eines Buchungsstapels | Höchstens 99.999 Buchungen je Datei | Wird nicht geprüft |
| Belegdatum | `TTMM` ohne Jahr | `TTMM` ohne Jahr |
| Zeichensatz | Standard ist ISO-8859-1 bzw. Windows-1252, Unicode nur mit Byte Order Mark (BOM) | Windows-1252. Zeichen, die es dort nicht gibt, werden zu `?` |
| Buchungstext | Höchstens 60 Zeichen | Eingabe auf 60 Zeichen begrenzt |
| Belegnummer (Belegfeld 1) | Höchstens 36 Zeichen. Leerzeichen, Umlaute, Punkt, Komma, Semikolon und Doppelpunkt sind unzulässig | Eingabe auf 36 Zeichen begrenzt, unzulässige Zeichen werden nicht geprüft |

Unicode-Dateien nimmt DATEV nur beim manuellen Import oder über die Online-Schnittstelle an. Der Download in Windows-1252 umgeht diese Einschränkung.

Beim Import erkennt das Dashboard Windows-1252 und UTF-8, auch UTF-8 ohne BOM.

### Was beim Import geprüft wird

| Feld in der Kopfzeile | Verhalten des Dashboards |
| --- | --- |
| 1: Kennzeichen | Muss `EXTF` oder `DTVF` sein |
| 4: Formatname | Muss eines der drei unterstützten Formate sein |
| 11 und 12: Berater- und Mandantennummer | Müssen zur zuerst importierten Firma passen |
| 15 und 16: Zeitraum | Bestimmen den Monat. Fehlen sie, zählt der Zeitraum im Dateinamen |
| 27: Sachkontenrahmen | Muss `03` (SKR03) oder leer sein |

Bei Buchungen prüft das Dashboard außerdem, ob Betrag und Belegdatum gültig und beide Konten vorhanden sind. Ist eine Zeile ungültig, wird die ganze Datei abgelehnt.

> [!IMPORTANT]
> **Nicht** geprüft werden Header-Version (`700`), Formatversion, Sachkontenlänge und Festschreibung. Prüfe eine heruntergeladene Datei deshalb vor der Übergabe, zum Beispiel mit einem Testimport im Steuerbüro.

### Festschreibung

Festgeschriebene Buchungen sind in DATEV endgültig gesperrt. Ob das beim Import passiert, steuert im Buchungsstapel das Feld 114:

| Wert | Bedeutung bei DATEV |
| --- | --- |
| `0` | Die Buchung wird nicht festgeschrieben |
| `1` | Nach dem Import ist der **ganze Stapel** gesperrt, auch wenn nur eine Buchung diesen Wert hat |
| leer | Nicht festgelegt, DATEV schreibt automatisch fest |

Auch die Kopfzeile hat in Feld 21 ein Kennzeichen für die Festschreibung. Das Dashboard übernimmt beide Angaben aus der importierten Datei unverändert. Neue Buchungen erhalten `0`. Steht in derselben Datei irgendwo eine `1`, werden sie trotzdem mit gesperrt.

Quelle: [DATEV, Buchungsstapel, Feld 114](https://developer.datev.de/de/file-formats/details/datev-format/format-description/booking-batch)

### Was im Download steht

DATEV empfiehlt für Buchungsstapel:

> „Erstellen Sie pro Buchungsperiode eine eigene Text-Datei“
>
> Quelle: [DATEV Developer Portal, Buchungsstapel](https://developer.datev.de/de/file-formats/details/datev-format/format-description/booking-batch)

Dazu passt der Download, denn er enthält immer genau einen Monat:

- Der Download enthält den Buchungsstapel des angezeigten Monats. Umfasst die importierte Datei mehrere Monate, gibt es je Monat eine eigene Datei.
- Der Dateiname lautet `EXTF_Buchungsstapel_TTMMJJJJ_bis_TTMMJJJJ_bearbeitet.csv`.
- In der Kopfzeile wird der Zeitpunkt der Erstellung erneuert. Bei mehreren Monaten wird auch der Zeitraum angepasst.
- Unveränderte Zeilen werden übernommen, siehe aber [Grenze 1](#bekannte-grenzen). In korrigierten Zeilen ändern sich nur die betroffenen Felder.
- Neue Buchungen stehen am Ende und sind als nicht festgeschrieben (`0`) gekennzeichnet, sofern die Datei diese Spalte hat.

### Spezifikation bei DATEV

- [Einstieg](https://developer.datev.de/de/file-formats/details/datev-format/getting-started)
- [Zeichensatz](https://developer.datev.de/de/file-formats/details/datev-format/character-set)
- [Formatbeschreibung](https://developer.datev.de/de/file-formats/details/datev-format/format-description)
- [Kopfzeile (Header)](https://developer.datev.de/de/file-formats/details/datev-format/format-description/header)
- [Buchungsstapel](https://developer.datev.de/de/file-formats/details/datev-format/format-description/booking-batch)

Stand der Angaben: 31.12.2026.

## Woher die Zahlen kommen

| Inhalt | Quelle |
| --- | --- |
| Buchungen | Datei „Buchungsstapel“ |
| Kunden und Lieferanten | Datei „Stammdaten“ |
| Kontennamen | Datei „Sachkonten“, sonst die hinterlegte Liste nach SKR03. Diese ist teils gekürzt und nicht einzeln gegen die amtliche DATEV-Liste geprüft |
| Summen und Diagramme | Vom Dashboard aus diesen Dateien berechnet |

## Bekannte Grenzen

1. **Der Download ist nicht immer textgleich mit dem Original.** Kontonummern (IBANs), E-Mail-Adressen und ähnliche Nummern werden im Buchungstext gekürzt, auch bei Buchungen, die du nicht geändert hast. Beträge und Konten ändern sich dadurch nicht. Kläre vor der Übergabe an das Steuerbüro, welche Datei gilt.
2. **Löschen hinterlässt im Download keine Spur.** Die gelöschte Buchung fehlt dort einfach. Für bereits **festgeschriebene** (endgültig gesperrte) Buchungen ist das nicht zulässig (§ 146 Abs. 4 AO, GoBD). Dort braucht es eine Stornobuchung, also eine Gegenbuchung, und danach die richtige Neubuchung. Das Dashboard warnt nicht, wenn eine Buchung festgeschrieben ist.
3. **Der offene Betrag bei Kunden ist kein reiner Umsatz.** Er kann auch Kautionen und durchlaufende Posten enthalten. Nicht zugeordnete Zahlungen fehlen, der Betrag kann daher zu hoch sein.
4. **Es gibt keine Anfangsbestände.** Kontostände lassen sich deshalb nicht ablesen.
5. **Erlöse minus Aufwand ergibt nicht den Gewinn.** Die Beträge sind brutto, und nicht alle Vorgänge zählen mit, zum Beispiel Kreditraten auf Darlehenskonten.
6. **Änderungen und Importe liegen nur in deinem Browser.** Beim Weitergeben der Datei gehen sie nicht mit. Beim Löschen der Browserdaten gehen sie verloren, beim Verschieben oder Umbenennen der Datei je nach Browser ebenfalls. Lade deinen Stand deshalb regelmäßig herunter.
7. **Es wird nur eine Firma unterstützt.** Die leere Vorlage nimmt nach dem ersten Import nur noch Dateien derselben Firma an, die Fassung mit Daten nur Dateien der eingebauten Firma.
8. **Der Kontenplan muss SKR03 mit vierstelligen Sachkonten sein.** DATEV erlaubt vier bis acht Stellen. Dateien mit längeren Kontonummern werden nicht abgelehnt, die Kennzahlen sind dann aber falsch.

## Wechsel vom alten Dashboard

Änderungen aus einer früheren Fassung erscheinen in einer neuen möglicherweise nicht. Lade dort die DATEV-CSV herunter und importiere sie in der neuen Fassung. Die Buchungen sind dann übernommen, die Markierungen „Neu“ und „Korrigiert“ aber nicht mehr sichtbar.

## Was am Design geändert wurde

- Ruhige, einheitliche Farben statt 3D-Effekten, Verläufen und Schatten
- Kompakte Kopfleiste mit Titel, Monat und Schaltflächen
- Schlanke Reiter und eine Dateizeile statt der großen Farbfläche
- Flache Balken in den Diagrammen, Name, Balken und Betrag in einer Zeile
- Tabelle mit mehr sichtbaren Spalten. „Vorher“ erscheint nur, wenn es Korrekturen gibt
- Bessere Darstellung auf dem Handy und im Dunkelmodus
- Eine Korrektur beim Drucken: Bisher blieben Felder nicht geöffneter Reiter leer
