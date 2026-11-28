> **Ergebnis von BC4 (26.11.2026), vor dem Lesen:**
>
> **Trockenlauf (ausgeführt):** 25 der 31 Testfälle wurden mit Attrappen ausgeführt, **23 bestanden, 2 nicht**. Einzelergebnisse in `trockenlauf.json`.
> - Nicht bestanden: TF-05 und TF-11. Ursache in beiden Fällen: Die Spracherkennung in Workflow 1 (Baustein „Eingang pruefen und pseudonymisieren“) ist zu eng. Kurze deutsche Mails gelten als „Sprache nicht erkannt“ und gehen in den manuellen Ablauf, statt extrahiert zu werden.
> - Nicht ausführbar (6): vier organisatorische Kriterien und zwei Betriebsziele, die sich nur über einen Monat Betrieb messen lassen.
> - Im Trockenlauf sind Mail-Postfach, Ollama, NocoDB, Postgres, Mailversand und die Reise-Mock-API durch Attrappen ersetzt, die Antworten des Sprachmodells sind fest vorgegeben. Geprüft ist also der Ablauf der Workflows, nicht die Qualität der Extraktion durch das Modell.
>
> **Statische Prüfung:** 25 von 31 bestanden, siehe `pruefung.json`.
>
> **Zum Bericht darunter:** Er kommt unverändert aus dem Generator v4.9.4 und stellt den Bau schlechter dar, als er ist. Workflow 1 wurde als ENTWURF ausgeliefert, weil die Datumsregel der statischen Prüfung falsch angeschlagen hat (der Workflow schützt Datumsangaben richtig, im Trockenlauf bestätigt). Der Bericht zählt einen Entwurf nicht mit. Deshalb stehen die Stories 2 bis 10 unten als „fehlt im Workflow“ und die Pflichten p2 bis p4 als „nein“, obwohl sie umgesetzt sind.

## BC4: Abgleich mit dem Ticket-Set del-kp-06-2026-11-19-104358

Projekt kp-06: 2 Epics, 19 Stories, 29 Akzeptanzkriterien.
Ticket-Set UNGÜLTIG (1): schema_version "3.7" ist weder 3.4 noch 3.5.
Workflow: 41 Bausteine geprüft.

