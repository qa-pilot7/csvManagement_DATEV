# DATEV-Dashboard: Anleitung

Diese Anleitung enthält keine echten Daten. Alle Namen, Beträge und Dateinamen sind Platzhalter.

Sie gilt für beide Fassungen:

- `DATEV-Dashboard_leer.html`: leere Vorlage ohne Buchungen, Namen, Beträge und Firmennummern
- `DATEV-Dashboard_neu.html`: Fassung mit eingebauten Buchungsdaten

## Das Wichtigste zuerst

- Das Dashboard zeigt Buchungen, die aus einem Buchhaltungsprogramm (zum Beispiel Lexware Office) für DATEV exportiert wurden. **DATEV** ist die Software, mit der Steuerbüros arbeiten.
- Es zeigt die Buchungen so, wie sie in der Datei stehen. Fehler in der Datei werden nicht automatisch erkannt oder korrigiert.
- Es hilft beim Ansehen und Prüfen. Das Buchhaltungsprogramm und die Prüfung durch das Steuerbüro ersetzt es nicht.
- **Vorsicht beim Weitergeben:** Die Fassung mit Daten enthält echte Namen und Beträge. Zum Weitergeben ist die leere Vorlage gedacht.
  
![Dashboard Framework](Screenshot%201.png)

## Öffnen

Doppelklick auf die Datei genügt. Sie öffnet sich im Browser (zum Beispiel Chrome, Edge, Firefox oder Safari in einer aktuellen Version). Eine Installation, ein Konto oder Internet sind nicht nötig. Die Daten bleiben auf deinem Computer.

## Erste Schritte mit der leeren Vorlage

1. Datei öffnen. Oben steht der laufende Monat, alle Werte sind 0,00 €.
2. „CSV importieren“ klicken und die DATEV-Dateien des Monats auswählen. Am besten alle drei auf einmal:

| Datei | Beispiel für den Dateinamen | Inhalt |
|---|---|---|
| Buchungsstapel | `EXTF_Buchungsstapel_TTMMJJJJ_bis_TTMMJJJJ.csv` | Alle Buchungen |
| Stammdaten | `EXTF_Stammdaten_TTMMJJJJ_bis_TTMMJJJJ.csv` | Kunden und Lieferanten |
| Sachkonten | `EXTF_Sachkonten_TTMMJJJJ_bis_TTMMJJJJ.csv` | Namen der Konten |

3. Das Dashboard springt zum importierten Monat und füllt Kennzahlen, Diagramme und Tabellen.

Für weitere Monate wiederholst du Schritt 2.

## Was du siehst

Oben wählst du den Monat. Darunter gibt es drei Reiter, einen je DATEV-Datei.

### 1. Buchungsstapel (alle Buchungen des Monats)

Eine **Buchung** hält einen Vorgang fest: Datum, Betrag und zwei Konten. Ein **Buchungsstapel** ist die Datei mit allen Buchungen eines Zeitraums.

| Anzeige | Was es bedeutet | Wie es berechnet wird |
|---|---|---|
| Geldeingang | Geld, das auf Bank, Kasse und Zahlungsdiensten ankam | Zahlungseingänge auf den Geldkonten 1000 bis 1299 |
| Geldausgang | Geld, das von dort abging | Zahlungsausgänge auf denselben Konten |
| Veränderung | Eingang minus Ausgang. **Das ist kein Kontostand** | Geldeingang − Geldausgang |
| Gebuchte Erlöse, brutto | Gebuchte Einnahmen einschließlich Umsatzsteuer, auch wenn noch nicht bezahlt | Alle Konten, die mit 8 beginnen |
| Gebuchter Aufwand, brutto | Gebuchte Kosten einschließlich Umsatzsteuer, soweit sie anfällt | Konten 2120, 3000 und alle Konten, die mit 4 beginnen. Erstattungen sind nicht abgezogen |
| Kundenbelege ohne Zahlung | Was laut Buchungen bei Kunden noch offen ist | Kundenbelege − zugeordnete Zahlungen |
| Gebuchte Kautionen | Erhaltene Sicherheitsleistungen. Sie werden zurückgezahlt und sind keine Einnahme | Buchungen auf Konto 1734 |

Die Kontonummern in dieser Tabelle stammen aus dem **SKR03**, einem allgemeinen Standard-Kontenplan. Sie sind keine Bankverbindungen.

Darunter findest du:

- **Geldeingang und Geldausgang pro Tag:** Blau nach oben ist Eingang, Orange nach unten ist Ausgang. Fahre mit der Maus über einen Tag, um die Beträge zu sehen.
- **Aufwand nach Konto:** die Kosten, der größte Posten zuerst.
- **Kunden: bezahlt und offen:** Blau ist bezahlt, Grau ist offen. Beispiel: „Kunde A, 0,00 € offen“.
- **Alle Buchungen:** die vollständige Liste mit Suche, Filter und Sortierung.

### 2. Stammdaten (Kunden und Lieferanten)

