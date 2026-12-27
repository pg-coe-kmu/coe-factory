> **Ergebnis von BC4 zum Lauf vom 27.12.2026, vor dem Lesen:**
>
> **Trockenlauf (ausgeführt):** 32 der 42 Testfälle wurden mit Attrappen ausgeführt, **30 bestanden**. Einzelergebnisse in `trockenlauf.json`.
> - **Nicht bestanden (2): Testfall 1, 26.** Was genau schiefging, steht je Testfall in der Tabelle „Ergebnis je Testfall“ direkt darunter.
> - Nicht ausführbar (10): Testfall 8, 11, 14, 15, 28, 29, 30, 33, 40, 41. Grund je Testfall in der Tabelle darunter.
> - Umgebung: n8n 1.123 lokal mit Postgres 16; Tabelle vorgangsprotokoll genau so angelegt, wie der Einrichtungs-Workflow der Lieferung es tut. Attrappen für das Mail-Postfach (Ausgabe in der Form des IMAP-Bausteins, Format „simple“), Ollama, NocoDB (Erfassungsbogen, Angebotsliste), den Mailversand, die Formulare und die Reise-Mock-API (Antworten in der Form der API-Beispiele travel-mock-api, um einen zweiten Flug je Richtung, ein zweites Hotel und einen zweiten Mietwagen ergänzt). Die Workflows 1 und 2 liefen verkettet wie im Betrieb; Workflow 2 wurde für seine eigenen Testfälle zusätzlich direkt angesprochen. In den Workflows wurden nur die Auslöser durch einen Aufruf ersetzt, die Platzhalter und Zugänge eingetragen und die Adresse der Mock-API auf die Attrappe gestellt. Geprüft ist der Ablauf der Workflows, nicht die Güte der Antworten. Geprüft ist der **Ablauf** der Workflows, nicht die Güte der Antworten.
> - E-Mail Überwachung, mehrere Mails in einem Abruf (Testfall 1): Der IMAP-Baustein liefert alle neuen Mails zusammen und markiert sie als gelesen, der Baustein „Uebergabe extraktion“ gibt aber nur die erste weiter. Von drei Reiseanfragen in einem Abruf wurde eine bearbeitet, zwei gingen ohne Meldung verloren. Das kann beim ersten Start mit mehreren ungelesenen Mails und bei zeitgleich eingehenden Mails auftreten. Einzelne Mails werden richtig verarbeitet. Nach dem Code hat der Bau von Lauf 1146 dieselbe Lücke (dort im Workflow Datenextraktion); sie wurde damals nicht geprüft. Die statische Prüfung erkennt das nicht.
> - Portalabfragen, Portalausfall (kein eigener Testfall): Ist die Mock-API nicht erreichbar oder antwortet sie mit 503, meldet Workflow 4 „keine_treffer“ statt eines Fehlers, auch in der Mail und im Protokoll. Ein Ausfall sieht damit aus wie eine erfolglose Suche. Erkennbar ist er daran, dass alle vier Zähler in der Spalte treffer auf 0 stehen.
> - Integrationsschicht, Portalausfall (Testfall 26): „Portal Statusabfrage“ und „Portal Aktion senden“ haben „Always Output Data“ und einen Fehlerausgang zugleich; bei einem Ausfall laufen beide Zweige. Es entstehen zwei Protokollzeilen (beide technischer_fehler) und zwei Eskalationsmails, eine davon mit der Ursache „HTTP 0“. Der Fallback selbst greift, die Anfragedaten sind gesichert. Bei Antwort 503 tritt der Fehler nicht auf. Derselbe Fehler wie im Bau von Lauf 1146; die statische Prüfung erkennt ihn nicht.
> - Integrationsschicht, Kundenmail (Testfälle 20, 22, 25): Die Mail beginnt mit dem Satz „… vor dem Versand von einem Menschen geprueft“, wird aber ohne Prüfung automatisch versandt (so verlangen es die Kriterien zum automatischen Versand). Der Satz stimmt für diese Mail nicht. Ursache ist die allgemeine Kennzeichnungsregel des Generators.
> - Die beiden Fehler aus dem Bau von Lauf 1205 treten nicht mehr auf: Der Text der Mail wird aus textPlain gelesen und erreicht Erkennung, Pseudonymisierung und Sprachmodell (Testfälle 1, 6, 16). Der Einrichtungs-Workflow legt alle Spalten an, in die die Workflows schreiben; kein Lauf bricht am Protokoll ab.
> - Kette: Workflow 1 ruft Workflow 2 auf und gibt dessen Status zurück; im Trockenlauf liefen beide verkettet wie im Betrieb (Testfall 1). Zwischen Erfassungsbogen, Portalabfragen (4) und Integrationsschicht (3) gibt es keinen Aufruf. Workflow 4 schreibt die Kennungen der Mock-API (flightId, returnFlightId, hotelId, roomId, carId, providerId) je Option in eigene Spalten der Angebotsliste; die Sachbearbeitung überträgt sie von Hand in das Formular von Workflow 3. Die Zeilen tragen vorgang_id und option_nr, aber keine Angebotsnummer; das Formular von Workflow 3 verlangt eine. Für Statusabfrage und Stornierung muss im Feld angebotsnummer die Buchungsnummer der Mock-API stehen (BOOK-…). Reservierung und Stornierung werden ohne Kunden-E-Mail abgelehnt.
> - Testfall-Datei: Die Testfälle 34 bis 39 und 42 nennen nur einen Teil der Formularfelder von Workflow 4; die fehlenden Werte stammen aus Testfall 31. Testfall 13 nennt als Mailtext nur „vollstaendige Angaben“; verwendet wurde der Text aus Testfall 6. Die Antworten des Sprachmodells wurden je Testfall fest vorgegeben. Zusätzlich geprüft wurden eine Mail mit Reisebezug nur im Text und drei Mails in einem Abruf (Testfall 1), eine Mail in fremder Sprache (Testfall 5) und der Portalausfall bei einer Stornierung (Testfall 26).
> - Zehn Testfälle sind nicht ausführbar (8, 11, 14, 15, 28, 29, 30, 33, 40, 41): Der Generator hat die Kriterien selbst als offen eingestuft (Korrektur und Freigabe durch Menschen in NocoDB, Quote als Betriebskennzahl, Puffer, RPA, Scraping), oder es geht um die Anzeige des Formulars.
> - Alle Mails enden mit dem Zusatz „This email was sent automatically with n8n“, auch die an Kunden. Das ist die Voreinstellung des Mail-Bausteins; der Generator schaltet sie nicht ab.
> - Grenzen: Die echte Reise-Mock-API wurde nicht aufgerufen. Die Attrappe antwortet in der Form der API-Beispiele vom 15.11.2026; ob die laufende API noch so antwortet, zeigt der Trockenlauf nicht. Geprüft ist der Ablauf, nicht die Güte der Extraktion. Der Generator meldet „Ticket-Set UNGÜLTIG: schema_version 3.7“ und hat trotzdem gebaut; ob er ein Ticket-Set der Fassung 3.7 vollständig liest, ist nicht geprüft.
>
> **Statische Prüfung:** 32 von 42 bestanden, siehe `pruefung.json`. Nicht bestanden: Testfall 8, 11, 13, 14, 15, 28, 29, 33, 40, 41.
>
> **Zum Bericht darunter:** Er kommt unverändert aus dem Generator v4.9.4. Der Generator führt selbst nichts aus; „Kriterien bestanden 0/…“ in der ersten Tabelle bedeutet nur das. Bei Widerspruch gilt dieser Kopf.