| # | Story | Titel | Bausteine | Kriterien bestanden | Status |
|---|---|---|---|---|---|
| 1 | st-5df5-0da1-9841-5793dbd06895-1 | Pflichtfeldschema für Erfassungsbogen dokumentieren und versionieren | 0 | 0/1 | fehlt im Workflow |
| 2 | st-5df5-0da1-9841-5793dbd06895-2 | E-Mail-Postfach für Extraktionsdienst zugänglich machen | 0 | 0/1 | fehlt im Workflow |
| 3 | st-5df5-0da1-9841-5793dbd06895-3 | Extraktion von Reisedaten aus E-Mails implementieren | 0 | 0/3 | fehlt im Workflow |
| 4 | st-5df5-0da1-9841-5793dbd06895-4 | Pflichtfeldprüfung und Rückfrage-Entwurf bei Lücken implementieren | 12 | 0/2 | gebaut, ungetestet |
| 5 | st-5df5-0da1-9841-5793dbd06895-5 | Unsichere Extraktionsergebnisse kennzeichnen | 0 | 0/1 | fehlt im Workflow |
| 6 | st-5df5-0da1-9841-5793dbd06895-6 | Revisionssichere Protokollierung der Extraktionsergebnisse umsetzen | 0 | 0/1 | fehlt im Workflow |
| 7 | st-5df5-0da1-9841-5793dbd06895-7 | Ausnahmebehandlung für nicht automatisierbare Anfragen implementieren | 0 | 0/3 | fehlt im Workflow |
| 8 | st-5df5-0da1-9841-5793dbd06895-8 | Transparenzhinweis für KI-gestützte Extraktion implementieren | 0 | 0/1 | fehlt im Workflow |
| 9 | st-5df5-0da1-9841-5793dbd06895-9 | Pseudonymisierung von E-Mail-Adressen und Telefonnummern vor der Extraktion | 0 | 0/1 | fehlt im Workflow |
| 10 | st-5df5-0da1-9841-5793dbd06895-10 | Zugangsdaten aus der Extraktion ausschließen | 0 | 0/1 | fehlt im Workflow |
| 11 | st-26d9-5ed3-1682-ce59de66b523-1 | Strukturierte Datenbasis in NocoDB sicherstellen | 0 | 0/1 | fehlt im Workflow |
| 12 | st-26d9-5ed3-1682-ce59de66b523-2 | Anbieterzugriffswege prüfen und dokumentieren | 0 | 0/1 | fehlt im Workflow |
| 13 | st-26d9-5ed3-1682-ce59de66b523-3 | Automatisierte Reservierung beim Anbieter anlegen | 8 | 0/2 | gebaut, ungetestet |
| 14 | st-26d9-5ed3-1682-ce59de66b523-4 | Buchungsstatus automatisch abrufen und aufbereiten | 4 | 0/2 | gebaut, ungetestet |
| 15 | st-26d9-5ed3-1682-ce59de66b523-5 | Stornierungsaufruf beim Anbieter auslösen und Ergebnis verarbeiten | 9 | 0/3 | gebaut, ungetestet |
| 16 | st-26d9-5ed3-1682-ce59de66b523-6 | Benachrichtigungsentwürfe für Kunden erstellen und zur Freigabe bereitstellen | 14 | 0/1 | gebaut, ungetestet |
| 17 | st-26d9-5ed3-1682-ce59de66b523-7 | Ausnahmen und manuelle Abläufe parallel unterstützen | 1 | 0/2 | gebaut, ungetestet |
| 18 | st-26d9-5ed3-1682-ce59de66b523-8 | Anbieterindividuelle Konfiguration der Integrationsschicht ermöglichen | 3 | 0/1 | gebaut, ungetestet |
| 19 | st-26d9-5ed3-1682-ce59de66b523-9 | Kennzeichnung automatisiert generierter Benachrichtigungen | 4 | 0/1 | gebaut, ungetestet |

**Ergebnis: nicht vollständig** - 19 von 19 Stories offen.

Die Tabelle oben zählt nur, ob eine Story-ID in einer Baustein-Notiz steht. Was umgesetzt ist, zeigt die Kriterientabelle; ob die Workflows zusammenpassen, die Kette; ob es läuft, erst ein Testlauf.

Quelle: `contracts/bc3-to-bc4/kp-06/del-kp-06-2026-11-19-104358/ticket_set.json` auf `main` (Datei 3ca5f32). Generator v4.9.4.

### Workflows

| Nr | Workflow | Rolle | Kriterien | Versuche | statische Prüfung | offene Fehler |
|---|---|---|---|---|---|---|
| 1/4 | Extraktion von Reisedaten aus E-Mails | sonstiges | 12 | 3 | nicht bestanden | Konfiguration: Das Telefonnummern-Muster /\b\d{1,2}\.\d{1,2}\.\d{2,4}\b/g trifft auch Datumsangaben ("03.06.2026" wird zu einer Telefonnummer). Reisedaten und andere Daten gehen dann verloren. Fasse das Muster so, dass Datumsformen (TT.MM.JJJJ, JJJJ-MM-TT, MM/TT/JJJJ) nicht getroffen werden, z. B. erst Datumsangaben schuetzen oder mindestens 9 Ziffern ohne Datumsform verlangen.; Eingang pruefen und pseudonymisieren: Das Telefonnummern-Muster /\b\d{1,2}\.\d{1,2}\.\d{2,4}\b/g trifft auch Datumsangaben ("03.06.2026" wird zu einer Telefonnummer). Reisedaten und andere Daten gehen dann verloren. Fasse das Muster so, dass Datumsformen (TT.MM.JJJJ, JJJJ-MM-TT, MM/TT/JJJJ) nicht getroffen werden, z. B. erst Datumsangaben schuetzen oder mindestens 9 Ziffern ohne Datumsform verlangen. |
| 2/4 | Pflichtfeldprüfung und Rückfrage-Entwurf | sonstiges | 2 | 2 | bestanden |  |
| 3/4 | Automatisierte Reservierung und Buchungsmanagement | sonstiges | 11 | 1 | bestanden |  |
| 4/4 | Benachrichtigungsentwürfe erstellen | sonstiges | 2 | 1 | bestanden |  |

