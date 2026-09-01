# Meldungen und Problemlösung auf der Uhr

Diese Seite beschreibt nur Meldungen und Zustände, die in der Wear-OS-App tatsächlich sichtbar sind. Gruppiert ist nach der Frage: **Was bedeutet das für mich, und was soll ich tun?**

## Häufige Meldungen

### „Zustand: GESPERRT“
- **Was sieht der Benutzer?** Die Startansicht mit `WatchReceiver v1.0`, `Zustand: GESPERRT` und dem Button `Anmelden`.
- **Bedeutung:** Die App ist nicht aktiv.
- **Was kann ich tun?** Auf `Anmelden` tippen.
- **Wann Hilfe anfordern?** Wenn die App trotz Anmeldung sofort wieder gesperrt wird.

### „Anmelden“
- **Was sieht der Benutzer?** Der Button zum Aktivieren der App.
- **Bedeutung:** Hier beginnt die aktive Nutzung mit Patientendaten und Messungen.
- **Was kann ich tun?** Tippen, wenn du die App nutzen willst.
- **Wann Hilfe anfordern?** Wenn die Aktivierung wiederholt fehlschlägt.

### „Patient: …“
- **Was sieht der Benutzer?** Der aktuelle Patientenname auf der Messungsseite.
- **Bedeutung:** Es ist ein aktiver Referenzpunkt geladen.
- **Was kann ich tun?** Nichts, außer prüfen, ob der angezeigte Name passt.
- **Wann Hilfe anfordern?** Wenn ein falscher Name angezeigt wird.

### „Messung erfolgt …“
- **Was sieht der Benutzer?** Eine laufende Messung mit animierten Punkten.
- **Bedeutung:** Die Messung läuft gerade.
- **Was kann ich tun?** Uhr ruhig halten und warten.
- **Wann Hilfe anfordern?** Wenn die Anzeige sehr lange stehen bleibt oder immer wieder abbricht.

🖼️ Bildplatzhalter: Screenshot der Meldung „Messung erfolgt …“ auf der Uhr. Die Meldung und die mögliche Benutzeraktion sollen vollständig sichtbar sein.

### „Messung war erfolgreich!“
- **Was sieht der Benutzer?** Eine Erfolgs-Toastnachricht.
- **Bedeutung:** Die Messung wurde abgeschlossen und gespeichert.
- **Was kann ich tun?** Nichts.
- **Wann Hilfe anfordern?** Nicht nötig, außer die Messung klappt trotzdem nicht zuverlässig.

### „Keine aktiven Patientendaten zum Löschen vorhanden.“
- **Was sieht der Benutzer?** Eine kurze Info nach dem Löschen.
- **Bedeutung:** Es ist keine aktive Erfassung bzw. kein aktiver Patient geladen.
- **Was kann ich tun?** Nichts, außer später erneut prüfen.
- **Wann Hilfe anfordern?** Wenn du sicher bist, dass ein aktiver Patient geladen sein müsste.

### „Umfrage deaktiviert!“
- **Was sieht der Benutzer?** Eine Info nach erfolgreicher Deaktivierung.
- **Bedeutung:** Die aktive Umfrage wurde beendet.
- **Was kann ich tun?** Nichts.
- **Wann Hilfe anfordern?** Nur wenn die Umfrage trotz Meldung weiter aktiv erscheint.

### „Patientendaten wurden gelöscht!“
- **Was sieht der Benutzer?** Eine Erfolgs-Toastnachricht nach dem Löschen.
- **Bedeutung:** Die lokalen Patientendaten wurden entfernt.
- **Was kann ich tun?** Nichts.
- **Wann Hilfe anfordern?** Wenn die Daten danach noch sichtbar sind.

### „Deaktivierung fehlgeschlagen (Serverfehler)!“
- **Was sieht der Benutzer?** Eine Fehlermeldung beim Löschen.
- **Bedeutung:** Die Umfrage konnte serverseitig nicht beendet werden.
- **Was kann ich tun?** Später erneut versuchen.
- **Wann Hilfe anfordern?** Wenn die Meldung wiederholt erscheint oder die App danach sofort wieder sperrt.

### „Löschen“ → Countdown → „Fertig“
- **Was sieht der Benutzer?** Einen roten Löschknopf, eine Sekundenanzeige während des Haltens und danach `Fertig`.
- **Bedeutung:** Das Löschen wird per langem Drücken ausgelöst.
- **Was kann ich tun?** Den Button gedrückt halten, bis `Fertig` erscheint.
- **Wann Hilfe anfordern?** Wenn der Countdown nie startet oder das Löschen nicht auslöst.

🖼️ Bildplatzhalter: Screenshot der Löschansicht auf der Uhr. Der rote Button, der Countdown und die mögliche Benutzeraktion sollen vollständig sichtbar sein.

## Wenn eine Messung nicht funktioniert

Diese Meldungen können während der aktiven Messung erscheinen:

- **„Eine erforderliche Berechtigung fehlt. Bitte überprüfe die App-Berechtigungen.“**  
  Gib die Berechtigungen frei und starte die Messung erneut.

