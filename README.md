# Budgetabweichungsanalyse mit SQL

Eine Arbeitsprobe zur Soll-Ist-Analyse synthetischer Kostenstellendaten. Sie zeigt den Weg von einzelnen Buchungen über eine SQL-Auswertung zu einer nachvollziehbaren Ursachenhypothese.

## Ergebnis in Kürze

- Die Abfrage aggregiert Buchungen je Kostenstelle, Konto und Monat, verknüpft sie mit dem Monatsbudget und sortiert nach absoluter Abweichung.
- Für K200 / Marketing, Konto A30, liegen die Ist-Kosten im November und Dezember 60–65 % unter Plan.
- Für K500 / IT, Konto A50, liegen die Oktoberkosten 110 % über Plan. Eine Aufschlüsselung zeigt eine Softwarelizenz über 8.189,41 €; sie ist größer als die gesamte Planüberschreitung von 5.436,61 €. Das stützt die Hypothese einer einmaligen Anschaffung, beweist sie aber nicht.

Die Daten sind vollständig synthetisch. Die Abfrage berücksichtigt nur Budgetpositionen mit mindestens einer Buchung und zeigt Abweichungen ab 2.500 € absolut; dies sind bewusste Grenzen der Auswertung.

## Belegkette

| Zweck | Datei |
|---|---|
| Ausführbare SQLite-Datenbank | `budgetabweichung_2026.db` |
| Tabellendaten zur direkten Einsicht | `buchungen.csv`, `budget.csv`, `konten.csv`, `kostenstellen.csv` |
| Tabellenstruktur (CREATE TABLE) | `budgetabweichung_2026.db.sql` |
| Hauptabfrage | `abweichungsanalyse.sql` |
| Gespeichertes Referenzergebnis der Hauptabfrage | `abweichungsanalyse.csv` |
| Ursachenabfrage zum Oktober-Ausreißer | `abweichungsanalyse_moegliche_ursache.sql` |
| Gespeichertes Referenzergebnis der Ursachenabfrage | `abweichungsanalyse_moegliche_ursache.csv` |

Die Datenbank ist zum direkten Ausführen der Abfragen gedacht. Die CSV-Dateien machen Eingaben und gespeicherte Ergebnisse prüfbar. Die Schema-Datei beschreibt die Tabellen, lädt aber die CSV-Daten nicht selbst in eine neue Datenbank.

## Ergebnisse ohne Kommandozeile ansehen

Für die Prüfung der Arbeitsprobe ist kein Terminal nötig. Die gespeicherten Ergebnisdateien können direkt geöffnet werden:

- [Ergebnis der Hauptabfrage](abweichungsanalyse.csv)
- [Ergebnis der Ursachenanalyse](abweichungsanalyse_moegliche_ursache.csv)

Die gleichnamigen SQL-Dateien zeigen, wie diese Ergebnisse berechnet werden.

## Optional: SQL-Abfragen selbst ausführen

Zum Ausführen der Abfragen wird die SQLite-CLI benötigt. CLI steht für *Command Line Interface* (Kommandozeilenprogramm). Hier ist damit `sqlite3` gemeint, das über ein Terminal wie PowerShell oder Windows Terminal bedient wird. SQLite muss dafür installiert sein.

Im Terminal wird der Repository-Ordner geöffnet. Anschließend wird jeweils **ein Befehl einzeln** ausgeführt:

```sh
sqlite3 -header -csv budgetabweichung_2026.db ".read abweichungsanalyse.sql"
sqlite3 -header -csv budgetabweichung_2026.db ".read abweichungsanalyse_moegliche_ursache.sql"
```

Dabei öffnet `sqlite3` die Datenbankdatei. `-header -csv` zeigt das Ergebnis mit Spaltennamen im CSV-Format; `.read` führt die angegebene SQL-Datei aus. Das Ergebnis erscheint im Terminal und überschreibt die gespeicherten Referenzdateien nicht. Ein Vergleich mit der passenden CSV-Datei ist anschließend möglich.