### Ergebnis je Testfall (BC4)

Jede Zeile ist ein Testfall aus `kp-06-testfaelle.json`. „Statisch“: Kriterium einem Baustein zugeordnet und Workflow ohne Prüffehler, nicht ausgeführt. „Trockenlauf“: mit Attrappen ausgeführt.

| Nr | Kriterium | Workflow | Erwartung | Statisch | Trockenlauf | Beobachtung |
|---|---|---|---|---|---|---|
| 1 | st-b61d-928d-5970-3f6f46e35829-1#1 | email-ueberwachung | Aufruf extraktion wird mit subject, textPlain und from ausgefuehrt und dessen status zurueckgegeben. | bestanden | **nicht bestanden** | Trockenlauf: Ausgeführt, 6 von 7 Prüfungen bestanden. Nicht bestanden: drei Reiseanfragen in einem Abruf: jede wird extrahiert (1 von 3 Boegen angelegt). Ursache: Der IMAP-Baustein gibt alle neuen Mails eines Abrufs zusammen weiter und markiert sie als gelesen. Der Baustein „Uebergabe extraktion“ nimmt davon nur die erste ($input.first()). Die übrigen Anfragen gehen ohne Meldung und ohne Protokollzeile verloren. Kommt je Abruf nur eine Mail an, läuft alles richtig; das ist der im Testfall beschriebene Fall, und er besteht. |
| 2 | st-b61d-928d-5970-3f6f46e35829-1#2 | email-ueberwachung | Kein Aufruf extraktion; Ausgabe status keine_reiseanfrage. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: kein Aufruf der Extraktion (kein Sprachmodell, kein Bogen, kein Protokoll); Ausgabe status keine_reiseanfrage; keine Mail; Lauf endet ohne Fehler. |
| 3 | st-b61d-928d-5970-3f6f46e35829-2#1 | extraktion | zielort=Madrid, erwachsene=2, abreiseort und Daten bleiben null. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: Bogen: zielort Madrid, erwachsene 2; abreiseort und beide Daten bleiben null; ungueltiges Datum und Kennung als Ort werden verworfen; budget und leistungsarten bleiben null; Lauf endet ohne Fehler; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 4 | st-b61d-928d-5970-3f6f46e35829-2#2 | extraktion | Bogen nur mit zielort angelegt, Rueckfrage an Sachbearbeitung versendet. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Bogen nur mit zielort angelegt; Rueckfrage geht an die Sachbearbeitung („FREIGABE ERFORDERLICH“); Ausgabe status rueckfrage_zur_freigabe; Lauf endet ohne Fehler. |
| 5 | st-b61d-928d-5970-3f6f46e35829-2#3 | extraktion | status=sonderfall und Benachrichtigungs-Mail an Sachbearbeitung. | bestanden | bestanden | Trockenlauf: Ausgeführt, 6 von 6 Prüfungen bestanden: Anhang als Informationstraeger: status sonderfall; Benachrichtigung an die Sachbearbeitung; Sprachmodell wird nicht gefragt; ungewoehnliche Sprache: ebenfalls sonderfall mit Mail, ohne Sprachmodell; Protokollzeile nennt den Grund; Lauf endet ohne Fehler. |
| 6 | st-b61d-928d-5970-3f6f46e35829-3#1 | extraktion | Alle Pflichtfelder befuellt, status=zur_pruefung. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: Text der Mail steht im Prompt an das Sprachmodell; alle Pflichtfelder im Bogen befuellt; status zur_pruefung im Bogen und in der Ausgabe; Lauf endet ohne Fehler; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 7 | st-b61d-928d-5970-3f6f46e35829-3#2 | extraktion | budget, hinreisedatum, rueckreisedatum sind null und in fehlende_felder. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: budget, hinreisedatum, rueckreisedatum sind im Bogen null; alle drei stehen in fehlende_felder; erkannte Felder bleiben erhalten (zielort Madrid, erwachsene 2); Lauf endet ohne Fehler. |
| 8 | st-b61d-928d-5970-3f6f46e35829-3#3 | extraktion | Offen: extrahierte_daten enthaelt Madrid, Korrektur braucht eigenen Workflow. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Korrekturen geschehen später in NocoDB; der Workflow hat dafür keinen Auslöser (vom Generator als offen eingestuft). Die Ursprungswerte selbst stehen im Protokoll, siehe Testfall 12. Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 9 | st-b61d-928d-5970-3f6f46e35829-4#1 | extraktion | Rueckfrage-Entwurf mit KI-Hinweis und Liste fehlender Felder an Sachbearbeitung, status=rueckfrage_zur_freigabe, Protokoll enthaelt rueckfrage_entwurf und kuenstlich_erzeugt=true. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: Mail an die Sachbearbeitung enthaelt den Entwurf mit KI-Hinweis; Entwurf listet die fehlenden Felder; status rueckfrage_zur_freigabe; Protokoll enthaelt rueckfrage_entwurf und kuenstlich_erzeugt = true; Lauf endet ohne Fehler. |
| 10 | st-b61d-928d-5970-3f6f46e35829-4#2 | extraktion | Keine Mail an a@example.org, nur an EINTRAGEN_SACHBEARBEITUNG_EMAIL mit Freigabe-Hinweis. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: genau eine Mail, nur an die Sachbearbeitung; keine Mail an a@b.de; Mail traegt den Freigabe-Hinweis („erst nach Ihrer Freigabe … senden“); Lauf endet ohne Fehler. |
| 11 | st-b61d-928d-5970-3f6f46e35829-5#1 | extraktion | Offen: korrigierte_daten bleibt in diesem Workflow null. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Korrigierte Werte entstehen ausserhalb des Workflows; korrigierte_daten bleibt leer (vom Generator als offen eingestuft). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 12 | st-b61d-928d-5970-3f6f46e35829-5#2 | extraktion | Eine Zeile in vorgangsprotokoll mit aktion, status, extrahierte_daten, bogen_id und fehlende_felder. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: genau eine Zeile in vorgangsprotokoll; Zeile nennt aktion, status, extrahierte_daten, bogen_id und fehlende_felder; Zeile hat einen Zeitstempel; Lauf endet ohne Fehler. |
| 13 | st-b61d-928d-5970-3f6f46e35829-6#1 | extraktion | Sachbearbeitung erhaelt Pruef-Mail und kann in NocoDB status setzen. | **nicht bestanden** | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Pruef-Mail an die Sachbearbeitung nennt freigeben, korrigieren und Sonderfall; Mail nennt den NocoDB-Datensatz; Bogen liegt mit status zur_pruefung in NocoDB; Lauf endet ohne Fehler. Statisch: Kriterium nur „einrichtung“ umgesetzt, nicht im Workflow. |
| 14 | st-b61d-928d-5970-3f6f46e35829-6#2 | extraktion | Offen: Freigabe erfolgt in NocoDB ausserhalb dieses Laufs. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Die Freigabe korrigierter Bögen geschieht durch einen Menschen in NocoDB; der Workflow hat dafür keinen Auslöser (vom Generator als offen eingestuft). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 15 | st-b61d-928d-5970-3f6f46e35829-6#3 | extraktion | Mindestens 50 Zeilen mit status=zur_pruefung im Vorgangsprotokoll. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Die Quote von 50 % ist eine Betriebskennzahl über viele Vorgänge; ein einzelner Lauf kann sie nicht zeigen (vom Generator als offen eingestuft). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 16 | st-b61d-928d-5970-3f6f46e35829-7#1 | extraktion | Prompt enthaelt [TEL_n] und [EMAIL_n], aber das Datum 10.12.2026 unveraendert. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Prompt enthaelt [TEL_n] und [EMAIL_n]; Prompt enthaelt weder Adresse noch Telefonnummer im Klartext; Datum 10.12.2026 bleibt im Prompt unveraendert; Lauf endet ohne Fehler. |
| 17 | st-b61d-928d-5970-3f6f46e35829-7#2 | extraktion | Bogen enthaelt kontakt_email=max@example.org und kontakt_telefon=0171 1234567. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: Bogen enthaelt kontakt_email = max@firma.de; Bogen enthaelt kontakt_telefon = 0171 1234567; Telefonnummer und Adresse gehen nicht an das Sprachmodell; im Protokoll stehen keine Kontaktdaten; Lauf endet ohne Fehler. |
| 18 | st-6798-a18a-3b28-988034dfd202-1#1 | integrationsschicht | Kein Portalaufruf, status abgelehnt. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: kein Aufruf des Portals; Ausgabe status abgelehnt; keine Mail; Lauf endet ohne Fehler. |
| 19 | st-6798-a18a-3b28-988034dfd202-2#1 | integrationsschicht | Protokollzeile mit zeitstempel, reservierungsnummer, buchungsstatus, zahlungsstatus, stornierbarkeit. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: genau eine Protokollzeile mit zeitstempel; Zeile nennt reservierungsnummer, buchungsstatus, zahlungsstatus und stornierbarkeit; Abfrage geht an /booking/snapshot mit der Buchungsnummer; Lauf endet ohne Fehler; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 20 | st-6798-a18a-3b28-988034dfd202-2#2 | integrationsschicht | reservierungsnummer RES-... im Protokoll und Bestätigungsmail versandt. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: reservierungsnummer RES-… im Protokoll; Bestaetigungsmail an k@example.org; Ausgabe status erfolgreich; Lauf endet ohne Fehler; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 21 | st-6798-a18a-3b28-988034dfd202-2#3 | integrationsschicht | gueltig ja, zahlungsstatus bezahlt, stornierbarkeit unbekannt im Protokoll. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: gueltig ja; zahlungsstatus bezahlt; stornierbarkeit unbekannt; Lauf endet ohne Fehler. |
| 22 | st-6798-a18a-3b28-988034dfd202-2#4 | integrationsschicht | stornierergebnis 'storniert am ...' protokolliert und Kundenmail versandt. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: stornierergebnis „storniert am …“ protokolliert; Kundenmail an k@example.org; Ausgabe status erfolgreich; Lauf endet ohne Fehler; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 23 | st-6798-a18a-3b28-988034dfd202-3#1 | integrationsschicht | 404-Meldung als fehler protokolliert, Eskalationsmail an Sachbearbeitung. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: 404-Meldung als fehler protokolliert; genau eine Eskalationsmail an die Sachbearbeitung; genau eine Protokollzeile; Lauf endet ohne Fehler. |
| 24 | st-6798-a18a-3b28-988034dfd202-3#2 | integrationsschicht | 409 führt zu status fehler, stornierergebnis 'nicht storniert', Eskalation. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: status fehler; stornierergebnis „nicht storniert“ mit dem Grund aus dem Portal; Eskalation: eskalation = true und Mail an die Sachbearbeitung; keine Mail an den Kunden; Lauf endet ohne Fehler. |
| 25 | st-6798-a18a-3b28-988034dfd202-4#1 | integrationsschicht | Mail enthält Reservierungsnummer, Gültig bis und Zahlungsfrist sowie KI-Hinweis. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Mail nennt die Reservierungsnummer; Mail nennt „Gueltig bis“ und „Zahlungsfrist“ mit Zeitpunkt; Mail beginnt mit dem KI-Hinweis; Lauf endet ohne Fehler. |
| 26 | st-6798-a18a-3b28-988034dfd202-5#1 | integrationsschicht | status technischer_fehler, Anfragedaten in korrigierte_daten gesichert, Eskalation. | bestanden | **nicht bestanden** | Trockenlauf: Ausgeführt, 4 von 6 Prüfungen bestanden. Nicht bestanden: genau eine Protokollzeile und genau eine Eskalationsmail (2 Zeilen (technischer_fehler, technischer_fehler), 2 Mails); Stornierung bei Ausfall: eine Zeile, eine Mail, keine Kundenmail (2 Zeilen (technischer_fehler, technischer_fehler), 2 Mails). Ursache: Die Bausteine „Portal Statusabfrage“ und „Portal Aktion senden“ haben zugleich „Always Output Data“ und einen Fehlerausgang. Ist das Portal nicht erreichbar, laufen deshalb beide Ausgänge: der normale mit einem leeren Datensatz (wird als „HTTP 0“ ausgewertet) und der Fehlerausgang („Fallback manuell“). Folge: zwei Protokollzeilen und zwei Eskalationsmails für einen Vorgang, eine davon mit der nichtssagenden Ursache „HTTP 0“. Der Kern des Kriteriums ist erfüllt: Der Fallback wird ausgelöst, die Anfragedaten sind gesichert, die Ausgabe meldet technischer_fehler. Antwortet das Portal mit 503, entsteht nur eine Zeile und eine Mail. Derselbe Fehler wie im Bau von Lauf 1146. |
| 27 | st-6798-a18a-3b28-988034dfd202-6#1 | integrationsschicht | Anfrage geht nur per https mit Body {bookingNumber}, ohne Kunden-E-Mail. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: Anfrage geht ueber https an /booking/cancel; Body ist genau {bookingNumber}; Kunden-E-Mail steht weder im Aufruf noch im Protokoll; Lauf endet ohne Fehler; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 28 | st-6798-a18a-3b28-988034dfd202-7#1 | integrationsschicht | Offen: Pufferkonzept wird ausserhalb dieses Workflows festgelegt. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Im Workflow gibt es keinen Puffer für Lastspitzen (vom Generator als offen eingestuft: Betriebsthema der n8n-Instanz). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 29 | st-6798-a18a-3b28-988034dfd202-8#1 | integrationsschicht | Offen: RPA-Anbindung und Risikodokumentation vor Umsetzung festlegen. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Im Workflow gibt es keine Browser-Automatisierung (vom Generator als offen eingestuft: das einzige Portal hat eine Schnittstelle, im Ticket ist kein Portal für RPA benannt). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 30 | st-6798-a18a-3b28-988034dfd202-9#1 | integrationsschicht | Hinweis 'Dieses System arbeitet KI-gestützt' ist sichtbar. | bestanden | nicht ausführbar | Trockenlauf: Nicht ausführbar: Der Trockenlauf zeigt kein Formular an. Statisch gesehen: Die Formularbeschreibung enthält den Hinweis „Dieses System arbeitet KI-gestützt. Sie interagieren mit einem KI-System (Art. 50 Abs. 1 AI-Act) …“. |
| 31 | st-634f-e760-7156-a256d03c3310-1#1 | portalabfragen | Eingabe pruefen liefert gueltig true und eingang mit Zahlen fuer erwachsene und budget. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: Eingabe pruefen liefert gueltig = true; erwachsene und budget sind Zahlen (2 und 2000); Lauf endet ohne Fehler. |
| 32 | st-634f-e760-7156-a256d03c3310-2#1 | portalabfragen | treffer enthaelt Zaehler fuer Hinfluege, Rueckfluege, Zimmer und Mietwagen. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: alle vier Suchen wurden gefragt (Hinflug, Rueckflug, Hotels, Mietwagen); treffer zaehlt Hinfluege 2, Rueckfluege 2, Zimmer 3, Mietwagen 2; Zaehler stehen auch im Protokoll; Lauf endet ohne Fehler; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 33 | st-634f-e760-7156-a256d03c3310-2#2 | portalabfragen | Kein Scraping-Baustein vorhanden; Kriterium bleibt offen bis zur Dokumentation. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Im Workflow gibt es keinen Scraping-Baustein (vom Generator als offen eingestuft: kein Portal nur mit Weboberfläche angebunden, Rechtsprüfung nicht dokumentiert). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 34 | st-634f-e760-7156-a256d03c3310-3#1 | portalabfragen | Hoechstens drei Optionen, aufsteigend nach gesamtpreis, alle <= 5000. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: hoechstens drei Optionen, alle <= 5000; aufsteigend nach Gesamtpreis, die guenstigste Kombination zuerst (914.98); Optionen enthalten Flug und Hotel, keinen Mietwagen; Lauf endet ohne Fehler. |
| 35 | st-634f-e760-7156-a256d03c3310-3#2 | portalabfragen | Status ausserhalb_budget, eine Option mit ausserhalb_budget true, E-Mail versendet und Protokollzeile vorhanden. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: Status ausserhalb_budget; genau eine Option, ausserhalb_budget = true; Mail an die Sachbearbeitung nennt die Option als ausserhalb des Budgets; Protokollzeile vorhanden, ausserhalb_budget = true; Lauf endet ohne Fehler. |
| 36 | st-634f-e760-7156-a256d03c3310-3#3 | portalabfragen | Keine Option mit gesamtpreis > 1000 erscheint mit ausserhalb_budget false. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Optionen vorhanden (665 und 952), keine ueber 1000; das Zimmer fuer 1540 erscheint nicht; keine Option ist als ausserhalb des Budgets markiert; Lauf endet ohne Fehler. |
| 37 | st-634f-e760-7156-a256d03c3310-3#4 | portalabfragen | Bis zu drei einheitlich strukturierte Zeilen in NocoDB mit freigabe_status zur_freigabe. | bestanden | bestanden | Trockenlauf: Ausgeführt, 6 von 6 Prüfungen bestanden: bis zu drei Zeilen in NocoDB, alle freigabe_status zur_freigabe; alle Zeilen haben dieselben Spalten; Zeilen nennen die Kennungen fuer die Reservierung (flightId, returnFlightId, hotelId, roomId, carId, providerId); Ausgabe status optionen_bereit; Lauf endet ohne Fehler; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 38 | st-634f-e760-7156-a256d03c3310-4#1 | portalabfragen | NocoDB-Tabelle enthaelt je Option eine Zeile mit vorgang_id und option_nr. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: je Option eine Zeile in NocoDB; jede Zeile hat vorgang_id und option_nr; nur Hotel in den Zeilen; Lauf endet ohne Fehler. |
| 39 | st-634f-e760-7156-a256d03c3310-4#2 | portalabfragen | NocoDB-Zeile hat ausserhalb_budget true. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: NocoDB-Zeile hat ausserhalb_budget = true; Ausgabe status ausserhalb_budget; Lauf endet ohne Fehler. |
| 40 | st-634f-e760-7156-a256d03c3310-5#1 | portalabfragen | Offen: kein Freigabe-Ausloeser in diesem Workflow. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Der Workflow hat keinen Auslöser für die Freigabe; die Übernahme mit Angebotsnummer fehlt (vom Generator als offen eingestuft). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 41 | st-634f-e760-7156-a256d03c3310-5#2 | portalabfragen | Offen: Freigabeprotokoll erst mit Freigabe-Ausloeser pruefbar. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Ohne Freigabe-Auslöser kann die Freigabe nicht protokolliert werden (vom Generator als offen eingestuft). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 42 | st-634f-e760-7156-a256d03c3310-6#1 | portalabfragen | vorgangsprotokoll enthaelt Zeile mit zeitstempel, aktion eingabepruefung und status eingabefehler. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Protokollzeile mit zeitstempel, aktion eingabepruefung und status eingabefehler; kein Aufruf der Portale; Ausgabe nennt den Grund (abreiseort fehlt); Lauf endet ohne Fehler. |

