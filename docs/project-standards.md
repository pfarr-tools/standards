# Standardanforderungen für neue Projekte

Diese Checkliste fasst die über mehrere Projekte etablierten technischen und
organisatorischen Standards zusammen. Sie ist eine Vorlage: projektspezifische
Entscheidungen (Framework, Dienste, Hosting, Qualitätsgates) werden beim Start
konkretisiert und dokumentiert. Sicherheits-, Datenisolations- und
Nachvollziehbarkeitsregeln gelten grundsätzlich.

## 1. Projektgrundlage und Arbeitsweise

- Ein GitHub-Issue ist die Quelle der Wahrheit für jede Aufgabe. Bestehende
  passende Issues verwenden; andernfalls vor der Umsetzung ein Issue anlegen.
- Issues werden auf Deutsch mit präzisem Titel, Kontext, gewünschtem Verhalten
  und prüfbaren Akzeptanzkriterien geschrieben. Kommentare zum Plan, zur
  Umsetzung und zur Verifikation bleiben ebenfalls auf Deutsch.
- Den abgestimmten Plan im Issue festhalten. Anforderungen und Akzeptanzkriterien
  sollen überprüfbar sein.
- Vor Änderungen Repository-Anweisungen, betroffene Dateien und Git-Status
  prüfen. Bestehende Nutzeränderungen, ungetrackte Dateien, generierte Artefakte
  und lokale Konfiguration erhalten.
- Neue Funktionalität zuerst durch fokussierte Tests beschreiben, dann
  implementieren. Nur für die Änderung relevante Tests und Qualitätsprüfungen
  ausführen; Ergebnisse frisch prüfen, bevor sie als erfolgreich gemeldet werden.
- Deutsche Dokumentation verwendet Umlaute und ß. Technische Bezeichner,
  Dateinamen, URLs und CLI-Optionen bleiben unverändert.
- Commit-Nachrichten verwenden Conventional Commits mit deutscher
  Satzbeschreibung: `<type>(<scope>): <Beschreibung>`. Typen wie `feat`,
  `fix`, `chore`, `build`, `docs` und `test` verwenden; der Scope ist optional.
  Die Beschreibung beginnt großgeschrieben. `fix` endet mit Punkt; `feat`,
  `chore`, `build`, `docs` und `test` enden ohne Punkt. Nur ausdrücklich
  gewünschte Änderungen committen und pushen.
- Der abschließende Commit verweist auf das Issue (`Fixes #N` bei erledigtem
  Issue, `Refs #N` wenn eine externe Bestätigung noch aussteht). Nach
  erfolgreicher Verifikation wird das Issue geschlossen, sofern keine
  abweichende Anweisung oder explizite Bestätigungsschranke gilt.
- Vor dem Merge den Implementierungs- und Verifikationsstand im Issue
  dokumentieren und den Kommentar nach dem Schreiben zurücklesen. GlitchTip-
  Issues werden zusätzlich wechselseitig mit dem GitHub-Issue verknüpft.

## 2. Zentraler Einstiegspunkt

- Betriebs-, Entwicklungs-, Installations-, Datenpflege-, Backup-, Test- und
  Deployment-Aktionen über ein zentrales, versioniertes Projektskript anbieten
  (im Pfarrplaner `./planer`). Keine zweite, konkurrierende Befehlssammlung
  etablieren.
- Das Skript bietet klare Unterbefehle und Hilfe, validiert Argumente,
  Umgebungsvariablen und Voraussetzungen, liefert verständliche Fehler und
  beendet fehlgeschlagene Abläufe mit einem Fehlercode.
- Unterbefehle müssen nichtinteraktiv verwendbar sein. Interaktive Abläufe
  unterstützen sichere Defaults, Validierung, Bestätigung destruktiver Schritte
  und den Abbruch ohne Seiteneffekte. Secrets werden verdeckt abgefragt.
- Verzweigungen für Entwicklung und Produktion werden explizit geroutet. Keine
  Produktionsoperation darf versehentlich durch einen Dev-Default ausgeführt
  werden.
- Shell-Skripte erhalten fokussierte automatisierte Tests; Dispatcher-Tests
  prüfen Routing, Argumente, Fehlerfälle und den Schutz vor falscher Umgebung.

## 3. Bootstrap und UI

- Der Bootstrap richtet eine neue Instanz reproduzierbar ein und ist bei
  Wiederholung idempotent. Er validiert Eingaben, erzeugt sichere Secrets,
  schreibt Konfiguration mit restriktiven Dateirechten und ersetzt vorhandene
  Schlüssel oder Zugangsdaten nicht stillschweigend.
