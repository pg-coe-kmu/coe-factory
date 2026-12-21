# Einrichtung: kp-06

Erzeugt vom Generator v4.9.4 am 2026-12-21. Nur Schritte, die kein Workflow selbst kann. Jeder Workflow trägt oben links eine Notiz mit denselben Angaben.

1. Alle Workflow-Dateien in n8n importieren (Workflows → Import from File). Die Nummer im Namen („kp-06 · 1/5 …“) zeigt die Reihenfolge.
2. Fehler-Workflow einrichten: In n8n unter Data Tables die Tabelle `bc4_fehlerprotokoll` anlegen (einmal für alle Projekte; Spalten `zeit`, `projekt`, `workflow`, `workflow_id`, `ausfuehrung_id`, `ausfuehrung_url`, `baustein`, `fehler`, `modus`, alle Text). Dann „kp-06 · Fehlerprotokoll“ importieren und speichern (veröffentlichen nur, wenn n8n es verlangt). In jedem Workflow unten unter Settings → Error Workflow „kp-06 · Fehlerprotokoll“ wählen.
3. Zuerst die aufgerufenen Workflows speichern und veröffentlichen, dann in den aufrufenden Workflows die Aufruf-Bausteine auf sie stellen (siehe je Workflow).

## kp-06 · 1/5 E-Mail Extraktion

1. Zugang für **emailReadImap** anlegen und in diesen Bausteinen auswählen: E-Mail-Eingang.
2. Im Baustein „Aufruf daten-extraktion“ bei Workflow „From list“ wählen und „kp-06 · 2/5 Datenextraktion“ auswählen.
3. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
4. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

## kp-06 · 2/5 Datenextraktion (ENTWURF, Prüfung nicht bestanden)

1. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Sachbearbeitung benachrichtigen.
2. Im Baustein „Aufruf erfassungsbogen-vorbereitung“ bei Workflow „From list“ wählen und „kp-06 · 3/5 Erfassungsbogen Vorbereitung“ auswählen.
3. EINTRAGEN_OLLAMA_URL (z. B. http://ollama:11434) und EINTRAGEN_OLLAMA_MODELL (z. B. mistral) setzen. (Baustein: Konfiguration)
4. EINTRAGEN_ABSENDER und EINTRAGEN_EMPFAENGER_SACHBEARBEITUNG setzen und SMTP-Zugang waehlen. (Baustein: Sachbearbeitung benachrichtigen)
5. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
6. Speichern und veröffentlichen (Publish). Lauscht nicht selbst, wird von „kp-06 · 1/5 E-Mail Extraktion“ gestartet.

## kp-06 · 3/5 Erfassungsbogen Vorbereitung

1. Zugang für **HTTP (nocoDbApiToken)** anlegen und in diesen Bausteinen auswählen: Erfassungsbogen speichern.
2. Zugang für **postgres** anlegen und in diesen Bausteinen auswählen: Protokoll schreiben, Protokoll Fehler.
3. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Sachbearbeitung Pruefung melden, Rueckfrage zur Freigabe melden.
4. Im Baustein „Konfiguration“ eintragen: `EINTRAGEN_NOCODB_URL`, `EINTRAGEN_NOCODB_TABELLE_ERFASSUNGSBOGEN`, `EINTRAGEN_ABSENDER`, `EINTRAGEN_EMPFAENGER_SACHBEARBEITUNG`.
5. NocoDB-URL, Tabellen-ID des Erfassungsbogens, Absender und Empfaenger der Sachbearbeitung eintragen. (Baustein: Konfiguration)
6. NocoDB-Tabelle mit Spalten Vorgangs_ID, Reisedaten, Reiseziele, Personenzahl, Budget, Extrahierte_Urwerte, Fehlende_Felder, Bogen_Status, Entscheidung (Auswahl offen/freigeben/korrigieren/sonderfall), Rueckfrage_Entwurf, Rueckfrage_Freigegeben, KI_erzeugt anlegen. (Baustein: Erfassungsbogen speichern)
7. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
8. Speichern und veröffentlichen (Publish). Lauscht nicht selbst, wird von „kp-06 · 2/5 Datenextraktion“ gestartet.

## kp-06 · 4/5 Integrationsschicht

1. Zugang für **HTTP (httpHeaderAuth)** anlegen und in diesen Bausteinen auswählen: Vorgang puffern, Portalaktion ausfuehren, Status eintragen, Fehler protokollieren.
2. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Kundenmail senden, Eskalation senden.
3. EINTRAGEN_NOCODB_URL und EINTRAGEN_NOCODB_TABELLE_VORGANGSLISTE setzen und Spalten zeitstempel, vorgangs_id, status, aktionsdetails, aktionstyp, angebotsnummer, benutzer_id, reservierungsnummer, buchungsstatus, zahlungsstatus, gueltig, stornierbar, bezahlt, stornierergebnis, gueltig_bis, zahlungsfrist, fehlermeldung, eskalation, kunden_email_bereitgestellt in NocoDB anlegen. (Baustein: Konfiguration)
4. EINTRAGEN_PORTAL_URL (https) setzen und Header-Auth-Zugang fuer das Anbieterportal auswaehlen. (Baustein: Portalaktion ausfuehren)
5. EINTRAGEN_ABSENDER und EINTRAGEN_SACHBEARBEITUNG_EMAIL setzen und SMTP-Zugang auswaehlen. (Baustein: Kundenmail senden)
6. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
7. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

## kp-06 · 5/5 Portalabfrage

1. Zugang für **HTTP (httpHeaderAuth)** anlegen und in diesen Bausteinen auswählen: Portal Flug, Portal Hotel, Portal Mietwagen, Angebotsliste NocoDB schreiben.
2. Zugang für **postgres** anlegen und in diesen Bausteinen auswählen: Vorgangsprotokoll schreiben.
3. Zugang für **emailSend** anlegen und in diesen Bausteinen auswählen: Sachbearbeitung benachrichtigen.
4. Im Baustein „Konfiguration“ eintragen: `EINTRAGEN_PORTAL_HOTEL_URL`, `EINTRAGEN_PORTAL_MIETWAGEN_URL`.
5. Portal-URLs EINTRAGEN_PORTAL_FLUG_URL, _HOTEL_URL, _MIETWAGEN_URL setzen und Header-Zugang waehlen. (Baustein: Konfiguration)
6. EINTRAGEN_NOCODB_URL und EINTRAGEN_NOCODB_TABELLE_ANGEBOTSLISTE setzen, Header-Zugang xc-token anlegen. (Baustein: Angebotsliste NocoDB schreiben)
7. In NocoDB-Angebotsliste zusaetzliche Spalten erfassungsbogen_id, gesamtpreis, ausserhalb_budget anlegen. (Baustein: Angebotsliste NocoDB schreiben)
8. EINTRAGEN_ABSENDER und EINTRAGEN_EMPFAENGER_SACHBEARBEITUNG setzen und SMTP-Zugang waehlen. (Baustein: Sachbearbeitung benachrichtigen)
9. Rechtliche Zulaessigkeit fuer Web-Scraping-Portale dokumentieren, bevor sie angebunden werden.
10. Settings → Error Workflow: „kp-06 · Fehlerprotokoll“ wählen.
11. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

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