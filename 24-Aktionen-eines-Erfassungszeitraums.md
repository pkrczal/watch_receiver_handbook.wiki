# Aktionen eines Erfassungszeitraums

Diese Seite dokumentiert die Aktionen, die im aktuellen normalen Benutzer-UI der Detailansicht eines Erfassungszeitraums sichtbar sind.

> Wichtige Abgrenzung: Im aktuellen System sind im normalen Detailbereich nur die folgenden sechs Aktionsbuttons sichtbar: "Auf Remote übertragen", "Lokal sperren", "Dauer verlängern", "Remote deaktivieren", "Hochladen in EDC" und "Lokal löschen".
>
> Aktionen wie "Daten synchronisieren" oder "Automatisches Polling jetzt ausführen" existieren im Code als Backend-/UI-Mechanismen, sind aber im Standardbenutzer-UI nicht sichtbar und deshalb hier nicht als normale Anwenderaktion beschrieben.

## Bildplatzhalter: Aktionsbereich eines aktiven Erfassungszeitraums

![Bildplatzhalter: Aktionsbereich eines aktiven Erfassungszeitraums. Alle für normale Benutzer sichtbaren Aktionen sollen erkennbar sein.](images/erfassungszeitraum-aktionsbereich-placeholder.png)

## Bildplatzhalter: Bestätigungsdialog für "Remote deaktivieren"

![Bildplatzhalter: Bestätigungsdialog für "Remote deaktivieren". Text und Schaltflächen vollständig sichtbar.](images/erfassungszeitraum-deaktivieren-dialog-placeholder.png)

## Bildplatzhalter: Bestätigungsdialog für "Lokal löschen"

![Bildplatzhalter: Bestätigungsdialog für "Lokal löschen". Text und Schaltflächen vollständig sichtbar.](images/erfassungszeitraum-lokal-loeschen-dialog-placeholder.png)

---

## 1) Auf Remote übertragen

### Anzeigename der Aktion

Auf Remote übertragen

### Wofür ist die Aktion gedacht?

Der Erfassungszeitraum wird nach der Erstellung zunächst lokal vorbereitet. Diese Aktion überträgt den Erfassungszeitraum an die konfigurierte Remote-Middleware / das passende ClinicalExchange-Gerät, damit dort der Erfassungszeitraum aktiv werden kann.

### Wann kann ich sie verwenden?

Nur für Erfassungszeiträume im passenden lokalen Startzustand:

- PENDING
- PUSH_FAILED_RETRYABLE

Zusätzlich muss der Status von Clinical Exchange als erreichbar gelten. Wenn der Backend-Status unbekannt oder der Dienst nicht erreichbar ist, ist der Button deaktiviert.

### Warum kann der Button ausgegraut sein?

Mögliche Gründe:

- Der Erfassungszeitraum ist nicht mehr in einem erlaubten Zustand (nicht PENDING / nicht PUSH_FAILED_RETRYABLE)
- Clinical Exchange ist aktuell nicht erreichbar
- Der Status von Clinical Exchange wurde noch nicht ermittelt
- Ein anderer laufender Vorgang blockiert die Aktion

### Was passiert nach dem Anklicken?

Der Frontend-Button startet den Remote-Push. Im Backend wird der Erfassungszeitraum in den Remote-Push-Prozess überführt und an die Remote-Middleware gesendet. Bei Erfolg wird der lokale Zustand entsprechend auf den aktiven Remote-Zustand gebracht.

### Muss ich die Aktion bestätigen?

Nein. Es gibt keinen eigenen Bestätigungsdialog vor der Ausführung.

### Woran erkenne ich Erfolg?

- Ein Erfolgshinweis erscheint als Benachrichtigung
- Die Statusanzeige des Erfassungszeitraums wird auf den passenden aktiven Zustand aktualisiert
- Die Detailansicht lädt nach der Mutation neu

### Was sollte ich bei einem Fehler tun?