- Einrichtung umfasst je nach Projekt URL/Host, Umgebungsmodus, erste
  Administrator:innen, Datenbank, Storage, Backups, Mail und Monitoring.
  Datenimport oder Restore sind optionale, klar getrennte Pfade mit Dry-Run,
  Zielprüfung und ausdrücklicher Bestätigung.
- Bootstrap-Ausgaben verraten keine Geheimnisse. Nichtinteraktive Installation
  über explizite Defaults/Flags ermöglichen und bei fehlenden zwingenden Werten
  verständlich abbrechen.
- Bei Webanwendungen beginnt die Oberfläche mit einem nachvollziehbaren
  Anwendungsgerüst: responsive Navigation mit Sidebar, klarer Inhaltsfläche,
  aktuellem Navigationszustand, mobil bedienbarer Sidebar und konsistenten
  Komponenten. Tastaturbedienung, Fokuszustände, Beschriftungen und Kontrast von
  Anfang an berücksichtigen.
- UI-Standards: ein konsistentes, wiederverwendbares Komponenten- und
  Designsystem verwenden (im Pfarrplaner Bootstrap/AdminLTE mit vorhandenen
  Vue-/Blade-Komponenten und Material-Design-Icons). Vorhandene Muster für
  Formulare, Modals, Tabellen, Meldungen, Buttons, Abstände und Farben
  wiederverwenden; keine konkurrierenden UI-Bibliotheken oder ad hoc
  Einzellösungen hinzufügen.
- App-Layout mit Topbar, responsiver Sidebar und klar abgegrenztem Hauptbereich
  aufbauen. Navigation zeigt den aktiven Ort, ist nach Berechtigungen gefiltert
  und bleibt per Tastatur und auf schmalen Viewports bedienbar. Tabellen werden
  auf kleinen Bildschirmen kontrolliert horizontal scrollbar; Inhalte werden
  nicht abgeschnitten.
- Interaktionen haben konsistente Lade-, Leer-, Erfolgs-, Fehler- und
  Deaktiviert-Zustände. Validierungsfehler stehen am Feld und in verständlicher
  Sprache. Destruktive Aktionen sind erkennbar und werden bestätigt; Toasts
  allein ersetzen keine dauerhaft sichtbare Statusinformation.
- Oberfläche und Hilfetexte sind standardmäßig auf Deutsch und verwenden
  verständliche Begriffe und korrekte Umlaute. Icons ersetzen keine
  zugänglichen Beschriftungen. Kontrast, Fokus, semantische Überschriften,
  Labels, ARIA-Zustände und Screenreader-Rückmeldungen sind Teil des Designs.
- UI-Änderungen werden anhand des echten Screens/Flows geprüft. Relevante
  Browser-/Dusk-Läufe legen Screenshots und Logs als Artefakte ab; bei
  Layoutänderungen mindestens Desktop- und schmale Viewportzustände prüfen.
- Bootstrap-Seiten und Einrichtungsdialoge erhalten Zustands-, Validierungs-
  und Fehlerdarstellungen sowie Tests der zentralen Abläufe. UI-Entscheidungen
  werden nicht nur in Backend-Defaults versteckt.

## 4. Docker und Umgebungen

- Entwicklung und Produktion sind getrennte, ausdrücklich konfigurierte
  Docker-Compose-Umgebungen mit passenden Images, Diensten, Netzwerken,
  Volumes und Sicherheitsprofilen. Produktionscontainer enthalten keine
  Entwicklungsabhängigkeiten oder unnötigen Build-Werkzeuge.
- Docker ist der reproduzierbare Weg für lokale Laufzeit, Builds, Formatierer,
  Analysewerkzeuge und Tests. Versionen und Images nachvollziehbar pinnen;
  GitHub-Actions-Referenzen auf vollständige Commit-SHAs pinnen und den Tag
  kommentieren.
- Persistente Daten liegen in benannten Volumes oder einem klar definierten
  externen Dienst. Anwendungsdateien nicht ungeprüft im Container-Dateisystem
  oder unter einem lokalen Storage-Pfad ablegen. Ports und Hosts konfigurierbar
  halten.
- Abhängigkeiten über Healthchecks und `depends_on` mit Health-Bedingungen
  absichern. Worker, Scheduler, Datenbank, Cache, Storage und Proxy müssen
  korrekt zusammen starten und wiederhergestellt werden.
- Compose-Netzwerke nach Bedarf trennen: interne Dienste nicht unnötig dem
  Internet aussetzen. Nur erforderliche Dienste erhalten Egress oder
  veröffentlichte Ports. Container laufen mit minimal nötigen Rechten.
- `.env`, `.env.*`, Zugangsdaten, Backups, Dumps, Objektbestände, Laufzeitdaten,
  `vendor/` und `node_modules/` nie committen. Build-Kontexte und `.gitignore`
  entsprechend absichern.
