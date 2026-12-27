# Einrichtung: kp-06

Erzeugt vom Generator v4.9.4 am 2026-12-27. Nur Schritte, die kein Workflow selbst kann. Jeder Workflow trägt oben links eine Notiz mit denselben Angaben.

1. Alle Workflow-Dateien in n8n importieren (Workflows → Import from File). Die Nummer im Namen („kp-06 · 1/4 …“) zeigt die Reihenfolge.
2. Postgres-Zugang anlegen, dann den Workflow „kp-06 · 0/4 Einrichtung“ einmal ausführen.
3. Fehler-Workflow einrichten: In n8n unter Data Tables die Tabelle `bc4_fehlerprotokoll` anlegen (einmal für alle Projekte; Spalten `zeit`, `projekt`, `workflow`, `workflow_id`, `ausfuehrung_id`, `ausfuehrung_url`, `baustein`, `fehler`, `modus`, alle Text). Dann „kp-06 · Fehlerprotokoll“ importieren und speichern (veröffentlichen nur, wenn n8n es verlangt). In jedem Workflow unten unter Settings → Error Workflow „kp-06 · Fehlerprotokoll“ wählen.
4. Zuerst die aufgerufenen Workflows speichern und veröffentlichen, dann in den aufrufenden Workflows die Aufruf-Bausteine auf sie stellen (siehe je Workflow).

## kp-06 · 1/4 E-Mail Überwachung und Extraktion

1. Zugang für **emailReadImap** anlegen und in diesen Bausteinen auswählen: E-Mail Eingang.
2. Im Baustein „Aufruf extraktion“ bei Workflow „From list“ wählen und „kp-06 · 2/4 Datenextraktion und Erfassungsbogen“ auswählen.
3. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
4. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

## kp-06 · 2/4 Datenextraktion und Erfassungsbogen

1. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Sonderfall melden, Rueckfrage zur Freigabe senden, Bogen zur Pruefung melden.
2. Zugang für **lmChatOllama** anlegen und in diesen Bausteinen auswählen: Ollama Modell.
3. Zugang für **HTTP (nocoDbApiToken)** anlegen und in diesen Bausteinen auswählen: Erfassungsbogen anlegen.
4. Zugang für **postgres** anlegen und in diesen Bausteinen auswählen: Vorgangsprotokoll schreiben.
5. NocoDB-Basisadresse und Tabellen-ID des Erfassungsbogens in EINTRAGEN_NOCODB_URL und EINTRAGEN_NOCODB_TABELLE_ID eintragen. (Baustein: Konfiguration)
6. Absender- und Sachbearbeitungsadresse in EINTRAGEN_ABSENDER und EINTRAGEN_SACHBEARBEITUNG_EMAIL eintragen. (Baustein: Konfiguration)
7. In NocoDB die Spalten kontakt_email und kontakt_telefon anlegen und status mit den Optionen zur_pruefung, rueckfrage_zur_freigabe, freigegeben, korrigiert, sonderfall versehen. (Baustein: Erfassungsbogen anlegen)
8. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
9. Speichern und veröffentlichen (Publish). Lauscht nicht selbst, wird von „kp-06 · 1/4 E-Mail Überwachung und Extraktion“ gestartet.

## kp-06 · 3/4 Integrationsschicht für Aktionen

1. Zugang für **postgres** anlegen und in diesen Bausteinen auswählen: Protokoll schreiben.
2. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: E-Mail Eskalation, E-Mail Kunde.
3. EINTRAGEN_ABSENDER und EINTRAGEN_SACHBEARBEITUNG_EMAIL in Konfiguration setzen. (Baustein: Konfiguration)
4. Formular-URL nur der Sachbearbeitung zugänglich machen (Zugriffsschutz). (Baustein: Formular)
5. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
6. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

## kp-06 · 4/4 Portalabfragen und Trefferkombination

1. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Sachbearbeitung informieren.
2. Zugang für **HTTP (nocoDbApiToken)** anlegen und in diesen Bausteinen auswählen: Optionen in NocoDB vorlegen.
3. Zugang für **postgres** anlegen und in diesen Bausteinen auswählen: Vorgangsprotokoll schreiben.
4. NocoDB-Basisadresse und Tabellen-ID der Angebotsliste eintragen (EINTRAGEN_NOCODB_URL, EINTRAGEN_NOCODB_TABELLE_ANGEBOTE). (Baustein: Konfiguration)
5. Absender und E-Mail-Adresse der Sachbearbeitung eintragen (EINTRAGEN_ABSENDER, EINTRAGEN_EMPFAENGER_SACHBEARBEITUNG). (Baustein: Konfiguration)
6. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
7. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

## Pflichten der Organisation

1. [AI-Act Art. 4] Personen, die das KI-System nutzen (Sachbearbeitung), müssen in der Nutzung des Systems geschult werden, um die erforderliche Kompetenz sicherzustellen. Wo: Einführung des Systems (kein spezifischer Schritt in den Epics)
2. [DSGVO Art. 32] Die Verarbeitung personenbezogener Daten muss durch technische und organisatorische Maßnahmen abgesichert werden, z. B. durch Verschlüsselung und Zugriffskontrollen. Wo: Gesamter Prozess (insbesondere Stories st-b61d-928d-5970-3f6f46e35829-2, st-6798-a18a-3b28-988034dfd202-6)
3. [DSGVO Art. 28] Bei Nutzung externer KI-Modelle oder API-Endpunkte muss ein Auftragsverarbeitungsvertrag (AV-Vertrag) abgeschlossen werden. Wo: Nutzung externer Modelle (laut Konzept ausgeschlossen, aber als Pflicht dokumentiert)
4. [AI-Act Art. 12, 13] Das KI-System muss eine Betriebsanleitung und Transparenzhinweise bereitstellen, die die Funktionsweise und Grenzen des Systems erklären (nur bei Hochrisiko, hier nicht zutreffend, aber als Dokumentationspflicht für limited) Wo: Dokumentation des Systems (kein spezifischer Schritt in den Epics)
5. [DSGVO Art. 5 Absatz 1 Buchstabe e] Personenbezogene Daten dürfen nur so lange gespeichert werden, wie es für den Zweck der Verarbeitung erforderlich ist. Aufbewahrungsfristen müssen definiert und umgesetzt werden. Wo: Vorgangsprotokoll (Stories st-b61d-928d-5970-3f6f46e35829-5, st-634f-e760-7156-a256d03c3310-6)
6. Menschlicher Entscheidungspunkt: Sachbearbeitung für Prüfung und Freigabe des Erfassungsbogens einbinden (st-b61d-928d-5970-3f6f46e35829-6). Festlegen, wer entscheidet.
7. Menschlicher Entscheidungspunkt: Integrationsschicht für manuelle Aktionsinitiierung einrichten (st-6798-a18a-3b28-988034dfd202-1). Festlegen, wer entscheidet.
8. Menschlicher Entscheidungspunkt: Fallback-Mechanismus für Portal-Updates oder -Ausfälle implementieren (st-6798-a18a-3b28-988034dfd202-5). Festlegen, wer entscheidet.
9. Menschlicher Entscheidungspunkt: Puffermechanismus für Lastspitzen in der Integrationsschicht einrichten (st-6798-a18a-3b28-988034dfd202-7). Festlegen, wer entscheidet.
10. Menschlicher Entscheidungspunkt: Treffer nach Budget prüfen und kombinieren (st-634f-e760-7156-a256d03c3310-3). Festlegen, wer entscheidet.
11. Menschlicher Entscheidungspunkt: Optionen einheitlich zur Freigabe aufbereiten (st-634f-e760-7156-a256d03c3310-4). Festlegen, wer entscheidet.
12. Menschlicher Entscheidungspunkt: Vorgangsprotokoll für Recherche und Freigabe führen (st-634f-e760-7156-a256d03c3310-6). Festlegen, wer entscheidet.