- Prüfen, ob Clinical Exchange erreichbar ist
- Prüfen, ob der Erfassungszeitraum noch im erlaubten Zustand ist
- Die Aktion erneut versuchen, wenn der Remote-Dienst kurzzeitig nicht erreichbar war
- Bei wiederholten Fehlern den Admin / Support kontaktieren

---

## 2) Lokal sperren

### Anzeigename der Aktion

Lokal sperren

### Wofür ist die Aktion gedacht?

Damit wird der Erfassungszeitraum lokal gesperrt, sobald er noch nicht auf das Remote-System übertragen wurde. Das verhindert spätere Änderungen am lokalen Erfassungszeitraum in diesem Status.

### Wann kann ich sie verwenden?

Nur im Status PENDING.

### Warum kann der Button ausgegraut sein?

Mögliche Gründe:

- Der Erfassungszeitraum ist bereits nicht mehr im Status PENDING
- Ein anderer laufender Vorgang blockiert die Aktion

### Was passiert nach dem Anklicken?

Der Backend-Aufruf setzt den Erfassungszeitraum lokal auf LOCKED. Danach wird die Detailansicht neu geladen.

### Muss ich die Aktion bestätigen?

Nein. Es gibt keinen separaten Bestätigungsdialog.

### Woran erkenne ich Erfolg?

- Erfolgsbenachrichtigung mit neuem Status
- Der Statusbadge wechselt auf LOCKED
- Die Detailansicht zeigt den aktuellen Zustand sofort neu an

### Was sollte ich bei einem Fehler tun?

- Prüfen, ob der Erfassungszeitraum tatsächlich noch im Status PENDING ist
- Keine weitere Aktion ausführen, bis der Zustand erneut geladen wurde
- Wenn der Fehler wiederholt auftritt, Support/Log prüfen

---

## 3) Dauer verlängern

### Anzeigename der Aktion

Dauer verlängern

### Wofür ist die Aktion gedacht?

Wenn der Erfassungszeitraum noch aktiv ist, kann sein Enddatum nachträglich verlängert werden, damit die Datenerfassung noch weiter läuft.

### Wann kann ich sie verwenden?

Nur für aktive Erfassungszeiträume.

Zusätzlich gilt die technische Obergrenze: Das neue Enddatum darf nicht mehr als sieben Tage nach dem Erstellungszeitpunkt liegen.

### Warum kann der Button ausgegraut sein?

Mögliche Gründe:

- Der Erfassungszeitraum ist nicht ACTIVE
- Clinical Exchange ist nicht erreichbar
- Der Erfassungszeitraum ist bereits in einem anderen Status, in dem eine Verlängerung nicht erlaubt ist
- Ein anderer laufender Vorgang blockiert die Aktion

### Was passiert nach dem Anklicken?

Es öffnet sich ein Dialog. Dort kann ein späteres Enddatum gewählt werden. Nach Bestätigung wird die Verlängerung an den Backend-Service gesendet und das Enddatum des Erfassungszeitraums aktualisiert.

### Muss ich die Aktion bestätigen?

Ja. Es gibt einen eigenen Dialog mit einem Auswahlfeld für das neue Enddatum und den Schaltflächen "Abbrechen" und "Verlängerung speichern".

### Woran erkenne ich Erfolg?

- Erfolgshinweis: Das Enddatum wurde erfolgreich verlängert
- Neuer Endzeitpunkt wird in der Detailansicht angezeigt
- Der Status bleibt aktiv, sofern die Aktion erfolgreich war

### Was sollte ich bei einem Fehler tun?

- Prüfen, ob der Erfassungszeitraum wirklich aktiv ist
- Das neue Enddatum muss später als das aktuelle Enddatum liegen
- Das Enddatum darf die maximale Verlängerung nicht überschreiten
- Wenn die Auswahl ungültig ist, den Wert korrigieren und erneut versuchen

---

## 4) Remote deaktivieren

### Anzeigename der Aktion

Remote deaktivieren

### Wofür ist die Aktion gedacht?

