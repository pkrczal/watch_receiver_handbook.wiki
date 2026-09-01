# Einen Erfassungszeitraum anlegen

Diese Anleitung beschreibt den tatsächlichen Ablauf in Watch Receiver von der Eingabe einer Fallnummer bis zu einem neu angelegten Erfassungszeitraum.

## Voraussetzungen

- Sie sind im Watch Receiver angemeldet.
- Für den gewünschten Patienten liegt eine gültige Fallnummer vor.
- Mindestens ein Datenerfassungsgerät ist im System konfiguriert und aktiviert.
- Für den Patienten existiert noch kein nicht gesperrter Erfassungszeitraum.

## Schritt 1: Patient über die Fallnummer auswählen

1. Öffnen Sie im Dashboard die Aktion **Neuer Patient** oder in der Patientenliste die Aktion **Patient registrieren / öffnen**.
2. Tragen Sie im Feld **Fallnummer** die Fallnummer des gewünschten Patienten ein.
3. Klicken Sie auf **Patient registrieren / öffnen**.

🖼️ Bildplatzhalter: Screenshot des Eingabefelds für die Fallnummer und der dazugehörigen Aktion.

Hinweis: Die Anfrage kann mehrere Sekunden dauern. Wenn eine gültige Fallnummer nicht gefunden wird, warten Sie etwa 1 Minute und versuchen Sie es erneut.

## Schritt 2: Patientendaten prüfen

1. Nach erfolgreicher Eingabe öffnet sich automatisch die Detailansicht des Patienten.
2. Prüfen Sie dort mindestens folgende Angaben:
   - Vorname
   - Nachname
   - Fallnummer
   - Patienten-ID
   - Geburtsdatum
3. Prüfen Sie zusätzlich den Status **PMS-Aktualität**.

Die Patientendaten werden beim Registrieren des Patienten automatisch über die Fallnummer geladen. Beim Öffnen der Patientendetails wird außerdem geprüft, ob eine Aktualisierung aus dem PMS erforderlich ist.

🖼️ Bildplatzhalter: Screenshot der geladenen Patientendaten vor der Bestätigung.

Hinweis: Prüfen Sie vor dem Fortfahren, ob Name und Geburtsdatum zum gewünschten Patienten gehören.

## Schritt 3: ClinicalWear-Uhr auswählen

1. Wechseln Sie im Patientenbereich **Erfassungszeitraum** auf **Erfassungszeitraum erstellen**.
2. Falls Sie den Ablauf über das Dashboard von einer Gerätekachel aus gestartet haben, ist die Uhr möglicherweise bereits vorausgewählt.
3. Falls keine Uhr vorausgewählt ist, wählen Sie im Feld **Datenerfassungsgerät** eine aktive ClinicalWear-Uhr aus.

Es ist immer eine Uhr erforderlich. Ohne ausgewähltes Datenerfassungsgerät kann der Erfassungszeitraum nicht erstellt werden.

🖼️ Bildplatzhalter: Screenshot der Auswahl der ClinicalWear-Uhr.

Hinweis: Wenn keine aktive Uhr auswählbar ist, kann kein Erfassungszeitraum angelegt werden.

## Schritt 4: Zeitraum festlegen

1. Tragen Sie **Startdatum und -zeit** ein.
2. Tragen Sie **Enddatum und -zeit** ein.

Erforderlich sind genau diese Angaben:

- Startdatum und -zeit
- Enddatum und -zeit
- Datenerfassungsgerät

Weitere Optionen sind in diesem Schritt nicht vorhanden.

Standardmäßig setzt die Oberfläche beim Öffnen der Maske einen Startzeitpunkt auf den aktuellen Zeitpunkt und einen Endzeitpunkt eine Stunde später. Diese Werte können angepasst werden.

🖼️ Bildplatzhalter: Screenshot der Eingabe von Start- und Endzeitpunkt.

Hinweis: Das Enddatum darf nicht vor dem Startdatum liegen.

## Schritt 5: Erfassungszeitraum erstellen

1. Prüfen Sie im Kopf der Seite noch einmal, ob der richtige Patient angezeigt wird.
2. Klicken Sie auf **Erfassungszeitraum erstellen**.

Für den Benutzer sichtbare Validierungen:

- Startdatum ist erforderlich.
- Enddatum ist erforderlich.
- Das Enddatum darf nicht vor dem Startdatum liegen.
- Ein Patient muss ausgewählt sein.
- Eine ClinicalWear-Uhr muss ausgewählt sein.
- Wenn das ausgewählte Datenerfassungsgerät bereits von einem anderen Erfassungszeitraum verwendet wird, wird die Erstellung abgelehnt.
- Wenn für den Patienten bereits ein nicht gesperrter Erfassungszeitraum vorhanden ist, ist die Erstellung nicht verfügbar.

Nach erfolgreicher Erstellung öffnet Watch Receiver automatisch die Detailansicht des neu angelegten Erfassungszeitraums. Der neue Erfassungszeitraum wird zunächst lokal mit dem Status **Ausstehend** angelegt.

🖼️ Bildplatzhalter: Screenshot des erfolgreich angelegten Erfassungszeitraums.

## Schritt 6: Prüfen, ob der Erfassungszeitraum aktiv ist

1. Öffnen Sie in der Detailansicht des neu angelegten Erfassungszeitraums den Bereich **Aktionen**.
2. Prüfen Sie den angezeigten Status des Erfassungszeitraums.

Direkt nach der Erstellung ist der Erfassungszeitraum noch nicht aktiv. Damit er aktiv wird, muss anschließend die Aktion **Auf Remote übertragen** ausgeführt werden. Erst danach kann der Erfassungszeitraum in den Status **Aktiv** wechseln.

Hinweis: Die erfolgreiche lokale Erstellung allein startet die Erfassung noch nicht auf der Uhr.

## Wenn die Erstellung nicht möglich ist

- **Fallnummer nicht gefunden:** Für die angegebene Fallnummer wurde kein Patient gefunden.
- **Patientendaten derzeit nicht verfügbar:** Die Patientendatenquelle ist momentan nicht erreichbar.
- **Keine aktive Uhr verfügbar:** Ohne aktives Datenerfassungsgerät ist keine Erstellung möglich.
- **Uhr bereits belegt:** Das ausgewählte Datenerfassungsgerät wird bereits von einem anderen Erfassungszeitraum verwendet.
- **Erstellung gesperrt:** Für diesen Patienten ist bereits ein nicht gesperrter Erfassungszeitraum vorhanden.
- **Ungültige Eingaben:** Fehlende Zeitangaben oder ein Endzeitpunkt vor dem Startzeitpunkt verhindern die Erstellung.

## Bilder

Nur anonymisierte Beispieldaten verwenden.

- 🖼️ Bildplatzhalter: Screenshot des Eingabefelds für die Fallnummer und der dazugehörigen Aktion.
- 🖼️ Bildplatzhalter: Screenshot der geladenen Patientendaten vor der Bestätigung.
- 🖼️ Bildplatzhalter: Screenshot der Auswahl der ClinicalWear-Uhr.
- 🖼️ Bildplatzhalter: Screenshot der Eingabe von Start- und Endzeitpunkt.
- 🖼️ Bildplatzhalter: Screenshot des erfolgreich angelegten Erfassungszeitraums.
