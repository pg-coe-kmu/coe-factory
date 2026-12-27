# Ergänzung zur Anleitung kp-06 (UC1 Reise, Lauf 1215)

Diese Angaben fehlen in `kp-06-anleitung.md`. Alles andere gilt wie dort beschrieben. **Vor dem Einrichten von Workflow 3 und 4 bitte Abschnitt 5 lesen.**

## 1. Welche Dateien in n8n kommen

| Datei | Was es ist | Importieren |
|---|---|---|
| `kp-06-0-einrichtung.json` | legt die Postgres-Tabelle an, einmal ausführen | ja, zuerst |
| `kp-06-fehlerprotokoll.json` | Hilfs-Workflow für Fehler | ja |
| `kp-06-2-extraktion.json` | Prozess, wird von Workflow 1 aufgerufen | ja, vor Workflow 1 |
| `kp-06-1-email-ueberwachung.json` | Prozess, startet bei neuer Mail | ja |
| `kp-06-3-integrationsschicht.json` | Prozess, startet über Formular | ja |
| `kp-06-4-portalabfragen.json` | Prozess, startet über Formular | ja |
| `kp-06-testfaelle.json`, `pruefung.json`, `trockenlauf.json`, alle `.md` | Daten und Dokumentation, keine Workflows | nein |

## 2. Welche Systeme gebraucht werden

| System | Wofür | Workflow |
|---|---|---|
| Test-Postfach (IMAP) | Reiseanfragen empfangen. Kein privates Postfach nehmen, der Workflow markiert Mails als gelesen. | 1 |
| Ollama mit `mistral` | Reisedaten aus der Mail lesen | 2 |
| NocoDB | Erfassungsbogen, Angebotsliste | 2, 4 |
| Postgres | Vorgangsprotokoll | 2, 3, 4 |
| SMTP | Mails verschicken | 2, 3, 4 |
| Reise-Mock-API | Suche, Reservierung, Buchungsstatus, Storno; ohne Anmeldung, Adresse ist schon eingetragen | 3, 4 |

n8n Cloud erreicht ein Ollama auf dem eigenen Rechner nicht direkt. Für den Test n8n am einfachsten auch lokal laufen lassen.

## 3. Tabelle „Erfassungsbogen“ in NocoDB (Workflow 2)

Spalten genau so benennen:
`abreiseort`, `zielort`, `hinreisedatum`, `rueckreisedatum`, `erwachsene`, `kinder`, `leistungsarten`, `budget`, `unsichere_felder`, `status`, `kontakt_email`, `kontakt_telefon`

`leistungsarten` ist Text, mit Komma getrennt (zum Beispiel `flug,hotel`). Datumsangaben haben die Form JJJJ-MM-TT.

## 4. Tabelle „Angebotsliste“ in NocoDB (Workflow 4)

Die Anleitung nennt die Spalten nicht. Gebraucht werden:
`vorgang_id`, `option_nr`, `gesamtpreis`, `waehrung`, `budget`, `ausserhalb_budget`, `abreiseort`, `zielort`, `hinreisedatum`, `rueckreisedatum`, `erwachsene`, `kinder`, `flightId`, `returnFlightId`, `hotelId`, `roomId`, `carId`, `providerId`, `freigabe_status`

## 5. Zuerst prüfen, ob die Reise-Mock-API antwortet

Vor dem Test von Workflow 3 und 4 im Browser öffnen:
`https://bc04-travel-mock-api.onrender.com/search/hotels?destination=Madrid&numberOfAdults=2`

- **Es kommt eine Liste mit Hotels:** Workflow 3 und 4 können getestet werden.
- **Es kommt ein Fehler oder nichts:** zuerst die API und ihre Datenbank starten. Workflow 4 meldet sonst „keine_treffer“, obwohl die API ausgefallen ist. Erkennbar in `vorgangsprotokoll`: In der Spalte `treffer` stehen alle vier Zähler auf 0.

## 6. Reihenfolge beim Testen

Es sind drei getrennte Stücke. Nur Workflow 1 ruft Workflow 2 selbst auf, alles andere überträgt ein Mensch.

1. **Posteingang (1, dann 2):** Mail an das Test-Postfach schicken. Am Ende liegt ein Erfassungsbogen in NocoDB, und die Sachbearbeitung bekommt eine Mail. **Immer nur eine Mail schicken und den Lauf abwarten** (siehe Abschnitt 8).
2. **Portalabfrage (4):** Die Angaben aus dem Erfassungsbogen in das Formular eintragen. Datum als JJJJ-MM-TT, bei `leistungsarten` zum Beispiel `Flug, Hotel, Mietwagen`. Bis zu drei Optionen stehen danach in der Angebotsliste.
3. **Reservierung (3):** Aktion `Reservierung` wählen und die Angaben der gewählten Option übertragen:

| Spalte in der Angebotsliste | Feld im Formular |
|---|---|
| `abreiseort` | `origin` |
| `zielort` | `destination` |
| `hinreisedatum` | `departureDate` |
| `rueckreisedatum` | `returnDate` |
| `erwachsene` | `adults` |
| `flightId`, `returnFlightId`, `hotelId`, `roomId`, `carId`, `providerId` | gleicher Name |

   Das Feld `angebotsnummer` ist Pflicht, die Angebotsliste hat aber keine. Für den Test eine eigene eintragen, zum Beispiel `vorgang_id` und `option_nr` zusammen. `kunde_email` muss gefüllt sein, sonst wird die Aktion abgelehnt.
4. **Statusabfrage und Stornierung (3):** Im Feld `angebotsnummer` muss die **Buchungsnummer** der Mock-API stehen (`BOOK-…`), nicht die Reservierungsnummer (`RES-…`). Eine Buchung entsteht erst nach der Zahlung (`POST /payment` der Mock-API). Dafür gibt es keinen Workflow, weil die Zahlung nicht Teil des Tickets ist. Eine Reservierung ist 30 Minuten gültig.

Kein Workflow liest `status` oder `freigabe_status` aus NocoDB. Eine Freigabe dort löst nichts aus, und die Rückfrage an den Kunden wird nicht versendet.

## 7. Nach jedem Lauf nachsehen

- **Postgres:** Steht eine neue Zeile in `vorgangsprotokoll`? Fehlt die Tabelle, bricht Workflow 3 erst ab, nachdem die Aktion bei der Mock-API schon ausgeführt ist. Deshalb die Einrichtung zuerst ausführen.
- **NocoDB:** Stehen die Optionen in der Angebotsliste? Scheitert der Eintrag, meldet Workflow 4 trotzdem `optionen_bereit`; der Hinweis steht nur im Text der Meldung.
- **Mail:** Ist die Mail an die Sachbearbeitung angekommen? Workflow 4 läuft auch ohne sie weiter.

## 8. Bekannte Fehler aus dem Trockenlauf

- **Mehrere Mails auf einmal (Testfall 1):** Kommen mehrere neue Mails in einem Abruf an, bearbeitet Workflow 1 nur die erste Reiseanfrage. Die anderen sind danach als gelesen markiert und gehen ohne Meldung verloren. Vor dem ersten Start das Postfach leeren.
- **Portalausfall (Testfall 26):** Ist die Mock-API nicht erreichbar, schreibt Workflow 3 zwei Zeilen ins Protokoll und schickt zwei Eskalationsmails, eine davon mit der Ursache „HTTP 0“.
- **Kundenmail:** Sie beginnt mit dem Hinweis, sie sei vor dem Versand von einem Menschen geprüft worden. Sie wird aber automatisch versandt.
- **Testfälle:** 34 bis 39 und 42 nennen nicht alle Pflichtfelder des Formulars von Workflow 4. Fehlende Werte aus Testfall 31 übernehmen.
- **Nicht ausführbar:** Testfälle 8, 11, 14, 15, 28, 29, 30, 33, 40 und 41. Gründe stehen in `trockenlauf.json`.

Der Trockenlauf lief gegen einen Nachbau der Mock-API, nicht gegen die echte.

## 9. Woher die Lücken kommen

**Im Ticket-Set von BC3 steht nicht:**
- die Schnittstelle der Portale (keine Adresse, kein Endpunkt, kein Beispiel)
- die Spalten von Erfassungsbogen, Angebotsliste und Vorgangsprotokoll; die Kriterien sprechen von „definierten Pflichtfeldern“, nennen sie aber nicht
- wodurch ein Workflow von einem fertigen Bogen oder einer Freigabe erfährt; fachlich verlangt das Ticket diese Übergaben
- ein Werkzeug für RPA und ein Mechanismus für den Puffer

Die ersten beiden Lücken hat BC4 für diesen Lauf mit Projektannahmen geschlossen. Sie stehen im Bericht unter „Annahmen“.

**Am Generator (v4.9.4) liegt:**
- Er wählt Formulare als Auslöser, wo das Ticket Erfassungsbogen oder Freigabe nennt, und stuft die Freigabe-Kriterien als „offen“ ein.
- Die Übergabe von Workflow 1 an 2 berücksichtigt nur eine Mail.
- Die Portal-Bausteine in Workflow 3 haben „Always Output Data“ und einen Fehlerausgang zugleich (Testfall 26).
- Workflow 4 behandelt einen Portalfehler wie eine Suche ohne Treffer.
- Die Kennzeichnungsregel für KI-Texte greift auch bei automatisch versandten Mails.
- Er meldet „Ticket-Set UNGÜLTIG“ (Schema-Fassung 3.7, bekannt sind 3.4 und 3.5) und baut trotzdem.

Die statische Prüfung erkennt diese Fehler nicht. Die Workflows werden nicht von Hand korrigiert; gefundene Fehler bleiben als Befund stehen.