- Konfiguration, Compose-Dateien und Startbefehle werden dokumentiert und
  automatisiert validiert. Lokale Ports nicht hart codieren, wenn sie
  konfigurierbar sein müssen.

## 5. Backup, Wiederherstellung und Datenmigration

- Vor produktiven Updates, Importen, Migrationen oder Restore ist ein aktuelles,
  verifiziertes Backup und ein dokumentierter Rückweg erforderlich.
- Backup-Strategien decken alle zustandsbehafteten Daten ab: relationale
  Datenbank, Objekt-/Dateispeicher und benötigte Konfiguration/Schlüssel.
  Sicherungen verschlüsseln, auf ein unabhängiges Ziel übertragen und
  Aufbewahrung/Rotation festlegen.
- Backup-Befehle unterstützen Erstellen, Auflisten, Prüfen und kontrolliertes
  Wiederherstellen. Restore testet die Sicherung in isolierter Umgebung,
  bewahrt wenn möglich den Zustand vor Restore und löscht oder überschreibt
  keine produktiven Daten ohne klare Zielprüfung und Bestätigung.
- Regelmäßig automatisierte Restore-Tests mit synthetischen Daten ausführen;
  Erfolg anhand wiederhergestellter Daten und Objekte prüfen, nicht nur anhand
  eines Exitcodes.
- Vor Import, Pull, Restore und Migration Zielumgebung, Host und Datenbankname
  explizit anzeigen und verifizieren. Bei Unklarheit abbrechen. Keine Tests mit
  Produktionsdatenbank oder Produktionszugangsdaten.
- Migrationen müssen Neuinstallation und Upgradepfad abdecken. Datenverluste,
  lange Sperren und nicht rückgängig zu machende Schritte dokumentieren.

## 6. Deployment und Releases

- Deployment-Strategie vor dem ersten Release dokumentieren: Image-Herkunft,
  Tag-/Versionsschema, Registry, Zielhosts, Authentifizierung, Reihenfolge,
  Healthcheck, Rollback und Zuständigkeit.
- Bevorzugt unveränderliche, versionierte Images aus CI bauen und veröffentlichen;
  nicht ausschließlich auf `latest` deployen. Ein expliziter lokaler Buildpfad
  darf als eigene Strategie angeboten werden.
- CI baut nach grünen Pflichtgates das Produktionsimage aus dem Release-Tag
  und veröffentlicht es in Docker Hub. Das Image erhält mindestens einen
  unveränderlichen Versions-/Release-Tag; Tag und App-Version müssen
  übereinstimmen. `latest` darf höchstens ein zusätzlicher Komfort-Tag sein,
  nie die einzige Release-Referenz.
- Docker-Hub-Anmeldung erfolgt ausschließlich mit geschützten CI-Secrets bzw.
  einem dedizierten Token mit minimalen Rechten. Build-/Push-Jobs hängen
  explizit von den Qualitäts- und Testjobs ab. PRs aus Forks dürfen keine
  Veröffentlichungszugänge erhalten.
- Build-Metadaten, Zielplattformen, Cache-Nutzung und Image-Scan sind im
  Workflow nachvollziehbar. Deployment referenziert einen konkreten Release-
  Tag oder Image-Digest, nicht stillschweigend einen veränderlichen Tag.
- Release-Pipeline führt Formatierung, Qualitätsgates, Tests und Build aus,
  veröffentlicht erst danach Images und Handbücher und deployt nur über
  geschützte Umgebungen und minimale Deploy-Secrets.
- Multi-Host-Rollouts seriell oder mit begrenzter Parallelität durchführen;
  bei Fehlern stoppen. Vor Update Backup erstellen oder bestätigten
  Backup-Status verlangen. Migrationen, App, Worker und Scheduler in sicherer
  Reihenfolge aktualisieren.
- Nach Start den Healthcheck sowie eine echte Deployment-Smoke-Prüfung
  ausführen (z. B. Health-Endpunkt, Loginseite und geschützte Ansicht). Alte
  Images erst nach erfolgreichem Healthcheck bereinigen; Rollback-Artefakte
  verfügbar halten.
- Versionen, Changelog, Migrationen, Betriebshandbuch und Release-Tag gemeinsam
  pflegen. Release- und Produktionsänderungen erst nach Review der Betriebs-
  und Migrationsdokumentation freigeben.

### Versionierung

- Für fortlaufende Anwendungsreleases das Schema `YYYY.MAJOR.MINOR` nutzen:
  `YYYY` ist das Releasejahr; `MAJOR` und `MINOR` werden nach den
  Projektversionierungsregeln fortgeschrieben. Release-Tags tragen ein
  führendes `v` (zum Beispiel `v2026.22.4`).
