> **Ergebnis von BC4 zum Lauf vom 21.12.2026, vor dem Lesen:**
>
> **Trockenlauf (ausgeführt):** 35 der 42 Testfälle wurden mit Attrappen ausgeführt, **34 bestanden**. Einzelergebnisse in `trockenlauf.json`.
> - **Nicht bestanden (1): Testfall 26.** Was genau schiefging, steht je Testfall in der Tabelle „Ergebnis je Testfall“ direkt darunter.
> - Nicht ausführbar (7): Testfall 16, 17, 29, 30, 33, 40, 41. Grund je Testfall in der Tabelle darunter.
> - Umgebung: n8n 1.123 lokal; Attrappen für das Mail-Postfach, Ollama, NocoDB (Erfassungsbogen, Vorgangsliste, Angebotsliste), Postgres (Vorgangsprotokoll), den Mailversand, die Formulare, das Anbieterportal und die drei Suchportale. Die Workflows 1 bis 3 liefen verkettet wie im Betrieb. Die Antworten der Portale folgen den Annahmen des Generators im Bericht, weil die Lieferung keine Schnittstelle nennt; ob echte Portale so antworten, zeigt der Trockenlauf nicht. Geprüft ist der **Ablauf** der Workflows, nicht die Güte der Antworten.
> - Integrationsschicht, Portalausfall (Testfall 26): „Portalaktion ausfuehren“ hat „Always Output Data“ und einen Fehlerausgang zugleich; bei einem Ausfall laufen beide Zweige. Es entstehen zwei Zeilen in der Vorgangsliste (fehlgeschlagen und fallback_manuell) und zwei gleiche Eskalationsmails mit der Ursache „Leere Antwort des Anbieterportals“; die Ausgabe meldet fehlgeschlagen statt fallback_manuell. Mit einem Mini-Workflow gegengeprüft: ohne „Always Output Data“ läuft nur der Fehlerausgang. Die statische Prüfung erkennt das nicht.
> - Integrationsschicht, Kundenmail (Testfälle 20, 22, 25): Die Mail beginnt mit dem Satz „… vor dem Versand von einem Menschen geprueft“, wird aber ohne Prüfung automatisch versandt (so verlangen es die Kriterien zum automatischen Versand). Der Satz stimmt für diese Mail nicht. Ursache ist die allgemeine Kennzeichnungsregel des Generators für Felder mit „entwurf“ im Namen.
> - Datenextraktion steht als Entwurf im Bau, weil die statische Prüfung dreimal dasselbe bemängelt hat (Telefon-Muster träfe Datumsangaben). Im Trockenlauf bestanden (Testfall 6): Datumsangaben bleiben erhalten, E-Mail-Adresse und Telefonnummer werden vor dem Sprachmodell ersetzt. Die Prüfregel sieht den Schutz der Datumsangaben und die Mindestzahl von 9 Ziffern nicht; die Einstufung als Entwurf ist ein Fehlalarm.
> - Testfall-Datei: Die Testfälle 32, 34 bis 39 und 42 nennen für das Formular der Portalabfrage nur einen Teil der Pflichtfelder, die Testfälle 23 bis 26 und 28 nur das Verhalten des Portals. Die fehlenden Formularwerte wurden aus den Testfällen 31 und 20 ergänzt; ohne Ergänzung endeten diese Fälle mit „eingabefehler“ oder wären nicht startbar.
> - Sieben Testfälle sind nicht ausführbar (16, 17, 29, 30, 33, 40, 41): Der Generator hat die Kriterien selbst als offen oder als Einrichtung eingestuft (Freigabe und Korrektur durch Menschen in NocoDB, Quote als Betriebskennzahl, RPA, rechtliche Prüfung für Scraping), oder es geht um die Anzeige des Formulars, die der Trockenlauf nicht zeigt.
> - Der Generator meldet im Bericht „Ticket-Set UNGÜLTIG: schema_version 3.7 ist weder 3.4 noch 3.5“ und hat trotzdem gebaut. Der Trockenlauf prüft nur die gebauten Workflows, nicht, ob der Generator ein Ticket-Set der Fassung 3.7 vollständig liest.
>
> **Statische Prüfung:** 34 von 42 bestanden, siehe `pruefung.json`. Nicht bestanden: Testfall 10, 13, 16, 17, 29, 33, 40, 41.
> - Workflow daten-extraktion: vom Generator v4.9.4 als Entwurf ausgeliefert (1 Meldungen der Datumsregel). Die Regel schlug falsch an: Der Baustein schützt Datumsangaben vor der Maskierung. Nachprüfung mit der korrigierten Regel (v4.9.5): ohne Fehler.
>
> **Zum Bericht darunter:** Er kommt unverändert aus dem Generator v4.9.4. Der Generator führt selbst nichts aus; „Kriterien bestanden 0/…“ in der ersten Tabelle bedeutet nur das. Bei Widerspruch gilt dieser Kopf.

### Ergebnis je Testfall (BC4)

Jede Zeile ist ein Testfall aus `kp-06-testfaelle.json`. „Statisch“: Kriterium einem Baustein zugeordnet und Workflow ohne Prüffehler, nicht ausgeführt. „Trockenlauf“: mit Attrappen ausgeführt.

