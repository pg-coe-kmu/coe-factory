# Einrichtung: kp-06

Erzeugt vom Generator v4.9.4 am 2026-11-26. Nur Schritte, die kein Workflow selbst kann. Jeder Workflow trägt oben links eine Notiz mit denselben Angaben.

1. Alle Workflow-Dateien in n8n importieren (Workflows → Import from File). Die Nummer im Namen („kp-06 · 1/4 …“) zeigt die Reihenfolge.
2. Fehler-Workflow einrichten: In n8n unter Data Tables die Tabelle `bc4_fehlerprotokoll` anlegen (einmal für alle Projekte; Spalten `zeit`, `projekt`, `workflow`, `workflow_id`, `ausfuehrung_id`, `ausfuehrung_url`, `baustein`, `fehler`, `modus`, alle Text). Dann „kp-06 · Fehlerprotokoll“ importieren und speichern (veröffentlichen nur, wenn n8n es verlangt). In jedem Workflow unten unter Settings → Error Workflow „kp-06 · Fehlerprotokoll“ wählen.
3. Zuerst die aufgerufenen Workflows speichern und veröffentlichen, dann in den aufrufenden Workflows die Aufruf-Bausteine auf sie stellen (siehe je Workflow).

## kp-06 · 1/4 Extraktion von Reisedaten aus E-Mails (ENTWURF, Prüfung nicht bestanden)

1. Zugang für **emailReadImap** anlegen und in diesen Bausteinen auswählen: E-Mail Eingang.
2. Zugang für **HTTP (httpHeaderAuth)** anlegen und in diesen Bausteinen auswählen: Erfassungsbogen schreiben.
3. Zugang für **postgres** anlegen und in diesen Bausteinen auswählen: Vorgangsprotokoll schreiben.
4. Im Baustein „Aufruf pflichtfeldpruefung“ bei Workflow „From list“ wählen und „kp-06 · 2/4 Pflichtfeldprüfung und Rückfrage-Entwurf“ auswählen.
5. EINTRAGEN_OLLAMA_URL, EINTRAGEN_OLLAMA_MODELL, EINTRAGEN_NOCODB_URL und EINTRAGEN_NOCODB_TABELLE_ID setzen. (Baustein: Konfiguration)
6. Im NocoDB-Erfassungsbogen die Spalte ki_hinweis anlegen und eine Farbmarkierung fuer unsichere_felder bzw. [UNSICHER] einrichten. (Baustein: Erfassungsbogen schreiben)
7. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
8. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

## kp-06 · 2/4 Pflichtfeldprüfung und Rückfrage-Entwurf

1. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Sachbearbeitung zur Freigabe informieren.
2. Zugang für **postgres** anlegen und in diesen Bausteinen auswählen: Protokoll schreiben.
3. Absenderadresse für EINTRAGEN_ABSENDER eintragen. (Baustein: Konfiguration)
4. E-Mail-Adresse der Sachbearbeitung für EINTRAGEN_SACHBEARBEITUNG_EMAIL eintragen. (Baustein: Konfiguration)
5. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
6. Speichern und veröffentlichen (Publish). Lauscht nicht selbst, wird von „kp-06 · 1/4 Extraktion von Reisedaten aus E-Mails“ gestartet.

## kp-06 · 3/4 Automatisierte Reservierung und Buchungsmanagement

1. Zugang für **HTTP (httpHeaderAuth)** anlegen und in diesen Bausteinen auswählen: Vorgangsliste schreiben.
2. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Sachbearbeitung benachrichtigen.
3. Im Baustein „Aufruf benachrichtigungsentwurf“ bei Workflow „From list“ wählen und „kp-06 · 4/4 Benachrichtigungsentwürfe erstellen“ auswählen.
4. EINTRAGEN_NOCODB_URL und EINTRAGEN_NOCODB_TABELLE_VORGANGSLISTE setzen. (Baustein: Konfiguration)
5. EINTRAGEN_ABSENDER und EINTRAGEN_EMPFAENGER_SACHBEARBEITUNG setzen. (Baustein: Konfiguration)
6. In der NocoDB-Tabelle vorgangsliste die Spalten zeitstempel, reservierungsnummer, status, message, zahlungsinformation, stornierbarkeit, aktion, ergebnis, ausnahme, angebotnummer, buchungsnummer, flug, hotel, mietwagen, gesamtpreis, http_status, freigabe_durch, entwurf_status anlegen. (Baustein: Vorgangsliste schreiben)
7. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
8. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

