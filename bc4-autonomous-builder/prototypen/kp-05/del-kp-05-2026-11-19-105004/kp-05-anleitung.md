# Einrichtung: kp-05

Erzeugt vom Generator v4.9.4 am 2026-11-28. Nur Schritte, die kein Workflow selbst kann. Jeder Workflow trägt oben links eine Notiz mit denselben Angaben.

1. Alle Workflow-Dateien in n8n importieren (Workflows → Import from File). Die Nummer im Namen („kp-05 · 1/2 …“) zeigt die Reihenfolge.
2. Datenbank anlegen: `kp-05-datenvertrag.sql` einmal im Supabase-SQL-Editor ausführen (oder Postgres-Zugang anlegen und den Workflow „kp-05 · 0/2 Einrichtung“ einmal ausführen). Mehrfach ausführbar.
3. Fehler-Workflow einrichten: In n8n unter Data Tables die Tabelle `bc4_fehlerprotokoll` anlegen (einmal für alle Projekte; Spalten `zeit`, `projekt`, `workflow`, `workflow_id`, `ausfuehrung_id`, `ausfuehrung_url`, `baustein`, `fehler`, `modus`, alle Text). Dann „kp-05 · Fehlerprotokoll“ importieren und speichern (veröffentlichen nur, wenn n8n es verlangt). In jedem Workflow unten unter Settings → Error Workflow „kp-05 · Fehlerprotokoll“ wählen.

## kp-05 · 1/2 Dokumentenindizierung

1. Zugang für **HTTP (googleDriveOAuth2Api)** anlegen und in diesen Bausteinen auswählen: Dateien der Quelle auflisten, Berechtigungen holen, Inhalt laden.
2. Zugang für **HTTP (supabaseApi)** anlegen und in diesen Bausteinen auswählen: Indexstand holen, Dokument entfernen, Dokument im Index ersetzen, Protokoll schreiben.
3. Zugang für **HTTP (openAiApi)** anlegen und in diesen Bausteinen auswählen: Embeddings berechnen.
4. Platzhalter EINTRAGEN_DRIVE_ORDNER_IDS (kommagetrennte Google-Drive-Ordner-IDs) und EINTRAGEN_SUPABASE_URL setzen. (Baustein: Konfiguration)
5. Settings → Error Workflow: „kp-05 · Fehlerprotokoll“ wählen.
6. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

## kp-05 · 2/2 Fragebeantwortung

1. Zugang für **HTTP (supabaseApi)** anlegen und in diesen Bausteinen auswählen: Protokoll Eingabefehler, Suche im Vektorspeicher, Protokoll keine Belege, Protokoll Antwort, Protokoll Fehler.
2. Zugang für **HTTP (openAiApi)** anlegen und in diesen Bausteinen auswählen: Frage einbetten.
3. Zugang für **lmChatAnthropic** anlegen und in diesen Bausteinen auswählen: Claude Modell.
4. EINTRAGEN_SUPABASE_URL und EINTRAGEN_NUTZER_EMAIL setzen. (Baustein: Konfiguration)
5. Zugaenge fuer Supabase, OpenAI und Anthropic auswaehlen; AVV und Mehrwert dokumentieren. (Baustein: Claude Modell)
6. Settings → Error Workflow: „kp-05 · Fehlerprotokoll“ wählen.
7. Veröffentlichen (Publish, oben rechts), damit der Auslöser lauscht.

## Pflichten der Organisation

1. [AI-Act Art. 4] Mitarbeitende, die das System nutzen, müssen über die Funktionsweise und Grenzen des KI-Systems informiert werden, um es sachkundig einsetzen zu können. Wo: Einführungsschulung für alle Nutzenden (Risikogegenmaßnahme im Eingangstext)
2. [DSGVO Art. 32] Die Verarbeitung der pseudonymisierten Daten muss durch technische und organisatorische Maßnahmen abgesichert werden, insbesondere durch Zugriffskontrollen und Verschlüsselung. Wo: Indizierungspipeline und Antwortgenerierung (st-35ec-f2fb-68d5-6d6dddfa6fa7-1, st-35ec-f2fb-68d5-6d6dddfa6fa7-3)
3. [DSGVO Art. 28] Bei Nutzung der Anthropic Claude API als Fallback muss ein Auftragsverarbeitungsvertrag (AVV) abgeschlossen werden, der den Anforderungen der DSGVO entspricht. Wo: Fallback auf Anthropic Claude API (st-35ec-f2fb-68d5-6d6dddfa6fa7-5, Akzeptanzkriterium: 'Given eine Frage, die mit lokalen Modellen nicht ausreichend beantwortet werden kann, When das System die Frage verarbeitet, Then wird die Claude API mit gültigem AVV genutzt...')