| Nr | Kriterium | Workflow | Erwartung | Statisch | Trockenlauf | Beobachtung |
|---|---|---|---|---|---|---|
| 1 | st-b61d-928d-5970-3f6f46e35829-1#1 | email-extraktion | Aufruf daten-extraktion wird mit email_id und email_content ausgefuehrt und der status des Ziels zurueckgegeben. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Übergabe enthält email_id und email_content; Datenextraktion wurde aufgerufen (Sprachmodell gefragt, Bogen angelegt); Status des Ziels kommt zurück; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 2 | st-b61d-928d-5970-3f6f46e35829-1#2 | email-extraktion | Es erfolgt kein Aufruf, Ausgabe status keine_reiseanfrage. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: kein Aufruf der Datenextraktion; Ausgabe status keine_reiseanfrage. |
| 3 | st-b61d-928d-5970-3f6f46e35829-2#1 | daten-extraktion | reiseziele Rom, personenzahl 3, reisedaten gesetzt, budget null. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: reiseziele Rom, personenzahl 3, reisedaten gesetzt, budget null; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 4 | st-b61d-928d-5970-3f6f46e35829-2#2 | daten-extraktion | Nur reiseziele gesetzt, ki_hinweis nennt reisedaten, personenzahl, budget. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: nur reiseziele gesetzt; ki_hinweis nennt reisedaten, personenzahl, budget. |
| 5 | st-b61d-928d-5970-3f6f46e35829-2#3 | daten-extraktion | status sonderfall und E-Mail an Sachbearbeitung gesendet. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: status sonderfall; E-Mail an die Sachbearbeitung gesendet; Sprachmodell wird nicht gefragt. |
| 6 | st-b61d-928d-5970-3f6f46e35829-7#1 | daten-extraktion | Prompt an Ollama enthaelt [EMAIL_1] und [TELEFON_1], das Datum 2026-06-03 bleibt unveraendert. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: Prompt enthält [EMAIL_1] und [TELEFON_1]; Prompt enthält weder Adresse noch Telefonnummer im Klartext; Datum 2026-06-03 bleibt im Prompt unverändert. |
| 7 | st-b61d-928d-5970-3f6f46e35829-7#2 | daten-extraktion | Antwort enthaelt kontaktdaten.email mit max@example.org | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Antwort enthält kontaktdaten.email mit max@firma.de; Adresse geht nicht an das Sprachmodell. |
| 8 | st-b61d-928d-5970-3f6f46e35829-3#1 | erfassungsbogen-vorbereitung | status zur_pruefung, NocoDB-Datensatz mit allen vier Feldern, Protokoll vollstaendig_vorausgefuellt=true. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: status zur_pruefung; NocoDB-Datensatz mit allen vier Feldern; Protokoll vollstaendig_vorausgefuellt = true; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 9 | st-b61d-928d-5970-3f6f46e35829-3#2 | erfassungsbogen-vorbereitung | Reisedaten und Budget sind im Bogen null, fehlende_felder nennt beide. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Reisedaten und Budget sind im Bogen null; fehlende_felder nennt beide. |
| 10 | st-b61d-928d-5970-3f6f46e35829-3#3 | erfassungsbogen-vorbereitung | Extrahierte_Urwerte in NocoDB und urspruengliche_werte im Protokoll enthalten die Ursprungswerte. | **nicht bestanden** | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Extrahierte_Urwerte in NocoDB enthalten die Ursprungswerte; urspruengliche_werte im Protokoll enthalten die Ursprungswerte. Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 11 | st-b61d-928d-5970-3f6f46e35829-4#1 | erfassungsbogen-vorbereitung | status rueckfrage_zur_freigabe, Entwurf beginnt mit KI-Hinweis, Protokoll rueckfrage_generiert=true und bogen_weitergeleitet=false. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: status rueckfrage_zur_freigabe; Entwurf beginnt mit dem KI-Hinweis; Protokoll rueckfrage_generiert = true und bogen_weitergeleitet = false. |
| 12 | st-b61d-928d-5970-3f6f46e35829-4#2 | erfassungsbogen-vorbereitung | Nur die Sachbearbeitung erhaelt eine E-Mail, Rueckfrage_Freigegeben ist false. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: nur die Sachbearbeitung erhält eine E-Mail; Rueckfrage_Freigegeben ist false. |
| 13 | st-b61d-928d-5970-3f6f46e35829-5#1 | erfassungsbogen-vorbereitung | Protokollzeile hat Spalte urspruengliche_werte gefuellt und korrigierte_werte leer. | **nicht bestanden** | bestanden | Trockenlauf: Ausgeführt, 1 von 1 Prüfungen bestanden: Protokollzeile: urspruengliche_werte gefüllt, korrigierte_werte leer. Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 14 | st-b61d-928d-5970-3f6f46e35829-5#2 | erfassungsbogen-vorbereitung | Protokollzeile nennt Schritte, fehlende Felder und Aktion extraktion_befuellung_rueckfrage_generiert. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Protokollzeile nennt Schritte und fehlende Felder; Aktion extraktion_befuellung_rueckfrage_generiert. |
| 15 | st-b61d-928d-5970-3f6f46e35829-6#1 | erfassungsbogen-vorbereitung | NocoDB-Datensatz hat Entscheidung=offen und die E-Mail nennt freigeben, korrigieren, sonderfall. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: NocoDB-Datensatz hat Entscheidung = offen; E-Mail nennt freigeben, korrigieren, sonderfall. |
| 16 | st-b61d-928d-5970-3f6f46e35829-6#2 | erfassungsbogen-vorbereitung | Nach Setzen von Entscheidung=freigeben in NocoDB ist der korrigierte Bogen freigegeben. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Die Freigabe geschieht durch einen Menschen im NocoDB-Feld „Entscheidung“; der Workflow hat dafür keinen Baustein (vom Generator als Einrichtung eingestuft). Statisch: Kriterium nur „einrichtung“ umgesetzt, nicht im Workflow. |
| 17 | st-b61d-928d-5970-3f6f46e35829-6#3 | erfassungsbogen-vorbereitung | Anteil vollstaendig_vorausgefuellt=true liegt bei mindestens 50 %. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Die Quote von 50 % ist eine Betriebskennzahl über viele Vorgänge; ein einzelner Lauf kann sie nicht zeigen (vom Generator als offen eingestuft). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 18 | st-6798-a18a-3b28-988034dfd202-1#1 | integrationsschicht | Status abgebrochen, kein Portalaufruf. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Status abgebrochen; kein Portalaufruf, kein Eintrag, keine E-Mail. |
| 19 | st-6798-a18a-3b28-988034dfd202-2#1 | integrationsschicht | Vorgangsliste enthaelt Zeile mit Zeitstempel und allen Statusspalten. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: Vorgangsliste enthält Zeile mit Zeitstempel und allen Statusspalten; Portal bekommt nur Aktionstyp, Angebotsnummer und Vorgangs-ID; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 20 | st-6798-a18a-3b28-988034dfd202-2#2 | integrationsschicht | Reservierungsnummer in Vorgangsliste und Bestaetigungsmail an k@example.org | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Reservierungsnummer in der Vorgangsliste; Bestätigungsmail an k@x.de. |
| 21 | st-6798-a18a-3b28-988034dfd202-2#3 | integrationsschicht | Spalten gueltig, stornierbar, bezahlt gesetzt, keine Kundenmail. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Spalten gueltig, stornierbar, bezahlt gesetzt; keine Kundenmail. |
| 22 | st-6798-a18a-3b28-988034dfd202-2#4 | integrationsschicht | Stornierergebnis eingetragen und Rueckmeldungsmail versandt. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Stornierergebnis eingetragen; Rückmeldungsmail an den Kunden versandt. |
| 23 | st-6798-a18a-3b28-988034dfd202-3#1 | integrationsschicht | Zeile mit Status fehlgeschlagen und Eskalationsmail an Sachbearbeitung. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Zeile mit Status fehlgeschlagen und Fehlermeldung; Eskalationsmail an die Sachbearbeitung, keine Kundenmail. |
| 24 | st-6798-a18a-3b28-988034dfd202-3#2 | integrationsschicht | Spalte eskalation=true und Ausgabe status fehlgeschlagen. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Spalte eskalation = true; Ausgabe status fehlgeschlagen. |
| 25 | st-6798-a18a-3b28-988034dfd202-4#1 | integrationsschicht | Kundenmail enthaelt R9, Gueltigkeit und Zahlungsfrist. | bestanden | bestanden | Trockenlauf: Ausgeführt, 1 von 1 Prüfungen bestanden: Kundenmail enthält R9, Gültigkeit und Zahlungsfrist. |
| 26 | st-6798-a18a-3b28-988034dfd202-5#1 | integrationsschicht | Zeile mit Status fallback_manuell und vollen Aktionsdaten, Eskalationsmail versandt. | bestanden | **nicht bestanden** | Trockenlauf: Ausgeführt, 3 von 5 Prüfungen bestanden. Nicht bestanden: genau eine Eskalation, und sie nennt den Ausfall des Portals (2 Mails: ["Portal meldet Fehler: Leere Antwort des Anbieterportals","Portal meldet Fehler: Leere Antwort des Anbieterportals"]); keine zweite Zeile mit anderem Ausgang, Ausgabe status fallback_manuell (Zeilen ["gepuffert","fehlgeschlagen","fallback_manuell"], Ausgabe {"status":"fehlgeschlagen","message":"Portal meldet Fehler: Leere Antwort ) Ursache: Der Baustein „Portalaktion ausfuehren“ hat zugleich „Always Output Data“ und einen Fehlerausgang. Fällt das Portal aus, laufen deshalb beide Ausgänge: der normale mit einem leeren Datensatz und der Fehlerausgang. Folge: zwei Zeilen in der Vorgangsliste (fehlgeschlagen mit „Leere Antwort des Anbieterportals“ und fallback_manuell), zwei gleiche Eskalationsmails mit der falschen Ursache, und die Ausgabe meldet fehlgeschlagen statt fallback_manuell. Der Hinweis „Portal nicht erreichbar, manuelle Bearbeitung noetig“ erreicht die Sachbearbeitung nicht. |
| 27 | st-6798-a18a-3b28-988034dfd202-6#1 | integrationsschicht | Aktion wird abgebrochen mit Hinweis auf fehlende HTTPS-Schnittstelle. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Aktion wird abgebrochen; Hinweis auf fehlende HTTPS-Schnittstelle. |
| 28 | st-6798-a18a-3b28-988034dfd202-7#1 | integrationsschicht | Zeile gepuffert vorhanden, Aufruf wird wiederholt, Vorgang geht nicht verloren. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: Zeile gepuffert vorhanden; Aufruf wird wiederholt; Vorgang geht nicht verloren (am Ende reserviert). |
| 29 | st-6798-a18a-3b28-988034dfd202-8#1 | integrationsschicht | Kein RPA im Workflow; Fallback manuell greift. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Im Workflow gibt es keine Browser-Automatisierung (vom Generator als offen eingestuft). Der manuelle Fallback selbst ist Gegenstand von Testfall 26. Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 30 | st-6798-a18a-3b28-988034dfd202-9#1 | integrationsschicht | Formular zeigt sichtbaren Hinweis auf KI-gestuetztes System. | bestanden | nicht ausführbar | Trockenlauf: Nicht ausführbar: Der Trockenlauf zeigt kein Formular an. Statisch gesehen: Die Formularbeschreibung enthält den Hinweis „Dieses System arbeitet KI-gestuetzt …“. |
| 31 | st-634f-e760-7156-a256d03c3310-1#1 | portalabfrage | Eingabe lesen liefert reisedaten-Objekt und budget 1500 als Zahl. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Eingabe lesen liefert reisedaten-Objekt; budget 1500 als Zahl. |
| 32 | st-634f-e760-7156-a256d03c3310-2#1 | portalabfrage | Treffer aggregieren enthaelt Treffer aller drei Portale. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: Treffer aggregieren enthält Treffer aller drei Portale; alle drei Portale wurden gefragt; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 33 | st-634f-e760-7156-a256d03c3310-2#2 | portalabfrage | Scraping-Portal wird erst nach dokumentierter Rechtspruefung als URL eingetragen. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Rechtliche Prüfung vor dem Eintragen eines Scraping-Portals ist ein Schritt der Einrichtung, kein Verhalten des Workflows. Statisch: Kriterium nur „einrichtung“ umgesetzt, nicht im Workflow. |
| 34 | st-634f-e760-7156-a256d03c3310-3#1 | portalabfrage | Hoechstens drei Optionen <=1500, aufsteigend nach Gesamtpreis. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: höchstens drei Optionen, alle <= 1500; aufsteigend nach Gesamtpreis, die drei günstigsten. |
| 35 | st-634f-e760-7156-a256d03c3310-3#2 | portalabfrage | Status ausserhalb_budget, E-Mail an Sachbearbeitung mit naechstguenstigster Option, Protokolleintrag. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: Status ausserhalb_budget; E-Mail an die Sachbearbeitung mit der nächstgünstigsten Option; Protokolleintrag. |
| 36 | st-634f-e760-7156-a256d03c3310-3#3 | portalabfrage | Keine Option ueber 800 erscheint mit ausserhalb_budget=false. | bestanden | bestanden | Trockenlauf: Ausgeführt, 1 von 1 Prüfungen bestanden: keine Option über 800 erscheint mit ausserhalb_budget = false. |
| 37 | st-634f-e760-7156-a256d03c3310-3#4 | portalabfrage | Bis zu drei Zeilen mit freigabestatus zur_freigabe in NocoDB und Protokolleintrag. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: bis zu drei Zeilen mit freigabestatus zur_freigabe in NocoDB; Protokolleintrag. |
| 38 | st-634f-e760-7156-a256d03c3310-4#1 | portalabfrage | Angebotsliste enthaelt Zeilen EB-1-A1 bis A3. | bestanden | bestanden | Trockenlauf: Ausgeführt, 1 von 1 Prüfungen bestanden: Angebotsliste enthält Zeilen EB-1-A1 bis A3. |
| 39 | st-634f-e760-7156-a256d03c3310-4#2 | portalabfrage | NocoDB-Zeile hat ausserhalb_budget=true. | bestanden | bestanden | Trockenlauf: Ausgeführt, 1 von 1 Prüfungen bestanden: NocoDB-Zeile hat ausserhalb_budget = true. |
| 40 | st-634f-e760-7156-a256d03c3310-5#1 | portalabfrage | Offen: von separatem Freigabe-Workflow zu pruefen. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Der Workflow hat keinen Auslöser für die Freigabe (vom Generator als offen eingestuft). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 41 | st-634f-e760-7156-a256d03c3310-5#2 | portalabfrage | Offen: Freigabeprotokoll durch separaten Workflow. | **nicht bestanden** | nicht ausführbar | Trockenlauf: Nicht ausführbar: Das Protokollieren der Freigabe braucht ein Freigabe-Ereignis, das der Workflow nicht empfängt (vom Generator als offen eingestuft). Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 42 | st-634f-e760-7156-a256d03c3310-6#1 | portalabfrage | vorgangsprotokoll hat Zeile mit vorgangs_id EB-1, zeitstempel und details. | bestanden | bestanden | Trockenlauf: Ausgeführt, 1 von 1 Prüfungen bestanden: vorgangsprotokoll hat Zeile mit vorgangs_id EB-1, zeitstempel und details. |