Dazu der Fehler-Workflow „kp-06 · Fehlerprotokoll“ (vom Generator, ohne Kriterium): Error Trigger → Data Table `bc4_fehlerprotokoll`.

3 von 4 Workflows bestehen die statische Prüfung (Form, Bausteinliste, Parameterformat, Platzhalter, Pflichtfähigkeiten der Rolle, Zusatzpflichten aus dem Ticket, Kriterien-Zuordnung, Schnittstelle). **Ausgeführt wurde nichts.**
- Plan: 3 Planversuche.
- Plan: extraktionsemails: unbekannte Kriterien entfernt (p2, p3, p4).
- Plan: reservierung: unbekannte Kriterien entfernt (p6, p8).
- Plan: st-26d9-5ed3-1682-ce59de66b523-7#2 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-26d9-5ed3-1682-ce59de66b523-8#1 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: Nach 3 Planversuchen nicht behoben: Diese Kriterien hast du unter "organisatorisch" gemeldet, sie beschreiben aber Verhalten des Systems (kein Vertrag, keine Dokumentation, keine Migration, kein manueller Ablauf): st-26d9-5ed3-1682-ce59de66b523-7#2, st-26d9-5ed3-1682-ce59de66b523-8#1. Ordne jedes dem Workflow zu, der es umsetzt (meist der Workflow mit den anderen Kriterien derselben Story).
- Plan: Plan im 3. Versuch mit Rueckfall.
- Plan: st-26d9-5ed3-1682-ce59de66b523-7#2 im Plan vergessen, per Code "reservierung" zugeordnet (Rueckfall nach 3 Planversuchen).
- Plan: st-26d9-5ed3-1682-ce59de66b523-8#1 im Plan vergessen, per Code "reservierung" zugeordnet (Rueckfall nach 3 Planversuchen).

### Kette

2 von 2 Aufrufen zwischen den Workflows passen (statisch: Aufruf-Baustein vorhanden, Felder laut Vertrag übergeben, Auslöser und Eingangsfelder des Ziels passen).

| von | nach | wann | Aufruf-Baustein | Felder | fehlen | Ziel passt | Status |
|---|---|---|---|---|---|---|---|
| 1/4 extraktionsemails | 2/4 pflichtfeldpruefung | Pflichtfelder fehlen | Aufruf pflichtfeldpruefung | extraktionsergebnis | – | ja | passt |
| 3/4 reservierung | 4/4 benachrichtigungsentwurf | Aktion abgeschlossen | Aufruf benachrichtigungsentwurf | reservierungsnummer, status, zahlungsinformation, stornierbarkeit | – | ja | passt |

### Kriterien

