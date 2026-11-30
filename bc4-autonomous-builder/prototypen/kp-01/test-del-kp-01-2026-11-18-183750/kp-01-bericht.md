> **Ergebnis von BC4 zum Lauf vom 23.11.2026, vor dem Lesen:**
>
> **Trockenlauf (ausgeführt):** 27 der 27 Testfälle wurden mit Attrappen ausgeführt, **26 bestanden**. Einzelergebnisse in `trockenlauf.json`.
> - **Nicht bestanden (1): Testfall 9.** Was genau schiefging, steht je Testfall in der Tabelle „Ergebnis je Testfall“ direkt darunter.
> - Umgebung: n8n 1.123 lokal; Attrappen für die Datentabelle der Klausurtermine, EspoCRM, Grafana, NocoDB (Wissensbasis und Workflow-Log), Ollama, Claude, Nextcloud (Ablage und Freigabe), OKR-Tooling, Whisper, PaddleOCR und den Mailversand. Die Workflows 1 bis 4 liefen verkettet wie im Betrieb. Geprüft ist der **Ablauf** der Workflows, nicht die Güte der Antworten.
> - Workflow 3, Baustein „Ollama Synthese“: Der Baustein sendet nie. Im Ausdruck für den Anfragekörper stehen zwei schließende geschweifte Klammern mitten im Ausdruck („options: {temperature: 0}}) }}“); n8n meldet „invalid syntax“, bevor eine Anfrage hinausgeht. Der Workflow fällt deshalb in jedem Lauf auf „Claude Fallback“ zurück: Das lokale Modell wird nie benutzt, jede Synthese geht an den Cloud-Dienst. Der Ablauf danach funktioniert (Testfälle 10 und 12 bestehen über den Fallback). Derselbe Fehlertyp wie im ersten UC2-Bau (Lauf 1090); die statische Prüfung des Generators erkennt ihn nicht.
> - Workflow 2 und 3: Die Kennungen der Pseudonymisierung passen nicht zusammen (PERSON_1 in Workflow 2, „[KONTAKT_A]“ in Workflow 3). Das Zurücksetzen des Namens nach der Verarbeitung findet nie statt. Betrifft Testfall 9. Nach außen geht dabei kein Klarname.
> - Workflow 2, Baustein „Normalisieren“: Das Feld daten.espo.email trägt weder Quellenvermerk noch den Hinweis „LAGEBILD VORLAEUFIG“; die Felder name, metric und record tragen beides. Geprüft wurde je Quelle, deshalb bestehen die Testfälle 6 und 8.
> - Workflow 2: Fällt eine Quelle aus, steht „teilweise“ nur im Log-Eintrag des Abrufs. Die Rückgabe des Workflows übernimmt den Status der Draft-Ablage („abgelegt_wartet_auf_freigabe“); wer nur die Rückgabe liest, sieht den Ausfall nicht (Testfall 8).
> - Nicht prüfbar im Trockenlauf: Zeitvorgaben wie „vor dem nächsten Morgen“ (Testfall 24) und der Zeitplan alle 15 Minuten. Geprüft ist, dass Dateien und Einträge nach einem Lauf vorliegen.
>
> **Statische Prüfung:** 25 von 27 bestanden, siehe `pruefung.json`. Nicht bestanden: Testfall 17, 25.
>
> **Zum Bericht darunter:** Er kommt unverändert aus dem Generator v4.9.4. Der Generator führt selbst nichts aus; „Kriterien bestanden 0/…“ in der ersten Tabelle bedeutet nur das. Bei Widerspruch gilt dieser Kopf.

### Ergebnis je Testfall (BC4)

Jede Zeile ist ein Testfall aus `kp-01-testfaelle.json`. „Statisch“: Kriterium einem Baustein zugeordnet und Workflow ohne Prüffehler, nicht ausgeführt. „Trockenlauf“: mit Attrappen ausgeführt.