---

## BC4: Abgleich mit dem Ticket-Set del-kp-06-2026-12-20-075248

Projekt kp-06: 3 Epics, 22 Stories, 42 Akzeptanzkriterien.
Ticket-Set UNGÜLTIG (1): schema_version "3.7" ist weder 3.4 noch 3.5.
Workflow: 58 Bausteine geprüft.

| # | Story | Titel | Bausteine | Kriterien bestanden | Status |
|---|---|---|---|---|---|
| 1 | st-b61d-928d-5970-3f6f46e35829-1 | E-Mail-Eingang für Reiseanfragen überwachen und Extraktionsprozess auslösen | 8 | 0/2 | gebaut, ungetestet |
| 2 | st-b61d-928d-5970-3f6f46e35829-2 | Reiseanfragedaten aus E-Mail-Text extrahieren und strukturieren | 0 | 0/3 | fehlt im Workflow |
| 3 | st-b61d-928d-5970-3f6f46e35829-3 | Erfassungsbogen mit extrahierten Daten vorausfüllen | 6 | 0/3 | gebaut, ungetestet |
| 4 | st-b61d-928d-5970-3f6f46e35829-4 | Fehlende Pflichtfelder erkennen und Rückfrage-E-Mail generieren | 5 | 0/2 | gebaut, ungetestet |
| 5 | st-b61d-928d-5970-3f6f46e35829-5 | Vorgangsprotokoll für extrahierte und korrigierte Daten führen | 4 | 0/2 | gebaut, ungetestet |
| 6 | st-b61d-928d-5970-3f6f46e35829-6 | Sachbearbeitung für Prüfung und Freigabe des Erfassungsbogens einbinden | 2 | 0/3 | gebaut, ungetestet |
| 7 | st-b61d-928d-5970-3f6f46e35829-7 | Pseudonymisierung von Kontaktdaten vor der Extraktion durchführen | 0 | 0/2 | fehlt im Workflow |
| 8 | st-6798-a18a-3b28-988034dfd202-1 | Integrationsschicht für manuelle Aktionsinitiierung einrichten | 4 | 0/1 | gebaut, ungetestet |
| 9 | st-6798-a18a-3b28-988034dfd202-2 | Automatische Statusübertragung und Protokollierung implementieren | 5 | 0/4 | gebaut, ungetestet |
| 10 | st-6798-a18a-3b28-988034dfd202-3 | Fehlerbehandlung und Eskalation für fehlgeschlagene Aktionen umsetzen | 5 | 0/2 | gebaut, ungetestet |
| 11 | st-6798-a18a-3b28-988034dfd202-4 | Automatischen E-Mail-Versand für Bestätigungen und Rückmeldungen einrichten | 3 | 0/1 | gebaut, ungetestet |
| 12 | st-6798-a18a-3b28-988034dfd202-5 | Fallback-Mechanismus für Portal-Updates oder -Ausfälle implementieren | 4 | 0/1 | gebaut, ungetestet |
| 13 | st-6798-a18a-3b28-988034dfd202-6 | Datenschutzkonforme Schnittstellen für personenbezogene Daten sicherstellen | 2 | 0/1 | gebaut, ungetestet |
| 14 | st-6798-a18a-3b28-988034dfd202-7 | Puffermechanismus für Lastspitzen in der Integrationsschicht einrichten | 1 | 0/1 | gebaut, ungetestet |
| 15 | st-6798-a18a-3b28-988034dfd202-8 | Browser-Automatisierung (RPA) für Portale ohne maschinenlesbare Schnittstelle bereitstellen | 0 | 0/1 | fehlt im Workflow |
| 16 | st-6798-a18a-3b28-988034dfd202-9 | Transparenzhinweis für KI-Nutzung in der zentralen Oberfläche einbauen | 2 | 0/1 | gebaut, ungetestet |
| 17 | st-634f-e760-7156-a256d03c3310-1 | Erfassungsbogen als Trigger verarbeiten | 5 | 0/1 | gebaut, ungetestet |
| 18 | st-634f-e760-7156-a256d03c3310-2 | Portalabfragen für Flug, Hotel und Mietwagen durchführen | 4 | 0/2 | gebaut, ungetestet |
| 19 | st-634f-e760-7156-a256d03c3310-3 | Treffer nach Budget prüfen und kombinieren | 4 | 0/4 | gebaut, ungetestet |
| 20 | st-634f-e760-7156-a256d03c3310-4 | Optionen einheitlich zur Freigabe aufbereiten | 4 | 0/2 | gebaut, ungetestet |
| 21 | st-634f-e760-7156-a256d03c3310-5 | Freigegebene Option in Angebotsliste übernehmen | 1 | 0/2 | gebaut, ungetestet |
| 22 | st-634f-e760-7156-a256d03c3310-6 | Vorgangsprotokoll für Recherche und Freigabe führen | 2 | 0/1 | gebaut, ungetestet |

