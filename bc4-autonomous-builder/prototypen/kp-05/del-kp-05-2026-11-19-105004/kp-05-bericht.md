> **Ergebnis von BC4 (28.11.2026), vor dem Lesen:**
>
> **Trockenlauf (ausgeführt):** 25 der 27 Testfälle wurden mit Attrappen ausgeführt, **25 bestanden**. Einzelergebnisse in `trockenlauf.json`.
> - Nicht ausführbar (2): Testfall 10 (das Kriterium ist im Fragen-Workflow als „offen“ markiert und im Indexierungs-Workflow in Testfall 3 ausgeführt) und Testfall 23 (Claude-Fallback, Entscheidung eines Menschen).
> - Im Trockenlauf sind Google Drive, OpenAI-Embeddings, Supabase und das Sprachmodell durch Attrappen ersetzt; Suchtreffer und Modellantwort sind je Testfall fest vorgegeben. Geprüft ist also der **Ablauf** der Workflows, nicht die Güte von Suche und Antwort. Die SQL-Funktionen des Datenvertrags liefen nicht in einer echten Datenbank.
> - Befunde, die keinen Testfall kippen: Fällt die Suche aus, entstehen zwei Protokolleinträge statt einem (Testfall 18). Der Inhalt ausgeschlossener Dokumente wird unnötig aus Drive geladen (Testfall 3).
>
> **Statische Prüfung:** 26 von 27 bestanden, siehe `pruefung.json`. Nicht bestanden: Testfall 23 (Claude-Fallback, nicht als Baustein umgesetzt).
>
> **Zweiter Bau:** Ein erster Bau derselben Lieferung (Ausführung 1090) bestand die statische Prüfung, der Fragen-Workflow fiel im Trockenlauf aber in allen 16 Testfällen durch (Tabelle `kp05gen_anfragen` fehlte im Datenvertrag; in einem Ausdruck stand `}}` mittendrin). Dieser Bau (Ausführung 1096) entstand mit drei zusätzlichen Projektannahmen, siehe Abschnitt „Annahmen“. Der erste Bau wurde nicht abgegeben.
>
> **Zum Bericht darunter:** Er kommt unverändert aus dem Generator v4.9.4. „Kriterien bestanden 0/…“ und „11 von 11 Stories offen“ in der ersten Tabelle bedeuten nur, dass der Generator selbst nichts ausführt. Unter „Annahmen“ stehen zwei Zeilen „[object Object]“; das ist ein Anzeigefehler des Generators.

## BC4: Abgleich mit dem Ticket-Set del-kp-05-2026-11-19-105004

Projekt kp-05: 1 Epics, 11 Stories, 24 Akzeptanzkriterien.
Ticket-Set UNGÜLTIG (1): schema_version "3.7" ist weder 3.4 noch 3.5.
Workflow: 48 Bausteine geprüft.

| # | Story | Titel | Bausteine | Kriterien bestanden | Status |
|---|---|---|---|---|---|
| 1 | st-35ec-f2fb-68d5-6d6dddfa6fa7-1 | Indizierungspipeline für Drive-Dokumente aufbauen | 14 | 0/4 | gebaut, ungetestet |
| 2 | st-35ec-f2fb-68d5-6d6dddfa6fa7-2 | Zugriffsrechtespiegelung zwischen Drive und RAG-Schicht implementieren | 6 | 0/2 | gebaut, ungetestet |
| 3 | st-35ec-f2fb-68d5-6d6dddfa6fa7-3 | Semantische Suche und Antwortgenerierung mit LLM umsetzen | 19 | 0/8 | gebaut, ungetestet |
| 4 | st-35ec-f2fb-68d5-6d6dddfa6fa7-4 | Quellenverweise und Metadaten korrekt ausgeben | 1 | 0/2 | gebaut, ungetestet |
| 5 | st-35ec-f2fb-68d5-6d6dddfa6fa7-5 | Fallback auf Anthropic Claude API bei lokaler Modell-Limitierung | 1 | 0/1 | gebaut, ungetestet |
| 6 | st-35ec-f2fb-68d5-6d6dddfa6fa7-6 | Indizierungsaktualisierung bei Dokumentenänderungen sicherstellen | 6 | 0/2 | gebaut, ungetestet |
| 7 | st-35ec-f2fb-68d5-6d6dddfa6fa7-7 | Steuerung der indizierten Ordner durch Wissensverantwortliche ermöglichen | 6 | 0/1 | gebaut, ungetestet |
| 8 | st-35ec-f2fb-68d5-6d6dddfa6fa7-8 | Quellenangaben in Antwortvorschlag integrieren | 1 | 0/1 | gebaut, ungetestet |
| 9 | st-35ec-f2fb-68d5-6d6dddfa6fa7-9 | Transparenzhinweis für KI-generierte Antworten integrieren | 1 | 0/1 | gebaut, ungetestet |
| 10 | st-35ec-f2fb-68d5-6d6dddfa6fa7-10 | Maschinenlesbare Kennzeichnung für KI-generierte Texte implementieren | 1 | 0/1 | gebaut, ungetestet |
| 11 | st-35ec-f2fb-68d5-6d6dddfa6fa7-11 | Pseudonymisierung der E-Mail-Adressen vor Modellaufruf sicherstellen | 2 | 0/1 | gebaut, ungetestet |