**Stammdaten** sind die festen Angaben zu Geschäftspartnern. Kunden heißen in der Buchhaltung **Debitoren**, Lieferanten **Kreditoren**. Die Balken zeigen, bei wie vielen Partnern eine Angabe vorhanden ist. E-Mail-Adressen, USt-IDs und IBANs werden nur als „vorhanden“ oder „fehlt“ angezeigt.

### 3. Sachkonten (Namen der Konten)

Ein **Sachkonto** ist eine Schublade für eine Art von Vorgang, zum Beispiel für Miete oder Telefon. Fehlt der Name eines Kontos in der DATEV-Datei, ergänzt das Dashboard ihn aus einer hinterlegten Liste nach SKR03. Steht das Konto auch dort nicht, erscheint „Ohne Namen“.

## Bedienung

| Du möchtest | So geht es |
|---|---|
| Einen Monat laden | „CSV importieren“ klicken oder die Dateien auf die Kopfleiste ziehen |
| Einen importierten Monat entfernen | „Import entfernen“. Das lässt sich nicht rückgängig machen |
| Den Monat wechseln | Auswahlfeld oder Pfeile oben |
| Eine Buchung suchen | Name, Text, Beleg, Konto oder Betrag in das Suchfeld eingeben |
| Eine Buchung ändern | „Korrigieren“ in der Zeile, Werte ändern, „Speichern“ |
| Eine Buchung ergänzen | „Neue Buchung“ |
| Eine Änderung zurücknehmen | „Rückgängig“ direkt danach, oder „Original“ in der geänderten Zeile |
| Eine gelöschte Buchung zurückholen | Filter „Gelöscht“ wählen, dann „Wiederherstellen“ |
| Das Ergebnis speichern | „DATEV-CSV herunterladen“ |
| Drucken oder als PDF sichern | Druckfunktion des Browsers. Es werden alle drei Reiter gedruckt |

Geänderte Zeilen sind gelb, neue grün und gelöschte rot hinterlegt. Bei geänderten Zeilen steht der alte Wert in der Spalte „Vorher“.

**Begriffe in der Tabelle**

- **Konto (Soll) und Gegenkonto (Haben):** die beiden Seiten einer Buchung. Bei einer Bankbuchung steht das Bankkonto im Soll, wenn Geld ankommt, und im Haben, wenn Geld abgeht.
- **BU:** Buchungsschlüssel. Er sagt DATEV vor allem, welche Umsatzsteuer gilt.
- **Beleg:** Nummer der Rechnung oder des Dokuments, zum Beispiel „RE-0000“.
- **Zeile:** Position in der DATEV-Datei. Die zwei Kopfzeilen zählen mit, die erste Buchung hat also Zeile 3.
- **EXTF:** Kennzeichen am Anfang von DATEV-Dateien, die aus einem anderen Programm stammen.

## Woher die Zahlen kommen

| Inhalt | Quelle |
|---|---|
| Buchungen | Datei „Buchungsstapel“ |
| Kunden und Lieferanten | Datei „Stammdaten“ |
| Kontennamen | Datei „Sachkonten“, sonst die hinterlegte Liste nach SKR03. Diese ist teils gekürzt und nicht einzeln gegen die amtliche DATEV-Liste geprüft |
| Summen und Diagramme | Vom Dashboard aus diesen Dateien berechnet |

## Bekannte Grenzen

1. **Der Download ist nicht immer textgleich mit dem Original.** Kontonummern (IBANs), E-Mail-Adressen und ähnliche Nummern werden im Buchungstext gekürzt, auch bei Buchungen, die du nicht geändert hast. Beträge und Konten ändern sich dadurch nicht. Kläre vor der Übergabe an das Steuerbüro, welche Datei gilt.
2. **Löschen hinterlässt im Download keine Spur.** Die gelöschte Buchung fehlt dort einfach. Für bereits **festgeschriebene** (endgültig gesperrte) Buchungen ist das nicht zulässig (§ 146 Abs. 4 AO, GoBD). Dort braucht es eine Stornobuchung, also eine Gegenbuchung, und danach die richtige Neubuchung.
3. **Der offene Betrag bei Kunden ist kein reiner Umsatz.** Er kann auch Kautionen und durchlaufende Posten enthalten. Nicht zugeordnete Zahlungen fehlen, der Betrag kann daher zu hoch sein.
4. **Es gibt keine Anfangsbestände.** Kontostände lassen sich deshalb nicht ablesen.
5. **Erlöse minus Aufwand ergibt nicht den Gewinn.** Die Beträge sind brutto, und nicht alle Vorgänge zählen mit, zum Beispiel Kreditraten auf Darlehenskonten.
6. **Änderungen und Importe liegen nur in deinem Browser.** Beim Weitergeben der Datei gehen sie nicht mit. Beim Löschen der Browserdaten gehen sie verloren, beim Verschieben oder Umbenennen der Datei je nach Browser ebenfalls. Lade deinen Stand deshalb regelmäßig herunter.
7. **Es wird nur eine Firma unterstützt.** Die leere Vorlage nimmt nach dem ersten Import nur noch Dateien derselben Firma an, die Fassung mit Daten nur Dateien der eingebauten Firma. Der Kontenplan muss SKR03 sein.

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