- Die Versionsnummer an allen festgelegten Stellen synchron aktualisieren
  (Manifest und Lockfile, Changelog, Container-Metadaten bzw. Build-Konfiguration).
  Release-Commits verwenden `chore(release): VERSION`.

### Pull Requests und Merge nach `main`

- Änderungen gehen über Branch und Pull Request nach `main`; der PR verlinkt
  das Issue und enthält Zusammenfassung, Testnachweise sowie relevante
  UI-Screenshots.
- Merge ist erst erlaubt, wenn Formatierungsprüfung, vollständige
  Qualitätsprüfung und Tests frisch erfolgreich sind. Für den Pfarrplaner sind
  die Mindestgates `./planer dev format:check`, `./planer dev quality` und
  `./planer dev test --no-browser --no-js`; außerdem müssen alle erforderlichen
  CI-, Sicherheits- und Review-Gates des Projekts grün sein.
- Pflichtprüfungen dürfen nicht umgangen werden. Bei Infrastrukturfehlern den
  Merge bis zur erfolgreichen Wiederholung zurückstellen.
- Issue- und Branch-schließende Merges nach Möglichkeit als Squash-Commit
  ausführen. `Fixes #N` nur verwenden, wenn das Issue damit erledigt ist.

## 7. Qualität, Formatierung und Dokumentation

- Eine versionierte Qualitätsreferenz (`QUALITY.md` oder gleichwertig) nennt
  Befehle, Gate-Werte, Baselines, Ausnahmen und den CI-Umfang. Werte werden bei
  Änderungen aktualisiert und nicht als zeitlose Tatsachen behandelt.
- Formatierung ist automatisiert und eindeutig einem Werkzeug zugeordnet.
  Beispielsweise Prettier für JS/Vue/CSS/JSON/YAML, projektspezifischer
  Formatter für Templates und Pint/Formatter für PHP. Formatierer laufen über
  den zentralen Docker-Einstiegspunkt.
- Formatierungsprüfung ist schreibgeschützt. Automatische Änderungen erfolgen
  nur durch einen ausdrücklichen Formatierungsbefehl. Qualitäts- und Analyse-
  Befehle dürfen Code nicht nebenbei ändern.
- Typanalyse, Lint, statische Sicherheitsanalyse, Secret-Scan,
  Workflow-Validierung, Dokumentationsprüfung und relevante Architekturchecks
  als getrennte, nachvollziehbare Gates einrichten. Neue Verstöße nicht durch
  breite Ignore-Regeln oder Baselines verdecken.
- Neue/geänderte öffentliche PHP-Deklarationen erhalten aussagekräftige PHPDoc;
  JS-/Vue-Deklarationen erhalten JSDoc bzw. geprüfte Typverträge. Dokumentation
  ist Teil der Änderung, sobald Installation, Betrieb, API, Sicherheit,
  Storage, Backup, Mail oder Deployment betroffen ist.
- Bedienungsanleitungen aufteilen: Nutzerabläufe, Administration/Betrieb und
  Architektur/API/Erweiterungen. Inhalte über Handbücher hinweg konsistent
  halten.
- Vor Merge auf den Hauptbranch laufen die vollständigen vereinbarten Gates
  frisch und erfolgreich. Feature-Branches dürfen schnelle fokussierte Checks
  verwenden, aber das ersetzt keine Merge-Gates.

### Statische Typanalyse: Backend und Frontend

- Das Ziel ist vollständig typisierter Anwendungscode vom Datenzugriff bis zur
  Oberfläche. Typen werden nicht nur als optionale IDE-Hilfe betrachtet:
  relevante PHP- und Frontend-Dateien müssen in CI analysiert werden.
- PHPStan mit Larastan auf Level 10 (oder dem höchsten sinnvollen Level des
  gewählten Ökosystems) umfasst Anwendung, Routen, Datenbankcode und Tests.
  Tests werden nicht aus der Analyse ausgeschlossen, um Typfehler zu umgehen.
  Projektbezogene strenge Regeln, Deprecation-Regeln und PHPUnit-Erweiterungen
  aktivieren, soweit sie mit dem Framework zusammenarbeiten.
- PHPDoc beschreibt präzise Parameter, Rückgaben, Properties, Generics,
  Collections, Shapes, Exceptions und Seiteneffekte. Framework-Magic wird an
  wenigen zentralen Stellen typisiert bzw. erklärt. `mixed`, unbegründete
  Casts, ungenaue PHPDoc-Typen und dynamische Properties nicht als bequeme
  Flucht aus der Analyse verwenden.
- PHPStan-Baseline standardmäßig leer halten. Keine neuen Befunde durch
  Baseline, breite `ignoreErrors`, `@phpstan-ignore` oder Suppressions
  verstecken. Notwendige Ausnahmen eng auf Regel und Pfad begrenzen,
  technisch begründen, dokumentieren und mit Folgearbeit versehen.
