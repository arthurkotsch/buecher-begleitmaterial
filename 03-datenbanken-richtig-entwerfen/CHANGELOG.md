# Änderungen am Begleitpaket

## Nach 1.2.0 (14.12.2026), Paket noch nicht neu gestempelt

### Prüfungen: 465 auf 466

U12: der Platz-Trigger der Kursanmeldung unter zwei Sitzungen. Bestand mit PostgreSQL 16.14.
PostgreSQL 19 war auf diesem Rechner nicht installiert. Die gestempelten Dateien nennen weiter 1.2.0.

### Prüfungen: 466 auf 469

E68 bis E70: `WITHOUT OVERLAPS`, `PERIOD` und `ON CONFLICT DO SELECT` unter zwei Sitzungen.
Bestanden am 14.12.2026 mit PostgreSQL 19.0. Eine noch nicht bestätigte Zielzeile lässt die
verweisende Einfügung nicht warten; sie scheitert sofort mit 23503. Die gestempelten Dateien
nennen weiter 1.2.0.

### Prüfungen: 469 auf 470

K55: `pg_receivewal` schreibt das noch offene WAL-Segment, `archive_command` hat dieselbe Datei nicht.
Bestanden am 14.12.2026 mit PostgreSQL 19.0. Die gestempelten Dateien nennen weiter 1.2.0.

### Prüfungen: 470 auf 471

K56: mit `synchronous_standby_names` wartet die Bestätigung, bis der Standby wieder antwortet.
Nach dem Stopp des Standby bleibt die Einfügung in `SyncRep` und wird danach bestätigt.
Bestanden am 14.12.2026 mit PostgreSQL 19.0. Die längere Antwortzeit ist nicht gemessen.
Die gestempelten Dateien nennen weiter 1.2.0.

### Prüfungen: 471 auf 472

M24: die Definition einer `UNLOGGED`-Tabelle kommt auf dem Standby an, der Inhalt ist während der
Wiederherstellung nicht lesbar. Bestanden am 14.12.2026 mit PostgreSQL 19.0. Die gestempelten
Dateien nennen weiter 1.2.0.

### Prüfungen: 472 auf 473

K57: eine Funktion aus einer Prüfregel des Abzugs läuft beim Laden der Zeilen und legt eine Tabelle an,
die der Abzug nicht enthält. Zeitzone und entzogenes `CONNECT` kommen nur mit `--create` zurück.
Bestanden am 14.12.2026 mit PostgreSQL 19.0. Die gestempelten Dateien nennen weiter 1.2.0.

## 1.2.0 (7.12.2026)

Erste öffentliche Fassung. Überarbeitung nach einem Gutachten mit 32 Punkten.

### Verhalten geändert

- Der Trigger für R2 erhöht `mitglied.sperrversion` (neue Spalte) statt `name = name` zu setzen.
- Der Löschlauf ist die Funktion `loesche_abgelaufene()`; das Konto `bib_loeschlauf` hat keine
  Tabellenrechte mehr. Das Protokoll hält beim Löschen keine Werte fest.

### Neu

Ergänzungen zu Idempotenz, Statusverlauf, Zeitpunkten und ISBN; `AGENTS.md`, `regeln.json`,
Entwurfsentscheidungen, Aufgaben zum Übertragen und zur Fehlersuche.

### Prüfungen: 453 auf 465

C41, D27, E62 bis E67, Z9, U9 bis U11. Z8 spielt zusätzlich eine ältere Sicherung zurück und
lässt den Löschlauf erneut laufen; B12 kennt die Spalte `mitglied.sperrversion`. Angepasst: E14, E61, K6, K36, K50, Z5, Z8.

## 1.1.0 (5.12.2026)

Stand nach der dritten Kritik des Manuskripts. Fachliche Korrekturen am Buch stehen in
[ERRATA.md](ERRATA.md).

### Prüfungen: 414 auf 453

| Programm | 1.0.0 | 1.1.0 | neu |
|---|---|---|---|
| kapitel-01 | 34 | 35 | T35 |
| kapitel-02 | 26 | 27 | P27 |
| kapitel-03 | 14 | 14 | – |
| kapitel-04 | 22 | 24 | B23, B24 |
| kapitel-05 | 36 | 40 | C37 bis C40 |
| kapitel-06 | 23 | 26 | D24 bis D26 |
| kapitel-07 | 57 | 61 | E58 bis E61 |
| kapitel-08 | 43 | 44 | F44 |
| kapitel-09 | 38 | 41 | G39 bis G41 |
| kapitel-10 | 41 | 48 | H42 bis H48 |
| kapitel-11 | 47 | 54 | K48 bis K54 |
| kapitel-12 | 17 | 23 | M18 bis M23 |
| gesamtablauf | 8 | 8 | – |
| uebertragen | 8 | 8 | – |

Mehrere bestehende Prüfungen wurden verschärft oder um Gegenfälle ergänzt; die Listings `dump`, `tls`
und `jsonb` werden jetzt so ausgeführt, wie sie gedruckt sind (`tls` mit 127.0.0.1 statt des
Beispielnetzes).

### Neu im Paket

- SQL-Listings je Kapitel (`sql/`) zusätzlich zu den LaTeX-Auszügen
- `schema/`, Beispieldaten aus den Kapiteln 1 und 2
- Übungen und Musterlösungen (`uebungen/`, `loesungen/`)
- Messrohdaten der Kapitel 5, 9 und 10 (`messdaten/`)
- Kompatibilitätsmatrix und ihre Protokolle (`kompatibilitaet/`)
- `README.md`, `INSTALLATION.md`, `ERRATA.md`, `LIZENZ.md`, `ABHAENGIGKEITEN.md`
- `package.json` und `package-lock.json` (PGlite 0.6.1 festgeschrieben)
- Prüfsummen (`SHA256SUMS`), reproduzierbares ZIP (`release/`), CI-Konfiguration (noch nie gelaufen)
- Startskripte auch für das Einstiegslabor

### Geändert

- `LIESMICH.txt` verweist auf die neuen Anleitungen.
- Messläufe der Kapitel 5, 9 und 10 neu, mit Rohdaten.

## 1.0.0 (5.12.2026)

Erste Fassung: Prüfprogramme mit 414 Prüfungen, Listing-Auszüge, Testbestand aus Kapitel 8,
Protokolle, zwei Startdateien, `LIESMICH.txt`. Nicht veröffentlicht.