**Ergebnis: nicht vollständig** - 22 von 22 Stories offen.

Die Tabelle oben zählt nur, ob eine Story-ID in einer Baustein-Notiz steht. Was umgesetzt ist, zeigt die Kriterientabelle; ob die Workflows zusammenpassen, die Kette; ob es läuft, erst ein Testlauf.

Quelle: `contracts/bc3-to-bc4/kp-06/del-kp-06-2026-12-20-075248/ticket_set.json` auf `main` (Datei b8f5277). Generator v4.9.4.

### Workflows

| Nr | Workflow | Rolle | Kriterien | Versuche | statische Prüfung | offene Fehler |
|---|---|---|---|---|---|---|
| 1/5 | E-Mail Extraktion | sonstiges | 2 | 1 | bestanden |  |
| 2/5 | Datenextraktion | sonstiges | 5 | 3 | nicht bestanden | Pseudonymisieren und pruefen: Das Telefonnummern-Muster /\+?\d[\d \/().-]{7,}\d/g trifft auch Datumsangaben ("2026-06-03" wird zu einer Telefonnummer). Reisedaten und andere Daten gehen dann verloren. Fasse das Muster so, dass Datumsformen (TT.MM.JJJJ, JJJJ-MM-TT, MM/TT/JJJJ) nicht getroffen werden, z. B. erst Datumsangaben schuetzen oder mindestens 9 Ziffern ohne Datumsform verlangen. |
| 3/5 | Erfassungsbogen Vorbereitung | sonstiges | 10 | 1 | bestanden |  |
| 4/5 | Integrationsschicht | sonstiges | 13 | 1 | bestanden |  |
| 5/5 | Portalabfrage | sonstiges | 12 | 1 | bestanden |  |

