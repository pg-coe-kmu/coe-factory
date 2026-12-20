# Bauplan — kp-06

**Lieferung:** `del-kp-06-2026-12-20-075248`  
**Konzept:** `4397ae98-28e8-4a24-a03c-332a258dc455`  
**Erzeugt am:** 2026-12-20 durch den BC3-Slicer

> Automatisch erzeugt aus dem Ticket-Set. Nicht von Hand ändern —
> Änderungen gehen beim nächsten Lauf verloren.

## Überblick

```mermaid
flowchart LR
  subgraph Eingang
    s0EMailTelefon["E-Mail / Telefon"]
  end
  subgraph Verarbeitung
    e0Reiseanfrage["Reiseanfrage-Daten aus E-Mail extrahier…<br/>7 Stories"]
    e1Medienbrchez["Medienbrüche zwischen Angebotsliste, An…<br/>9 Stories"]
    e2Assistenzsys["Assistenzsystem für Angebotsrecherche u…<br/>6 Stories"]
  end
  subgraph Ausgang
    s2n8n["n8n"]
    s3Ollama["Ollama"]
    s6PostgreSQL16["PostgreSQL 16"]
    s7NocoDB["NocoDB"]
  end
  subgraph "Lesend und schreibend"
    s1Erfassungsbo["Erfassungsbogen"]
    s4Angebotslist["Angebotsliste"]
    s5Vorgangslist["Vorgangsliste"]
  end
  s0EMailTelefon --> e0Reiseanfrage
  s0EMailTelefon --> e1Medienbrchez
  e0Reiseanfrage --> s1Erfassungsbo
  s1Erfassungsbo --> e2Assistenzsys
  e0Reiseanfrage --> s2n8n
  e1Medienbrchez --> s2n8n
  e2Assistenzsys --> s2n8n
  e0Reiseanfrage --> s3Ollama
  s4Angebotslist --> e1Medienbrchez
  e2Assistenzsys --> s4Angebotslist
  e1Medienbrchez --> s5Vorgangslist
  s5Vorgangslist --> e1Medienbrchez
  e1Medienbrchez --> s6PostgreSQL16
  e2Assistenzsys --> s6PostgreSQL16
  e2Assistenzsys --> s7NocoDB
```

Die Epics stehen in der Reihenfolge der Umsetzungsempfehlung von BC2. Das ist kein Ablauf.

## Komponenten

| Komponente | Rolle | Anbindung | Use Case |
|---|---|---|---|
| E-Mail / Telefon | Quelle | Email | Reiseanfrage-Daten aus E-Mail ext…, Medienbrüche zwischen Angebotslis… |
| Erfassungsbogen | Ziel, Quelle | Datei | Reiseanfrage-Daten aus E-Mail ext…, Angebotsrecherche und Optionszusa… |
| Angebotsliste | Quelle, Ziel | Datei | Medienbrüche zwischen Angebotslis…, Angebotsrecherche und Optionszusa… |
| Vorgangsliste | Quelle+Ziel | Datei | Medienbrüche zwischen Angebotslis… |
| n8n | Ziel | API | Reiseanfrage-Daten aus E-Mail ext…, Medienbrüche zwischen Angebotslis…, Angebotsrecherche und Optionszusa… |
| Ollama | Ziel | API | Reiseanfrage-Daten aus E-Mail ext… |
| PostgreSQL 16 | Ziel | DB | Medienbrüche zwischen Angebotslis…, Angebotsrecherche und Optionszusa… |
| NocoDB | Ziel | API | Angebotsrecherche und Optionszusa… |

## Tech-Stack laut Konzept (BC2)

- n8n (Workflow-Automatisierung, Trigger und Orchestrierung)
- Ollama mit Mistral oder Llama (lokale LLM-Extraktion, EU/OSS)
- NocoDB (strukturierte Ablage des Erfassungsbogens)
- PostgreSQL 16 (Vorgangsprotokoll)
- Nextcloud Hub (Dokumentenablage und Sachbearbeiterzugriff)
- n8n (Workflow-Orchestrierung und Portalanbindung)
- NocoDB (zentrale Vorgangsliste und Angebotsliste)
- PostgreSQL 16 (Vorgangsprotokoll und Fehlerlog)
- Grafana + Loki (Monitoring und Auswertung der Integrationsschicht)
- Nextcloud Hub (Ablage von Bestätigungsdokumenten)
- n8n (Workflow-Orchestrierung und Portalabfrage)
- Ollama mit Mistral oder Llama (optionale LLM-Kommentierung der Optionen)
- NocoDB (Präsentation der Angebotsoptionen zur Freigabe, Angebotsliste)
- PostgreSQL 16 (Vorgangsprotokoll, Angebotsdatenbank)
- Nextcloud Hub (Dokumentenablage für strukturierte Angebotsübersichten)