| Kriterium | Workflow | Umsetzung | Bausteine | Wie |
|---|---|---|---|---|
| st-5df5-0da1-9841-5793dbd06895-2#1 | extraktionsemails (Entwurf) | baustein | E-Mail Eingang, Konfiguration | Der IMAP-Ausloeser liest neue Mails und Konfiguration uebergibt Text, Absender und Telefonnummer an die Verarbeitung. |
| st-5df5-0da1-9841-5793dbd06895-3#1 | extraktionsemails (Entwurf) | baustein | Ollama Extraktion, Extraktion auswerten, Erfassungsbogen schreiben, Vorgangsprotokoll schreiben | Erkannte Felder werden sofort in je eine NocoDB-Spalte geschrieben und mit Zeitstempel protokolliert; die Zwei-Minuten-Grenze haengt am IMAP-Abrufintervall. |
| st-5df5-0da1-9841-5793dbd06895-3#2 | extraktionsemails (Entwurf) | baustein | KI Anfrage bauen, Extraktion auswerten | Das Modell setzt nur ausdruecklich genannte Werte, die Auswertung setzt leere oder ungueltige Werte auf null und laesst sie im Bogen leer. |
| st-5df5-0da1-9841-5793dbd06895-3#3 | extraktionsemails (Entwurf) | baustein | Eingang pruefen und pseudonymisieren, Ausnahme vorhanden, Ausnahme melden | Deutsch und Englisch werden erkannt und extrahiert, unbekannte Sprachen gehen als Ausnahme in den manuellen Ablauf. |
| st-5df5-0da1-9841-5793dbd06895-5#1 | extraktionsemails (Entwurf) | baustein | Extraktion auswerten, Erfassungsbogen schreiben | Unsichere Felder stehen in der Spalte unsichere_felder und Textwerte erhalten das Praefix [UNSICHER]; die Farbhervorhebung richtet die Einrichtung in NocoDB ein. |
| st-5df5-0da1-9841-5793dbd06895-6#1 | extraktionsemails (Entwurf) | baustein | Protokoll vorbereiten, Vorgangsprotokoll schreiben | Jeder Zweig schreibt Zeitstempel, pseudonymisierten Text, Ergebnis, Status und Meldung in vorgangsprotokoll; Korrekturen und Freigaben protokollieren die nachgelagerten Schritte. |
| st-5df5-0da1-9841-5793dbd06895-7#1 | extraktionsemails (Entwurf) | baustein | Eingang pruefen und pseudonymisieren, Ausnahme melden | Leere Mails und als Telefonanfrage erkannte Eingaenge erhalten den Status ausnahme und verbleiben im manuellen Ablauf. |
| st-5df5-0da1-9841-5793dbd06895-7#2 | extraktionsemails (Entwurf) | baustein | KI Anfrage bauen, Extraktion auswerten | Meldet das Modell Mehrstopp- oder Gruppenreisen als ungewoehnlich, wird der Status ausnahme mit dem Hinweis auf manuelle Nachpruefung gesetzt. |
| st-5df5-0da1-9841-5793dbd06895-7#3 | extraktionsemails (Entwurf) | offen | – | Die Quote von 50 bis 65 % ist ein Betriebsziel, das sich nur ueber die protokollierten Status im Betrieb messen laesst; kein Baustein. |
| st-5df5-0da1-9841-5793dbd06895-8#1 | extraktionsemails (Entwurf) | baustein | Extraktion auswerten, Erfassungsbogen schreiben | Jeder Bogeneintrag und jede Ausgabe enthaelt das Feld ki_hinweis mit dem Hinweis, dass ein KI-System extrahiert hat. |
| st-5df5-0da1-9841-5793dbd06895-9#1 | extraktionsemails (Entwurf) | baustein | Eingang pruefen und pseudonymisieren, KI Anfrage bauen | Datumsangaben werden vorher mit drei getrennten Mustern geschuetzt, dann werden E-Mail-Adressen und Telefonnummern ab 9 Ziffern vor dem Modell durch [EMAIL_n]/[TEL_n] ersetzt; Absenderdaten bleiben nur fuer die Kundenkommunikation getrennt erhalten. |
| st-5df5-0da1-9841-5793dbd06895-10#1 | extraktionsemails (Entwurf) | baustein | Eingang pruefen und pseudonymisieren, Extraktion auswerten | Zeilen mit Passwort, PIN, Login oder Benutzername werden vor der KI entfernt, und Werte mit Zugangsdaten-Mustern werden verworfen. |
| st-5df5-0da1-9841-5793dbd06895-4#1 | pflichtfeldpruefung | baustein | Pflichtfelder pruefen, Luecken vorhanden?, Rueckfrage-Entwurf erstellen, Sachbearbeitung zur Freigabe informieren | Fehlende Pflichtfelder werden aus extraktionsergebnis erkannt, ein gekennzeichneter Rückfrage-Entwurf mit den Lücken erzeugt und der Sachbearbeitung per E-Mail zur Freigabe zugesandt. |
| st-5df5-0da1-9841-5793dbd06895-4#2 | pflichtfeldpruefung | baustein | Rueckfrage-Entwurf erstellen, Sachbearbeitung zur Freigabe informieren, Ausgabe | Der Entwurf geht nur an die Sachbearbeitung, wird mit freigabe_status ausstehend zurückgegeben und nie automatisch an den Kunden versendet. |
| st-26d9-5ed3-1682-ce59de66b523-3#1 | reservierung | baustein | Reservierung anlegen, Anbieterantwort auswerten, Vorgangsliste schreiben, Aufruf benachrichtigungsentwurf | Reservierung per API anlegen, reservationNumber automatisch in die Vorgangsliste schreiben und Bestaetigungsentwurf zur Freigabe erstellen lassen. |
| st-26d9-5ed3-1682-ce59de66b523-3#2 | reservierung | baustein | Anbieterantwort auswerten, Vorgangsliste schreiben | Ergebnis mit Spalten zeitstempel und status wird nach der Reservierung in die Vorgangsliste geschrieben. |
| st-26d9-5ed3-1682-ce59de66b523-4#1 | reservierung | baustein | Buchungsstatus abrufen, Anbieterantwort auswerten, Vorgangsliste schreiben, Aufruf benachrichtigungsentwurf | Snapshot abrufen, status, zahlungsinformation und stornierbarkeit (sonst unbekannt) in eigene Spalten schreiben und Auskunftsentwurf erstellen lassen. |
| st-26d9-5ed3-1682-ce59de66b523-4#2 | reservierung | baustein | Vorgangsliste schreiben | Jede Buchungspruefung wird mit zeitstempel und status protokolliert. |
| st-26d9-5ed3-1682-ce59de66b523-5#1 | reservierung | baustein | Stornierung ausloesen, Anbieterantwort auswerten, Vorgangsliste schreiben, Aufruf benachrichtigungsentwurf | Storno-Aufruf, Ergebnis storniert/nicht gefunden/fehlgeschlagen in Spalte ergebnis, danach Stornierungsentwurf zur Freigabe. |
| st-26d9-5ed3-1682-ce59de66b523-5#2 | reservierung | baustein | Anbieterantwort auswerten, Ausnahme vorhanden, Sachbearbeitung benachrichtigen | Nicht erfolgreiche oder unklare Antworten setzen ausnahme=true und loesen eine E-Mail an die Sachbearbeitung aus; an Kunden wird nichts versendet. |
| st-26d9-5ed3-1682-ce59de66b523-5#3 | reservierung | baustein | Vorgangsliste schreiben | Jede Stornierung wird mit zeitstempel und status protokolliert. |
| st-26d9-5ed3-1682-ce59de66b523-6#1 | reservierung | baustein | Uebergabe benachrichtigungsentwurf, Aufruf benachrichtigungsentwurf, Antwort bauen | Nach jeder Aktion wird der Entwurf erzeugt und nur an die Sachbearbeitung zurueckgegeben, kein Versand an Kunden. |
| st-26d9-5ed3-1682-ce59de66b523-7#2 | reservierung | einrichtung | – | Die 60-%-Quote ist ein Messziel, das organisatorisch aus den Spalten aktion und ergebnis der Vorgangsliste ausgewertet wird. |
| st-26d9-5ed3-1682-ce59de66b523-8#1 | reservierung | baustein | Konfiguration, Anbieterantwort auswerten, Vorgangsliste schreiben | Feldzuordnung je Leistungsart in Konfiguration steuert die Extraktion in die Spalten flug, hotel und mietwagen. |
| st-26d9-5ed3-1682-ce59de66b523-9#1 | reservierung | baustein | Aufruf benachrichtigungsentwurf, Antwort bauen | Der Zielworkflow setzt kuenstlich_erzeugt=true, Antwort bauen uebernimmt es und meldet kennzeichnung_vorhanden. |
| st-26d9-5ed3-1682-ce59de66b523-6#1 | benachrichtigungsentwurf | baustein | Entwurf erstellen, Vorgangsliste schreiben, Sachbearbeitung informieren, Antwort | Der Entwurf wird mit Status entwurf_zur_freigabe in die Vorgangsliste geschrieben und per E-Mail nur an die Sachbearbeitung zur Freigabe gesendet; ein Kundenversand erfolgt im Workflow nicht. |
| st-26d9-5ed3-1682-ce59de66b523-9#1 | benachrichtigungsentwurf | baustein | Entwurf erstellen, Antwort | Der Entwurf traegt das maschinenlesbare Feld kuenstlich_erzeugt: true samt Objekt kennzeichnung und beginnt mit dem Hinweissatz. |
| st-5df5-0da1-9841-5793dbd06895-1#1 | – | organisatorisch | – | Dokumentation und Versionierung sind organisatorische Aufgaben. |
| st-26d9-5ed3-1682-ce59de66b523-1#1 | – | organisatorisch | – | Migration von Daten ist eine organisatorische Aufgabe. |
| st-26d9-5ed3-1682-ce59de66b523-2#1 | – | organisatorisch | – | Prüfung und Dokumentation von Zugriffswegen sind organisatorische Aufgaben. |
| st-26d9-5ed3-1682-ce59de66b523-7#1 | – | organisatorisch | – | Manuelle Abläufe sind organisatorische Entscheidungen. |