| Nr | Kriterium | Workflow | Erwartung | Statisch | Trockenlauf | Beobachtung |
|---|---|---|---|---|---|---|
| 1 | st-703c-a5c0-a016-79366fe7cea8-1#1 | klausurvorbereitung | Datenabruf wird aufgerufen und die Zeile steht danach auf erledigt. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Datenabruf wurde aufgerufen (Abruf bei EspoCRM, Grafana, NocoDB); Zeile 7 der Termintabelle wird auf erledigt gesetzt; Ausgabe: Lauf erledigt; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 2 | st-703c-a5c0-a016-79366fe7cea8-1#2 | klausurvorbereitung | Die Datei-Erstellungszeit des Drafts in Nextcloud liegt vor dem Klausurbeginn. | bestanden | bestanden | Trockenlauf: Ausgeführt, 2 von 2 Prüfungen bestanden: Draft liegt in Nextcloud, abgelegt vor dem Klausurbeginn; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 3 | st-703c-a5c0-a016-79366fe7cea8-2#1 | datenabruf | Bei erreichbaren Quellen steht im Log ein Eintrag mit status erfolgreich und Meldung zum Abruf aller drei Quellen. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: Log-Eintrag mit status erfolgreich und Meldung zum Abruf aller drei Quellen; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 4 | st-703c-a5c0-a016-79366fe7cea8-2#2 | datenabruf | Die Geschaeftsfuehrung erhaelt eine E-Mail mit 'Grafana' und daten.grafana.metric enthaelt den Ausfallhinweis. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: E-Mail an die Geschäftsführung nennt Grafana; daten.grafana.metric enthält den Ausfallhinweis; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 5 | st-703c-a5c0-a016-79366fe7cea8-2#3 | datenabruf | daten.espo enthaelt nur name und email, keine Telefonnummer. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: daten.espo enthält nur name und email; Telefonnummer steht weder in der Ausgabe noch im Prompt noch in einer Datei; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 6 | st-703c-a5c0-a016-79366fe7cea8-3#1 | datenabruf | Jedes Feld in daten enthaelt '[Quelle: ...' und den Abrufzeitpunkt. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: jede der drei Quellen in daten trägt „[Quelle: …“ und den Abrufzeitpunkt; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 7 | st-703c-a5c0-a016-79366fe7cea8-4#1 | datenabruf | daten.nocodb.record enthaelt 'KB-Abschnitt: AUSSTEHEND'. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: daten.nocodb.record enthält „KB-Abschnitt: AUSSTEHEND“; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 8 | st-703c-a5c0-a016-79366fe7cea8-7#1 | datenabruf | Alle Datenfelder enthalten 'LAGEBILD VORLAEUFIG' und status ist teilweise. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: jede der drei Quellen in daten trägt „LAGEBILD VORLAEUFIG“; Abruf ist im Log mit status teilweise vermerkt; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 9 | st-703c-a5c0-a016-79366fe7cea8-9#1 | datenabruf | Die Uebergabe enthaelt PERSON_1 und KONTAKT_1, draft_aufgeloest enthaelt wieder Max Muster. | bestanden | **nicht bestanden** | Trockenlauf: Ausgeführt, 3 von 4 Prüfungen bestanden. Nicht bestanden: draft_aufgeloest enthält wieder „Max Muster“ (draft_aufgeloest nennt den Namen nicht; Kontaktzeile im Draft: "Ansprechpartner: [KONTAKT_A].") Ursache: Die beiden Workflows benutzen verschiedene Kennungen. Workflow 2 ersetzt den Namen durch PERSON_1 und will PERSON_1 im fertigen Draft wieder zurücktauschen. Workflow 3 schreibt in den Prompt aber fest „[KONTAKT_A]“. Das Sprachmodell sieht PERSON_1 nie und kann es nicht in den Draft schreiben; es gibt nichts zurückzutauschen. Der Name fehlt deshalb im Dokument für die Geschäftsführung. |
| 10 | st-703c-a5c0-a016-79366fe7cea8-5#1 | textsynthese | Draft enthaelt Abschnitte Lagebild mit Umsatz und Churn sowie Agenda-Entwurf, ohne Klarnamen oder E-Mail. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Draft hat die Abschnitte Lagebild (mit Umsatz und Churn) und Agenda-Entwurf; weder Klarname noch E-Mail-Adresse im Draft oder im Prompt; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 11 | st-703c-a5c0-a016-79366fe7cea8-5#2 | textsynthese | Bei ungueltiger Ollama-URL und ungueltigem Claude-Zugang wird E-Mail gesendet, Rueckgabe status fehler_llm_nicht_erreichbar mit leerem draft, Draft-Ablage nicht aufgerufen. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: E-Mail an die Geschäftsführung: LLM nicht erreichbar; Rückgabe: status fehler_llm_nicht_erreichbar, draft leer; Draft-Ablage nicht aufgerufen (keine Datei in Nextcloud); nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 12 | st-703c-a5c0-a016-79366fe7cea8-8#1 | textsynthese | Der an die Draft-Ablage uebergebene draft beginnt mit dem KI-Hinweissatz und enthaelt ki_generiert: true im Kopf und im Metadatenkommentar. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: übergebener Draft beginnt mit dem KI-Hinweissatz; ki_generiert: true im Kopf und im Metadatenkommentar; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 13 | st-703c-a5c0-a016-79366fe7cea8-6#1 | draftablage | Datei Klausur-Draft_2025-03-10_09_00_ENTWURF_NICHT_FREIGEGEBEN.md liegt im Ordner, Mail an Geschaeftsfuehrung, status abgelegt_wartet_auf_freigabe. | bestanden | bestanden | Trockenlauf: Ausgeführt, 5 von 5 Prüfungen bestanden: Datei Klausur-Draft_2025-03-10_09_00_ENTWURF_NICHT_FREIGEGEBEN.md liegt im Ordner; E-Mail an die Geschäftsführung; status abgelegt_wartet_auf_freigabe; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 14 | st-703c-a5c0-a016-79366fe7cea8-6#2 | draftablage | Rueckgabe hat final=false und freigabestatus nicht_freigegeben; Dokumentkopf nennt Status ENTWURF. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Rückgabe: final false, freigabestatus nicht_freigegeben; Dokumentkopf nennt den Status ENTWURF; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 15 | st-592d-60c5-c0cd-4eab59bdbf35-7#1 | draftablage | Dokument beginnt mit dem KI-Hinweissatz und die Mail enthaelt den Hinweis auf KI-Erzeugung. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Dokument beginnt mit dem KI-Hinweissatz; E-Mail enthält den Hinweis auf KI-Erzeugung; nur bekannte Aufrufe an die nachgespielten Dienste; E-Mails gehen nur an die Geschäftsführung. |
| 16 | st-592d-60c5-c0cd-4eab59bdbf35-1#1 | protokollverarbeitung | Der Lauf geht durch 'OCR PaddleOCR'. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: Lauf geht durch „OCR PaddleOCR“; Lauf endet erfolgreich; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 17 | st-592d-60c5-c0cd-4eab59bdbf35-1#2 | protokollverarbeitung | Der NocoDB-Eintrag enthaelt 'Extraktion Whisper abgeschlossen'. | **nicht bestanden** | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: Log-Eintrag enthält „Extraktion Whisper abgeschlossen“; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 18 | st-592d-60c5-c0cd-4eab59bdbf35-2#1 | protokollverarbeitung | protokoll enthaelt die Abschnitte Beschluesse, Diskussionspunkte und Aktionspunkte. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: protokoll enthält die Abschnitte Beschluesse, Diskussionspunkte und Aktionspunkte; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 19 | st-592d-60c5-c0cd-4eab59bdbf35-2#2 | protokollverarbeitung | protokoll enthaelt 'aus Bild extrahiert'. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: protokoll enthält „aus Bild extrahiert“; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 20 | st-592d-60c5-c0cd-4eab59bdbf35-2#3 | protokollverarbeitung | In Nextcloud existiert eine Freigabe nur fuer die konfigurierte Gruppe mit Leserecht. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: genau eine Freigabe, für die Protokolldatei; Freigabe nur für die konfigurierte Gruppe, nur Leserecht; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 21 | st-592d-60c5-c0cd-4eab59bdbf35-3#1 | protokollverarbeitung | Im OKR-Tooling existiert ein Objective mit status 'entwurf' und Key Results. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: OKR-Tooling erhält ein Objective mit status entwurf und Key Results; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 22 | st-592d-60c5-c0cd-4eab59bdbf35-3#2 | protokollverarbeitung | Die OKR-Eintraege sind ohne manuellen Schritt mit Quelle 'n8n Protokollverarbeitung' vorhanden. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: OKR-Eintrag im selben Lauf, Quelle „n8n Protokollverarbeitung“; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 23 | st-592d-60c5-c0cd-4eab59bdbf35-3#3 | protokollverarbeitung | status ist 'teilweise' und eine _OKR.json liegt in Nextcloud. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: status teilweise; eine _OKR.json liegt in Nextcloud; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 24 | st-592d-60c5-c0cd-4eab59bdbf35-4#1 | protokollverarbeitung | status ist 'erfolgreich', Datei und OKR-Eintrag liegen vor dem naechsten Morgen vor. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: status erfolgreich; Protokolldatei und OKR-Eintrag liegen nach dem Lauf vor; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 25 | st-592d-60c5-c0cd-4eab59bdbf35-4#2 | protokollverarbeitung | kp01gen_workflow_log enthaelt einen Eintrag mit status und meldung. | **nicht bestanden** | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: Log-Eintrag mit status und meldung; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. Statisch: Kriterium nur „offen“ umgesetzt, nicht im Workflow. |
| 26 | st-592d-60c5-c0cd-4eab59bdbf35-5#1 | protokollverarbeitung | protokoll enthaelt 'aus Audio extrahiert' und einen Abschnitt Beschluesse. | bestanden | bestanden | Trockenlauf: Ausgeführt, 3 von 3 Prüfungen bestanden: protokoll enthält „aus Audio extrahiert“ und den Abschnitt Beschluesse; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. |
| 27 | st-592d-60c5-c0cd-4eab59bdbf35-6#1 | protokollverarbeitung | protokoll beginnt mit dem KI-Hinweis, enthaelt 'ki_erzeugt: true' und okr.metadaten.ki_erzeugt ist true. | bestanden | bestanden | Trockenlauf: Ausgeführt, 4 von 4 Prüfungen bestanden: protokoll beginnt mit dem KI-Hinweis und enthält „ki_erzeugt: true“; okr.metadaten.ki_erzeugt ist true; genau ein Eintrag im Workflow-Log; nur bekannte Aufrufe an die nachgespielten Dienste. |

