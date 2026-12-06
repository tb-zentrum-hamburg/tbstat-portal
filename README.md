# tbstat-portal

Passwortgeschütztes Statistikportal des Tuberkulose-Zentrums Hamburg zur TB-Surveillance 2000–2025 (Schwerpunkt 2017–2025) (verschlüsselte Single-File-HTML-Seiten, AES-256-GCM).

**Aktuelle Version: v1.8** (06.12.2026)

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
- v1.4 (04.12.2026): Hauptorgan nach Klärung in der Akte bei zwei Fällen auf Lunge korrigiert (150/A/2021, 045/M/2025): Lunge 1.149 Fälle (77,4 %), Lymphknoten extrathorakal 115, Pleura 61 (Organdiagramm in `tbhhstat`). Versionsnummer auf den Anmeldeseiten auf 1.4.
- v1.5 (04.12.2026): Nacherfassung eingearbeitet: Infektiosität der Lungen-TB 2019–2022 neu (111: 429, 112: 414, 128: 165; Basis 1.306), Pleura 62 (007/M/2019), Geburtsland 080/M/2022 Deutschland (Deutschland 2022: 24, Afghanistan 2022: 25). Hinweis: Abschnitt „Erkrankungszeit nach Einreise“ und Infektiosität bei Obdachlosen stehen weiter auf dem früheren Datenstand.
- v1.6 (04.12.2026): Abschnitte „Screeningpotenzial bei eingewanderten Kindern“ (100 Kinder <15 J., 39 nicht in D geboren, Ukraine 7 Fälle), „Erkrankungszeit nach Einreise“ (n=723, Median 5 J., Mittelwert 9,5 J.) und Infektiosität bei Obdachlosen (111: 46,5 %, 112: 42,0 % der Lungen-TB 2019–2025) neu aus der bereinigten Excel berechnet; gelöschte Einreisejahre bei in Deutschland Geborenen berücksichtigt.
- v1.7 (05.12.2026): Neuer Abschnitt „01b Langzeitverlauf 2000–2025“ in `tbhhstat` (dunkle und helle Fassung): Fälle, Inzidenz, Geschlecht, Altersgruppen und Organ für 2000–2016 ergänzt (Basis: `Statistik_2000-2025_neu_2_1_updated_anonym.xlsx`, Blatt „Verlauf 2000-2025“, 3.487 Fälle 2000–2016). Mit Hinweis, dass die Daten 2000–2016 nachträglich aus den digitalen Akten extrahiert sind, sowie zum Bruch 2016/2017, zu den Zensus-Brüchen der Bevölkerungszahlen und zum fehlenden Organ 2017. Die übrigen Abschnitte (2017–2025) sind unverändert. Versionsnummer auf den Anmeldeseiten aller zehn Dateien auf 1.7 angehoben, Verschlüsselung der beiden `tbhhstat`-Dateien mit neuem IV erneuert.
- v1.8 (06.12.2026): Abschnitt „01b Langzeitverlauf 2000–2025“ in `tbhhstat` (dunkle und helle Fassung) um soziale Merkmale ergänzt: Anteil obdachloser Patienten 2001–2025 (2001–2016 Akten, Anteil an Fällen mit Angabe; 2017–2025 Fallliste, Anteil an allen Fällen) sowie Anteil mit schädlichem Alkoholgebrauch und Drogenkonsum 2001–2016 (Basis: Blatt „Soziales 2000-2025“). Hinweis zu unterschiedlichen Quellen und Definitionen, zum Bruch 2016/2017 und zur fehlenden Datenlage ab 2017. Übrige Abschnitte unverändert. Versionsnummer auf den Anmeldeseiten aller zehn Dateien auf 1.8 angehoben, Verschlüsselung der beiden `tbhhstat`-Dateien mit neuem IV erneuert.