Dazu der Fehler-Workflow „kp-06 · Fehlerprotokoll“ (vom Generator, ohne Kriterium): Error Trigger → Data Table `bc4_fehlerprotokoll`.

4 von 5 Workflows bestehen die statische Prüfung (Form, Bausteinliste, Parameterformat, Platzhalter, Pflichtfähigkeiten der Rolle, Zusatzpflichten aus dem Ticket, Kriterien-Zuordnung, Schnittstelle). **Ausgeführt wurde nichts.**
- Plan: st-b61d-928d-5970-3f6f46e35829-6#3 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.

### Kette

2 von 2 Aufrufen zwischen den Workflows passen (statisch: Aufruf-Baustein vorhanden, Felder laut Vertrag übergeben, Auslöser und Eingangsfelder des Ziels passen).

| von | nach | wann | Aufruf-Baustein | Felder | fehlen | Ziel passt | Status |
|---|---|---|---|---|---|---|---|
| 1/5 email-extraktion | 2/5 daten-extraktion | Reiseanfrage erkannt | Aufruf daten-extraktion | email_id, email_content | – | ja | passt |
| 2/5 daten-extraktion | 3/5 erfassungsbogen-vorbereitung | Extraktion erfolgreich | Aufruf erfassungsbogen-vorbereitung | extrahierte_daten | – | ja | passt |

### Kriterien

