# Übezimmer – gemeinsame Arbeitsregeln

Diese Regeln gelten für alle Assistenzsysteme, die an diesem Repository arbeiten. Das Übezimmer dient der musikalischen Ausbildung; Entwicklung ist Mittel zum Zweck.

## Rollen und Entscheidungswege

- Claude führt den laufenden, individuellen Übeplan und die bestehende Wochenkontrolle. ChatGPT prüft den Lernweg und die Aussagekraft der Ergebnisse kritisch, in der Regel einmal im Monat.
- Es gibt genau einen aktiven Lehrplan und ein gemeinsames Kompetenzprofil. Keine konkurrierenden Tagespläne.
- Der Lernende entscheidet über Zielkonflikte, größere Richtungswechsel und die Freigabe zur Übernahme von App-Änderungen.
- Beide Assistenten dokumentieren relevante Entscheidungen so, dass der jeweils andere sie anhand der freigegebenen Daten nachvollziehen kann. Übereinstimmung der KIs ersetzt keinen Nachweis des Lernerfolgs.
- Individuelle Wochenpläne dürfen im privaten Datenspeicher innerhalb der ausdrücklich autorisierten Unterrichtsaufgabe angepasst werden; dafür ist kein App-Code-Pull-Request nötig. Eine fehlende Berechtigung wird nicht umgangen.

## Entwicklungsfokus bis einschließlich 31. Januar 2027

Die Baupause dient dem regelmäßigen Üben. Keine neue Architektur, umfangreiche Refactorings, neuen Übungsserien oder zusätzlichen Gamification-Module.

Ausgenommen sind nur kleine, geprüfte Änderungen für:

1. Fehler, die Üben oder Datensicherheit beeinträchtigen.
2. Bessere Erfassung konkreter Fehlermuster beim Akkordklang (Soll-Akkord, Antwort und Übungskontext).
3. Freiwillige, sehr kurze Rückmeldung zu Schwierigkeit und Freude am Üben.

Auch Ausnahmen werden einzeln besprochen und in einem eigenen Pull Request geprüft. Pro Woche höchstens eine inhaltliche Änderung am Unterricht; Änderungen und Gründe werden privat dokumentiert. Nach dem 31. Januar wird die Priorisierung neu abgestimmt, nicht automatisch ein Umbau gestartet.

## Git-Workflow

1. Vor Beginn den aktuellen Stand von `main`, diese Datei, [DIDAKTIK.md](DIDAKTIK.md) und offene Pull Requests prüfen.
2. Eine klar abgegrenzte Aufgabe mit Zweck und Abnahmekriterien vereinbaren; einen eigenen, kurzlebigen Branch von aktuellem `main` verwenden.
3. Nur ein Assistent bearbeitet gleichzeitig App-Code, insbesondere die zentrale `index.html`. Offene PRs, Zuständigkeit und mögliche Konflikte vor einer Bearbeitung prüfen; bei Kollision pausieren und abstimmen.
4. Kleine, nachvollziehbare Commits erstellen. Fremde Änderungen nicht ungeprüft überschreiben; kein Force-Push auf gemeinsame Branches.
5. Änderungen per Pull Request vorlegen, möglichst zunächst als Entwurf. Zweck, betroffene Dateien, Risiken, Tests und gegebenenfalls Datenkompatibilität beschreiben.
6. Der andere Assistent kann anhand des Diffs prüfen. Den produktiven Branch `main` erst nach Freigabe durch den Lernenden aktualisieren. Bei Konflikten oder unklaren Testergebnissen nicht zusammenführen.
7. Die Anwendung passend zum Änderungstyp prüfen (Hörübungen, MIDI, iOS/Chrome, Speicherung/Abgleich). Nicht tatsächlich geprüfte Hardware- oder Browserpfade ausdrücklich kennzeichnen.

## Daten und Sicherheit

- Das Repository `uebezimmer` ist öffentlich, einschließlich Branches, Commit-Historie, Issues und Pull Requests. Hier stehen nur allgemeines didaktisches Konzept, Arbeitsregeln und App-Code.
- Persönliche Fortschrittswerte, Zeitreihen, Aufnahmen, Kompetenzprofile, Motivationsantworten und individuelle Wochenberichte bleiben im privaten Repository `uebezimmer-daten` bzw. lokal in der App. Zugriff nur nach ausdrücklicher Autorisierung und in dem dafür nötigen Umfang.
- Keine Zugangstoken, Passwörter, personenbezogenen Rohdaten oder privaten Übungsinhalte in öffentliche Dateien, Logs, Issues, PRs oder Commit-Nachrichten schreiben.
- Gespeicherten Lernfortschritt und bestehende Datenformate erhalten. Datenmigrationen nur nach vorheriger Abstimmung, mit Sicherung und überprüfbarer Rückfallmöglichkeit.
- Regelmäßige Auswertungen erfolgen über die dafür eingerichteten, autorisierten Abläufe. Eine bloße Rollenbeschreibung startet keine Hintergrundüberwachung.

## Maßstab

Musikalischer Fortschritt und tatsächlich nutzbare Übezeit sind wichtiger als neue Funktionen. Wenn eine Änderung dazu nicht beiträgt, wird sie zurückgestellt.