### Erkannte Fähigkeiten und Hinweise

**Extraktion von Reisedaten aus E-Mails**: –
- Hinweis: Schnittstelle: Die Endbausteine nennen die Ausgabefelder extraktionsergebnis nicht ausdruecklich.

**Pflichtfeldprüfung und Rückfrage-Entwurf**: –

**Automatisierte Reservierung und Buchungsmanagement**: –

**Benachrichtigungsentwürfe erstellen**: –

15 Testfälle beschrieben (Datei `kp-06-testfaelle.json`), noch nicht ausgeführt.

### Gelesene Lieferung

Ticket-Set, Blueprint, Compliance-Audit, API-Beispiele (travel-mock-api).

| Pflicht | an | Story | im Workflow zugeordnet |
|---|---|---|---|
| p1 [AI-Act Art. 4] | organisation | – | Anleitung |
| p2 [AI-Act Art. 50 Absatz 1] | bc4 | st-5df5-0da1-9841-5793dbd06895-8 | nein |
| p3 [DSGVO Art. 25] | bc4 | st-5df5-0da1-9841-5793dbd06895-9 | nein |
| p4 [DSGVO Art. 25] | bc4 | st-5df5-0da1-9841-5793dbd06895-10 | nein |
| p5 [DSGVO Art. 32] | plattform | – | Anleitung |
| p6 [DSGVO Art. 22 Absatz 1] | bc4 | st-26d9-5ed3-1682-ce59de66b523-3, st-26d9-5ed3-1682-ce59de66b523-4, st-26d9-5ed3-1682-ce59de66b523-5, st-26d9-5ed3-1682-ce59de66b523-6 | ja (statisch) |
| p7 [DSGVO Art. 28] | organisation | – | Anleitung |
| p8 [AI-Act Art. 50 Absatz 2] | bc4 | st-26d9-5ed3-1682-ce59de66b523-9 | ja (statisch) |
| p9 [AI-Act Art. 12] | organisation | – | Anleitung |

