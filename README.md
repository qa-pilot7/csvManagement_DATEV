# DATEV-Dashboard: Anleitung

Datei: `DATEV-Dashboard_neu.html` · Stand: 30.12.2026 · Enthaltener Monat: Januar 2024

## Das Wichtigste zuerst

- Das Dashboard zeigt die Buchungen, die aus Lexware Office für DATEV exportiert wurden. **DATEV** ist die Software, mit der Steuerbüros arbeiten.
- Gezeigt wird der **unkorrigierte Originalexport**. Bekannte Fehler sind darin noch enthalten. Die Zahlen sind ein Arbeitsstand und kein geprüftes Ergebnis.
- Das Dashboard hilft beim Ansehen und Prüfen. Es ersetzt weder Lexware Office noch die Prüfung durch das Steuerbüro.
- **Die Datei enthält echte Namen von Kunden und Lieferanten sowie Beträge.** Bitte nur an Personen weitergeben, die diese Daten sehen dürfen.

## Öffnen

Doppelklick auf die Datei genügt. Sie öffnet sich im Browser (zum Beispiel Chrome, Edge, Firefox oder Safari in einer aktuellen Version). Eine Installation, ein Konto oder Internet sind nicht nötig. Die Daten bleiben auf deinem Computer.

## Was du siehst

Oben wählst du den Monat. Darunter gibt es drei Reiter, einen je DATEV-Datei.

### 1. Buchungsstapel (alle Buchungen des Monats)

Eine **Buchung** hält einen Vorgang fest: Datum, Betrag und zwei Konten. Ein **Buchungsstapel** ist die Datei mit allen Buchungen eines Zeitraums.

| Anzeige | Januar 2024 | Was es bedeutet | Wie es berechnet wird |
|---|---:|---|---|
| Geldeingang | 13.273,16 € | Geld, das auf Commerzbank und PayPal ankam | Zahlungseingänge auf den Geldkonten 1000 bis 1299 |
| Geldausgang | 20.173,19 € | Geld, das von dort abging | Zahlungsausgänge auf denselben Konten |
| Veränderung | −6.900,03 € | Eingang minus Ausgang. **Das ist kein Kontostand** | 13.273,16 − 20.173,19 |
| Gebuchte Erlöse, brutto | 24.547,21 € | Gebuchte Einnahmen einschließlich Umsatzsteuer, auch wenn noch nicht bezahlt | Alle Konten, die mit 8 beginnen (hier 8400 und 8640) |
| Gebuchter Aufwand, brutto | 8.783,46 € | Gebuchte Kosten einschließlich Umsatzsteuer, soweit sie anfällt | Konten 2120, 3000 und alle Konten, die mit 4 beginnen. Erstattungen sind nicht abgezogen |
| Kundenbelege ohne Zahlung | 21.431,49 € | Was laut Buchungen bei Kunden noch offen ist | Kundenbelege 31.095,14 € minus zugeordnete Zahlungen 9.663,65 € |
| Gebuchte Kautionen | 5.750,00 € | Sicherheitsleistungen der Mieter. Sie werden zurückgezahlt und sind keine Einnahme | Buchungen auf Konto 1734 |

Darunter findest du:

- **Geldeingang und Geldausgang pro Tag:** Blau nach oben ist Eingang, Orange nach unten ist Ausgang. Fahre mit der Maus über einen Tag, um die Beträge zu sehen.
- **Aufwand nach Konto:** die Kosten, der größte Posten zuerst.
- **Kunden: bezahlt und offen:** Blau ist bezahlt, Grau ist offen.
- **Alle Buchungen:** die vollständige Liste mit Suche, Filter und Sortierung.

### 2. Stammdaten (Kunden und Lieferanten)

**Stammdaten** sind die festen Angaben zu Geschäftspartnern. Enthalten sind 31 Partner: 10 Kunden (**Debitoren**) und 21 Lieferanten (**Kreditoren**). Die Balken zeigen, bei wie vielen Partnern eine Angabe vorhanden ist. E-Mail-Adressen, USt-IDs und IBANs werden nur als „vorhanden“ oder „fehlt“ angezeigt.

### 3. Sachkonten (Namen der Konten)

Ein **Sachkonto** ist eine Schublade für eine Art von Vorgang, zum Beispiel 4210 für Miete. Im Januar werden 26 Sachkonten genutzt. Die DATEV-Datei benennt davon nur zwei, nämlich 1201 (Paypal) und 1203 (Commerzbank Konto). Die übrigen Namen sind nach dem **SKR03** ergänzt, dem Standard-Kontenplan deiner Buchhaltung.

## Bedienung

| Du möchtest | So geht es |
|---|---|
| Einen weiteren Monat laden | „CSV importieren“ klicken oder die Dateien auf die Kopfleiste ziehen. Mehrere Dateien auf einmal sind möglich |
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
- **Beleg:** Nummer der Rechnung oder des Dokuments.
- **EXTF:** Kennzeichen am Anfang von DATEV-Dateien, die aus einem anderen Programm stammen.

## Woher die Zahlen kommen