---

## BC4: Abgleich mit dem Ticket-Set del-kp-01-2026-11-18-183750

Projekt kp-01: 2 Epics, 16 Stories, 27 Akzeptanzkriterien.
Ticket-Set UNGÜLTIG (1): schema_version "3.6" ist weder 3.4 noch 3.5.
Workflow: 80 Bausteine geprüft.

| # | Story | Titel | Bausteine | Kriterien bestanden | Status |
|---|---|---|---|---|---|
| 1 | st-703c-a5c0-a016-79366fe7cea8-1 | Termingesteuerte Workflow-Auslösung für Klausur-Vorbereitung | 14 | 0/2 | gebaut, ungetestet |
| 2 | st-703c-a5c0-a016-79366fe7cea8-2 | Datenabruf aus EspoCRM, Grafana und NocoDB | 14 | 0/3 | gebaut, ungetestet |
| 3 | st-703c-a5c0-a016-79366fe7cea8-3 | Transparente Kennzeichnung der Datenquellen und Abrufzeitpunkte | 1 | 0/1 | gebaut, ungetestet |
| 4 | st-703c-a5c0-a016-79366fe7cea8-4 | Verarbeitung unstrukturierter KB-Input-Daten | 2 | 0/1 | gebaut, ungetestet |
| 5 | st-703c-a5c0-a016-79366fe7cea8-5 | Textsynthese des Lagebilds und Agenda-Entwurfs durch LLM | 14 | 0/2 | gebaut, ungetestet |
| 6 | st-703c-a5c0-a016-79366fe7cea8-6 | Ablage des Drafts in Nextcloud Hub und Freigabeprozess | 10 | 0/2 | gebaut, ungetestet |
| 7 | st-703c-a5c0-a016-79366fe7cea8-7 | Kennzeichnung vorläufiger Lagebilder bei Ad-hoc-Klausuren | 2 | 0/1 | gebaut, ungetestet |
| 8 | st-703c-a5c0-a016-79366fe7cea8-8 | Kennzeichnung LLM-generierter Inhalte im Lagebild und Agenda-Entwurf | 4 | 0/1 | gebaut, ungetestet |
| 9 | st-703c-a5c0-a016-79366fe7cea8-9 | Pseudonymisierung von Zugangsdaten vor LLM-Verarbeitung | 4 | 0/1 | gebaut, ungetestet |
| 10 | st-592d-60c5-c0cd-4eab59bdbf35-1 | Eingabeformat des Klausur-Inputs erkennen und Extraktionsschritt einleiten | 11 | 0/2 | gebaut, ungetestet |
| 11 | st-592d-60c5-c0cd-4eab59bdbf35-2 | Strukturierten Protokollentwurf aus Klausur-Notizen generieren | 5 | 0/3 | gebaut, ungetestet |
| 12 | st-592d-60c5-c0cd-4eab59bdbf35-3 | OKR-Kaskade aus Protokoll ableiten und ins OKR-Tooling eintragen | 5 | 0/3 | gebaut, ungetestet |
| 13 | st-592d-60c5-c0cd-4eab59bdbf35-4 | Protokollentwurf und OKR-Vorschläge für Freigabe bereitstellen | 6 | 0/2 | gebaut, ungetestet |
| 14 | st-592d-60c5-c0cd-4eab59bdbf35-5 | Protokollentwurf aus Audio-Aufzeichnungen kennzeichnen und validieren | 2 | 0/1 | gebaut, ungetestet |
| 15 | st-592d-60c5-c0cd-4eab59bdbf35-6 | Kennzeichnung LLM-generierter Protokollentwürfe und OKR-Vorschläge | 4 | 0/1 | gebaut, ungetestet |
| 16 | st-592d-60c5-c0cd-4eab59bdbf35-7 | Hinweis auf KI-Interaktion bei Protokollentwurf und OKR-Vorschlägen | 3 | 0/1 | gebaut, ungetestet |