- **„Dieser Sensor wird auf deinem Gerät nicht unterstützt.“**  
  Das ist auf diesem Gerät nicht lösbar. Auf einem anderen Gerät messen oder Hilfe anfordern.

- **„Die Messung hat zu lange gedauert. Bitte versuche es erneut.“**  
  Nochmals messen und die Uhr ruhig halten.

- **„Das Gerät wurde während der Messung bewegt. Bitte halte das Gerät ruhig.“**  
  Neu messen und den Arm still halten.

- **„Die Signalqualität ist zu niedrig. Bitte positioniere das Gerät neu.“**  
  Uhr neu anlegen und erneut messen.

- **„Die Messung wurde abgebrochen.“**  
  Noch einmal starten, wenn das nicht absichtlich war.

- **„Ungültige Messdaten. Bitte versuche es erneut.“**  
  Neu messen; die Aufnahme war technisch nicht brauchbar.

- **„Der Sensor ist vorübergehend nicht verfügbar. Bitte versuche es später erneut.“**  
  Später noch einmal versuchen.

## Wenn Verbindungs- oder Systemprobleme auftreten

- **„Es ist keine Internetverbindung verfügbar.“**  
  Verbindung prüfen; ohne Netz gehen Serverfunktionen nicht.

- **„Der Server ist nicht erreichbar!“**  
  Später erneut versuchen.

- **„Die Serveranfrage hat zu lange gedauert. Bitte IMI kontaktieren!“**  
  Nicht nur erneut versuchen, sondern Hilfe anfordern.

- **„Ungültige Antwort vom Server. Bitte IMI kontaktieren!“**  
  Das ist kein Benutzerfehler.

- **„Die Authentifizierung ist fehlgeschlagen. Bitte IMI kontaktieren!“**  
  Der Zugang kann nicht hergestellt werden.

- **„Die Umfrage ist abgelaufen!“**  
  Die aktive Sitzung ist nicht mehr gültig; die App sperrt sich.

- **„Ein Datenbankfehler ist aufgetreten!“**  
  Nichts selbst reparieren; Hilfe anfordern.

- **„Beschädigte Daten wurden erkannt. Bitte IMI kontaktieren!“**  
  Sofort Hilfe anfordern.

- **„Ein unerwarteter Fehler ist aufgetreten. Bitte IMI kontaktieren!“**  
  Ebenfalls Hilfe anfordern.

## Wenn keine Messdaten vorhanden sind

Es gibt **keine eigene Meldung** mit genau diesem Wortlaut. In der aktuellen UI sieht man dann eher Platzhalter wie `---` oder Zähler mit `0`.

Wenn eine Messung zwar lief, aber keine brauchbaren Werte entstanden sind, erscheint stattdessen die passende Fehlermeldung wie **„Ungültige Messdaten. Bitte versuche es erneut.“**

## Wenn die App nicht gefunden wird

Auf der Uhr gibt es dafür **keine eigene Meldung** in dieser App. Wenn du die App nicht öffnen kannst, liegt das Problem außerhalb der sichtbaren Meldungen auf der Uhr.

## Hintergrundstatus und Wartung

Auf der Seite für die Hintergrundaufgabe siehst du:

- **„Aktion: Eingereiht“** – die Aufgabe wartet noch.
- **„Aktion: Wird ausgeführt“** – die Aufgabe läuft gerade.
- **„Aktion: Erfolgreich abgeschlossen“** – der letzte Lauf war erfolgreich.
- **„Aktion: Fehlgeschlagen“** – der Lauf war nicht erfolgreich.
- **„Aktion: Blockiert“** – die Aufgabe kann im Moment nicht starten.
- **„Aktion: Abgebrochen“** – der Lauf wurde beendet.
- **„Aktion: Unbekannt“** – kein klarer Status verfügbar.

### „Zurücksetzten“ / „Wird zurückgesetzt ...“
- **Was sieht der Benutzer?** Den Reset-Button auf der Wartungsseite.
- **Bedeutung:** Die Hintergrundaufgabe wird gerade neu gestartet.
- **Was kann ich tun?** Warten, bis der Status wieder normal ist.
- **Wann Hilfe anfordern?** Wenn der Reset lange hängen bleibt.

Außerdem kann dort `Zeit: --` erscheinen, wenn kein nächster Laufzeitpunkt bekannt ist.

## Wann sollte ich Hilfe anfordern?

Hilfe solltest du anfordern, wenn:

- eine Server-, Authentifizierungs-, Datenbank- oder Datenkorruptionsmeldung wiederholt erscheint,
- die App nach dem Anmelden sofort wieder gesperrt wird,
- eine Messung trotz korrekter Haltung und Berechtigungen nicht funktioniert,
- die Meldung `Die Serveranfrage hat zu lange gedauert. Bitte IMI kontaktieren!` erscheint,
- du die aktive Umfrage nicht beenden oder löschen kannst.

## Support

Bei wiederholten Problemen: **IMI kontaktieren**.