## kp-06 · 4/4 Benachrichtigungsentwürfe erstellen

1. Zugang für **HTTP (httpHeaderAuth)** anlegen und in diesen Bausteinen auswählen: Vorgangsliste schreiben.
2. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Sachbearbeitung informieren.
3. EINTRAGEN_NOCODB_URL und EINTRAGEN_NOCODB_TABELLE_VORGANGSLISTE setzen. (Baustein: Konfiguration)
4. EINTRAGEN_ABSENDER und EINTRAGEN_EMPFAENGER_SACHBEARBEITUNG setzen. (Baustein: Konfiguration)
5. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
6. Speichern und veröffentlichen (Publish). Lauscht nicht selbst, wird von „kp-06 · 3/4 Automatisierte Reservierung und Buchungsmanagement“ gestartet.

## Pflichten der Organisation

1. [AI-Act Art. 4] Schulung der Sachbearbeitung zur Nutzung des KI-gestützten Extraktionsdienstes und zur Erkennung von Halluzinationen oder unsicheren Extraktionsergebnissen. Wo: Extraktion von Reisedaten aus E-Mails implementieren (st-5df5-0da1-9841-5793dbd06895-3)
2. [DSGVO Art. 32] Sicherstellung, dass alle personenbezogenen Daten während der Übertragung und Speicherung verschlüsselt werden, insbesondere bei der Synchronisation mit Anbieterportalen. Wo: Automatisierte Reservierung beim Anbieter anlegen (st-26d9-5ed3-1682-ce59de66b523-3), Buchungsstatus automatisch abrufen und aufbereiten (st-26d9-5ed3-1682-ce59de66b523-4), Stornierungsaufruf beim Anbieter auslösen und Ergebnis verarbeiten (st-26d9-5ed3-1682-ce59de66b523-5)
3. [DSGVO Art. 28] Abschluss eines Auftragsverarbeitungsvertrags (AV-Vertrag) mit dem externen Modellanbieter, falls der Extraktionsdienst nicht ausschließlich über Ollama (self-hosted) läuft. Wo: Extraktion von Reisedaten aus E-Mails implementieren (st-5df5-0da1-9841-5793dbd06895-3)
4. [AI-Act Art. 12] Bereitstellung einer Betriebsanleitung für die Sachbearbeitung, die erklärt, wie der Extraktionsdienst funktioniert, welche Daten verarbeitet werden und wie mit unsicheren Extraktionsergebnissen umzugehen ist. Wo: Extraktion von Reisedaten aus E-Mails implementieren (st-5df5-0da1-9841-5793dbd06895-3)
5. Kriterium st-5df5-0da1-9841-5793dbd06895-1#1: Dokumentation und Versionierung sind organisatorische Aufgaben.
6. Kriterium st-26d9-5ed3-1682-ce59de66b523-1#1: Migration von Daten ist eine organisatorische Aufgabe.
7. Kriterium st-26d9-5ed3-1682-ce59de66b523-2#1: Prüfung und Dokumentation von Zugriffswegen sind organisatorische Aufgaben.
8. Kriterium st-26d9-5ed3-1682-ce59de66b523-7#1: Manuelle Abläufe sind organisatorische Entscheidungen.
9. Menschlicher Entscheidungspunkt: Pflichtfeldprüfung und Rückfrage-Entwurf bei Lücken implementieren (st-5df5-0da1-9841-5793dbd06895-4). Festlegen, wer entscheidet.
10. Menschlicher Entscheidungspunkt: Revisionssichere Protokollierung der Extraktionsergebnisse umsetzen (st-5df5-0da1-9841-5793dbd06895-6). Festlegen, wer entscheidet.
11. Menschlicher Entscheidungspunkt: Benachrichtigungsentwürfe für Kunden erstellen und zur Freigabe bereitstellen (st-26d9-5ed3-1682-ce59de66b523-6). Festlegen, wer entscheidet.