- Ergänzend Taint-/Datenflussanalyse für nicht vertrauenswürdige Eingaben,
  Ausgaben, SQL, Dateipfade, Shell-Aufrufe und Remote-Requests verwenden.
  Sicherheitsbefunde an der Quelle oder Senke beheben und mit Tests absichern.
- Frontend-Code erhält durchgängige Typprüfung: TypeScript im Strict-Modus
  (oder JavaScript mit `checkJs` und vollständigen JSDoc-Verträgen, falls das
  Projekt bewusst bei JS bleibt). Vue-Komponenten, Composables, Stores,
  Event-Handler, API-Antworten und Tests gehören in den Typcheck.
- Zusätzliche TypeScript-Optionen wie `noUncheckedIndexedAccess`,
  `exactOptionalPropertyTypes`, `noImplicitOverride` und
  `noFallthroughCasesInSwitch` aktivieren, soweit der Codebestand sie tragen
  kann. Keine pauschalen `any`-Typen, Type Assertions oder `@ts-ignore`; bei
  unvermeidbaren Bibliotheksgrenzen lokal validieren und die Ausnahme
  begründen.
- Backend-/Frontend-Verträge sind explizit und zentral: Request- und
  Response-Payloads, Validierungsfehler, geteilte Seiten-Props, IDs, Enums und
  optionale Felder konsistent typisieren. Typen nach Möglichkeit aus einem
  stabilen Schema/API-Vertrag generieren; sonst zentrale Definitionen und
  Vertragstests nutzen, die Backend-Payloads gegen Frontend-Typen absichern.
  Doppelte, auseinanderlaufende Typdefinitionen vermeiden.
- Daten aus Netzwerk, Browser-Speicher, Umgebungsvariablen oder dynamischen
  Framework-Schnittstellen gelten zur Laufzeit zunächst als unbekannt. An
  Systemgrenzen validieren/parsen, bevor sie in intern typisierten Code
  gelangen; statische Typen ersetzen keine Laufzeitvalidierung.
- Typanalyse ist ein blockierendes Qualitätsgate. Neue/geänderte Typverträge
  erhalten fokussierte Tests, und Änderungen an gemeinsam genutzten Payloads
  werden auf beiden Seiten geprüft.

## 8. Tests und Isolation

- Jede neue Funktion oder Fehlerkorrektur erhält fokussierte Regressionstests.
  Sicherheitskritische Abläufe brauchen positive und negative Tests sowie
  Berechtigungsprüfungen.
- Tests laufen ausschließlich gegen explizit isolierte Testressourcen. Vor
  Datenbanktests die tatsächlich wirksame Verbindung und den Datenbanknamen
  prüfen. Verbindung zu Dev- oder Produktionsdatenbanken bedeutet Abbruch.
- Jeder Testlauf MUSS eine eigene, ausschließlich für diesen Lauf bestimmte
  Datenbank verwenden. Das gilt auch für schnelle Einzeltests, Tests aus IDEs,
  CI-Jobs, parallele Läufe und Browser-/Dusk-Tests. Bevorzugt eine temporäre
  SQLite-`:memory:`-Datenbank; andernfalls einen dedizierten Namen und Benutzer
  in einer eigens gestarteten Testdatenbank bzw. einem kurzlebigen Compose-
  Projekt verwenden. Niemals eine gemeinsam genutzte Dev-, Staging- oder
  Produktionsdatenbank verwenden. Wenn die Isolation nicht zweifelsfrei
  nachweisbar ist, Test abbrechen.
- Standardtests bevorzugen SQLite `:memory:` oder eine dedizierte, kurzlebige
  Testdatenbank. Repräsentative Tests mit dem Produktionsdatenbanktyp laufen in
  einem separaten Compose-Projekt und eigenem Volume, das nach dem Lauf entfernt
  wird.
- Framework-Reset-Mechanismen wie `RefreshDatabase` niemals mit der normalen
  App-Konfiguration ausführen. Niemals PHPUnit direkt mit ungeprüfter
  Container-Standardkonfiguration starten.
- Neben Unit-/Featuretests relevante Integrations-, Migration-, Backup-Restore-,
  Browser- und Deployment-Smoke-Tests einplanen. Browser/E2E-Tests erhalten eine
  eigene Testumgebung und Testzugänge, die in Dev/Produktion gesperrt sind.
- Dusk-/Browser-Screenshots als überprüfbare Artefakte erzeugen: bei Fehlern
  automatisch Screenshots und Logs sichern; für wichtige UI-Abläufe gezielte
  Screenshots oder visuelle Regressionen im Test-Report bereitstellen. Keine
  echten personenbezogenen Daten oder Produktionsinhalte in Artefakten.