---

## BC4: Abgleich mit dem Ticket-Set del-kp-06-2026-12-20-075248

Projekt kp-06: 3 Epics, 22 Stories, 42 Akzeptanzkriterien.
Ticket-Set UNGÜLTIG (1): schema_version "3.7" ist weder 3.4 noch 3.5.
Workflow: 58 Bausteine geprüft.

| # | Story | Titel | Bausteine | Kriterien bestanden | Status |
|---|---|---|---|---|---|
| 1 | st-b61d-928d-5970-3f6f46e35829-1 | E-Mail-Eingang für Reiseanfragen überwachen und Extraktionsprozess auslösen | 8 | 0/2 | gebaut, ungetestet |
| 2 | st-b61d-928d-5970-3f6f46e35829-2 | Reiseanfragedaten aus E-Mail-Text extrahieren und strukturieren | 8 | 0/3 | gebaut, ungetestet |
| 3 | st-b61d-928d-5970-3f6f46e35829-3 | Erfassungsbogen mit extrahierten Daten vorausfüllen | 3 | 0/3 | gebaut, ungetestet |
| 4 | st-b61d-928d-5970-3f6f46e35829-4 | Fehlende Pflichtfelder erkennen und Rückfrage-E-Mail generieren | 3 | 0/2 | gebaut, ungetestet |
| 5 | st-b61d-928d-5970-3f6f46e35829-5 | Vorgangsprotokoll für extrahierte und korrigierte Daten führen | 6 | 0/2 | gebaut, ungetestet |
| 6 | st-b61d-928d-5970-3f6f46e35829-6 | Sachbearbeitung für Prüfung und Freigabe des Erfassungsbogens einbinden | 2 | 0/3 | gebaut, ungetestet |
| 7 | st-b61d-928d-5970-3f6f46e35829-7 | Pseudonymisierung von Kontaktdaten vor der Extraktion durchführen | 3 | 0/2 | gebaut, ungetestet |
| 8 | st-6798-a18a-3b28-988034dfd202-1 | Integrationsschicht für manuelle Aktionsinitiierung einrichten | 6 | 0/1 | gebaut, ungetestet |
| 9 | st-6798-a18a-3b28-988034dfd202-2 | Automatische Statusübertragung und Protokollierung implementieren | 6 | 0/4 | gebaut, ungetestet |
| 10 | st-6798-a18a-3b28-988034dfd202-3 | Fehlerbehandlung und Eskalation für fehlgeschlagene Aktionen umsetzen | 4 | 0/2 | gebaut, ungetestet |
| 11 | st-6798-a18a-3b28-988034dfd202-4 | Automatischen E-Mail-Versand für Bestätigungen und Rückmeldungen einrichten | 3 | 0/1 | gebaut, ungetestet |
| 12 | st-6798-a18a-3b28-988034dfd202-5 | Fallback-Mechanismus für Portal-Updates oder -Ausfälle implementieren | 2 | 0/1 | gebaut, ungetestet |
| 13 | st-6798-a18a-3b28-988034dfd202-6 | Datenschutzkonforme Schnittstellen für personenbezogene Daten sicherstellen | 3 | 0/1 | gebaut, ungetestet |
| 14 | st-6798-a18a-3b28-988034dfd202-7 | Puffermechanismus für Lastspitzen in der Integrationsschicht einrichten | 0 | 0/1 | fehlt im Workflow |
| 15 | st-6798-a18a-3b28-988034dfd202-8 | Browser-Automatisierung (RPA) für Portale ohne maschinenlesbare Schnittstelle bereitstellen | 0 | 0/1 | fehlt im Workflow |
| 16 | st-6798-a18a-3b28-988034dfd202-9 | Transparenzhinweis für KI-Nutzung in der zentralen Oberfläche einbauen | 1 | 0/1 | gebaut, ungetestet |
| 17 | st-634f-e760-7156-a256d03c3310-1 | Erfassungsbogen als Trigger verarbeiten | 6 | 0/1 | gebaut, ungetestet |
| 18 | st-634f-e760-7156-a256d03c3310-2 | Portalabfragen für Flug, Hotel und Mietwagen durchführen | 5 | 0/2 | gebaut, ungetestet |
| 19 | st-634f-e760-7156-a256d03c3310-3 | Treffer nach Budget prüfen und kombinieren | 3 | 0/4 | gebaut, ungetestet |
| 20 | st-634f-e760-7156-a256d03c3310-4 | Optionen einheitlich zur Freigabe aufbereiten | 3 | 0/2 | gebaut, ungetestet |
| 21 | st-634f-e760-7156-a256d03c3310-5 | Freigegebene Option in Angebotsliste übernehmen | 0 | 0/2 | fehlt im Workflow |
| 22 | st-634f-e760-7156-a256d03c3310-6 | Vorgangsprotokoll für Recherche und Freigabe führen | 3 | 0/1 | gebaut, ungetestet |