| Kriterium | Workflow | Umsetzung | Bausteine | Wie |
|---|---|---|---|---|
| st-b61d-928d-5970-3f6f46e35829-1#1 | email-extraktion | baustein | E-Mail-Eingang, Eingang lesen und Reiseanfrage erkennen, Reiseanfrage erkannt?, Uebergabe daten-extraktion, Aufruf daten-extraktion, Ergebnis Extraktion | Eingehende Mails werden per IMAP gelesen und bei Reise-Schluesselwoertern in Betreff oder Inhalt an die Datenextraktion uebergeben. |
| st-b61d-928d-5970-3f6f46e35829-1#2 | email-extraktion | baustein | Reiseanfrage erkannt?, Keine Reiseanfrage | Mails ohne Reisebegriffe laufen in den falschen Zweig und loesen keine Extraktion aus; Telefonanfragen erreichen diesen E-Mail-Workflow gar nicht. |
| st-b61d-928d-5970-3f6f46e35829-2#1 | daten-extraktion (Entwurf) | baustein | Prompt bauen, Ollama Extraktion, Extraktion auswerten | Das Modell liefert nur eindeutig genannte Werte, der Code setzt alle uebrigen der vier Felder auf null. |
| st-b61d-928d-5970-3f6f46e35829-2#2 | daten-extraktion (Entwurf) | baustein | Extraktion auswerten, Aufruf erfassungsbogen-vorbereitung, Antwort bauen | Teilweise erkannte Daten werden vorausgefuellt an den Erfassungsbogen gegeben und fehlende Felder als ki_hinweis zur Vervollstaendigung durch die Sachbearbeitung genannt. |
| st-b61d-928d-5970-3f6f46e35829-2#3 | daten-extraktion (Entwurf) | baustein | Pseudonymisieren und pruefen, Sonderfall?, Sachbearbeitung benachrichtigen, Antwort Sonderfall | Eine Heuristik erkennt fremde Sprache oder Anhangverweise, markiert status sonderfall und sendet eine E-Mail an die Sachbearbeitung. |
| st-b61d-928d-5970-3f6f46e35829-7#1 | daten-extraktion (Entwurf) | baustein | Pseudonymisieren und pruefen, Prompt bauen | Datumsangaben werden vorab geschuetzt, dann werden E-Mail-Adressen und Telefonnummern (mind. 9 Ziffern) vor dem Modellaufruf durch [EMAIL_n]/[TELEFON_n] ersetzt. |
| st-b61d-928d-5970-3f6f46e35829-7#2 | daten-extraktion (Entwurf) | baustein | Extraktion auswerten, Antwort bauen | Kennungen werden nach der Extraktion ueber die Zuordnungstabelle durch die Originalkontakte ersetzt und als kontaktdaten zurueckgegeben. |
| st-b61d-928d-5970-3f6f46e35829-3#1 | erfassungsbogen-vorbereitung | baustein | Bogen pruefen, Erfassungsbogen speichern, Sachbearbeitung Pruefung melden, Protokoll schreiben | Vollstaendige Daten werden in alle Pflichtfelder des NocoDB-Bogens geschrieben, mit Status zur_pruefung gemeldet und vollstaendig_vorausgefuellt protokolliert. |
| st-b61d-928d-5970-3f6f46e35829-3#2 | erfassungsbogen-vorbereitung | baustein | Bogen pruefen | Nur erkannte, nicht leere Felder werden uebernommen, nicht erkannte Pflichtfelder bleiben null. |
| st-b61d-928d-5970-3f6f46e35829-3#3 | erfassungsbogen-vorbereitung | offen | – | Korrekturen erfolgen spaeter in NocoDB; dieser Workflow sichert nur die Ursprungswerte (Extrahierte_Urwerte, urspruengliche_werte), das Erfassen der Korrektur braucht einen eigenen, im Projekt nicht vorgesehenen Workflow. |
| st-b61d-928d-5970-3f6f46e35829-4#1 | erfassungsbogen-vorbereitung | baustein | Bogen pruefen, Bogen vollstaendig, Rueckfrage zur Freigabe melden, Protokoll schreiben | Fehlende Pflichtfelder erzeugen einen gekennzeichneten Rueckfrage-Entwurf zur Freigabe, der Bogen bleibt mit bogen_weitergeleitet=false protokolliert. |
| st-b61d-928d-5970-3f6f46e35829-4#2 | erfassungsbogen-vorbereitung | baustein | Erfassungsbogen speichern, Rueckfrage zur Freigabe melden | Der Entwurf wird nur der Sachbearbeitung mit Rueckfrage_Freigegeben=false vorgelegt und nie an den Kunden gesendet. |
| st-b61d-928d-5970-3f6f46e35829-5#1 | erfassungsbogen-vorbereitung | offen | – | Ursprungswerte stehen in Spalte urspruengliche_werte, die Spalte korrigierte_werte kann erst ein Workflow fuellen, der Korrekturen aus NocoDB empfaengt, den das Projekt nicht vorsieht. |
| st-b61d-928d-5970-3f6f46e35829-5#2 | erfassungsbogen-vorbereitung | baustein | Protokolldaten, Protokoll schreiben, Fehler Ablage, Protokoll Fehler | Extraktionsuebernahme, Befuellung, Rueckfrage und Fehler werden je Vorgang mit Schritt, Ursprungswerten und fehlenden Feldern protokolliert; Korrekturschritte siehe 5#1. |
| st-b61d-928d-5970-3f6f46e35829-6#1 | erfassungsbogen-vorbereitung | baustein | Erfassungsbogen speichern, Sachbearbeitung Pruefung melden | Der Bogen liegt in NocoDB mit Feld Entscheidung (freigeben/korrigieren/sonderfall), die Sachbearbeitung wird per E-Mail informiert. |
| st-b61d-928d-5970-3f6f46e35829-6#2 | erfassungsbogen-vorbereitung | einrichtung | – | Die Bestaetigung der Korrekturen erfolgt durch die Sachbearbeitung ueber das Feld Entscheidung=freigeben in NocoDB, das eingerichtet werden muss. |
| st-b61d-928d-5970-3f6f46e35829-6#3 | erfassungsbogen-vorbereitung | offen | – | Die Quote ist eine Betriebskennzahl, die aus vollstaendig_vorausgefuellt im Protokoll ausgewertet, aber nicht im Workflow erzwungen werden kann. |
| st-6798-a18a-3b28-988034dfd202-1#1 | integrationsschicht | baustein | Aktion initiieren, Konfiguration, Bestaetigt?, Abbruch ohne Freigabe | Nur mit Bestaetigung 'ja, Aktion ausfuehren' und vorhandener Angebotsnummer geht die Aktion weiter, sonst Abbruch. |
| st-6798-a18a-3b28-988034dfd202-2#1 | integrationsschicht | baustein | Rueckmeldung auswerten, Eintrag aufbauen, Status eintragen | Reservierungsnummer, Buchungs-, Zahlungsstatus, Stornierbarkeit und Stornierergebnis werden mit Zeitstempel je Spalte in die Vorgangsliste geschrieben. |
| st-6798-a18a-3b28-988034dfd202-2#2 | integrationsschicht | baustein | Eintrag aufbauen, Status eintragen, E-Mail-Entwurf erstellen, Kundenmail senden | Reservierungsnummer wird automatisch eingetragen und die Bestaetigungsmail versandt. |
| st-6798-a18a-3b28-988034dfd202-2#3 | integrationsschicht | baustein | Eintrag aufbauen, Status eintragen | Bei Statusabfrage werden gueltig, stornierbar und bezahlt in eigene Spalten zurueckgeschrieben. |
| st-6798-a18a-3b28-988034dfd202-2#4 | integrationsschicht | baustein | Eintrag aufbauen, Status eintragen, Kundenmail senden | Stornierergebnis wird in eigene Spalte eingetragen und Rueckmeldungsmail versandt. |
| st-6798-a18a-3b28-988034dfd202-3#1 | integrationsschicht | baustein | Aktion erfolgreich?, Fehler aufbauen, Fehler protokollieren, Eskalation senden | Portalfehler werden mit Status fehlgeschlagen und Fehlermeldung protokolliert und per E-Mail an die Sachbearbeitung eskaliert. |
| st-6798-a18a-3b28-988034dfd202-3#2 | integrationsschicht | baustein | Fehler protokollieren, Eskalation senden, Ausgabe Fehler | Fehlerstatus und eskalation=true stehen in der Vorgangsliste, die Eskalationsmail wird immer gesendet. |
| st-6798-a18a-3b28-988034dfd202-4#1 | integrationsschicht | baustein | E-Mail-Entwurf erstellen, Kundenmail senden | Mail mit Reservierungsnummer, Gueltigkeit und Zahlungsfrist wird bei Reservierung/Stornierung an den Kunden versandt. |
| st-6798-a18a-3b28-988034dfd202-5#1 | integrationsschicht | baustein | Portalaktion ausfuehren, Fallback manuell, Fehler protokollieren, Eskalation senden | Nach Wiederholungen fuehrt der Fehlerausgang zu Status fallback_manuell mit allen Aktionsdaten in der Vorgangsliste und Eskalation. |
| st-6798-a18a-3b28-988034dfd202-6#1 | integrationsschicht | baustein | Konfiguration, Portalaktion ausfuehren | Nur HTTPS-Portaladressen werden zugelassen und nur Aktionstyp, Angebotsnummer und Vorgangs-ID uebertragen. |
| st-6798-a18a-3b28-988034dfd202-7#1 | integrationsschicht | baustein | Vorgang puffern, Portalaktion ausfuehren | Jede Aktion wird vor der Ausfuehrung als gepuffert gespeichert und die Portalaufrufe werden bei Ueberlast wiederholt statt verworfen. |
| st-6798-a18a-3b28-988034dfd202-8#1 | integrationsschicht | offen | – | Fuer RPA-Anbindung fehlt im Ticket ein Werkzeug und Portalangaben; Portale ohne API fallen ueber den Fallback in manuelle Bearbeitung, Risiko ist in der Dokumentation festzuhalten. |
| st-6798-a18a-3b28-988034dfd202-9#1 | integrationsschicht | baustein | Aktion initiieren | Die Formularbeschreibung zeigt beim Laden den Hinweis auf KI-gestuetzte Arbeitsweise. |
| st-634f-e760-7156-a256d03c3310-1#1 | portalabfrage | baustein | Erfassungsbogen, Eingabe lesen, Eingabe gueltig | Formularwerte werden zu erfassungsbogen_id, reisedaten{start,end,destination} und budget als Zahl umgewandelt und geprueft. |
| st-634f-e760-7156-a256d03c3310-2#1 | portalabfrage | baustein | Portal Flug, Portal Hotel, Portal Mietwagen, Treffer aggregieren | Drei Portal-APIs werden abgefragt und deren Treffer in einer Liste je Kategorie aggregiert. |
| st-634f-e760-7156-a256d03c3310-2#2 | portalabfrage | einrichtung | – | Web-Scraping setzt eine dokumentierte rechtliche Pruefung voraus; ein Scraping-Dienst ist dann als Portal-URL mit gleichem Antwortformat einzutragen. |
| st-634f-e760-7156-a256d03c3310-3#1 | portalabfrage | baustein | Kombinieren und aufbereiten, Vorgangsprotokoll schreiben | Alle Kombinationen werden nach Gesamtpreis sortiert und die bis zu drei guenstigsten im Budget gewaehlt und protokolliert. |
| st-634f-e760-7156-a256d03c3310-3#2 | portalabfrage | baustein | Kombinieren und aufbereiten, Sachbearbeitung benachrichtigen, Vorgangsprotokoll schreiben | Ohne Treffer im Budget wird die naechstguenstigste Option als ausserhalb_budget markiert, protokolliert und per E-Mail an die Sachbearbeitung gemeldet. |
| st-634f-e760-7156-a256d03c3310-3#3 | portalabfrage | baustein | Kombinieren und aufbereiten | Optionen ueber Budget werden nur im Ausnahmefall einzeln und markiert ausgegeben, nie als regulaere Vorschlaege. |
| st-634f-e760-7156-a256d03c3310-3#4 | portalabfrage | baustein | Kombinieren und aufbereiten, Angebotsliste NocoDB schreiben, Vorgangsprotokoll schreiben | Bis zu drei Optionen werden einheitlich strukturiert mit freigabestatus zur_freigabe in NocoDB abgelegt und protokolliert. |
| st-634f-e760-7156-a256d03c3310-4#1 | portalabfrage | baustein | Angebotsliste NocoDB schreiben | Die Optionen werden in die NocoDB-Angebotsliste mit Freigabestatus zur_freigabe geschrieben. |
| st-634f-e760-7156-a256d03c3310-4#2 | portalabfrage | baustein | Kombinieren und aufbereiten, Angebotsliste NocoDB schreiben | Die Spalte ausserhalb_budget wird fuer Optionen ueber Budget auf true gesetzt. |
| st-634f-e760-7156-a256d03c3310-5#1 | portalabfrage | offen | – | Die Freigabe erfolgt durch einen Menschen in NocoDB; dieser Workflow hat laut Schnittstelle keinen Freigabe-Ausloeser, er legt Angebotsnummern nur vorab an. |
| st-634f-e760-7156-a256d03c3310-5#2 | portalabfrage | offen | – | Die Protokollierung der erteilten Freigabe braucht ein Freigabe-Ereignis, das dieser Workflow laut Schnittstelle nicht empfaengt. |
| st-634f-e760-7156-a256d03c3310-6#1 | portalabfrage | baustein | Protokoll vorbereiten, Vorgangsprotokoll schreiben | Rechercheergebnis und Vorschlaege werden mit Zeitstempel in vorgangsprotokoll geschrieben. |