- Tests sind deterministisch, bereinigen ausschließlich ihre eigenen
  Ressourcen und dürfen parallele oder lokale Daten nicht verändern.

## 9. Handbücher und Website-Build

- Handbücher sind versioniert, strukturiert und lokal reproduzierbar baubar.
  Der Build läuft im Docker- bzw. zentralen Skriptworkflow und prüft Links,
  Navigation und notwendige Abhängigkeiten.
- Website- und Dokumentations-Builds in CI ausführen, Artefakte klar
  veröffentlichen und Deployment vom Anwendungsimage entkoppeln, wenn die
  Veröffentlichungszyklen verschieden sind.
- Veröffentlichte Inhalte gegen das gebaute Artefakt und die öffentliche URL
  prüfen. Bei Deployments sicherstellen, dass fehlende oder veraltete
  Unterseiten nicht unbemerkt verschwinden.
- Betriebsänderungen im Administratorhandbuch, Nutzeränderungen im
  Benutzerhandbuch und technische Verträge im Entwickler-/Technikhandbuch
  dokumentieren.

## 10. Monitoring und GlitchTip

- Produktionsfehler zentral mit GlitchTip (oder kompatiblem Sentry-System)
  erfassen. Entwicklung und Produktion durch getrennte Projekte/Umgebungen und
  Tags unterscheidbar halten.
- DSN und Tags über Umgebungsvariablen konfigurieren; keine Zugangsdaten in
  Quellcode, Logs oder Fehlertexte schreiben. Healthchecks und Logs ergänzen
  Fehlertracking, ersetzen es aber nicht.
- Vor einer Fehlerbehebung Ereignisdetails und Stacktrace prüfen. Nur notwendige
  technische Informationen übernehmen; personenbezogene Daten und Secrets
  niemals in Issues, Commits oder Dokumentation kopieren.
- GlitchTip-Issues und GitHub-Issues wechselseitig verlinken. GlitchTip-Fehler
  mit beschriftetem vollständigem Link referenzieren, nicht nur mit `#N`, damit
  keine Verwechslung mit GitHub-Issues entsteht.
- GlitchTip-Issues nicht ohne ausdrückliche Freigabe als gelöst markieren.
  Werden produktive Fehler beobachtet, den betroffenen Produktions- und
  Entwicklungsdatensatz nicht verwechseln.

## 11. Sicherheit und Barrierefreiheit

- Rollen, Mandantengrenzen und Berechtigungen serverseitig durch Policies oder
  gleichwertige Regeln erzwingen. UI-Ausblenden ist keine Autorisierung.
- Eingaben validieren, Ausgaben kontextgerecht escapen, CSRF/CORS/Session-
  Einstellungen bewusst konfigurieren und sichere HTTP-Header setzen.
- Secrets zufällig erzeugen, restriktiv speichern, nie ausgeben und Rotation
  dokumentieren. CI-Secrets nur in geschützten Umgebungen bereitstellen.
- Abhängigkeiten, Dockerfiles und CI-Workflows regelmäßig auf Schwachstellen
  und Fehlkonfigurationen prüfen. Ausnahmen eng begrenzen, begründen und
  nachverfolgen.
- UI von Anfang an mit semantischen Elementen, zugänglichen Labels, Tastatur-
  bedienung, Fokusführung, Kontrast und Alternativtext bauen. Statische und
  browserbasierte A11y-Prüfungen in die Qualitätsgates aufnehmen.

## 12. API-Verträge und Kompatibilität

- Öffentliche APIs, Webhooks und integrationsfähige Payloads erhalten einen
  versionierten, dokumentierten Vertrag mit Schema, Authentifizierung,
  Fehlerformat und Beispielen.
- Änderungen an bestehenden Schnittstellen sind abwärtskompatibel, soweit es
  die Produktanforderungen erlauben. Breaking Changes werden versioniert,
  angekündigt und mit einem Migrationszeitraum versehen.
- Schema- und Vertragstests prüfen sowohl erzeugte Antworten als auch
  akzeptierte Requests. Clienttypen nach Möglichkeit aus dem Schema generieren;
  andernfalls zentrale Typen und Tests gegen echte Backend-Payloads verwenden.
- Webhooks und externe Rückrufe validieren Signaturen, Zeitfenster und
  Wiederholungen. Idempotency Keys oder gleichwertige Verfahren verhindern
  doppelte Seiteneffekte bei Retries.

## 13. Datenlebenszyklus und Datenschutz

- Für jede Datenklasse Zweck, Quelle, Rechts-/Produktgrundlage, Aufbewahrungs-
  dauer, Zugriff, Weitergabe, Export und Löschung dokumentieren.
- Nur Daten erheben, die für den Zweck erforderlich sind. Personenbezogene,
  sensible und geheime Werte in Logs, Telemetrie, Testdaten und Screenshots
  minimieren oder redigieren.