**Ergebnis: nicht vollständig** - 22 von 22 Stories offen.

Die Tabelle oben zählt nur, ob eine Story-ID in einer Baustein-Notiz steht. Was umgesetzt ist, zeigt die Kriterientabelle; ob die Workflows zusammenpassen, die Kette; ob es läuft, erst ein Testlauf.

Quelle: `contracts/bc3-to-bc4/kp-06/del-kp-06-2026-12-20-075248/ticket_set.json` auf `main` (Datei b8f5277). Generator v4.9.4.

### Workflows

| Nr | Workflow | Rolle | Kriterien | Versuche | statische Prüfung | offene Fehler |
|---|---|---|---|---|---|---|
| 1/4 | E-Mail Überwachung und Extraktion | sonstiges | 2 | 1 | bestanden |  |
| 2/4 | Datenextraktion und Erfassungsbogen | sonstiges | 15 | 2 | bestanden |  |
| 3/4 | Integrationsschicht für Aktionen | sonstiges | 13 | 2 | bestanden |  |
| 4/4 | Portalabfragen und Trefferkombination | sonstiges | 12 | 1 | bestanden |  |

Dazu der Fehler-Workflow „kp-06 · Fehlerprotokoll“ (vom Generator, ohne Kriterium): Error Trigger → Data Table `bc4_fehlerprotokoll`.