## Epics und Stories

### Reiseanfrage-Daten aus E-Mail extrahieren und Erfassungsbogen automatisch befüllen

`ep-b61d-928d-5970-3f6f46e35829`  
**Ziel:** Den manuellen Übertragungsschritt von Reiseanfragen aus E-Mails in den Erfassungsbogen durch KI-gestützte Extraktion und Vorausfüllung automatisieren, um die Sachbearbeitung zu entlasten und die Datenqualität zu erhöhen.  
**Kategorien:** it:backend, it:integration, it:ai-pipeline

| Story | Titel | Akzeptanzkriterien |
|---|---|---|
| 1 | E-Mail-Eingang für Reiseanfragen überwachen und Extraktions… | 2 |
| 2 | Reiseanfragedaten aus E-Mail-Text extrahieren und strukturi… | 3 |
| 3 | Erfassungsbogen mit extrahierten Daten vorausfüllen | 3 |
| 4 | Fehlende Pflichtfelder erkennen und Rückfrage-E-Mail generi… | 2 |
| 5 | Vorgangsprotokoll für extrahierte und korrigierte Daten füh… | 2 |
| 6 | Sachbearbeitung für Prüfung und Freigabe des Erfassungsboge… | 3 |
| 7 | Pseudonymisierung von Kontaktdaten vor der Extraktion durch… | 2 |

### Medienbrüche zwischen Angebotsliste, Anbieterportal und Vorgangsliste schließen

`ep-6798-a18a-3b28-988034dfd202`  
**Ziel:** Automatisierung der manuellen Datentransfers zwischen Vorgangsliste, Anbieterportalen und E-Mail-Versand zur Vermeidung von Medienbrüchen in den Teilprozessen Reservierung, Buchungsprüfung und Stornierung.  
**Kategorien:** it:backend, it:integration

| Story | Titel | Akzeptanzkriterien |
|---|---|---|
| 1 | Integrationsschicht für manuelle Aktionsinitiierung einrich… | 1 |
| 2 | Automatische Statusübertragung und Protokollierung implemen… | 4 |
| 3 | Fehlerbehandlung und Eskalation für fehlgeschlagene Aktione… | 2 |
| 4 | Automatischen E-Mail-Versand für Bestätigungen und Rückmeld… | 1 |
| 5 | Fallback-Mechanismus für Portal-Updates oder -Ausfälle impl… | 1 |
| 6 | Datenschutzkonforme Schnittstellen für personenbezogene Dat… | 1 |
| 7 | Puffermechanismus für Lastspitzen in der Integrationsschich… | 1 |
| 8 | Browser-Automatisierung (RPA) für Portale ohne maschinenles… | 1 |
| 9 | Transparenzhinweis für KI-Nutzung in der zentralen Oberfläc… | 1 |

### Assistenzsystem für Angebotsrecherche und Optionszusammenstellung

`ep-634f-e760-7156-a256d03c3310`  
**Ziel:** Automatisierte Aggregation und Aufbereitung von bis zu drei Angebotsoptionen aus Buchungsportalen zur Freigabe durch die Sachbearbeitung.  
**Kategorien:** it:backend, it:integration, it:ai-pipeline

| Story | Titel | Akzeptanzkriterien |
|---|---|---|
| 1 | Erfassungsbogen als Trigger verarbeiten | 1 |
| 2 | Portalabfragen für Flug, Hotel und Mietwagen durchführen | 2 |
| 3 | Treffer nach Budget prüfen und kombinieren | 4 |
| 4 | Optionen einheitlich zur Freigabe aufbereiten | 2 |
| 5 | Freigegebene Option in Angebotsliste übernehmen | 2 |
| 6 | Vorgangsprotokoll für Recherche und Freigabe führen | 1 |

---

3 Epics · 22 Stories · 8 Komponenten