**Ergebnis: nicht vollständig** - 11 von 11 Stories offen.

Die Tabelle oben zählt nur, ob eine Story-ID in einer Baustein-Notiz steht. Was umgesetzt ist, zeigt die Kriterientabelle; ob die Workflows zusammenpassen, die Kette; ob es läuft, erst ein Testlauf.

Quelle: `contracts/bc3-to-bc4/kp-05/del-kp-05-2026-11-19-105004/ticket_set.json` auf `main` (Datei 48539c4). Generator v4.9.4.

### Workflows

| Nr | Workflow | Rolle | Kriterien | Versuche | statische Prüfung | offene Fehler |
|---|---|---|---|---|---|---|
| 1/2 | Dokumentenindizierung | rag_indexierung | 9 | 3 | bestanden |  |
| 2/2 | Fragebeantwortung | rag_fragen | 18 | 2 | bestanden |  |

Dazu der Fehler-Workflow „kp-05 · Fehlerprotokoll“ (vom Generator, ohne Kriterium): Error Trigger → Data Table `bc4_fehlerprotokoll`.

2 von 2 Workflows bestehen die statische Prüfung (Form, Bausteinliste, Parameterformat, Platzhalter, Pflichtfähigkeiten der Rolle, Zusatzpflichten aus dem Ticket, Kriterien-Zuordnung, Schnittstelle). **Ausgeführt wurde nichts.**
- Plan: 2 Planversuche.
- Plan: Story st-35ec-f2fb-68d5-6d6dddfa6fa7-2 (fragen) haengt von st-35ec-f2fb-68d5-6d6dddfa6fa7-1 (indexierung) ab; die Workflows sind nur ueber Daten gekoppelt (eigene Ausloeser).
- Plan: Story st-35ec-f2fb-68d5-6d6dddfa6fa7-3 (fragen) haengt von st-35ec-f2fb-68d5-6d6dddfa6fa7-1 (indexierung) ab; die Workflows sind nur ueber Daten gekoppelt (eigene Ausloeser).
- Plan: Plan im 2. Versuch ohne Fehler.
- Plan: st-35ec-f2fb-68d5-6d6dddfa6fa7-1#3 (Zugriffsrechte) per Code auch "fragen" zugeordnet.
- Plan: st-35ec-f2fb-68d5-6d6dddfa6fa7-2#1 (Zugriffsrechte) per Code auch "indexierung" zugeordnet.
- Plan: st-35ec-f2fb-68d5-6d6dddfa6fa7-2#2 (Zugriffsrechte) per Code auch "indexierung" zugeordnet.

### Kette

Kein Aufruf zwischen den Workflows geplant; sie sind nur über Daten gekoppelt (eigene Auslöser).

### Kriterien