**Ergebnis: nicht vollständig** - 16 von 16 Stories offen.

Die Tabelle oben zählt nur, ob eine Story-ID in einer Baustein-Notiz steht. Was umgesetzt ist, zeigt die Kriterientabelle; ob die Workflows zusammenpassen, die Kette; ob es läuft, erst ein Testlauf.

Quelle: `contracts/bc3-to-bc4/kp-01/test-del-kp-01-2026-11-18-183750/ticket_set.json` auf `main` (Datei 92d2e5e). Generator v4.9.4.

### Workflows

| Nr | Workflow | Rolle | Kriterien | Versuche | statische Prüfung | offene Fehler |
|---|---|---|---|---|---|---|
| 1/5 | Klausurvorbereitung | sonstiges | 2 | 1 | bestanden |  |
| 2/5 | Datenabruf und Normalisierung | sonstiges | 7 | 1 | bestanden |  |
| 3/5 | Textsynthese Lagebild und Agenda | sonstiges | 3 | 2 | bestanden |  |
| 4/5 | Draft-Ablage und Freigabe | sonstiges | 3 | 1 | bestanden |  |
| 5/5 | Protokollverarbeitung und OKR | sonstiges | 12 | 1 | bestanden |  |

Dazu der Fehler-Workflow „kp-01 · Fehlerprotokoll“ (vom Generator, ohne Kriterium): Error Trigger → Data Table `bc4_fehlerprotokoll`.

