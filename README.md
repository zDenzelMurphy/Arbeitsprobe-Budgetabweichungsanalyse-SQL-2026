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

## Ergebnisse und Abfragen nachvollziehen

Die gespeicherten Ergebnisse lassen sich direkt in GitHub oder einem Tabellenprogramm ansehen:

- [Ergebnis der Hauptabfrage](abweichungsanalyse.csv)
- [Ergebnis der Ursachenanalyse](abweichungsanalyse_moegliche_ursache.csv)

Die SQL-Dateien dokumentieren, wie die Werte berechnet werden. Die CSV-Datensätze lassen sich auch in andere relationale Datenbanken importieren. Die bereitgestellte Datenbankdatei ist im SQLite-Format; die SQL-Abfragen sind für SQLite geschrieben und benötigen in anderen Datenbanksystemen gegebenenfalls kleinere Syntaxanpassungen.
