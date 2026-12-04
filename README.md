# Pfarr.tools Projektstandards

Eine wiederverwendbare Grundlage für neue Softwareprojekte: Arbeitsweise,
Benutzeroberflächen, Architektur, Typisierung, Tests, Betrieb, Sicherheit und
Veröffentlichung.

## Einstieg

- [Vollständige Projektstandards](docs/project-standards.md) – maßgebliche
  Anforderungen und Projektstart-Checkliste.
- [Mitwirken](CONTRIBUTING.md) – Änderungen vorschlagen und prüfen.

Die Vorgaben sind als Standardbasis gedacht. Beim Projektstart werden
Framework-, Hosting- und Produktentscheidungen konkretisiert und dokumentiert.
Sicherheits-, Datenisolations- und Qualitätsgates dürfen nicht stillschweigend
abgesenkt werden. Abweichungen sollen begründet, eng begrenzt und überprüfbar
sein.

## Grundsätze

- Issues, Pläne und Commit-Beschreibungen werden auf Deutsch geführt.
- Jeder Testlauf verwendet eine eigene, isolierte Datenbank.
- Backend und Frontend erhalten durchgängige statische Typprüfung.
- Releases werden nach bestandenen Qualitäts- und Testgates versioniert gebaut.
- CI veröffentlicht Produktionsimages mit konkreten Release-Tags in Docker Hub.
- Produktive Änderungen benötigen ein verifiziertes Backup und einen
  dokumentierten Rollback-Pfad.

## Pflege

Standards werden über Issues und Pull Requests geändert. Jede Änderung enthält
Begründung, betroffene Anforderungen und eine Prüfung auf Widersprüche zur
übrigen Referenz. Projektprofile dürfen ergänzen und verschärfen; weichere
Anforderungen müssen sichtbar begründet werden.
