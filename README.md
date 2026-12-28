# Ali Dlaimi

**Ich baue KI-Assistenten, die im eigenen Haus laufen, Berechtigungen einhalten und getestet sind, bevor sie jemand benutzt.**

Zürich · Python, RAG, Agenten, Evals, Kubernetes · [ali.dlaimi@gmx.ch](mailto:ali.dlaimi@gmx.ch)

## Zwei Personen, dieselbe Frage, zwei Antworten

[![Dieselbe Frage, zwei Benutzer: Die Studentin erhält keine Angaben, der Mitarbeiter erhält Betrag und Quelle](https://raw.githubusercontent.com/alidlaimi/rag-assistent/main/docs/screenshots/07_vergleich.png)](https://github.com/alidlaimi/rag-assistent)

Die Studentin darf das Dokument nicht sehen, also erfährt sie nichts davon. Das entscheidet die Datenbankabfrage, nicht der Prompt. Ein Sprachmodell kann man überreden, eine SQL-Bedingung nicht.

## Projekte

### [rag-assistent](https://github.com/alidlaimi/rag-assistent)
Beantwortet Fragen zu Verwaltungsdokumenten, immer mit Quelle. Läuft mit lokalem Modell auf Kubernetes, ohne Verbindung ins Internet.
**Belegt:** 28 Berechtigungstests, inklusive Prompt-Injection. Testset: 30/30 mit Claude, 25/32 mit dem lokalen Modell.

### [creative-automation-agent](https://github.com/alidlaimi/creative-automation-agent)
Macht aus einem kurzen Briefing geprüfte Werbemittel mit echten Produktdaten. Ein Quality Gate stoppt falsche Preise und erfundene Rabatte, die Freigabe bleibt beim Menschen.
**Belegt:** 16 von 16 Negativtests gestoppt, rund 3 Rappen pro Variante. Private Arbeitsprobe, nicht mit Galaxus abgestimmt.

### [migrations-check](https://github.com/alidlaimi/migrations-check)
Vergleicht ERP-Daten vor und nach einem Upgrade und blockiert den Go-Live, wenn etwas nicht stimmt.
**Belegt:** Alle 9 eingebauten Fehler gefunden, kein Fehlalarm bei der sauberen Migration. Getestet an einem nachgebildeten Odoo-Upgrade.

## Wie ich arbeite

- **Ich entscheide, der Agent setzt um.** Ziel, Architektur, Regeln und Abnahmekriterien lege ich fest. Claude Code implementiert.
- **Messen statt behaupten.** Tests, Evals und CI zeigen, ob es funktioniert.
- **Grenzen gehören ins README.** In jedem Projekt steht, was es noch nicht kann.

## Kontakt

Ich zeige die Projekte gerne live, 15 Minuten genügen: [ali.dlaimi@gmx.ch](mailto:ali.dlaimi@gmx.ch)
