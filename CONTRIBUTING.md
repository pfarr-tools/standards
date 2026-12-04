# Mitwirken

## Änderungen vorschlagen

1. Ein passendes GitHub-Issue auf Deutsch eröffnen oder ein bestehendes Issue
   verwenden.
2. Problem, gewünschtes Ergebnis und prüfbare Akzeptanzkriterien beschreiben.
3. Den abgestimmten Vorschlag im Issue festhalten, bevor größere Änderungen
   umgesetzt werden.
4. Einen Branch und Pull Request erstellen. Der PR verlinkt das Issue und
   erläutert Auswirkungen auf andere Abschnitte.

## Schreibregeln

- Deutsche Prosa verwendet Umlaute und ß. Dateinamen, Codebezeichner, URLs und
  CLI-Optionen bleiben technisch korrekt.
- Anforderungen sollen eindeutig und prüfbar sein. Empfehlungen als solche
  kennzeichnen; zwingende Muss-Regeln ausdrücklich formulieren.
- Keine projektgebundenen Zugangsdaten, personenbezogenen Daten oder
  Produktionsdetails eintragen.
- Bei Querverweisen relative Markdown-Links verwenden und Zielpfade prüfen.
- Neue Ausnahmen begründen, begrenzen und mit einem Review- oder Ablaufdatum
  versehen.

## Prüfung und Merge

- Vor dem PR `git diff --check` ausführen und alle geänderten Links prüfen.
- Die vollständigen Standards auf doppelte, widersprüchliche oder veraltete
  Vorgaben gegenlesen.
- Commits folgen Conventional Commits mit deutscher Beschreibung. Für einen
  Issue-schließenden Commit `Fixes #N` verwenden.
- Nach erfolgreicher Prüfung den Umsetzungs- und Verifikationsstand im Issue
  dokumentieren. Merge nach `main` nur bei grünen Pflichtprüfungen und Reviews.