### Erkannte Fähigkeiten und Hinweise

**E-Mail Extraktion**: –

**Datenextraktion**: –

**Erfassungsbogen Vorbereitung**: –

**Integrationsschicht**: –

**Portalabfrage**: –

37 Testfälle beschrieben (Datei `kp-06-testfaelle.json`), noch nicht ausgeführt.

### Gelesene Lieferung

Ticket-Set, Blueprint, Compliance-Audit.

| Pflicht | an | Story | im Workflow zugeordnet |
|---|---|---|---|
| p1 [AI-Act Art. 4] | organisation | – | Anleitung |
| p2 [AI-Act Art. 50 Absatz 1] | bc4 | st-6798-a18a-3b28-988034dfd202-9 | ja (statisch) |
| p3 [DSGVO Art. 25] | bc4 | st-b61d-928d-5970-3f6f46e35829-7 | nein |
| p4 [DSGVO Art. 32] | plattform | – | Anleitung |
| p5 [DSGVO Art. 28] | organisation | – | Anleitung |
| p6 [DSGVO Art. 22] | bc4 | st-b61d-928d-5970-3f6f46e35829-6, st-6798-a18a-3b28-988034dfd202-1, st-634f-e760-7156-a256d03c3310-5 | nein |
| p7 [AI-Act Art. 12, 13] | organisation | – | Anleitung |
| p8 [DSGVO Art. 5 Absatz 1 Buchstabe c] | bc4 | st-b61d-928d-5970-3f6f46e35829-2 | nein |
| p9 [DSGVO Art. 5 Absatz 1 Buchstabe e] | organisation | – | Anleitung |

