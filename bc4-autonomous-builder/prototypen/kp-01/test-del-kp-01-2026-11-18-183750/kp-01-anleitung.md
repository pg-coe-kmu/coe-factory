# Einrichtung: kp-01

Erzeugt vom Generator v4.9.4 am 2026-11-23. Nur Schritte, die kein Workflow selbst kann. Jeder Workflow trägt oben links eine Notiz mit denselben Angaben.

1. Alle Workflow-Dateien in n8n importieren (Workflows → Import from File). Die Nummer im Namen („kp-01 · 1/5 …“) zeigt die Reihenfolge.
2. Fehler-Workflow einrichten: In n8n unter Data Tables die Tabelle `bc4_fehlerprotokoll` anlegen (einmal für alle Projekte; Spalten `zeit`, `projekt`, `workflow`, `workflow_id`, `ausfuehrung_id`, `ausfuehrung_url`, `baustein`, `fehler`, `modus`, alle Text). Dann „kp-01 · Fehlerprotokoll“ importieren und speichern (veröffentlichen nur, wenn n8n es verlangt). In jedem Workflow unten unter Settings → Error Workflow „kp-01 · Fehlerprotokoll“ wählen.
3. Zuerst die aufgerufenen Workflows speichern und veröffentlichen, dann in den aufrufenden Workflows die Aufruf-Bausteine auf sie stellen (siehe je Workflow).

## kp-01 · 1/5 Klausurvorbereitung

1. Im Baustein „Aufruf datenabruf“ bei Workflow „From list“ wählen und „kp-01 · 2/5 Datenabruf und Normalisierung“ auswählen.
2. Im Baustein „Aufruf protokollverarbeitung“ bei Workflow „From list“ wählen und „kp-01 · 5/5 Protokollverarbeitung und OKR“ auswählen.
3. Data Table kp01gen_klausurtermine mit den Spalten klausurtermin, status, notizen_text, notizen_format und ausgeloest_am anlegen und Termine mit status offen eintragen. (Baustein: Offene Termine holen)
4. vorlauf_stunden bei Bedarf anpassen. (Baustein: Konfiguration)
5. Settings → Error Workflow: „kp-01 · Fehlerprotokoll“ wählen.
6. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

## kp-01 · 2/5 Datenabruf und Normalisierung

1. Zugang für **HTTP (httpHeaderAuth)** anlegen und in diesen Bausteinen auswählen: EspoCRM abrufen, Grafana abrufen, NocoDB abrufen, Protokoll Abruf, Protokoll Ende.
2. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Fehlerbenachrichtigung Geschaeftsfuehrung.
3. Im Baustein „Konfiguration“ eintragen: `EINTRAGEN_ESPOCRM_URL`, `EINTRAGEN_GRAFANA_ABFRAGE_URL`, `EINTRAGEN_NOCODB_URL`, `EINTRAGEN_NOCODB_TABELLE_KB`, `EINTRAGEN_NOCODB_TABELLE_KP01GEN_WORKFLOW_LOG`, `EINTRAGEN_ABSENDER`, `EINTRAGEN_EMPFAENGER_GESCHAEFTSFUEHRUNG`.
4. Im Baustein „Aufruf textsynthese“ bei Workflow „From list“ wählen und „kp-01 · 3/5 Textsynthese Lagebild und Agenda“ auswählen.
5. EspoCRM-URL, Grafana-Abfrage-URL, NocoDB-URL und Tabellen-IDs (KB und kp01gen_workflow_log) eintragen. (Baustein: Konfiguration)
6. Settings → Error Workflow: „kp-01 · Fehlerprotokoll“ wählen.
7. Speichern und veröffentlichen (Publish). Lauscht nicht selbst, wird von „kp-01 · 1/5 Klausurvorbereitung“ gestartet.

## kp-01 · 3/5 Textsynthese Lagebild und Agenda