Plattform-Standards: Verschlüsselung aller personenbezogenen Daten während der Übertragung und Speicherung, Zentrales Audit-Log für alle automatisierten Aktionen und Freigabeschritte, PII-Filter zur Pseudonymisierung von E-Mail-Adressen und Telefonnummern vor der Verarbeitung.

### Annahmen

Projektannahmen (Formular):
- Anbieterportal ist die Reise-Mock-API https://bc04-travel-mock-api.onrender.com (Suche, Reservierung, Buchungsstatus, Storno).
- API-Beispiele: travel-mock-api
- Erfassungsbogen (NocoDB): jede Angabe in einer eigenen Spalte, alle Workflows nutzen genau diese Namen: abreiseort, zielort, hinreisedatum, rueckreisedatum, erwachsene, kinder, leistungsarten, budget, unsichere_felder, status. Pflichtfelder: abreiseort, zielort, hinreisedatum, rueckreisedatum, erwachsene, leistungsarten, budget.
- Reservierung: Die Sachbearbeitung gibt im Formular die Angebotsdaten für die Mock-API ein (origin, destination, departureDate, returnDate, adults, flightId, returnFlightId, hotelId, roomId, carId, providerId).

Vom Generator getroffen:
- Die E-Mail-Extraktion erfolgt durch ein KI-System, das die Reisedaten automatisch extrahiert.
- Die Pseudonymisierung von E-Mail-Adressen und Telefonnummern erfolgt vor der Verarbeitung durch den Extraktionsdienst.
- Zugangsdaten werden nicht vom Extraktionsdienst verarbeitet oder weitergegeben.
- Benachrichtigungsentwürfe werden als künstlich erzeugt gekennzeichnet.
- extraktionsemails: Statuswerte sind erfasst, rueckfrage, ausnahme und technischer_fehler.
- extraktionsemails: Der Erfassungsbogen erhaelt zusaetzlich die Spalte ki_hinweis.
- extraktionsemails: Telefonanfragen erkennt der Workflow an Betreff oder Text (Telefonnotiz, Telefonanfrage, Anruf vom).
- extraktionsemails: Ollama laeuft ohne Anmeldung im internen Netz, die Antwort steht im Feld response.
- extraktionsemails: Im Protokoll steht der pseudonymisierte E-Mail-Text, nicht der Klartext.
- extraktionsemails: Ungewoehnlich heisst Mehrstoppreisen, Gruppenreise ueber 9 Personen oder nicht abbildbare Kombination.
- extraktionsemails: Datumsangaben werden mit drei getrennten Mustern durch Platzhalter geschuetzt; das Telefonmuster verlangt mindestens 9 Ziffern und laeuft nur auf dem geschuetzten Text.
- pflichtfeldpruefung: Statuswerte rueckfrage_entwurf_erstellt, vollstaendig und eingabefehler festgelegt, da die Schnittstelle keine Liste nennt.
- pflichtfeldpruefung: Der Rückfrage-Entwurf wird per Vorlage aus den fehlenden Feldern gebaut, ohne LLM-Aufruf, für verlässliches Ergebnis.
- pflichtfeldpruefung: Spalte email bleibt null, weil die Schnittstelle keine E-Mail-Adresse übergibt.
- pflichtfeldpruefung: kinder ist kein Pflichtfeld laut Projektannahmen; leer heißt null, leerer Text oder leere Liste.
- pflichtfeldpruefung: Die Freigabe und der Versand an den Kunden erfolgen manuell durch die Sachbearbeitung außerhalb dieses Workflows.
- pflichtfeldpruefung: Auch in den Zweigen ohne Rückfrage (vollstaendig, eingabefehler) trägt rueckfrageentwurf den Kennzeichnungs-Hinweis und kuenstlich_erzeugt true, da das Feld einen Entwurfstext enthält.
- reservierung: Die Formularfelder aktion und freigabe sind zusaetzlich zu den Eingangsfeldern noetig, um die Aktion zu waehlen und die menschliche Freigabe (p6) zu belegen.
- reservierung: Zusaetzliche Statuswerte: reserviert, storniert, nicht_gefunden, fehlgeschlagen, eingabefehler sowie der Anbieterstatus (z. B. PAID) bei der Buchungspruefung.
- reservierung: Bei Reservierungen ist die Stornierbarkeit unbekannt, da die Reservierungsantwort keine Stornobedingungen enthaelt.
- reservierung: Nicht gefundene Buchungen werden ebenfalls als Ausnahme an die Sachbearbeitung gemeldet.
- reservierung: Der Benachrichtigungsentwurf wird auch bei Ausnahmen erstellt, aber nie versendet.
- benachrichtigungsentwurf: Zusaetzliche Statuswerte entwurf_zur_freigabe, eingabefehler und technischer_fehler, da die Schnittstelle keine Liste nennt.
- benachrichtigungsentwurf: Der Entwurf wird aus einer festen Vorlage erstellt; kein Sprachmodell noetig, Kennzeichnung trotzdem gesetzt.
- benachrichtigungsentwurf: Pflicht sind reservierungsnummer und status; leere Zahlungsinformation/Stornierbarkeit werden als unbekannt ausgegeben.
- benachrichtigungsentwurf: Die Freigabe und der Kundenversand erfolgen manuell durch die Sachbearbeitung ausserhalb dieses Workflows.

### Vergleich mit dem Soll

Macht der Generator bewusst nicht selbst. Dafür `kp-06-alle-workflows.json` in den Workflow „Vergleich mit Soll“ einfügen.