4 von 4 Workflows bestehen die statische Prüfung (Form, Bausteinliste, Parameterformat, Platzhalter, Pflichtfähigkeiten der Rolle, Zusatzpflichten aus dem Ticket, Kriterien-Zuordnung, Schnittstelle). **Ausgeführt wurde nichts.**
- Plan: st-6798-a18a-3b28-988034dfd202-9#1 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.

### Kette

1 von 1 Aufrufen zwischen den Workflows passen (statisch: Aufruf-Baustein vorhanden, Felder laut Vertrag übergeben, Auslöser und Eingangsfelder des Ziels passen).

| von | nach | wann | Aufruf-Baustein | Felder | fehlen | Ziel passt | Status |
|---|---|---|---|---|---|---|---|
| 1/4 email-ueberwachung | 2/4 extraktion | Betreff oder Inhalt ist Reiseanfrage | Aufruf extraktion | subject, textPlain, from | – | ja | passt |

### Kriterien

| Kriterium | Workflow | Umsetzung | Bausteine | Wie |
|---|---|---|---|---|
| st-b61d-928d-5970-3f6f46e35829-1#1 | email-ueberwachung | baustein | E-Mail Eingang, Reiseanfrage erkennen, Ist Reiseanfrage, Uebergabe extraktion, Aufruf extraktion, Ergebnis Extraktion | Eingehende Mails werden per Schluesselwoertern in Betreff und Text als Reiseanfrage erkannt und rufen den Extraktions-Workflow auf. |
| st-b61d-928d-5970-3f6f46e35829-1#2 | email-ueberwachung | baustein | Ist Reiseanfrage, Keine Reiseanfrage | Mails ohne Reisebezug enden im Zweig mit Status keine_reiseanfrage ohne Aufruf; Telefonanfragen erreichen den E-Mail-Ausloeser nicht. |
| st-b61d-928d-5970-3f6f46e35829-2#1 | extraktion | baustein | KI Extraktion, Extraktion auswerten | Das Modell setzt null fuer nicht eindeutige Felder und der Code uebernimmt nur formal gueltige Werte, der Rest bleibt leer. |
| st-b61d-928d-5970-3f6f46e35829-2#2 | extraktion | baustein | Extraktion auswerten, Erfassungsbogen anlegen, Rueckfrage zur Freigabe senden | Auch kurze E-Mails werden mit den erkannten Feldern angelegt und die Sachbearbeitung wird zur Vervollstaendigung informiert. |
| st-b61d-928d-5970-3f6f46e35829-2#3 | extraktion | baustein | Pseudonymisierung, IF Sonderfall, Sonderfall melden, Protokoll Sonderfall | Heuristik fuer Anhang-Hinweise, fremde Sprache oder leere Mail markiert den Sonderfall und schickt eine E-Mail an die Sachbearbeitung. |
| st-b61d-928d-5970-3f6f46e35829-3#1 | extraktion | baustein | Extraktion auswerten, Erfassungsbogen anlegen, Bogen zur Pruefung melden | Bei vollstaendigen Pflichtfeldern wird der Bogen mit Status zur_pruefung in NocoDB angelegt und die Sachbearbeitung benachrichtigt. |
| st-b61d-928d-5970-3f6f46e35829-3#2 | extraktion | baustein | Extraktion auswerten | Nicht erkannte Pflichtfelder werden als null geschrieben und in fehlende_felder aufgefuehrt. |
| st-b61d-928d-5970-3f6f46e35829-3#3 | extraktion | offen | – | Korrekturen erfolgen spaeter in NocoDB; dieser Workflow wird nur bei E-Mail-Eingang aufgerufen, er protokolliert die Ursprungswerte, die Speicherung der Korrektur braucht einen eigenen Ausloeser. |
| st-b61d-928d-5970-3f6f46e35829-4#1 | extraktion | baustein | Extraktion auswerten, IF Rueckfrage noetig, Rueckfrage zur Freigabe senden, Protokoll Extraktion | Fehlende Pflichtfelder erzeugen einen strukturierten, als KI-erzeugt gekennzeichneten Rueckfrage-Entwurf an die Sachbearbeitung, der Bogen erhaelt Status rueckfrage_zur_freigabe und wird nicht weitergegeben, die Rueckfrage steht im Protokoll. |
| st-b61d-928d-5970-3f6f46e35829-4#2 | extraktion | baustein | Rueckfrage zur Freigabe senden | Der Entwurf geht nur an die Sachbearbeitung mit Freigabe-Hinweis, ein Versand an den Kunden erfolgt nie automatisch. |
| st-b61d-928d-5970-3f6f46e35829-5#1 | extraktion | offen | – | Die Ursprungswerte stehen in extrahierte_daten; korrigierte_daten kann erst ein Workflow fuellen, der auf das Speichern von Korrekturen in NocoDB reagiert, der in der Schnittstelle nicht vorgesehen ist. |
| st-b61d-928d-5970-3f6f46e35829-5#2 | extraktion | baustein | Protokoll Extraktion, Protokoll Sonderfall, Vorgangsprotokoll schreiben | Jeder Zweig schreibt Aktion, Status, Ursprungswerte, Bogen-ID, fehlende Felder und Rueckfrage in eigene Spalten; Korrekturschritte siehe 5#1. |
| st-b61d-928d-5970-3f6f46e35829-6#1 | extraktion | einrichtung | Bogen zur Pruefung melden | Die Sachbearbeitung prueft in NocoDB; die Spalte status muss die Optionen freigegeben, korrigiert und sonderfall bieten. |
| st-b61d-928d-5970-3f6f46e35829-6#2 | extraktion | offen | – | Die Freigabe korrigierter Boegen ist eine menschliche Handlung in NocoDB nach diesem Lauf und braucht einen eigenen Ausloeser. |
| st-b61d-928d-5970-3f6f46e35829-6#3 | extraktion | offen | – | Die Quote ist eine Betriebskennzahl und wird ueber die Spalten status und fehlende_felder im Vorgangsprotokoll ausgewertet. |
| st-b61d-928d-5970-3f6f46e35829-7#1 | extraktion | baustein | Pseudonymisierung | E-Mail-Adressen und Telefonnummern (mind. 9 Ziffern, Datumsangaben geschuetzt) werden vor dem Prompt durch [EMAIL_n]/[TEL_n] ersetzt. |
| st-b61d-928d-5970-3f6f46e35829-7#2 | extraktion | baustein | Extraktion auswerten, Erfassungsbogen anlegen | Die Originalkontaktdaten werden aus der Zuordnung wieder eingesetzt und als kontakt_email/kontakt_telefon im Bogen gespeichert. |
| st-6798-a18a-3b28-988034dfd202-1#1 | integrationsschicht | baustein | Formular, Eingabe pruefen, Bestaetigt und gueltig, Abgelehnt | Nur bei Auswahl 'Ja, Aktion ausfuehren' im Formular geht die Aktion ans Portal, sonst Status abgelehnt. |
| st-6798-a18a-3b28-988034dfd202-2#1 | integrationsschicht | baustein | Ergebnis auswerten, Protokoll schreiben | Reservierungsnummer, Buchungs-, Zahlungsstatus, Stornierbarkeit und Stornierergebnis werden je in eigener Spalte mit Zeitstempel ins vorgangsprotokoll geschrieben. |
| st-6798-a18a-3b28-988034dfd202-2#2 | integrationsschicht | baustein | Ergebnis auswerten, Protokoll schreiben, E-Mail Kunde | Nach Reservierung wird die reservationNumber automatisch protokolliert und eine Bestätigungs-E-Mail versandt. |
| st-6798-a18a-3b28-988034dfd202-2#3 | integrationsschicht | baustein | Portal Statusabfrage, Ergebnis auswerten, Protokoll schreiben | Snapshot wird abgefragt und gueltig, stornierbar (unbekannt statt ja), zahlungsstatus systemseitig gespeichert. |
| st-6798-a18a-3b28-988034dfd202-2#4 | integrationsschicht | baustein | Portal Aktion senden, Ergebnis auswerten, Protokoll schreiben, E-Mail Kunde | Stornierergebnis mit cancelledAt wird protokolliert und eine Rückmeldungs-E-Mail an den Kunden versandt. |
| st-6798-a18a-3b28-988034dfd202-3#1 | integrationsschicht | baustein | Ergebnis auswerten, Protokoll schreiben, E-Mail Eskalation | 4xx-Antworten (404, 409) werden mit message als Fehler protokolliert und per E-Mail an die Sachbearbeitung eskaliert. |
| st-6798-a18a-3b28-988034dfd202-3#2 | integrationsschicht | baustein | Ergebnis auswerten, Fallback manuell, Protokoll schreiben, Eskalation noetig, E-Mail Eskalation | Jeder Fehlerzweig schreibt Status und Fehler in eigene Spalten und löst die Eskalation aus. |
| st-6798-a18a-3b28-988034dfd202-4#1 | integrationsschicht | baustein | Ergebnis auswerten, E-Mail Kunde | E-Mail enthält Reservierungsnummer, Gültigkeit und Zahlungsfrist (expiresAt) bzw. Stornodaten aus der Portalantwort. |
| st-6798-a18a-3b28-988034dfd202-5#1 | integrationsschicht | baustein | Portal Statusabfrage, Portal Aktion senden, Fallback manuell, E-Mail Eskalation | Netzwerkfehler/Timeout und 5xx führen zu technischer_fehler mit gesicherten Anfragedaten und Eskalation zur manuellen Bearbeitung. |
| st-6798-a18a-3b28-988034dfd202-6#1 | integrationsschicht | baustein | Eingabe pruefen, Portal Aktion senden, Portal Statusabfrage | Nur HTTPS-Adressen werden zugelassen und nur die für die Aktion nötigen Felder gesendet; AV-Vertrag mit Anbietern bleibt organisatorisch. |
| st-6798-a18a-3b28-988034dfd202-7#1 | integrationsschicht | offen | – | Ein Puffer für Lastspitzen ist Betriebsthema der n8n-Instanz und kein Baustein dieses Workflows; Konzept dafür steht aus. |
| st-6798-a18a-3b28-988034dfd202-8#1 | integrationsschicht | offen | – | Das einzige Portal hat eine API; für RPA fehlt im Ticket ein konkretes Portal und das Risiko muss dokumentiert werden. |
| st-6798-a18a-3b28-988034dfd202-9#1 | integrationsschicht | baustein | Formular | Die Formularbeschreibung zeigt beim Laden den Hinweis, dass das System KI-gestützt arbeitet. |
| st-634f-e760-7156-a256d03c3310-1#1 | portalabfragen | baustein | Erfassungsbogen, Konfiguration, Eingabe pruefen | Das Formular liefert die Felder, die typisiert, geprueft und als Objekt eingang fuer die Abfragen bereitgestellt werden. |
| st-634f-e760-7156-a256d03c3310-2#1 | portalabfragen | baustein | Fluege Hinreise suchen, Fluege Rueckreise suchen, Hotels suchen, Mietwagen suchen, Treffer kombinieren | Alle vier Suchendpunkte der Mock-API werden abgefragt und die Treffer in einem Code-Baustein aggregiert. |
| st-634f-e760-7156-a256d03c3310-2#2 | portalabfragen | offen | – | Es ist kein nur per Weboberflaeche erreichbares Portal angebunden und die rechtliche Zulaessigkeit von Web-Scraping ist nicht dokumentiert. |
| st-634f-e760-7156-a256d03c3310-3#1 | portalabfragen | baustein | Treffer kombinieren | Kombinationen werden nach Gesamtpreis sortiert und die bis zu drei guenstigsten innerhalb des Budgets ausgewaehlt. |
| st-634f-e760-7156-a256d03c3310-3#2 | portalabfragen | baustein | Treffer kombinieren, Sachbearbeitung informieren, Vorgangsprotokoll schreiben | Ohne Treffer im Budget wird die naechstguenstige Kombination als ausserhalb_budget markiert, per E-Mail gemeldet und protokolliert. |
| st-634f-e760-7156-a256d03c3310-3#3 | portalabfragen | baustein | Treffer kombinieren | Optionen ueber Budget erscheinen nur, wenn keine im Budget existiert, und dann ausdruecklich markiert, nie als regulaerer Vorschlag. |
| st-634f-e760-7156-a256d03c3310-3#4 | portalabfragen | baustein | Treffer kombinieren, Optionen in NocoDB vorlegen, Sachbearbeitung informieren | Bis zu drei Optionen werden in einheitlicher Struktur in NocoDB abgelegt und der Sachbearbeitung zur Freigabe gemeldet. |
| st-634f-e760-7156-a256d03c3310-4#1 | portalabfragen | baustein | Optionen in NocoDB vorlegen | Je Option wird eine Zeile mit freigabe_status zur_freigabe in die NocoDB-Angebotstabelle geschrieben. |
| st-634f-e760-7156-a256d03c3310-4#2 | portalabfragen | baustein | Treffer kombinieren, Optionen in NocoDB vorlegen | Das Feld ausserhalb_budget wird je Option gesetzt und in NocoDB, E-Mail und Protokoll mitgefuehrt. |
| st-634f-e760-7156-a256d03c3310-5#1 | portalabfragen | offen | – | Die Freigabe erfolgt spaeter in NocoDB durch einen Menschen; die SCHNITTSTELLE sieht dafuer keinen Ausloeser vor, daher fehlt der Uebernahmeschritt mit Angebotsnummer. |
| st-634f-e760-7156-a256d03c3310-5#2 | portalabfragen | offen | – | Ohne Freigabe-Ausloeser kann die Freigabe nicht protokolliert werden; die Spalte angebotsnummer bleibt hier leer. |
| st-634f-e760-7156-a256d03c3310-6#1 | portalabfragen | baustein | Protokolldaten Recherche, Protokolldaten Eingabefehler, Vorgangsprotokoll schreiben | Jeder Lauf schreibt Zeitstempel, Aktion, Status, Eingangsdaten, Optionen und Trefferzahlen in eigene Spalten von vorgangsprotokoll. |

