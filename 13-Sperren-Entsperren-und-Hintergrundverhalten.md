# Sperren, Entsperren und Hintergrundverhalten

Diese Seite erklärt, was passiert, wenn das Display der Uhr ausgeht, die Uhr gesperrt wird oder ClinicalWear nicht mehr sichtbar im Vordergrund ist.

## Die wichtigsten Unterschiede

| Situation                           | Was bedeutet das?                                                                                                                  |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Display ist aus**                 | Die Anzeige der Uhr ist ausgeschaltet. Ein laufender Erfassungszeitraum wird dadurch nicht automatisch beendet.                    |
| **Wear-OS-Uhr ist gesperrt**        | Die Gerätesperre der Uhr ist aktiv. Dies ist nicht dasselbe wie das Sperren innerhalb von ClinicalWear.                            |
| **ClinicalWear ist nicht sichtbar** | Die App befindet sich nicht im Vordergrund. Das bedeutet nicht automatisch, dass die Datenerfassung beendet wurde.                 |
| **ClinicalWear ist gesperrt**       | Die Anwendung befindet sich in ihrem eigenen Zustand „GESPERRT“.                                                                   |
| **Erfassungszeitraum ist beendet**  | Der Erfassungszeitraum ist nicht mehr aktiv. Dies ist unabhängig davon, ob das Display der Uhr gerade ein- oder ausgeschaltet ist. |

**Wichtig:** Die normale Bildschirmsperre der Uhr und der Zustand **„GESPERRT“** innerhalb von ClinicalWear sind zwei unterschiedliche Dinge.

## Wenn das Display ausgeht

Das Display der Uhr muss während eines aktiven Erfassungszeitraums nicht dauerhaft eingeschaltet bleiben.

Wenn das Display automatisch dunkel wird, wird ein laufender Erfassungszeitraum dadurch nicht automatisch beendet.

Sie müssen das Display daher nicht künstlich eingeschaltet halten.

## Wenn ClinicalWear nicht mehr sichtbar ist

ClinicalWear muss nicht dauerhaft im Vordergrund geöffnet bleiben.

Wenn Sie zum Zifferblatt wechseln, eine andere Ansicht der Uhr öffnen oder das Display ausgeht, bedeutet dies nicht automatisch, dass die laufende Datenerfassung beendet wurde.

Wenn Sie ClinicalWear wieder benötigen, öffnen Sie die App erneut.

Weitere Informationen dazu finden Sie unter [Schnell zur ClinicalWear-App](12-Schnell-zur-ClinicalWear-App.md).

## Wenn Sie ClinicalWear erneut öffnen

Nach dem erneuten Öffnen zeigt ClinicalWear den aktuell verfügbaren Zustand der Anwendung an.

Bei einem weiterhin aktiven Erfassungszeitraum stehen die dafür vorgesehenen Ansichten zur Verfügung.

Ist ClinicalWear dagegen im Zustand **„GESPERRT“**, sehen Sie die gesperrte Ausgangsansicht mit der Möglichkeit zur erneuten Anmeldung beziehungsweise Aktivierung.

## Muss ich etwas erneut starten?

Normalerweise müssen Sie einen Erfassungszeitraum nicht allein deshalb erneut starten, weil:

* das Display ausgegangen ist,
* die Wear-OS-Uhr gesperrt wurde oder
* ClinicalWear vorübergehend nicht sichtbar war.

Wenn ClinicalWear nach dem erneuten Öffnen jedoch die gesperrte Ausgangsansicht anzeigt, prüfen Sie den aktuellen Zustand und verwenden Sie gegebenenfalls die vorgesehene Anmeldefunktion.

## Wann ist ClinicalWear tatsächlich gesperrt?

ClinicalWear besitzt eine eigene Funktion zum **Sperren** der Anwendung.

Diese Funktion ist nicht mit der normalen Gerätesperre von Wear OS zu verwechseln.

Wenn ClinicalWear ausdrücklich gesperrt wurde, zeigt die Anwendung anschließend wieder den Zustand **„GESPERRT“** an.

Auch Änderungen oder das Ablaufen des aktiven Erfassungszeitraums können dazu führen, dass ClinicalWear diesen nicht mehr als aktiv verwenden kann.

Die genaue Bedeutung der ClinicalWear-Sperrfunktion sollte deshalb nicht allein aus der Display-Sperre der Uhr abgeleitet werden.

## Was soll ich tun, wenn ich unsicher bin?

Wenn Sie nicht sicher sind, ob ClinicalWear noch für den aktuellen Erfassungszeitraum aktiv ist:

1. Entsperren Sie die Uhr.
2. Öffnen Sie ClinicalWear erneut.
3. Prüfen Sie die angezeigte Ansicht.
4. Wenn die gesperrte Ausgangsansicht angezeigt wird, prüfen Sie den Erfassungszeitraum beziehungsweise verwenden Sie die vorgesehene Anmeldung.
5. Wenn eine unerwartete Meldung erscheint, beachten Sie [[14 - Meldungen und Problemlösung|14-Meldungen-und-Problemloesung]]

## Häufige Fragen

**Muss ClinicalWear ständig geöffnet bleiben?**
Nein. Ein Verlassen der sichtbaren App beendet den Erfassungszeitraum nicht automatisch.

**Muss das Display ständig eingeschaltet bleiben?**
Nein.

**Beendet die Wear-OS-Bildschirmsperre die Erfassung?**
Nein. Die Gerätesperre und der ClinicalWear-Zustand „GESPERRT“ sind voneinander zu unterscheiden.

**Startet das Entsperren der Uhr die Erfassung erneut?**
Nein. Das Entsperren der Uhr ist lediglich eine Funktion des Geräts.

**Wie komme ich nach dem Entsperren wieder zu ClinicalWear?**
Öffnen Sie ClinicalWear über die Anzeige auf dem Zifferblatt oder über die App-Liste.