Plattform-Standards: Verschlüsselung personenbezogener Daten in Ruhe und bei Übertragung, Zugriffskontrollen für personenbezogene Daten, Zentrales Audit-Log für alle Verarbeitungsschritte, Löschungs-Cron für Vorgangsprotokolle nach definierten Fristen.

### Annahmen

- NocoDB wird als zentrale Vorgangsliste und Angebotsliste verwendet.
- PostgreSQL wird für das Vorgangsprotokoll genutzt.
- E-Mail-Adressen und Telefonnummern werden vor der Verarbeitung pseudonymisiert.
- email-extraktion: Die Erkennung erfolgt regelbasiert ueber Schluesselwoerter, ohne KI, damit keine personenbezogenen Daten unpseudonymisiert an ein Modell gehen.
- email-extraktion: email_id wird aus der Message-ID gebildet, sonst aus Absender, Datum und Betreff.
- email-extraktion: Zusaetzlicher Statuswert keine_reiseanfrage fuer nicht weitergeleitete E-Mails.
- email-extraktion: Telefonanfragen kommen nicht per E-Mail an und loesen daher in diesem Workflow nie eine Extraktion aus.
- daten-extraktion: Ollama wird ueber /api/generate mit format json ohne Authentifizierung angesprochen; Antwort im Feld response.
- daten-extraktion: Zusaetzliche Statuswerte: sonderfall, extraktion_fehlgeschlagen, technischer_fehler.
- daten-extraktion: Kontaktdaten werden nicht in extrahierte_daten, sondern als eigenes Feld kontaktdaten an den Aufrufer zurueckgegeben, um die Vertragsform einzuhalten.
- daten-extraktion: Sonderfaelle werden heuristisch ueber fehlende deutsche/englische Funktionswoerter und Anhangverweise bei kurzem Text erkannt.
- daten-extraktion: Es werden nur die vier Felder reisedaten, reiseziele, personenzahl, budget extrahiert (Datenminimierung).
- daten-extraktion: Datumsangaben (TT.MM.JJJJ, JJJJ-MM-TT, MM/TT/JJJJ) werden vor der Telefon-Pseudonymisierung durch Platzhalter §Dn§ geschuetzt und danach wiederhergestellt.
- erfassungsbogen-vorbereitung: Pflichtfelder sind reisedaten, reiseziele, personenzahl und budget.
- erfassungsbogen-vorbereitung: Die Vorgangs-ID wird aus extrahierte_daten.vorgangs_id uebernommen, sonst als VG-<Zeitstempel> erzeugt.
- erfassungsbogen-vorbereitung: Statuswerte zur_pruefung, rueckfrage_zur_freigabe und technischer_fehler sind festgelegt.
- erfassungsbogen-vorbereitung: Die NocoDB-API v2 (/api/v2/tables/<id>/records) wird verwendet.
- integrationsschicht: Das Anbieterportal nimmt POST <portal_url>/aktionen mit {aktionstyp, angebotsnummer, vorgangs_id} an und antwortet mit {erfolg, reservierungsnummer, buchungsstatus, zahlungsstatus, gueltig, stornierbar, bezahlt, stornierergebnis, gueltig_bis, zahlungsfrist, fehler}.
- integrationsschicht: Statuswerte abgebrochen, gepuffert, reserviert, storniert, status_aktualisiert, fehlgeschlagen und fallback_manuell sind festgelegt, da die Schnittstelle keine Liste nennt.
- integrationsschicht: Da keine Vorgangs-ID im Eingang steht, wird sie aus Angebotsnummer und Zeitstempel gebildet.
- integrationsschicht: Die Kunden-E-Mail-Adresse wird als optionales Formularfeld kunden_email erfasst, da die Schnittstelle keine Quelle nennt.
- integrationsschicht: Die Pufferung erfolgt durch sofortiges Speichern in der Vorgangsliste und wiederholte Portalaufrufe; eine externe Warteschlange ist nicht vorgesehen.
- portalabfrage: Portale antworten mit {angebote:[{id,anbieter,beschreibung,preis}]}, preis als Gesamtpreis.
- portalabfrage: Kategorien ohne Treffer werden bei der Kombination ausgelassen.
- portalabfrage: Personenzahl ist nicht in der Schnittstelle und wird nicht abgefragt.
- portalabfrage: Zusaetzliche Statuswerte: zur_freigabe, ausserhalb_budget, keine_treffer, eingabefehler, fehler_angebotsliste.
- portalabfrage: Angebotsnummer = erfassungsbogen_id + '-A' + Rang.

### Vergleich mit dem Soll

Macht der Generator bewusst nicht selbst. Dafür `kp-06-alle-workflows.json` in den Workflow „Vergleich mit Soll“ einfügen.