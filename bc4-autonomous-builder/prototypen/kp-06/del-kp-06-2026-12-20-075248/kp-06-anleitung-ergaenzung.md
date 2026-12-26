# Ergänzung zur Anleitung kp-06 (UC1 Reise, Lauf 1146)

Diese Angaben fehlen in `kp-06-anleitung.md`. Alles andere gilt wie dort beschrieben.

## 1. Woher die Systeme kommen

| System | Wofür | Woher |
|---|---|---|
| Ollama (Mistral oder Llama) | Reisedaten aus der Mail lesen | von BC3 vorgegeben |
| NocoDB | Erfassungsbogen, Vorgangsliste, Angebotsliste | von BC3 vorgegeben |
| Postgres | Vorgangsprotokoll | von BC3 vorgegeben |
| IMAP | Mails empfangen | vom Generator gewählt |
| SMTP | Mails verschicken | vom Generator gewählt |

## 2. Postfach für den E-Mail-Eingang (Workflow 1)

Ein Test-Postfach nehmen, kein privates. Der Workflow markiert neue Mails als gelesen. Beispiel Gmail:

- Host: `imap.gmail.com`
- Port: `993`, SSL an
- Passwort: ein App-Passwort, nicht das normale

## 3. Tabelle in Postgres anlegen (Workflow 3 und 5)

Beide Workflows schreiben in dieselbe Tabelle `vorgangsprotokoll` im Schema `public`. Fehlt sie, schlägt das Protokollieren fehl. Einmal ausführen:

```sql
CREATE TABLE IF NOT EXISTS public.vorgangsprotokoll (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  zeitstempel timestamptz,
  vorgangs_id text,
  aktion text,
  status text,
  details text,
  schritt text,
  urspruengliche_werte text,
  korrigierte_werte text,
  fehlende_felder text,
  vollstaendig_vorausgefuellt boolean,
  rueckfrage_generiert boolean,
  bogen_weitergeleitet boolean,
  anzahl_treffer integer,
  angebotsnummern text,
  optionen_anzahl integer,
  ausserhalb_budget boolean
);
```

Gibt es in der Datenbank schon eine Tabelle mit diesem Namen, ändert der Befehl nichts. Dann prüfen, ob alle Spalten vorhanden sind.

## 4. Angebotsliste in NocoDB (Workflow 5)

Die Anleitung nennt nur drei zusätzliche Spalten. Vollständig sind es sieben:
`zeitstempel`, `angebotsnummer`, `optionen`, `freigabestatus`, `erfassungsbogen_id`, `gesamtpreis`, `ausserhalb_budget`

## 5. NocoDB-Zugang in Workflow 4

Die Bausteine „Vorgang puffern“, „Status eintragen“ und „Fehler protokollieren“ brauchen einen Header-Zugang mit dem Namen `xc-token` und dem NocoDB-Token als Wert. „Portalaktion ausfuehren“ braucht einen eigenen Zugang für das Anbieterportal.

## 6. Ollama und n8n Cloud

n8n Cloud erreicht ein Ollama auf dem eigenen Rechner nicht direkt. Für den Test n8n am einfachsten auch lokal laufen lassen.

## 7. Testfälle

`kp-06-testfaelle.json` ist kein Workflow und lässt sich nicht in n8n importieren. Es ist eine Liste mit Eingabe und erwartetem Ergebnis, lesbar in GitHub oder im Texteditor. Die Ergebnisse stehen in `trockenlauf.json`.