- Aufbewahrungs- und Löschfristen technisch umsetzen und regelmäßig prüfen;
  Löschung muss abhängige Suchindizes, Caches, Exporte und Backups berücksichtigen.
- Datenexport und Kontolöschung als verständliche, autorisierte Abläufe
  entwerfen. Rechtlich erforderliche Ausnahmen und Fristen in der
  Betreiber-/Datenschutzdokumentation benennen.
- Entwicklungs- und Testumgebungen verwenden synthetische oder wirksam
  anonymisierte Daten. Produktionskopien nur über einen dokumentierten,
  freigegebenen und sicheren Prozess nutzen.

## 14. Abhängigkeiten und Lieferkette

- Abhängigkeiten regelmäßig und planbar aktualisieren. Sicherheitsupdates
  zeitnah behandeln; größere Upgrades mit Kompatibilitätstests und
  Migrationsnotizen versehen.
- Neue Pakete benötigen einen nachvollziehbaren Nutzen, aktive Pflege,
  passende Lizenz und akzeptable Sicherheitslage. Keine unnötigen oder
  doppelt vorhandenen Bibliotheken einführen.
- Lockfiles und Container-Basisimages versionieren. Build- und
  Release-Abhängigkeiten nach Möglichkeit pinnen; Herkunft und Integrität
  veröffentlichter Artefakte nachvollziehbar halten.
- Lizenz- und Schwachstellenprüfungen in CI ausführen. Jede Ausnahme benennt
  betroffene Version, Grund, Risiko, Verantwortliche und Ablauf-/Reviewdatum.
- Veraltete Abhängigkeiten, Ausnahmen und Baselines regelmäßig aufräumen;
  Ausnahmen verfallen nicht stillschweigend zu permanenten Regeln.

## 15. Resilienz und externe Dienste

- Für jede Netzwerkoperation Verbindungs- und Antwortzeitlimits setzen.
  Wiederholungen sind begrenzt, mit Backoff/Jitter versehen und auf
  wiederholbare Operationen beschränkt.
- Externe Fehler verständlich und sicher behandeln. Keine sensiblen Details
  an Benutzer:innen ausgeben; Logs und Fehlertracking enthalten genug Kontext
  zur Diagnose, aber keine Secrets.
- Bei zeitweiligen Ausfällen kontrolliert degradieren oder Vorgänge in eine
  persistente Queue stellen. Queues definieren Retry-Limits, Dead-Letter-
  Behandlung, Überwachung und sichere Wiederaufnahme.
- Schreibende Retries müssen idempotent sein oder Duplikate zuverlässig
  erkennen. Nebenläufigkeit, Zeitüberschreitungen und Teilfehler in Tests
  abdecken.
- Rate-Limits, Circuit Breaker oder Backpressure dort einsetzen, wo
  Lastspitzen oder Ausfälle sonst Kaskaden verursachen könnten.

## 16. Betrieb, Logs und Alarmierung

- Strukturierte Logs enthalten Zeit, Schweregrad, Dienst, Umgebung und eine
  Correlation-/Request-ID. Passwörter, Tokens, DSNs, personenbezogene Inhalte
  und vollständige sensible Payloads werden redigiert.
- Fehlertracking, Metriken und Healthchecks ergänzen sich. Readiness und
  Liveness unterscheiden; ein erfolgreicher Prozessstatus darf keine
  unerreichbare kritische Abhängigkeit verschleiern.
- Alarmierungen benennen konkrete Auswirkungen und enthalten einen Link zu
  Dashboard, Logsuche oder Runbook. Schwellenwerte so setzen, dass sie
  handlungsrelevant sind und unnötige Alarmfluten vermeiden.
- Für häufige Störungen, Backup/Restore, Deployment/Rollback und
  Zugangsdatenrotation ein knappes Runbook pflegen. Verantwortlichkeit und
  Eskalationsweg nennen.
- Nach relevanten Ausfällen Ursachen, Auswirkungen und konkrete
  Verbesserungsmaßnahmen dokumentieren; keine personenbezogenen Daten in
  öffentliche Incident-Berichte übernehmen.

## 17. Konfiguration als Schnittstelle

- Umgebungsvariablen, CLI-Optionen, Konfigurationsdateien und Defaults sind
  dokumentierte Schnittstellen. Namen, Wertebereiche, Pflichtstatus und
  Auswirkungen werden zentral beschrieben.
- Konfiguration beim Start früh validieren und bei fehlenden oder ungültigen
  Pflichtwerten mit einer konkreten, geheimnisfreien Meldung abbrechen.
- Änderungen an Namen, Semantik oder Defaults wie API-Änderungen behandeln:
  dokumentieren, Übergangsweg bieten und Deployments koordinieren.