5 von 5 Workflows bestehen die statische Prüfung (Form, Bausteinliste, Parameterformat, Platzhalter, Pflichtfähigkeiten der Rolle, Zusatzpflichten aus dem Ticket, Kriterien-Zuordnung, Schnittstelle). **Ausgeführt wurde nichts.**
- Plan: 3 Planversuche.
- Plan: st-703c-a5c0-a016-79366fe7cea8-1#1 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-703c-a5c0-a016-79366fe7cea8-2#2 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-703c-a5c0-a016-79366fe7cea8-2#3 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-703c-a5c0-a016-79366fe7cea8-3#1 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-703c-a5c0-a016-79366fe7cea8-5#1 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-703c-a5c0-a016-79366fe7cea8-5#2 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-703c-a5c0-a016-79366fe7cea8-6#1 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-703c-a5c0-a016-79366fe7cea8-6#2 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-592d-60c5-c0cd-4eab59bdbf35-1#1 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-592d-60c5-c0cd-4eab59bdbf35-2#1 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-592d-60c5-c0cd-4eab59bdbf35-2#2 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-592d-60c5-c0cd-4eab59bdbf35-2#3 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-592d-60c5-c0cd-4eab59bdbf35-3#1 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: st-592d-60c5-c0cd-4eab59bdbf35-3#3 vom Plan als organisatorisch gemeldet, beschreibt aber Systemverhalten; wird gebaut.
- Plan: Plan im 3. Versuch ohne Fehler.

### Kette

4 von 4 Aufrufen zwischen den Workflows passen (statisch: Aufruf-Baustein vorhanden, Felder laut Vertrag übergeben, Auslöser und Eingangsfelder des Ziels passen).

| von | nach | wann | Aufruf-Baustein | Felder | fehlen | Ziel passt | Status |
|---|---|---|---|---|---|---|---|
| 1/5 klausurvorbereitung | 2/5 datenabruf | nach Auslösung | Aufruf datenabruf | klausurtermin | – | ja | passt |
| 1/5 klausurvorbereitung | 5/5 protokollverarbeitung | nach Auslösung | Aufruf protokollverarbeitung | klausurtermin, notizen.text, notizen.format | – | ja | passt |
| 2/5 datenabruf | 3/5 textsynthese | nach Datenabruf | Aufruf textsynthese | klausurtermin, daten.espo.name, daten.espo.email, daten.grafana.metric, daten.nocodb.record | – | ja | passt |
| 3/5 textsynthese | 4/5 draftablage | nach Textsynthese | Aufruf draftablage | klausurtermin, draft | – | ja | passt |

### Kriterien

