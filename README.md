# tbstat-portal

Passwortgeschütztes Statistikportal des Tuberkulose-Zentrums Hamburg zur TB-Surveillance 2017–2025 (verschlüsselte Single-File-HTML-Seiten, AES-256-GCM).

**Aktuelle Version: v1.3** (04.12.2026)

## Dateien

- `index.html`, `tbhhstat.html`, `tbhhmap.html`, `tbhhrki.html`, `tbhh2025.html`: dunkle Fassung
- `*_hell.html`: helle Fassung derselben Seiten
- Die öffentliche Kurzfassung ohne Passwort liegt im Repository `tbstat-dashboard`.

## Versionierung

- Schema `vHAUPT.NEBEN` wie im Repository `tbstat-dashboard`: Jede inhaltliche Änderung erhöht die Nebennummer (v1.0, v1.1, v1.2 …). Die Hauptnummer steigt nur bei grundlegendem Umbau.
- Die Version steht auf der Anmeldeseite jeder Datei (unten) und als Git-Tag `vX.Y` am jeweiligen Commit.
- Jede Änderung erhält einen Eintrag im Changelog und eine Commit-Nachricht der Form `Portal vX.Y: Kurzbeschreibung`.
- Dunkle und helle Fassung werden immer gemeinsam geändert und tragen dieselbe Versionsnummer.

## Changelog

- v1.0 (14.11.2026): Versionierung eingeführt. Ausgangsstand mit den Seiten `index`, `tbhhstat`, `tbhhmap`, `tbhhrki` und `tbhh2025` in dunkler und heller Fassung.
- v1.1 (14.11.2026): Versionsnummer auf der Anmeldeseite aller zehn Dateien (dunkle und helle Fassung) ergänzt. Git-Tags eingeführt.
- v1.2 (03.12.2026): Datenstand von `tbhhstat` (dunkle und helle Fassung) auf die bereinigte Excel `Statistik_ab_2017_neu_2_1_updated_anonym.xlsx` gebracht: Inzidenz 2022 (8,5) und 2023 (11,1), Medianalter 2019 und 2025 (38,5), Infektiosität (112: 60 in 2020, 46 in 2022, 63 in 2025; doppelt markierte Fälle zählen nur als 111), Geburtsland (Deutschland und häufige Länder), Anlass der Diagnose und Altersgruppen der Kinder (n=45 und n=55). Versionsnummer auf den Anmeldeseiten aller zehn Dateien auf 1.2 gesetzt. `tbhhmap`, `tbhhrki`, `tbhh2025` und `index` sind inhaltlich unverändert.
- v1.3 (04.12.2026): Kommentartexte und Kennzahlenkarten im Abschnitt „Anlass der Diagnosestellung“ von `tbhhstat` (dunkle und helle Fassung) an die Diagrammdaten angeglichen (Basis n=1.726): Umgebungsuntersuchung 137 Fälle (7,9 %, Kinder 57 %), § 36 IfSG gesamt 154 Fälle, GU Geflüchtete/Asyl 3,4 %, JVA 2,5 %, JVA + Obdachlose 4,1 %, undifferenzierte GU-Aufnahmen 2017 24 Fälle (1,4 %), Symptomabklärung Erwachsene 68,3 % und Kinder 40,0 %. Versionsnummer auf den Anmeldeseiten aller zehn Dateien auf 1.3 gesetzt. Übrige Seiten inhaltlich unverändert.
- v1.5 (04.12.2026): Nach Klärung in der Akte ist 080/M/2022 in Deutschland geboren (vorher Afghanistan): Deutschland 2022 jetzt 24 Fälle, Afghanistan 2022 jetzt 25 (Länderverlauf, Länder-Matrix, Deutschland-vs.-Ausland in `tbhhstat`). Abschnitt „Erkrankungszeit nach Einreise“ ist weiter auf dem früheren Datenstand. Versionsnummer auf 1.5.