### Erkannte Fähigkeiten und Hinweise

**E-Mail Überwachung und Extraktion**: –

**Datenextraktion und Erfassungsbogen**: –

**Integrationsschicht für Aktionen**: –

**Portalabfragen und Trefferkombination**: –

42 Testfälle beschrieben (Datei `kp-06-testfaelle.json`), noch nicht ausgeführt.

### Gelesene Lieferung

Ticket-Set, Blueprint, Compliance-Audit, API-Beispiele (travel-mock-api).

| Pflicht | an | Story | im Workflow zugeordnet |
|---|---|---|---|
| p1 [AI-Act Art. 4] | organisation | – | Anleitung |
| p2 [AI-Act Art. 50 Absatz 1] | bc4 | st-6798-a18a-3b28-988034dfd202-9 | ja (statisch) |
| p3 [DSGVO Art. 25] | bc4 | st-b61d-928d-5970-3f6f46e35829-7 | ja (statisch) |
| p4 [DSGVO Art. 32] | plattform | – | Anleitung |
| p5 [DSGVO Art. 28] | organisation | – | Anleitung |
| p6 [DSGVO Art. 22] | bc4 | st-b61d-928d-5970-3f6f46e35829-6, st-6798-a18a-3b28-988034dfd202-1, st-634f-e760-7156-a256d03c3310-5 | nein |
| p7 [AI-Act Art. 12, 13] | organisation | – | Anleitung |
| p8 [DSGVO Art. 5 Absatz 1 Buchstabe c] | bc4 | st-b61d-928d-5970-3f6f46e35829-2 | ja (statisch) |
| p9 [DSGVO Art. 5 Absatz 1 Buchstabe e] | organisation | – | Anleitung |