Damit wird die Datenerfassung auf dem Remote-Gerät / in der Remote-Middleware beendet. Diese Aktion ist das Gegenstück zur Aktivierung des Erfassungszeitraums im Remote-System und ist bewusst irreversible im Sinne der Remote-Ordnung.

### Wann kann ich sie verwenden?

Für aktive oder sonst noch nicht final abgeschlossene Erfassungszeiträume, soweit der Zustand eine Remote-Deaktivierung zulässt. Ein offenbarender Teil der Logik verhindert den Aufruf in Zuständen wie LOCKED, DEACTIVATED_BY_USER, DEACTIVATED_BY_SYSTEM_EXPIRED oder PENDING/PUSHING.

### Warum kann der Button ausgegraut sein?

Mögliche Gründe:

- Der Erfassungszeitraum ist in einem Zustand, der eine Deaktivierung nicht zulässt
- Clinical Exchange ist nicht erreichbar oder unbekannt
- Ein anderer laufender Vorgang blockiert die Aktion

### Was passiert nach dem Anklicken?

Nach Klick erscheint ein Bestätigungsdialog. Nach Bestätigung wird der Remote-Erfassungszeitraum deaktiviert. Im Backend läuft dabei auch eine abschließende EDC-Übertragung mit, sofern dafür Daten vorliegen; danach wird der Ablauf im lokalen Zustand weitergeführt.

### Muss ich die Aktion bestätigen?

Ja. Vor dem Aufruf erscheint ein Bestätigungsdialog mit Hinweistext, Statuszusammenfassung und Bestätigungsbutton.

### Woran erkenne ich Erfolg?

- Erfolgshinweis: "Remote-Erfassungszeitraum erfolgreich deaktiviert"
- Status aktualisiert sich auf den passenden deaktivierten Zustand
- Die Detailansicht zeigt den neuen Zustand nach dem Neu laden an

### Was sollte ich bei einem Fehler tun?

- Prüfen, ob Clinical Exchange erreichbar ist
- Prüfen, ob der Erfassungszeitraum nicht schon final deaktiviert wurde
- Wenn der Remote-Server nicht erreichbar war, später erneut versuchen
- Nicht erneut mehrfach hintereinander klicken, solange der Vorgang noch läuft

> Wichtig: Diese Aktion betrifft die Remote-Deaktivierung, nicht das lokale Löschen aus dem Watch Receiver.

---

## 5) Hochladen in EDC

### Anzeigename der Aktion

Hochladen in EDC

### Wofür ist die Aktion gedacht?

Diese Aktion lädt die erfassten Daten des Erfassungszeitraums direkt in das externe Datenerfassungssystem / EDC hoch. Das ist eine andere Funktion als "Auf Remote übertragen": Erstes betrifft die Bereitstellung des Erfassungszeitraums an die Remote-Middleware, zweites betrifft den Upload der tatsächlichen Datenerfassung in das EDC.

### Wann kann ich sie verwenden?

Nur für aktive Erfassungszeiträume.

### Warum kann der Button ausgegraut sein?

Mögliche Gründe:

- Der Erfassungszeitraum ist nicht ACTIVE
- Es gibt aktuell keine passenden EDC-Upload-Bedingungen für den Zustand
- Ein anderer laufender Vorgang blockiert die Ausführung

### Was passiert nach dem Anklicken?

Der Backend-EDC-Upload wird gestartet. Dabei werden die für den Erfassungszeitraum vorhandenen Daten an das EDC übergeben. Der Upload-Status wird in der Detailansicht bzw. als Ergebnis mitgeteilt.

### Muss ich die Aktion bestätigen?

Nein. Es gibt keinen normalen Bestätigungsdialog für diese Aktion.

### Woran erkenne ich Erfolg?

- Erfolgs- oder Informationsbenachrichtigung mit EDC-Status
- Ergebnisbereich zeigt den erfolgreichen Upload bzw. den finalen State
- Wenn ein Dateiname / Upload-Objekt zurückkommt, erscheint dieser im Ergebnis