| Inhalt | Quelle |
|---|---|
| 110 Buchungen | `EXTF_Buchungsstapel_01012024_bis_31012024.csv` |
| 31 Geschäftspartner | `EXTF_Stammdaten_01012024_bis_31012024.csv` |
| 2 Kontennamen | `EXTF_Sachkonten_01012024_bis_31012024.csv` |
| Übrige Kontennamen | Im Dashboard hinterlegte Liste nach SKR03, teils gekürzt. Nicht einzeln gegen die amtliche DATEV-Liste geprüft |
| Summen und Diagramme | Vom Dashboard aus diesen Dateien berechnet |

Geprüft am 30.12.2026: Ein frischer Import der drei Dateien ergibt dieselben Werte wie die eingebauten Daten. Altes und neues Dashboard liefern dieselben Zahlen, Texte und Downloads.

## Bekannte Grenzen

1. **Der Download ist nicht textgleich mit dem Original.** Kontonummern (IBANs), E-Mail-Adressen und ähnliche Nummern werden im Buchungstext gekürzt, auch bei Buchungen, die du nicht geändert hast. Im Januar betrifft das 18 von 110 Buchungen. Beträge und Konten ändern sich dadurch nicht. Für das Steuerbüro sollte vorher geklärt sein, welche Datei gilt.
2. **Löschen hinterlässt im Download keine Spur.** Die gelöschte Buchung fehlt dort einfach. Für bereits **festgeschriebene** (endgültig gesperrte) Buchungen ist das nicht zulässig (§ 146 Abs. 4 AO, GoBD). Dort braucht es eine Stornobuchung, also eine Gegenbuchung, und danach die richtige Neubuchung.
3. **Bekannte Buchungsfehler sind noch enthalten.** Die Prüfung vom Dezember 2026 stuft im Januar 11 Buchungen als „Korrigieren“ und 60 als „Prüfen“ ein (`auswertung/Pruefung_DATEV_Januar_2024.xlsx`, Blatt „Ergebnis“). Achtung bei den Zeilennummern: Das Dashboard zählt die zwei Kopfzeilen der Datei mit. Zeile 3 im Dashboard ist deshalb Zeile 1 in der Prüfliste. Der korrigierte Entwurf liegt getrennt unter `auswertung/2024/`.
4. **Der offene Betrag bei Kunden ist kein reiner Umsatz.** In den Kundenbelegen von 31.095,14 € stecken 24.452,01 € Erlöse, 5.750,00 € Kautionen und 893,13 € durchlaufende Posten. Außerdem sind viele Zahlungen noch nicht zugeordnet, daher ist nicht sicher, dass die Kunden wirklich so viel schulden.
5. **Es gibt keine Anfangsbestände.** Kontostände lassen sich deshalb nicht ablesen.
6. **Der Aufwand ist nicht der Gewinnabzug.** Kreditraten auf Konto 630 (Januar: 5.092,75 €) sind nicht enthalten, und die Beträge sind brutto. Einnahmen minus Aufwand ergibt hier also nicht den Gewinn.
7. **Nur Januar 2024 ist eingebaut.** Weitere Monate musst du importieren.
8. **Änderungen liegen nur in deinem Browser.** Wer die Datei weitergibt, gibt Änderungen und importierte Monate nicht mit. Beim Löschen der Browserdaten gehen sie verloren, beim Verschieben oder Umbenennen der Datei je nach Browser ebenfalls. Lade deinen Stand deshalb regelmäßig herunter.
9. **Der Import nimmt nur Dateien deiner Firma an** (Beraternummer 474769, Mandantennummer 20042, SKR03). Ändert das neue Steuerbüro diese Nummern, muss das Dashboard angepasst werden.

## Wechsel vom alten Dashboard

Hast du im alten Dashboard schon etwas geändert, erscheint das im neuen möglicherweise nicht. Lade dort die DATEV-CSV herunter und importiere sie im neuen Dashboard. Die Buchungen sind dann übernommen, die Markierungen „Neu“ und „Korrigiert“ aber nicht mehr sichtbar.

## Leere Vorlage

`DATEV-Dashboard_leer.html` ist dasselbe Dashboard ohne Buchungen, Namen, Beträge und Firmennummern. Lade zuerst über „CSV importieren“ deine DATEV-Dateien. Danach nimmt es nur noch Dateien derselben Firma an. Enthalten bleiben 24 allgemeine Kontennamen nach SKR03, damit Konten lesbar sind. Importierte Daten liegen nur in deinem Browser, die Datei selbst bleibt leer.

## Was gegenüber dem alten Dashboard geändert wurde

- Ruhige, einheitliche Farben statt 3D-Effekten, Verläufen und Schatten
- Kompakte Kopfleiste mit Titel, Monat und Schaltflächen
- Schlanke Reiter und eine Dateizeile statt der großen Farbfläche
- Flache Balken in den Diagrammen, Name, Balken und Betrag in einer Zeile
- Tabelle mit mehr sichtbaren Spalten. „Vorher“ erscheint nur, wenn es Korrekturen gibt
- Bessere Darstellung auf dem Handy und im Dunkelmodus
- Eine Korrektur beim Drucken: Bisher blieben Felder nicht geöffneter Reiter leer

Berechnungen, Buchungen, Texte, Import und Download sind unverändert.