Plattform-Standards: Verschlüsselung personenbezogener Daten in Ruhe und bei Übertragung, Zugriffskontrollen für personenbezogene Daten, Zentrales Audit-Log für alle Verarbeitungsschritte, Löschungs-Cron für Vorgangsprotokolle nach definierten Fristen.

### Annahmen

Projektannahmen (Formular):
- Anbieterportal ist die Reise-Mock-API https://bc04-travel-mock-api.onrender.com (Suche, Reservierung, Buchungsstatus, Storno).
- API-Beispiele: travel-mock-api
- Erfassungsbogen (NocoDB): jede Angabe in einer eigenen Spalte, alle Workflows nutzen genau diese Namen: abreiseort, zielort, hinreisedatum, rueckreisedatum, erwachsene, kinder, leistungsarten, budget, unsichere_felder, status. Pflichtfelder: abreiseort, zielort, hinreisedatum, rueckreisedatum, erwachsene, leistungsarten, budget.
- Reservierung: Die Sachbearbeitung gibt im Formular die Angebotsdaten für die Mock-API ein (origin, destination, departureDate, returnDate, adults, flightId, returnFlightId, hotelId, roomId, carId, providerId).
- E-Mail-Eingang: Der IMAP-Baustein von n8n (Format simple) liefert den Betreff im Feld subject, den Text der Mail im Feld textPlain (HTML in textHtml) und den Absender im Feld from. Ein Feld text gibt es nicht.
- Vorgangsprotokoll (Postgres, Tabelle vorgangsprotokoll): Jeder Workflow, der in die Tabelle schreibt, liefert das SQL für alle seine Spalten mit (CREATE TABLE IF NOT EXISTS und ALTER TABLE ... ADD COLUMN IF NOT EXISTS). Der Einrichtungs-Workflow legt jede Spalte an, in die ein Workflow schreibt.