| Kriterium | Workflow | Umsetzung | Bausteine | Wie |
|---|---|---|---|---|
| st-35ec-f2fb-68d5-6d6dddfa6fa7-1#1 | indexierung | baustein | Dateien der Quelle auflisten, Inhalt laden, Text in Abschnitte zerlegen, Embeddings berechnen, Dokument im Index ersetzen | Textdokumente aus Google Drive werden geladen, zerlegt und mit Name, Pfad, Aenderungsdatum gespeichert; OCR entfaellt laut Projektannahmen. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-1#2 | indexierung | baustein | Indexstand vergleichen, Dokument im Index ersetzen, Laufprotokoll bauen, Protokoll schreiben | Neue Dokumente werden indexiert, das Protokoll haelt Zeitstempel und Anzahl fest; die Kontrollanfrage ist ein manueller Test. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-1#3 | indexierung | baustein | Berechtigungen auswerten, Chunks vorhanden? | Nicht spiegelbare Freigaben (Gruppen, fehlende Angaben) fuehren zu ausgeschlossen_rechte ohne Indexierung. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-1#4 | indexierung | baustein | Text in Abschnitte zerlegen, Chunks vorhanden? | Dokumente ohne Textebene werden als leer markiert und nicht indexiert. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-2#1 | indexierung | baustein | Berechtigungen auswerten, Dokument-Anfrage bauen | berechtigt wird je Dokument aus den Drive-Berechtigungen mitgespeichert; die Filterung erfolgt in kp05gen_suche. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-2#2 | indexierung | baustein | Berechtigungen auswerten, Dokument-Anfrage bauen | Das berechtigt-Mapping im Index verhindert die Nennung in der Suche. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-6#1 | indexierung | baustein | Indexstand vergleichen, Dokument im Index ersetzen | Geaenderter Stand (md5Checksum bzw. modifiedTime) loest kp05gen_ersetze_dokument aus. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-6#2 | indexierung | baustein | Indexstand vergleichen | Unveraenderte Dokumente werden uebersprungen. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-7#1 | indexierung | baustein | Konfiguration, Ordner aufteilen, Dokument entfernen | Nur konfigurierte Ordner werden gelesen, Dokumente anderer Ordner werden aus dem Index entfernt. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-1#3 | fragen | offen | – | Ausschluss geschieht in der Indizierung, nicht in diesem Workflow. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-2#1 | fragen | baustein | Suche vorbereiten, Suche im Vektorspeicher | Suche mit nutzer, nur berechtigte Dokumente. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-2#2 | fragen | baustein | Suche im Vektorspeicher, Antwort pruefen | Nur Quellen aus berechtigten Treffern erlaubt. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-3#1 | fragen | baustein | Antwort pruefen, Protokoll Antwort | Nur zitierte IDs unter den Treffern werden Quellen und protokolliert. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-3#2 | fragen | baustein | Prompt bauen, Antwort pruefen | Widersprueche mit allen Quellen genannt und gekennzeichnet. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-3#3 | fragen | baustein | Treffer vorhanden, Keine Belege melden | Ohne Treffer Hinweis ohne KI. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-3#4 | fragen | baustein | Antwort pruefen | Offene Teile genannt, TEILANTWORT markiert. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-3#5 | fragen | baustein | Eingabe pruefen, Eingabe gueltig, Eingabefehler melden | Leer oder zu lang wird mit Hinweis zurueckgewiesen. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-3#6 | fragen | baustein | Technischer Fehler, Protokoll Fehler | Fehlerausgaenge melden technischer_fehler. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-3#7 | fragen | baustein | Antwort pruefen, Ausgabe Antwort | Ein Status aus fester Liste je Zweig. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-3#8 | fragen | baustein | Keine Belege melden, Antwort pruefen | Hinweis auf fehlende gesicherte Belege. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-4#1 | fragen | baustein | Antwort pruefen | Quelle mit Dokument, Pfad, Abschnitt, Stand. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-4#2 | fragen | baustein | Antwort pruefen | Zitate gegen Chunk-Inhalt geprueft, sonst entfernt. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-5#1 | fragen | einrichtung | Claude Modell | AVV und dokumentierter Mehrwert sind Menschen-Entscheidungen. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-8#1 | fragen | baustein | Antwort pruefen | Quellenliste am Antwortende. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-9#1 | fragen | baustein | Konfiguration, Antwort pruefen | Antwort beginnt mit dem KI-Hinweis. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-10#1 | fragen | baustein | Ausgabe Antwort | Ausgabe mit data-ai-generated true. |
| st-35ec-f2fb-68d5-6d6dddfa6fa7-11#1 | fragen | baustein | Eingabe pruefen, Prompt bauen, Antwort pruefen | E-Mail durch PERSON_-Kennung ersetzt, danach aufgeloest. |

