# Geplänkel – Demo mit vier Spielmodi

Eine kleine, offlinefähige Web-App für den Spieleabend mit **3 bis 12 Personen**. Das Handy dient als digitaler Spielleiter. Die eigentlichen Hinweise und Antworten werden **mündlich** gegeben.

## Start

Öffne `index.html` in einem Browser oder veröffentliche sie mit GitHub Pages. Es sind keine Server, Benutzerkonten, Bibliotheken oder Internetzugriffe nötig.

## Die vier Modi

### Wortstich

Ein geheimer Begriff wird den aktiven Erklärern einzeln gezeigt. Das erste Team gibt einen Hinweis mit **genau einem Wort** und hat einen Rateversuch. Danach wechselt das Team. Wer das Wort errät, bekommt einen Punkt. Die Startreihenfolge rotiert.

Varianten:
- **Klassisch:** ein Punkt für den Treffer.
- **Blitz:** je zehn Sekunden für Hinweis und Rateversuch; Timer von der App.
- **Risiko:** leicht = ein Punkt, mittel = zwei Punkte, schwer = drei Punkte. Die ausgewählte Schwierigkeit gilt für beide Teams.
- **Chaos:** jede dritte Runde eine zusätzliche Hinweisregel (mündlich einzuhalten).

Kategorien, zufällige Kategorie und Schwierigkeitsgrade sind wählbar. Mit drei Spielern oder im Modus „Jeder für sich“ erklärt eine Person, alle übrigen dürfen raten; der erste richtige Rater bekommt den Punkt.

### Bauchgefühl

Die Erklärer sehen **dieselbe geheime Zahl von 0 bis 10**. Alle hören dann ein bis drei zufällige Fragen aus **unterschiedlichen Themenbereichen**. Jeder Erklärer nennt mündlich zu jeder Frage ein Beispiel, das nach eigener Einschätzung zur geheimen Zahl passt. Anschließend tippen die Rater ihre Schätzungen nacheinander und verdeckt ein.

- Exakt getroffen: **3 Punkte**
- Eine Zahl daneben: **2 Punkte**
- Zwei Zahlen daneben: **1 Punkt**
- Weiter entfernt: **0 Punkte**

Die Anzahl der Fragen kann auf 1, 2 oder 3 festgelegt werden. Bei „Automatisch“ bestimmt die Schwierigkeit der ersten zufälligen Frage die Anzahl (1 bis 3). Keine feste Kategorieauswahl, bewusst bunt gemischt. Beide Teams können Punkte bekommen.

### Unikat

Eine Person ist **Dirigent** und bekommt eine Frage. Sie gibt ihre geheime Antwort ein. Die anderen denken sich jeweils eine Antwort aus und sagen sie anschließend laut. Dann wird die Antwort des Dirigenten gezeigt. Wer **genau dasselbe** oder sinngleich geantwortet hat, scheidet aus. Die Gruppe entscheidet manuell über Übereinstimmungen; die App markiert ausgeschiedene Personen.

Die Fragen werden ungefähr alle zwei Durchgänge enger. Spätestens nach zehn Fragen endet die Partie; wenn mehrere überleben, teilen sie sich das Ergebnis. Bei einer Revanche wechselt der Dirigent. Keine Teamaufteilung.

### Kopfkino

Ein Erklärer sieht für höchstens **15 Sekunden** eine der **16 enthaltenen Originalillustrationen**. Danach verschwindet das Bild. Die Person beschreibt es mündlich einem Mitspieler. Anschließend stellt die App **drei Detailfragen**. Die Antworten werden ausgesprochen; die App zeigt auf Wunsch die Lösung und die Gruppe markiert „Richtig“ oder „Falsch“. Jede richtige Antwort bringt einen Punkt. In Teams wechselt das aktive Team von Runde zu Runde; im Einzelmodus erhalten Erklärer und Rater jeweils dieselbe Punktzahl.

## Spielerzahlen und Teams

- **3–12 Personen**.
- „Jeder für sich“ oder **2 bis 4 Teams** (mindestens zwei Personen pro Team).
- Ungerade Spielerzahlen sind möglich (z. B. fünf Personen: 3 gegen 2).
- Rollen von Erklärern und Ratenden rotieren bei Teams automatisch.
- Teams können gemischt werden.

## Bedienelemente

- **Menü → Runde abbrechen**: ohne Punkte zur Rundenauflösung bzw. bei Unikat zur nächsten Frage.
- **Menü → Partie beenden**: Partie vorzeitig mit vorhandenem Punktestand beenden.
- **Revanche**: gleiche Einstellungen, neuer Spielstart.
- **Spielstatistik**: Ergebnisse bleiben lokal im verwendeten Browser gespeichert (localStorage). Sie werden nicht zwischen Geräten synchronisiert.

## GitHub Pages – bisheriges Repository aktualisieren

1. Lade `index.html` in dein bestehendes Repository **direkt ins Hauptverzeichnis** hoch und ersetze dort die bisherige `index.html`.
2. Optional: Ersetze auch `README.md`.
3. Die GitHub-Pages-Einstellung bleibt `main` und `/(root)`.
4. Nach der Veröffentlichung öffnest du den GitHub-Pages-Link, **nicht** die Repository-Dateiansicht.
5. Falls eine alte Version angezeigt wird: Seite neu laden, am Rechner ggf. mit `Strg + F5`.

**Wichtig:** Nicht die ZIP-Datei selbst hochladen. Sie vorher entpacken und die Dateien aus dem ZIP-Archiv hochladen.

## Technischer Umfang der Demo

Die Anwendung besteht vollständig aus einer einzelnen HTML-Datei inklusive CSS, JavaScript und Vektorillustrationen. Sie benötigt keine externen Assets. Die Bildrätsel verwenden bewusst stilisierte Illustrationen statt Fotos. Echte Online-Räume, Accounts, automatische Spracherkennung und automatische semantische Auswertung sind **nicht** enthalten.

Die Implementierung wurde mit automatisierten Browser-Tests in Chromium geprüft. Ein Test auf deinem iPhone oder dem Siemens-GitHub-Pages-Server ist damit nicht ersetzt.