1. Zugang für **lmChatAnthropic** anlegen und in diesen Bausteinen auswählen: Claude Modell.
2. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Benachrichtigung Geschaeftsfuehrung.
3. Im Baustein „Aufruf draftablage“ bei Workflow „From list“ wählen und „kp-01 · 4/5 Draft-Ablage und Freigabe“ auswählen.
4. EINTRAGEN_OLLAMA_URL (z. B. http://ollama:11434) und EINTRAGEN_OLLAMA_MODELL (z. B. mistral) setzen. (Baustein: Konfiguration)
5. EINTRAGEN_ABSENDER und EINTRAGEN_EMPFAENGER_GESCHAEFTSFUEHRUNG setzen. (Baustein: Konfiguration)
6. Settings → Error Workflow: „kp-01 · Fehlerprotokoll“ wählen.
7. Speichern und veröffentlichen (Publish). Lauscht nicht selbst, wird von „kp-01 · 2/5 Datenabruf und Normalisierung“ gestartet.

## kp-01 · 4/5 Draft-Ablage und Freigabe

1. Zugang für **HTTP (httpBasicAuth)** anlegen und in diesen Bausteinen auswählen: Draft in Nextcloud ablegen.
2. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Geschaeftsfuehrung benachrichtigen.
3. EINTRAGEN_NEXTCLOUD_URL, EINTRAGEN_NEXTCLOUD_BENUTZER und EINTRAGEN_NEXTCLOUD_ORDNER setzen; der Ordner muss existieren und nur fuer die Geschaeftsfuehrung freigegeben sein. (Baustein: Konfiguration)
4. EINTRAGEN_ABSENDER und EINTRAGEN_EMPFAENGER_GESCHAEFTSFUEHRUNG setzen und SMTP-Zugang auswaehlen. (Baustein: Geschaeftsfuehrung benachrichtigen)
5. Freigabeverfahren festlegen: Die Geschaeftsfuehrung benennt die Datei nach Pruefung in _FREIGEGEBEN um oder verschiebt sie in einen Final-Ordner.
6. Settings → Error Workflow: „kp-01 · Fehlerprotokoll“ wählen.
7. Speichern und veröffentlichen (Publish). Lauscht nicht selbst, wird von „kp-01 · 3/5 Textsynthese Lagebild und Agenda“ gestartet.

## kp-01 · 5/5 Protokollverarbeitung und OKR

1. Zugang für **lmChatAnthropic** anlegen und in diesen Bausteinen auswählen: Modell Protokoll, Modell OKR.
2. Zugang für **HTTP (httpBasicAuth)** anlegen und in diesen Bausteinen auswählen: Protokoll in Nextcloud ablegen, Zugriff beschraenken, OKR-Datei in Nextcloud ablegen.
3. Zugang für **HTTP (httpHeaderAuth)** anlegen und in diesen Bausteinen auswählen: OKR ins Tooling eintragen, Log schreiben.
4. EINTRAGEN_NEXTCLOUD_URL, EINTRAGEN_NEXTCLOUD_BENUTZER, EINTRAGEN_NEXTCLOUD_ORDNER und EINTRAGEN_NEXTCLOUD_GRUPPE setzen; Ordner nur fuer die Geschaeftsfuehrung zugaenglich anlegen. (Baustein: Konfiguration)
5. EINTRAGEN_OKR_TOOLING_URL, EINTRAGEN_WHISPER_URL und EINTRAGEN_PADDLEOCR_URL setzen. (Baustein: Konfiguration)
6. EINTRAGEN_NOCODB_URL und EINTRAGEN_NOCODB_TABELLE_KP01GEN_WORKFLOW_LOG setzen. (Baustein: Konfiguration)
7. Settings → Error Workflow: „kp-01 · Fehlerprotokoll“ wählen.
8. Speichern und veröffentlichen (Publish). Lauscht nicht selbst, wird von „kp-01 · 1/5 Klausurvorbereitung“ gestartet.

## Pflichten der Organisation

1. [AI-Act Art. 4] Die Personen, die das KI-System nutzen (Geschäftsführung), müssen über ausreichende KI-Kompetenz verfügen, um die Funktionsweise, Grenzen und Risiken des Systems zu verstehen. Wo: Freigabeprozess des Drafts in Nextcloud Hub (ep-7fab-6)
2. [DSGVO Art. 32] Die Sicherheit der Verarbeitung muss gewährleistet sein, insbesondere durch Verschlüsselung der Daten während der Übertragung und Speicherung sowie durch Zugriffsbeschränkungen auf Nextcloud Hub. Wo: Ablage des Drafts in Nextcloud Hub (ep-7fab-6), Protokollentwurf und OKR-Vorschläge ablegen (ep-ef702fb3-4)
3. [DSGVO Art. 28] Bei Nutzung eines externen LLM-Anbieters (z. B. Claude API) muss ein Auftragsverarbeitungsvertrag (AV-Vertrag) abgeschlossen werden. Wo: Textsynthese durch LLM (ep-7fab-5, ep-ef702fb3-2, ep-ef702fb3-3)
4. [DSGVO Art. 13] Die Geschäftsführung muss über die Verarbeitung ihrer Daten durch das KI-System informiert werden, einschließlich Zweck, Rechtsgrundlage und Speicherdauer. Wo: Freigabeprozess des Drafts in Nextcloud Hub (ep-7fab-6)
5. Kriterium st-592d-60c5-c0cd-4eab59bdbf35-1#2: offen: kein Messverfahren im Konzept
6. Kriterium st-592d-60c5-c0cd-4eab59bdbf35-4#2: offen: kein Messverfahren im Konzept
7. Menschlicher Entscheidungspunkt: Ablage des Drafts in Nextcloud Hub und Freigabeprozess (st-703c-a5c0-a016-79366fe7cea8-6). Festlegen, wer entscheidet.
8. Menschlicher Entscheidungspunkt: OKR-Kaskade aus Protokoll ableiten und ins OKR-Tooling eintragen (st-592d-60c5-c0cd-4eab59bdbf35-3). Festlegen, wer entscheidet.
9. Menschlicher Entscheidungspunkt: Protokollentwurf und OKR-Vorschläge für Freigabe bereitstellen (st-592d-60c5-c0cd-4eab59bdbf35-4). Festlegen, wer entscheidet.