### Erkannte Fähigkeiten und Hinweise

**Dokumentenindizierung**: laden (Dateien der Quelle auflisten, Berechtigungen holen, Inhalt laden); zerlegen (Text in Abschnitte zerlegen, Dokument-Anfrage bauen, Laufprotokoll bauen); einbetten (Embeddings berechnen); speichern (Dokument im Index ersetzen, Protokoll schreiben)

**Fragebeantwortung**: einbetten (Frage einbetten); suchen (Suche im Vektorspeicher); ki (KI Antwort); quellen (Antwort pruefen); protokoll (Protokoll Antwort, Protokoll Fehler)

27 Testfälle beschrieben (Datei `kp-05-testfaelle.json`), noch nicht ausgeführt.

### Gelesene Lieferung

Ticket-Set, Blueprint, Compliance-Audit.

| Pflicht | an | Story | im Workflow zugeordnet |
|---|---|---|---|
| p1 [AI-Act Art. 50 Absatz 1] | bc4 | st-35ec-f2fb-68d5-6d6dddfa6fa7-9 | ja (statisch) |
| p2 [AI-Act Art. 50 Absatz 2] | bc4 | st-35ec-f2fb-68d5-6d6dddfa6fa7-10 | ja (statisch) |
| p3 [AI-Act Art. 4] | organisation | – | Anleitung |
| p4 [DSGVO Art. 25] | bc4 | st-35ec-f2fb-68d5-6d6dddfa6fa7-11 | ja (statisch) |
| p5 [DSGVO Art. 32] | plattform | – | Anleitung |
| p6 [DSGVO Art. 28] | organisation | – | Anleitung |

Plattform-Standards: Zentrale Pseudonymisierungs-Komponente für Kontaktdaten (E-Mail-Adressen) vor Modellaufrufen, Verschlüsselung der Daten während der Verarbeitung und Speicherung, Zugriffskontrollen für die Indizierungspipeline und Antwortgenerierung, Audit-Log für alle Modellaufrufe und Datenzugriffe.

### Annahmen

Projektannahmen (Formular):
- Tabellenpräfix: kp05gen
- OCR ist im Prototyp nicht vorgesehen; nur Dokumente mit Textebene werden indexiert.
- Pseudonymisiert werden ausschließlich E-Mail-Adressen, so wie es das Ticket verlangt. Telefonnummern und Datumsangaben werden im Prototyp nicht maskiert.
- Alle Workflows schreiben ausschließlich in Tabellen, die der Datenvertrag anlegt. Anfragen werden nur in kp05gen_protokoll protokolliert; keine weitere Tabelle und kein Postgres-Baustein dafür.
- JSON-Körper für HTTP-Bausteine werden in einem Code-Baustein davor als Feld body gebaut; der HTTP-Baustein übergibt nur JSON.stringify($json.body). Innerhalb eines Ausdrucks dürfen zwei schließende geschweifte Klammern nie direkt hintereinander stehen, außer am Ende des Ausdrucks.
- Indexierung und Fragebeantwortung nutzen für Embeddings denselben Dienst und dasselbe Modell.

Vom Generator getroffen:
- Die Indizierung erfolgt periodisch und berücksichtigt nur Dokumente mit Textebene.
- Die Fragebeantwortung erfolgt über einen Chat-Eingang und pseudonymisiert E-Mail-Adressen vor der Verarbeitung.
- indexierung: Quelle ist Google Drive (laut Ticket), gelesen per HTTP mit Google-Drive-Zugang; Nextcloud wird nicht verwendet.
- indexierung: Embeddings via OpenAI text-embedding-3-small (1536 Dimensionen).
- indexierung: Nur Textdateien und Google-Dokumente werden indexiert; OCR entfaellt.
- indexierung: Gruppen- oder Freigaben ohne E-Mail gelten als nicht spiegelbar; 'anyone' und 'domain' werden als '*' gespeichert.
- indexierung: Als Pfad wird der Dateiname gespeichert, da die Drive-Liste keinen Ordnerpfad liefert.
- fragen: [object Object]
- fragen: [object Object]

### Vergleich mit dem Soll

Macht der Generator bewusst nicht selbst. Dafür `kp-05-alle-workflows.json` in den Workflow „Vergleich mit Soll“ einfügen.