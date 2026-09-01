# Sperren, Entsperren und Hintergrundverhalten

Diese Seite beschreibt nur das Verhalten, das im aktuellen Projekt eindeutig sichtbar ist.

## Die wichtigsten Unterschiede

| Situation | Was das für dich bedeutet |
|---|---|
| **Bildschirm ist aus / Uhr ist gesperrt** | Die Uhr ist nicht sichtbar. Das bedeutet nicht automatisch, dass die Erfassung beendet ist. |
| **ClinicalWear-Anwendung ist nicht sichtbar** | Die App ist nicht im Vordergrund. Das bedeutet nicht automatisch, dass sie gestoppt wurde. |
| **Erfassungszeitraum ist beendet** | Der aktive Zeitraum für den Patienten ist abgelaufen oder vom System als nicht mehr aktiv bewertet. |
| **Datenerfassung wurde tatsächlich gestoppt** | Die App wurde gesperrt oder der aktive Zeitraum wurde ungültig und die App wurde daraufhin gesperrt. |

## Was passiert im Alltag?

### Wenn das Display ausgeht
Wenn die Uhr dunkel wird, läuft die ClinicalWear-App nicht automatisch aus.  
Wenn du die App vorher aktiviert hattest, bleibt die Erfassung im Hintergrund weiter aktiv.

### Wenn die Uhr automatisch gesperrt wird
Die automatische Gerätesperre ist **nicht dasselbe** wie das Beenden der ClinicalWear-Erfassung.  
Solange die App nicht ausdrücklich gesperrt wurde, ist sie weiterhin aktiv.

### Wenn die Uhr später wieder entsperrt wird
Nach dem Entsperren bleibt die App in ihrem bisherigen Zustand:

- **war die App aktiv**, bleibt sie aktiv
- **war die App gesperrt**, bleibt sie gesperrt

Ein reines Entsperren startet nichts neu.

### Wenn die Anwendung nicht mehr sichtbar im Vordergrund ist
Die Erfassung wird dadurch nicht automatisch beendet.  
Die App kann weiterlaufen, auch wenn du sie gerade nicht siehst.

### Wenn die Anwendung erneut geöffnet wird
Wenn die App aktiv war, kommst du wieder in die ClinicalWear-App.  
Wenn die App gesperrt war, siehst du wieder die gesperrte Ansicht.

🖼️ **Bildplatzhalter:** ClinicalWear-App während eines aktiven Erfassungszeitraums kurz bevor die Uhr gesperrt wird.

🖼️ **Bildplatzhalter:** Ansicht unmittelbar nach dem erneuten Entsperren bzw. erneuten Öffnen der App.

## Antworten aus Benutzersicht

**Muss ich die App ständig geöffnet lassen?**  
Nein.

**Muss das Display ständig eingeschaltet bleiben?**  
Nein.

**Was passiert nach dem erneuten Entsperren?**  
Die App bleibt in ihrem bisherigen Zustand. Ein Entsperren allein startet nichts neu.

**Wo lande ich nach dem erneuten Öffnen?**  
In der ClinicalWear-App im aktuellen Zustand der Sitzung.

**Muss ich etwas erneut starten?**  
Nur dann, wenn die App gesperrt wurde.

**Was sollte ich tun, wenn die App nach dem Entsperren nicht sichtbar ist?**  
Öffne ClinicalWear erneut über die App-Liste oder über eine ClinicalWear-Anzeige auf dem Zifferblatt.

## Wann wird wirklich gestoppt?

Die Datenerfassung wird nicht schon dadurch gestoppt, dass die Uhr dunkel ist oder die App nicht sichtbar ist.

Ein tatsächliches Stoppen passiert nur, wenn:

- die App ausdrücklich gesperrt wird, oder
- der aktive Erfassungszeitraum ungültig wird und die App daraufhin gesperrt wird.

## Offene Punkte für Review

- **Offener Punkt für Review:** Ob der Erfassungszeitraum exakt am Endzeitpunkt endet oder erst beim nächsten Abgleich als beendet erkannt wird.
- **Offener Punkt für Review:** Was bei einem kompletten Neustart des Geräts im Einzelfall zuerst sichtbar ist, wenn die App vorher aktiv war.

## Hinweis für den Alltag

Wenn du unsicher bist, ob die Erfassung noch läuft, öffne ClinicalWear einfach erneut.  
Wenn du die gesperrte Ansicht siehst, muss die App erneut aktiviert werden.