Vom Generator getroffen:
- Die E-Mail-Überwachung erkennt zuverlässig Reiseanfragen anhand von Schlüsselwörtern im Betreff oder Inhalt.
- Die Extraktion der Reiseanfragedaten erfolgt durch ein KI-Modell, das pseudonymisierte Daten verarbeitet.
- Die Integrationsschicht ermöglicht die manuelle Initiierung von Aktionen durch die Sachbearbeitung über ein Formular.
- Portalabfragen werden parallel durchgeführt, um die Effizienz zu maximieren.
- email-ueberwachung: Die Erkennung erfolgt regelbasiert ueber Schluesselwoerter ohne KI, daher keine Pseudonymisierung in diesem Workflow noetig.
- email-ueberwachung: Zusaetzlicher Statuswert keine_reiseanfrage fuer nicht weitergeleitete Mails.
- email-ueberwachung: Ist from ein Objekt, wird die erste Adresse als Text verwendet.
- extraktion: Statuswerte zur_pruefung, rueckfrage_zur_freigabe, sonderfall und technischer_fehler sind festgelegt, da die Schnittstelle keine Liste nennt.
- extraktion: Fuer die Wiederherstellung der Kontaktdaten (7#2) werden die Zusatzspalten kontakt_email und kontakt_telefon im Erfassungsbogen angenommen; ins Protokoll gelangen keine Kontaktdaten.
- extraktion: Leistungsarten werden als kommagetrennter Text aus flug, hotel, mietwagen gespeichert, Datumsangaben als JJJJ-MM-TT.
- extraktion: Sonderfaelle werden heuristisch erkannt (Anhang-Hinweis bei kurzem Text, kein deutsches oder englisches Stoppwort, leere Mail).
- extraktion: Als lokales Modell wird Ollama mit mistral laut Blueprint verwendet.
- extraktion: Die Reise-Mock-API wird in diesem Workflow nicht benoetigt.
- extraktion: Jede Protokollzeile mit rueckfrage_entwurf setzt kuenstlich_erzeugt=true und der Text beginnt mit dem Pflichthinweis; die Spalte kuenstlich_erzeugt wird im mitgelieferten SQL angelegt.
- integrationsschicht: Die Vorgangsliste wird durch die Tabelle vorgangsprotokoll abgebildet.
- integrationsschicht: Für Statusabfrage und Stornierung ist die angebotsnummer die Buchungsnummer (BOOK-...).
- integrationsschicht: Statuswerte: erfolgreich, fehler, technischer_fehler und zusätzlich abgelehnt (fehlende Bestätigung oder Pflichtangabe).
- integrationsschicht: Die Kunden-E-Mail-Adresse wird von der Sachbearbeitung im Formular eingegeben und nicht gespeichert.
- integrationsschicht: Zahlungsfrist entspricht expiresAt der Reservierung (30 Minuten).
- integrationsschicht: Bestätigung erfolgt über das Pflichtfeld bestaetigung im Formular.
- integrationsschicht: Der Puffer für Lastspitzen (st-...-7#1) ist nicht im Workflow umgesetzt und steht auf offen.
- portalabfragen: Statuswerte: eingabefehler, optionen_bereit, ausserhalb_budget, keine_treffer.
- portalabfragen: Leistungsarten werden per Stichwort (Flug, Hotel/Unterkunft, Miet/Wagen/Auto) erkannt; nicht genannte Leistungen fliessen nicht in die Kombination ein.
- portalabfragen: Die Portale werden nacheinander abgefragt; ein Portalfehler wird als fehlende Treffer behandelt.
- portalabfragen: Flugpreis wird je Strecke laut API uebernommen, Hotel = pricePerNight x Naechte, Mietwagen = pricePerDay x Tage.
- portalabfragen: Je Leistung gehen die fuenf guenstigsten Treffer in die Kombination ein.
- portalabfragen: Die Vorgangs-ID wird hier erzeugt, da der Erfassungsbogen keine liefert.
- portalabfragen: NocoDB wird per REST-API v2 (bulk insert) beschrieben.

### Vergleich mit dem Soll

Macht der Generator bewusst nicht selbst. Dafür `kp-06-alle-workflows.json` in den Workflow „Vergleich mit Soll“ einfügen.