### Was sollte ich bei einem Fehler tun?

- Prüfen, ob EDC erreichbar und konfiguriert ist
- Prüfen, ob der Erfassungszeitraum noch ACTIVE ist
- Wenn kein Upload möglich ist, die Datei / den Fehlercode beachten und erneut versuchen
- Bei wiederholten Fehlern den Systemadministrator kontaktieren

> Wichtig: "Auf Remote übertragen" und "Hochladen in EDC" sind bewusst unterschiedliche Funktionen und dürfen nicht verwechselt werden.

---

## 6) Lokal löschen

### Anzeigename der Aktion

Lokal löschen

### Wofür ist die Aktion gedacht?

Diese Aktion markiert den Erfassungszeitraum nur lokal als gelöscht. Sie entfernt ihn aus der normalen lokalen Liste, lässt aber den Datenbankeintrag im Watch Receiver erhalten. Sie deaktiviert den Erfassungszeitraum nicht automatisch im Remote-System.

### Wann kann ich sie verwenden?

Wenn der Erfassungszeitraum nicht bereits lokal als gelöscht markiert ist und nicht aktiv ist. Wenn er aktiv ist, muss er zuerst remote deaktiviert werden.

### Warum kann der Button ausgegraut sein?

Mögliche Gründe:

- Der Erfassungszeitraum ist bereits aktiv
- Der Erfassungszeitraum ist bereits lokal als gelöscht markiert
- Der Remote-Zustand des Erfassungszeitraums ist unklar
- Ein anderer laufender Vorgang blockiert die Aktion

### Was passiert nach dem Anklicken?

Nach Bestätigung wird nur der lokale Status auf DELETED gesetzt. Der Erfassungszeitraum verschwindet aus der gewöhnlichen lokalen Liste. Die Remote-Seite bleibt unverändert, falls nicht zusätzlich "Remote deaktivieren" ausgeführt wird.

### Muss ich die Aktion bestätigen?

Ja. Es erscheint ein Bestätigungsdialog mit Warnhinweisen.

### Woran erkenne ich Erfolg?

- Erfolgsbenachrichtigung mit der lokalen Löschung
- Der Erfassungszeitraum erscheint nicht mehr in der normalen lokalen Ansicht
- Die Detailansicht bleibt nach der Löschung nicht mehr geöffnet, falls der Nutzer dorthin navigiert war

### Was sollte ich bei einem Fehler tun?

- Prüfen, ob der Erfassungszeitraum aktiv ist; falls ja, zuerst remote deaktivieren
- Wenn der Aktionstext auf "Remote-Zustand unklar" verweist, die Remote-Statuslage prüfen
- Nicht erneut auslösen, bis der aktuelle Status neu geladen wurde

---

## Was im normalen Benutzer-UI nicht enthalten ist

Diese Aktionen sind im aktuellen normalen UI nicht sichtbar und deshalb nicht Teil dieses Handbuchs:

- Daten synchronisieren
- Automatisches Polling jetzt ausführen
- Remote-Daten laden
- Remote-Daten anzeigen
- Debug-/Dev-Tools-Aktionen unter Feature-Flags

Diese Funktionen sind technisch vorhanden, aber nicht Teil der normalen Anwenderoberfläche und daher nicht als Standardaktion für den Benutzer dokumentiert.

---

## Kurzfazit

Im aktuellen normalen Benutzer-UI ist der Erfassungszeitraum in der Detailansicht hauptsächlich durch diese sechs Aktionen steuerbar:

1. Auf Remote übertragen
2. Lokal sperren
3. Dauer verlängern
4. Remote deaktivieren
5. Hochladen in EDC
6. Lokal löschen

Die wichtigste Unterscheidung ist dabei:

- "Auf Remote übertragen" = Erfassungszeitraum wird an die Remote-Middleware übergeben
- "Hochladen in EDC" = Erfasste Daten werden in das EDC-System geladen

Beide Aktionen sind technisch und fachlich verschieden und sollten nicht als dieselbe Funktion verstanden werden.