- Secrets von normalen Einstellungen trennen, nur den benötigten Prozessen
  bereitstellen und Rotation ohne unnötige Ausfallzeit ermöglichen.
- Lokale, Test-, Staging- und Produktionsprofile klar unterscheiden;
  unsichere Defaults dürfen nicht unbemerkt in Produktion aktiv sein.

## 18. Architekturentscheidungen und Modulgrenzen

- Größere oder folgenreiche Architekturentscheidungen mit kurzen ADRs
  (Architecture Decision Records) dokumentieren: Kontext, Entscheidung,
  Alternativen und Folgen.
- Module definieren Zuständigkeiten und erlaubte Abhängigkeiten. Fachlogik
  nicht unkontrolliert in UI, Controller, Jobs oder Infrastruktur verteilen.
- Wichtige Modulgrenzen mit Architekturtests oder statischen Checks absichern.
  Ausnahmen sind lokal, begründet und mit einem Abbauplan versehen.
- Gemeinsame Bibliotheken nur bei tatsächlich gemeinsamem Bedarf extrahieren;
  vorzeitige Abstraktionen und zirkuläre Abhängigkeiten vermeiden.

## 19. Maintainer, Support und Schwachstellenmeldungen

- Für Repository und zentrale Module Maintainer oder verantwortliche Teams
  benennen. Ownership-Dateien und Review-Anforderungen aktuell halten.
- CONTRIBUTING-Dokumentation erklärt lokalen Start, Tests, Formatierung,
  Branch-/PR-Ablauf und die erwartete Form von Fehlerberichten.
- Einen privaten Meldeweg für Sicherheitslücken angeben und sensible
  Schwachstellen nicht zuerst in öffentlichen Issues veröffentlichen.
- Supportgrenzen, unterstützte Laufzeit-/Browser-Versionen und
  Sicherheitsupdate-Zeiträume dokumentieren.
- Beiträge und Moderation erfolgen respektvoll; ein kurzer Verhaltenskodex
  und ein klarer Eskalationsweg helfen bei offenen Community-Projekten.

## 20. Projektstart-Checkliste

- [ ] Repository-Regeln und Issue-Prozess festlegen.
- [ ] Deutsche Issue-Vorlage, Conventional-Commit-Regeln, Versionsschema und
      Pull-Request-/Merge-Gates definieren.
- [ ] `./<projekt>`-ähnlichen zentralen Einstiegspunkt mit Hilfe und Tests
      einrichten.
- [ ] Dev-/Prod-Compose, Healthchecks, persistente Volumes und sichere Netze
      definieren.
- [ ] Bootstrap inklusive Secrets, Admin, Backup und nichtinteraktivem Modus
      spezifizieren und testen.
- [ ] UI-Grundgerüst mit responsiver Sidebar und zugänglichen Zuständen bauen.
- [ ] Isolierte Standardtests und Produktionsdatenbank-Paritätstests aufsetzen.
- [ ] Formatierung, statische Analyse, Lint, Sicherheits- und Secret-Scans
      sowie `QUALITY.md` einrichten.
- [ ] PHPStan/Larastan auf strengem Level sowie Strict-Frontend-Typprüfung
      einschalten und Backend-/Frontend-Verträge absichern.
- [ ] Backup-Ziel, Verschlüsselung, Aufbewahrung und Restore-Test festlegen.
- [ ] Release-/Image- und Deploymentstrategie samt Healthcheck und Rollback
      dokumentieren.
- [ ] CI baut das Produktionsimage nach grünen Pflichtgates und veröffentlicht
      versionierte Tags in Docker Hub.
- [ ] Handbuch-Site bauen, in CI prüfen und Deployment dokumentieren.
- [ ] Browser-/Dusk-Testumgebung mit Screenshots und Artefaktaufbewahrung
      einrichten.
- [ ] GlitchTip für getrennte Dev- und Produktionsprojekte konfigurieren.
- [ ] API-/Webhook-Verträge und deren Kompatibilitätstests definieren.
- [ ] Datenklassen, Aufbewahrung, Export und Löschung festlegen.
- [ ] Abhängigkeits-, Lizenz- und Lieferkettenpflege planen.
- [ ] Resilienzverhalten für externe Dienste und Queues definieren.
- [ ] Strukturierte Logs, handlungsrelevante Alerts und Runbooks einrichten.
- [ ] Konfiguration dokumentieren und beim Start validieren.
- [ ] Architekturentscheidungen, Modulgrenzen und Verantwortliche festhalten.
- [ ] Supportweg und vertrauliche Schwachstellenmeldung bereitstellen.
- [ ] Nutzer-, Admin- und Technikdokumentation sowie Sicherheits- und
      Barrierefreiheitstests ergänzen.
