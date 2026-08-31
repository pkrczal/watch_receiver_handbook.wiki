# Ansichten und Messungen

Diese Seite beschreibt alle Ansichten, die während eines aktiven Erfassungszeitraums in der Clinical Wear App zu sehen sind, sowie die verfügbaren Messfunktionen.

## Inhaltsverzeichnis

1. [Start der App](#start-der-app)
2. [Navigation innerhalb der App](#navigation-innerhalb-der-app)
3. [Schritte & Herzfrequenz-Ansicht](#schritte--herzfrequenz-ansicht)
4. [Messungen durchführen](#messungen-durchführen)
   - [Sauerstoffmessung (SpO₂)](#sauerstoffmessung-spo₂)
   - [Temperaturmessung](#temperaturmessung)
5. [Daten & Synchronisierung](#daten--synchronisierung)
6. [Patientendaten löschen](#patientendaten-löschen)
7. [Woran erkenne ich eine erfolgreiche Messung?](#woran-erkenne-ich-eine-erfolgreiche-messung)
8. [Wenn eine Messung nicht möglich ist](#wenn-eine-messung-nicht-möglich-ist)

---

## Start der App

### Gesperrte Ansicht

Wenn du die App startest, siehst du eine gesperrte Ansicht mit folgenden Elementen:

- **App-Name:** „WatchReceiver v1.0"
- **Status:** Zeigt „Zustand: LOCKED"
- **Button:** Ein großer Button mit der Aufschrift „Anmelden"

**Was muss ich tun?**
Drücke auf den Button „Anmelden". Die App verbindet sich mit dem Server und aktiviert die Messungen.

**Woran erkenne ich, dass die Anmeldung erfolgreich war?**
Die App wechselt von der gesperrten Ansicht zu einer aktiven Ansicht mit mehreren Seiten. Diese kannst du durch Wischen nach links oder rechts navigieren.

---

## Navigation innerhalb der App

Nach der Anmeldung kannst du die App durch **Wischen nach links oder rechts** navigieren. Es gibt insgesamt 4 verschiedene Seiten (Ansichten). Oben unten siehst du kleine Punkte, die anzeigen, auf welcher Seite du dich gerade befindest.

**Die 4 Seiten:**

1. **Patientendaten löschen** (Seite 1)
   - Für die Deaktivierung deiner Erfassung
   
2. **Schritte & Herzfrequenz** (Seite 2)
   - Zeigt aktuelle Schritte und Herzfrequenzdaten

3. **Messungen durchführen** (Seite 3) ← *Hier startest du Messungen*
   - Der Button für Sauerstoff- und Temperaturmessungen

4. **Synchronisierungsstatus** (Seite 4)
   - Zeigt Informationen zur Datenübertragung

Du kannst jederzeit zwischen diesen Seiten hin und her wischen.

---

## Schritte & Herzfrequenz-Ansicht

### Wozu dient diese Ansicht?

Diese Ansicht zeigt deine aktuellen Aktivitätsdaten während der aktiven Erfassung.

### Welche Informationen sehe ich?

- **Schritte:** Die Anzahl der Schritte, die die Uhr seit Beginn der Erfassung gezählt hat
- **Aggregate:** Die Anzahl der erfassten Herzfrequenz-Datensätze
- **Verarbeitete Aggregate:** Die Anzahl der Datensätze, die bereits verarbeitet wurden
- **Sperren-Button:** Ein Button am unteren Ende der Ansicht

### Welche Aktion kann ich ausführen?

Du kannst auf den Button **„Sperren"** drücken, um die aktive Erfassung zu beenden und die App zu sperren.

**Warnung:** Bitte verwende diese Funktion nur, wenn du die Erfassung wirklich beenden möchtest!

---

## Messungen durchführen

### Beschreibung der Ansicht

Diese Seite ist die Hauptseite für Messungen. Du siehst hier:

- **Patientennamen:** Der vollständige Name des Patienten, für den die Messung durchgeführt wird
- **Button:** Ein Button mit der Aufschrift **„SpO2 / Temp - Messen"**

🖼️ **Bildplatzhalter:** Screenshot der Messansicht mit dem Button „SpO2 / Temp - Messen" deutlich sichtbar, vor der Messung.

### Sauerstoffmessung (SpO₂)

**Wozu dient diese Messung?**

Die Sauerstoffmessung (SpO₂) misst den Sauerstoffgehalt in deinem Blut. Dieser Wert wird mit Sensoren an der Uhr gemessen.

**Wie starte ich die Messung?**

1. Navigiere zur Messungsseite (die 3. Seite)
2. Drücke auf den Button **„SpO2 / Temp - Messen"**

**Was passiert während der Messung?**

- Die Ansicht ändert sich und zeigt die Nachricht: **„Messung erfolgt ..."** mit animierten Punkten (die Punkte vermehren sich für ca. 1-2 Sekunden)
- Die Uhr arbeitet im Hintergrund

**Wie lange dauert die Messung?**

Die Messung dauert bis zu **30 Sekunden**. Dies ist die maximale Zeit, die die Uhr benötigt, um einen Messwert zu erfassen.

**Was muss ich während der Messung tun?**

⚠️ **Wichtig:** Halte die Uhr während der Messung ruhig!

- Halte dein Handgelenk ruhig und bewegungslos
- Achte darauf, dass die Rückseite der Uhr einen guten Kontakt mit deinem Handgelenk hat
- Vermeide große Bewegungen oder Schütteln

**Woran erkenne ich, dass die Messung erfolgreich war?**

Nach der Messung siehst du eine **Meldung (Toast-Nachricht)** oben oder unten am Bildschirm, die sagt:

**„Messung war erfolgreich!"**

Die Ansicht wechselt dann zurück zur normalen Messungsseite mit dem Button „SpO2 / Temp - Messen".

🖼️ **Bildplatzhalter:** Screenshot der Erfolgsmeldung „Messung war erfolgreich!" deutlich sichtbar.

**Was passiert nach einer erfolgreichen Messung?**

- Der gemessene Sauerstoffwert wird auf der Uhr gespeichert
- Später werden diese Daten an den Server übertragen (siehe Seite „Daten & Synchronisierung")
- Du kannst eine neue Messung starten, indem du erneut auf den Button drückst

**Offener Punkt für Review:** Können mehrere Messungen hintereinander durchgeführt werden, ohne dass eine Wartezeit nötig ist?

---

### Temperaturmessung

**Wozu dient diese Messung?**

Die Temperaturmessung misst die **Hauttemperatur (Objekttemperatur)** und die **Umgebungstemperatur** mit Sensoren an der Uhr.

**Wie starte ich die Messung?**

1. Navigiere zur Messungsseite (die 3. Seite)
2. Drücke auf denselben Button: **„SpO2 / Temp - Messen"**

**Wichtig:** Die Temperaturmessung wird **zusammen mit der Sauerstoffmessung** durchgeführt. Du drückst nur einen Button, aber beide Messungen laufen nacheinander ab.

**Welche Werte werden gemessen?**

- **Objekttemperatur (Hauttemperatur):** Die Temperatur deiner Haut an dem Ort, wo die Uhr anliegt
- **Umgebungstemperatur:** Die Temperatur der Luft um die Uhr herum

**Was passiert während der Messung?**

- Die Ansicht zeigt: **„Messung erfolgt ..."** mit animierten Punkten
- Die Messung läuft automatisch im Hintergrund

**Wie lange dauert die Messung?**

Die Temperaturmessung dauert bis zu **30 Sekunden**, beginnt aber erst **nach** der Sauerstoffmessung.

**Die zeitliche Abfolge:**
1. Zuerst misst die Uhr den Sauerstoffwert (bis zu 30 Sekunden)
2. Danach misst die Uhr die Temperatur (bis zu 30 Sekunden)
3. Insgesamt kann die komplette Messung bis zu **60 Sekunden** dauern

**Was muss ich während der Messung tun?**

⚠️ **Wichtig:** Halte die Uhr während der **gesamten Messung** ruhig!

- Während der Sauerstoffmessung: Halten Sie das Handgelenk ganz ruhig
- Während der Temperaturmessung: Halten Sie weiterhin ruhig still
- Bewege dich nicht, bis die Erfolgsmeldung erscheint

**Woran erkenne ich, dass die Messung erfolgreich war?**

Nach beiden Messungen siehst du die Meldung:

**„Messung war erfolgreich!"**

**Was passiert nach einer erfolgreichen Messung?**

- Beide Messwerte (Sauerstoff und Temperatur) werden auf der Uhr gespeichert
- Die Werte werden später an den Server übertragen
- Du kannst eine neue Messung starten

🖼️ **Bildplatzhalter:** Screenshot der Messansicht während laufender Messung mit „Messung erfolgt ..." Nachricht.

---

## Daten & Synchronisierung

### Wozu dient diese Ansicht?

Diese Seite zeigt den Status der Datenübertragung. Die Uhr sendet die gesammelten Daten regelmäßig an einen Server.

### Welche Informationen sehe ich?

- **Aktion:** Der aktuelle Status der Datenübertragung (z.B. „Synchronisieren", „Warten", etc.)
- **Zeit:** Die nächste geplante Übertragungszeit
- **Versuche:** Wie viele Versuche die Uhr bereits unternommen hat, die Daten zu übertragen
- **Button:** Ein Button „Zurücksetzen" (in seltenen Fällen)

### Was bedeuten die verschiedenen Aktionszustände?

- **Synchronisieren:** Die Uhr sendet gerade Daten an den Server
- **Warten:** Die Uhr wartet auf den nächsten Übertragungszeitpunkt
- **Fehler:** Es gab ein Problem bei der Übertragung (z.B. keine Internetverbindung)

**Offener Punkt für Review:** Welche Datenmenge wird pro Übertragung synchronisiert?

---

## Patientendaten löschen

### Wozu dient diese Ansicht?

Mit dieser Ansicht kannst du deine Erfassung beenden und alle lokalen Patientendaten von der Uhr löschen.

### Welche Informationen sehe ich?

- Ein großer **roter Button** mit der Aufschrift **„Löschen"**
- Um den Button herum ein Kreis, der sich langsam füllt

### Welche Aktion kann ich ausführen?

Um die Daten zu löschen, musst du den roten Button **gedrückt halten** (nicht nur kurz antippen).

### Wie lange muss ich den Button gedrückt halten?

Du musst den Button für **10 Sekunden** gedrückt halten. Der Kreis um den Button füllt sich während dieser Zeit. Der Button zeigt auch die verbleibende Zeit in Sekunden an.

### Was passiert während des Löschens?

Während du den Button hältst, siehst du:
- Der Kreis füllt sich allmählich
- Der Button zeigt die verbleibende Zeit an (z.B. „9 s", „8 s", etc.)
- Nach 10 Sekunden ändert sich der Text zu **„Fertig"**

🖼️ **Bildplatzhalter:** Screenshot des roten Löschen-Buttons in verschiedenen Stadien (zu Beginn, in der Mitte, und kurz vor Abschluss).

### Woran erkenne ich, dass das Löschen erfolgreich war?

Nach erfolgreichem Löschen:
- Du siehst die Meldung: **„Patientendaten wurden gelöscht!"**
- Die App wechselt zurück zur **gesperrten Ansicht**
- Du siehst wieder den Button „Anmelden"

**Warnung:** Nach dem Löschen werden alle lokalen Daten von der Uhr entfernt. Stelle sicher, dass die Daten vorher synchronisiert wurden!

**Offener Punkt für Review:** Können gelöschte Daten wiederhergestellt werden?

---

## Woran erkenne ich eine erfolgreiche Messung?

### Visuelles Zeichen

Nach einer Sauerstoff- oder Temperaturmessung erscheint eine **Erfolgsmeldung (Toast-Nachricht)** mit folgendem Text:
Messung war erfolgreich!

Diese Meldung erscheint oben oder unten am Bildschirm und verschwindet nach wenigen Sekunden von selbst.

### Nach der Meldung

- Die Ansicht wechselt zurück zur normalen Messungsseite
- Der Button „SpO2 / Temp - Messen" ist wieder verfügbar
- Du kannst eine neue Messung starten

### Speicherung der Daten

Wenn eine Messung erfolgreich ist, werden die Werte **automatisch in der Datenbank der Uhr gespeichert**. Du musst nichts Weiteres tun.

---

## Wenn eine Messung nicht möglich ist

### Fehlerhafte Messung

Falls die Messung **fehlschlägt**, siehst du eine **Fehlermeldung (Toast-Nachricht)** mit einer erklärenden Meldung.

### Häufige Fehlermeldungen und deren Ursachen

| Fehlermeldung | Ursache | Was tun? |
|---|---|---|
| **Das Gerät wurde während der Messung bewegt. Bitte halte das Gerät ruhig.** | Du hast dein Handgelenk während der Messung bewegt | Halte die Uhr beim nächsten Versuch ganz ruhig |
| **Die Signalqualität ist zu niedrig. Bitte positioniere das Gerät neu.** | Die Uhr sitzt nicht richtig am Handgelenk oder der Sensor hat keinen guten Kontakt | Passe die Position der Uhr an und versuche es erneut |
| **Die Messung hat zu lange gedauert. Bitte versuche es erneut.** | Die Messung konnte nicht innerhalb von 30 Sekunden abgeschlossen werden | Warte einige Sekunden und starte eine neue Messung |
| **Dieser Sensor wird auf deinem Gerät nicht unterstützt.** | Deine Uhr hat keinen Sensor für diese Messung | Kontaktiere IMI, wenn diese Nachricht unerwartet erscheint |
| **Eine erforderliche Berechtigung fehlt. Bitte überprüfe die App-Berechtigungen.** | Der App wurden nicht alle notwendigen Berechtigungen erteilt | Überprüfe die App-Berechtigungen in den Uhr-Einstellungen |
| **Es ist keine Internetverbindung verfügbar.** | Die Uhr ist nicht mit dem Internet verbunden (nur für Synchronisierung relevant) | Stelle sicher, dass deine Uhr mit WLAN oder Bluetooth verbunden ist |

### Was muss ich bei Fehlern tun?

1. Lies die Fehlermeldung sorgfältig durch
2. Behebe das Problem, das in der Meldung genannt wird (z.B. Uhr ruhig halten)
3. Versuche die Messung erneut
4. Wenn der Fehler wiederholt auftritt, kontaktiere IMI

**Offener Punkt für Review:** Gibt es eine maximale Anzahl von Messungsversuchen pro Tag oder pro Stunde?

---

## Zusätzliche Informationen

### Berechtigungen

Die App benötigt die folgenden Berechtigungen, um Messungen durchzuführen:
- Zugriff auf Sensoren am Handgelenk (Sauerstoff, Temperatur)
- Internetzugang (für Datenübertragung)
- Standort (für klinische Kontextinformationen)

### Datenschutz

Alle gemessenen Daten werden verschlüsselt auf der Uhr gespeichert. Nur während der Synchronisierung werden sie an einen Server übertragen.