| Kriterium | Workflow | Umsetzung | Bausteine | Wie |
|---|---|---|---|---|
| st-703c-a5c0-a016-79366fe7cea8-1#1 | klausurvorbereitung | baustein | Zeitplan, Konfiguration, Offene Termine holen, Faellige Termine, Termin faellig?, Termin als erledigt markieren | Der Zeitplan prueft alle 15 Minuten die offenen Termine und loest beim Erreichen des konfigurierten Vorlaufs genau einmal aus. |
| st-703c-a5c0-a016-79366fe7cea8-1#2 | klausurvorbereitung | baustein | Konfiguration, Aufruf datenabruf, Ergebnis gesamt | Die Ausloesung erfolgt mit 48 Stunden Vorlauf vor dem Klausurbeginn und startet die Kette Datenabruf, Textsynthese und Draft-Ablage in Nextcloud; der Zeitstempelvergleich nach der Klausur bleibt eine manuelle Pruefung. |
| st-703c-a5c0-a016-79366fe7cea8-2#1 | datenabruf | baustein | EspoCRM abrufen, Grafana abrufen, NocoDB abrufen, Normalisieren, Protokoll Abruf | Alle drei Quellen werden abgerufen und das Ergebnis je Quelle in kp01gen_workflow_log protokolliert. |
| st-703c-a5c0-a016-79366fe7cea8-2#2 | datenabruf | baustein | Normalisieren, Quelle ausgefallen?, Fehlerbenachrichtigung Geschaeftsfuehrung, Uebergabe textsynthese | Bei nicht erreichbarer Quelle geht eine E-Mail an die Geschaeftsfuehrung und die Daten tragen einen Ausfallhinweis fuer den Draft. |
| st-703c-a5c0-a016-79366fe7cea8-2#3 | datenabruf | baustein | EspoCRM abrufen, Normalisieren | Aus EspoCRM werden nur Name und E-Mail eines Kontakts abgefragt und uebernommen. |
| st-703c-a5c0-a016-79366fe7cea8-3#1 | datenabruf | baustein | Normalisieren | Jedes Datenfeld beginnt mit Quellsystem und Abrufzeitpunkt, die so in den Draft gelangen. |
| st-703c-a5c0-a016-79366fe7cea8-4#1 | datenabruf | baustein | Normalisieren | Unstrukturierter oder fehlender KB-Input wird durch den Marker 'KB-Abschnitt: AUSSTEHEND' statt Platzhaltertext ersetzt. |
| st-703c-a5c0-a016-79366fe7cea8-7#1 | datenabruf | baustein | Normalisieren, Antwort bauen | Bei unvollstaendiger Datenbasis tragen alle Datenfelder den Vermerk 'LAGEBILD VORLAEUFIG'. |
| st-703c-a5c0-a016-79366fe7cea8-9#1 | datenabruf | baustein | Normalisieren, Uebergabe textsynthese, Antwort bauen, Protokoll Abruf | Name und E-Mail werden vor der Uebergabe durch PERSON_1/KONTAKT_1 ersetzt und nach der Textsynthese in draft_aufgeloest wieder eingesetzt. |
| st-703c-a5c0-a016-79366fe7cea8-5#1 | textsynthese | baustein | Prompt bauen, Ollama Synthese, Claude Fallback, Draft bauen | Der Prompt verlangt Lagebild mit allen Grafana-Metriken und Agenda-Entwurf mit strategischen Themen; fehlen Metriken im Text, haengt Draft bauen sie als Rohdaten an (Messverfahren offen). |
| st-703c-a5c0-a016-79366fe7cea8-5#2 | textsynthese | baustein | Ollama Synthese, Claude Fallback, Fehler melden, Benachrichtigung Geschaeftsfuehrung, Fehlerantwort | Scheitern Ollama und Claude, wird eine E-Mail an die Geschaeftsfuehrung gesendet und ohne Draft mit Status fehler_llm_nicht_erreichbar geantwortet. |
| st-703c-a5c0-a016-79366fe7cea8-8#1 | textsynthese | baustein | Draft bauen, Uebergabe draftablage, Aufruf draftablage | Der Draft beginnt mit dem KI-Hinweissatz, einem JSON-Metadatenkommentar und einem YAML-Kopf (ki_generiert: true) und wird so an die Draft-Ablage uebergeben. |
| st-703c-a5c0-a016-79366fe7cea8-6#1 | draftablage | baustein | Eingabe pruefen, Draft in Nextcloud ablegen, Geschaeftsfuehrung benachrichtigen | Der Draft wird per WebDAV in den konfigurierten Nextcloud-Ordner geschrieben und die Geschaeftsfuehrung per E-Mail zur Freigabe darauf hingewiesen. |
| st-703c-a5c0-a016-79366fe7cea8-6#2 | draftablage | baustein | Eingabe pruefen, Ergebnis abgelegt | Die Datei ist im Namen und Kopf als ENTWURF_NICHT_FREIGEGEBEN gekennzeichnet und die Rueckgabe setzt final=false; die eigentliche Freigabe trifft die Geschaeftsfuehrung in Nextcloud. |
| st-592d-60c5-c0cd-4eab59bdbf35-7#1 | draftablage | baustein | Eingabe pruefen, Benachrichtigung vorbereiten, Geschaeftsfuehrung benachrichtigen | Der Dokumentkopf beginnt mit dem KI-Hinweis und die Bereitstellungs-Mail weist ausdruecklich auf KI-Erzeugung hin. |
| st-592d-60c5-c0cd-4eab59bdbf35-1#1 | protokollverarbeitung | baustein | Format erkennen, Extraktion noetig, Ist Audio, Transkription Whisper, OCR PaddleOCR | Das Format aus notizen.format wird erkannt und Audio an Whisper, Bilder an PaddleOCR geleitet. |
| st-592d-60c5-c0cd-4eab59bdbf35-2#1 | protokollverarbeitung | baustein | KI Protokoll, Protokollentwurf bauen | Die KI liefert JSON mit Beschluessen, Diskussions- und Aktionspunkten, das einheitlich als Markdown formatiert wird. |
| st-592d-60c5-c0cd-4eab59bdbf35-2#2 | protokollverarbeitung | baustein | Text bereitstellen, Protokollentwurf bauen | Bei Audio/Bild steht 'aus Audio extrahiert' bzw. 'aus Bild extrahiert' im Kopf und als Kennzeichnung im Entwurf. |
| st-592d-60c5-c0cd-4eab59bdbf35-2#3 | protokollverarbeitung | baustein | Protokoll in Nextcloud ablegen, Zugriff beschraenken | Die Datei liegt im zugriffsbeschraenkten Ordner und wird nur lesend fuer die berechtigte Gruppe freigegeben. |
| st-592d-60c5-c0cd-4eab59bdbf35-3#1 | protokollverarbeitung | baustein | KI OKR, OKR aufbereiten, OKR ins Tooling eintragen | Die KI leitet Objectives mit Key Results ab, die mit status 'entwurf' ins OKR-Tooling geschrieben werden. |
| st-592d-60c5-c0cd-4eab59bdbf35-3#2 | protokollverarbeitung | baustein | OKR ins Tooling eintragen | Der Workflow legt die Eintraege direkt per API an, sodass keine manuelle Uebertragung noetig ist. |
| st-592d-60c5-c0cd-4eab59bdbf35-3#3 | protokollverarbeitung | baustein | OKR-Datei in Nextcloud ablegen | Scheitert der Aufruf des OKR-Tooling, wird das OKR-Objekt als JSON-Datei in Nextcloud abgelegt. |
| st-592d-60c5-c0cd-4eab59bdbf35-4#1 | protokollverarbeitung | baustein | Protokoll in Nextcloud ablegen, OKR ins Tooling eintragen, Ergebnis zusammenfassen | Direkt nach dem Aufruf werden Protokoll abgelegt und OKR eingetragen; der Zeitpunkt haengt vom Ausloeser der Klausurvorbereitung ab. |
| st-592d-60c5-c0cd-4eab59bdbf35-5#1 | protokollverarbeitung | baustein | Transkription Whisper, Protokollentwurf bauen | Transkript wird zu Beschluessen verarbeitet und der Entwurf mit 'aus Audio extrahiert' markiert; inhaltliche Stichprobe bleibt bei der Geschaeftsfuehrung. |
| st-592d-60c5-c0cd-4eab59bdbf35-6#1 | protokollverarbeitung | baustein | Protokollentwurf bauen, OKR aufbereiten | Der Entwurf beginnt mit dem KI-Hinweis und einem Kopf 'ki_erzeugt: true'; OKR-Objekte tragen metadaten.ki_erzeugt=true. |
| st-592d-60c5-c0cd-4eab59bdbf35-1#2 | – | organisatorisch | – | offen: kein Messverfahren im Konzept |
| st-592d-60c5-c0cd-4eab59bdbf35-4#2 | – | organisatorisch | – | offen: kein Messverfahren im Konzept |

### Erkannte Fähigkeiten und Hinweise

**Klausurvorbereitung**: –

**Datenabruf und Normalisierung**: –
- Hinweis: Schnittstelle: Die Endbausteine nennen die Ausgabefelder daten nicht ausdruecklich.

**Textsynthese Lagebild und Agenda**: –

**Draft-Ablage und Freigabe**: –

**Protokollverarbeitung und OKR**: –

27 Testfälle beschrieben (Datei `kp-01-testfaelle.json`), noch nicht ausgeführt.

### Gelesene Lieferung

Ticket-Set, Blueprint, Compliance-Audit.

| Pflicht | an | Story | im Workflow zugeordnet |
|---|---|---|---|
| p1 [AI-Act Art. 4] | organisation | – | Anleitung |
| p2 [AI-Act Art. 50 Absatz 1] | bc4 | st-592d-60c5-c0cd-4eab59bdbf35-7 | ja (statisch) |
| p3 [AI-Act Art. 50 Absatz 2] | bc4 | st-703c-a5c0-a016-79366fe7cea8-8, st-592d-60c5-c0cd-4eab59bdbf35-6 | ja (statisch) |
| p4 [DSGVO Art. 25] | bc4 | st-703c-a5c0-a016-79366fe7cea8-9 | ja (statisch) |
| p5 [DSGVO Art. 32] | plattform | – | Anleitung |
| p6 [DSGVO Art. 28] | organisation | – | Anleitung |
| p7 [DSGVO Art. 5 Absatz 1 Buchstabe c] | bc4 | st-703c-a5c0-a016-79366fe7cea8-2 | ja (statisch) |
| p8 [DSGVO Art. 13] | organisation | – | Anleitung |

Plattform-Standards: Verschlüsselung der Daten während der Übertragung und Speicherung in Nextcloud Hub, Zugriffsbeschränkungen auf Nextcloud Hub für Klausur-Dokumente und OKR-Einträge, Zentrales Audit-Log für alle Workflow-Schritte in NocoDB.

### Annahmen

Projektannahmen (Formular):
- Tabellenpräfix: kp01gen

Vom Generator getroffen:
- NocoDB wird als zentrales Audit-Log verwendet.
- Nextcloud Hub wird für die Ablage von Drafts und Protokollen genutzt.
- Der Zugriff auf Nextcloud Hub ist beschränkt auf berechtigte Personen.
- klausurvorbereitung: Klausurtermine liegen in der n8n Data Table kp01gen_klausurtermine (Praefix laut Projektannahme); offene Termine haben status offen.
- klausurvorbereitung: Der Vorlauf betraegt standardmaessig 48 Stunden, die Pruefung erfolgt alle 15 Minuten.
- klausurvorbereitung: Die Notizen werden aus den Spalten notizen_text und notizen_format gelesen, ohne Eintrag als leerer Text im Format text.
- klausurvorbereitung: Die Statuswerte nichts_faellig und erledigt sind zusaetzlich festgelegt.
- datenabruf: Quellen- und Abrufvermerke sowie Vorlaeufig- und KB-Marker werden in die Textfelder von daten eingebettet, da daten nur die vier Vertragsfelder hat.
- datenabruf: Aus EspoCRM wird nur der erste Kontakt der Contact-Liste (Felder name, emailAddress) uebernommen.
- datenabruf: Die Grafana-Abfrage-URL liefert JSON, das als Text in grafana.metric uebernommen wird.
- datenabruf: KB-Input gilt als strukturiert, wenn die NocoDB-Liste nicht leer ist und jeder Datensatz mindestens ein gefuelltes Feld hat.
- datenabruf: Zusaetzliche Statuswerte: erfolgreich, teilweise, technischer_fehler.
- datenabruf: Die aufgeloesten Klarnamen stehen im Zusatzfeld draft_aufgeloest, damit das Feld draft des Ziels unveraendert bleibt.
- datenabruf: Dieser Workflow schreibt selbst keinen Entwurfstext; die KI-Kennzeichnung erfolgt in der Textsynthese.
- textsynthese: Ollama wird ueber /api/generate mit stream=false angesprochen; die Antwort steht in response.
- textsynthese: Claude dient nur als Fallback, wenn Ollama fehlschlaegt oder leer antwortet; der Prompt wird dafuer in 'Prompt fuer Fallback' als Feld prompt bereitgestellt.
- textsynthese: Name und E-Mail aus EspoCRM gehen nur pseudonymisiert an das LLM.
- textsynthese: Zusaetzliche Statuswerte fehler_llm_nicht_erreichbar und fehler_ablage.
- textsynthese: Die maschinenlesbare Kennzeichnung steht im Draft-Text als YAML-Kopf und JSON-Kommentar; das Setzen von Datei-Metadaten in Nextcloud uebernimmt die Draft-Ablage.
- draftablage: Die Ablage erfolgt per WebDAV-PUT unter remote.php/dav/files/<benutzer>/<ordner>.
- draftablage: Die Freigabe selbst erfolgt manuell in Nextcloud durch Umbenennen oder Verschieben; der Workflow wartet nicht darauf.
- draftablage: Zusaetzliche Statuswerte: abgelegt_wartet_auf_freigabe, abgelegt_benachrichtigung_fehlgeschlagen, eingabefehler, technischer_fehler.
- draftablage: Der KI-Hinweis wird bei der Bereitstellung einmalig per E-Mail und dauerhaft im Dokumentkopf gegeben, nicht bei jedem einzelnen Dateizugriff.
- protokollverarbeitung: Bei Audio/Bild enthaelt notizen.text die URL der Datei; Whisper und PaddleOCR antworten mit Feld text.
- protokollverarbeitung: Unterstuetzte Formatangaben: text/txt/md/markdown, audio/mp3/wav/m4a/ogg, bild/image/png/jpg.
- protokollverarbeitung: Statuswerte: erfolgreich, teilweise (OKR nur als Datei abgelegt), fehler.
- protokollverarbeitung: Statt Ollama wird das Anthropic-Modell claude-sonnet-5-5 genutzt, da kein Ollama-Endpunkt angegeben ist.
- protokollverarbeitung: Das OKR-Tooling nimmt das OKR-Objekt per POST als JSON an.
- protokollverarbeitung: Die Zugriffsbeschraenkung erfolgt ueber eine Nextcloud-Gruppenfreigabe mit Leserecht im eingeschraenkten Ordner.

### Vergleich mit dem Soll

Macht der Generator bewusst nicht selbst. Dafür `kp-01-alle-workflows.json` in den Workflow „Vergleich mit Soll“ einfügen.