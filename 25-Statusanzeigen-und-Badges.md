# Statusanzeigen und Badges

Im watchReceiver werden verschiedene Statusanzeigen verwendet. Sie zeigen nicht alle dasselbe an.

Ein Status kann sich beispielsweise beziehen auf:

1. den **Erfassungszeitraum**,
2. die **automatische Datenabfrage**,
3. einen **einzelnen empfangenen Datenpunkt** oder
4. die **Erreichbarkeit eines angebundenen Systems**.

> **Wichtig:** Ein aktiver Erfassungszeitraum kann gleichzeitig eine fehlgeschlagene Datenabfrage haben. Umgekehrt bedeutet eine erfolgreiche Datenabfrage nicht automatisch, dass der Erfassungszeitraum noch aktiv ist.

## Status des Erfassungszeitraums

Dieser Status beschreibt den aktuellen Zustand des gesamten Erfassungszeitraums im watchReceiver.

### Ausstehend

Der Erfassungszeitraum wurde im watchReceiver angelegt, aber noch nicht erfolgreich an das angebundene Remote-System übertragen.

**Was sollten Sie tun?**
Verwenden Sie **„Auf Remote übertragen“**, wenn der Erfassungszeitraum aktiviert werden soll.

Weitere Informationen finden Sie unter [[22 - Einen Erfassungszeitraum anlegen|22-Einen-Erfassungszeitraum-anlegen]]

### Wird übertragen

Der Erfassungszeitraum wird gerade an das Remote-System übertragen.

**Was sollten Sie tun?**
Warten Sie auf den Abschluss der Aktion.

Starten Sie währenddessen keine weitere Aktion für denselben Erfassungszeitraum.

### Aktiv

Der Erfassungszeitraum befindet sich in der laufenden Erfassungsphase.

In diesem Zustand stehen die für eine aktive Erfassung vorgesehenen Funktionen zur Verfügung.

**Was sollten Sie tun?**
Normalerweise nichts. Prüfen Sie bei Bedarf, ob Daten eingehen und ob die automatische Datenabfrage weiterhin funktioniert.

### Übertragung fehlgeschlagen

Wenn die Übertragung des Erfassungszeitraums zum Remote-System nicht erfolgreich abgeschlossen werden konnte, zeigt der watchReceiver einen entsprechenden Fehlerstatus.

Je nach Art des Fehlers kann ein erneuter Versuch möglich sein.

**Was sollten Sie tun?**

1. Prüfen Sie die angezeigte Meldung.
2. Prüfen Sie die Erreichbarkeit des Remote-Systems.
3. Führen Sie nur dann einen erneuten Übertragungsversuch durch, wenn die Anwendung dies zulässt.

Bei wiederholten Fehlern wenden Sie sich an die zuständige Unterstützung.

> **Wichtig:** Nach einem Verbindungsabbruch kann der tatsächliche Zustand im Remote-System zunächst unklar sein. Starten Sie deshalb nicht mehrfach unmittelbar hintereinander dieselbe Übertragung.

### Gesperrt

Der Erfassungszeitraum ist im watchReceiver gesperrt und befindet sich nicht mehr im normalen aktiven Zustand.

**Wichtig:** Der Status **„Gesperrt“** bedeutet nicht automatisch, dass ausschließlich die Aktion **„Lokal sperren“** ausgeführt wurde. Auch andere Abschlussabläufe können zu einem gesperrten lokalen Zustand führen.

Welche weiteren Aktionen möglich sind, hängt vom konkreten Verlauf und dem aktuellen Zustand ab.

### Vom Benutzer deaktiviert

Dieser Status zeigt an, dass eine Deaktivierung des Erfassungszeitraums durch einen Benutzer beziehungsweise den vorgesehenen Benutzerablauf erfolgt ist [[11 - Ansichten und Messungen|11-Ansichten-und-Messungen]]

Der Erfassungszeitraum befindet sich anschließend nicht mehr in der normalen aktiven Erfassungsphase.

### Wegen Ablauf deaktiviert

Dieser Status zeigt an, dass der Erfassungszeitraum aufgrund seines zeitlichen Ablaufs nicht mehr aktiv ist.

**Was sollten Sie tun?**
Normalerweise ist keine erneute Aktivierung dieses Erfassungszeitraums erforderlich. Prüfen Sie bei Bedarf, ob alle erwarteten Daten eingegangen sind.

### Gelöscht

Der Erfassungszeitraum wird im watchReceiver lokal als gelöscht behandelt, und ist nichtmehr sichtbar

## Status der automatischen Datenabfrage

Der watchReceiver fragt während eines laufenden Erfassungszeitraums regelmäßig nach neuen Informationen und Daten.

Im Frontend kann dieser Mechanismus als **Polling** beziehungsweise **Polling-Job** bezeichnet werden.

Der Polling-Status beschreibt nur diese automatische Abfrage und **nicht** den Zustand des gesamten Erfassungszeitraums.

### Geplant

Eine weitere automatische Abfrage ist vorgesehen.

**Was sollten Sie tun?**
Nichts. Der watchReceiver wartet auf den nächsten geplanten Zeitpunkt.

### Läuft

Eine automatische Abfrage wird gerade durchgeführt.

**Was sollten Sie tun?**
Warten Sie auf den Abschluss.

### Warte auf Wiederholung

Eine vorherige Abfrage war nicht erfolgreich. Der watchReceiver wartet, bevor automatisch ein weiterer Versuch durchgeführt wird.

**Was sollten Sie tun?**
Normalerweise zunächst abwarten.

Prüfen Sie bei wiederholten Fehlern zusätzlich die Erreichbarkeit des Remote-Systems.

### Abgeschlossen

Die automatische Abfrage für diesen Erfassungszeitraum wird nicht weiter regulär fortgeführt.

Dieser Zustand kann beispielsweise im Zusammenhang mit einem abgeschlossenen beziehungsweise nicht mehr aktiven Erfassungszeitraum auftreten.

### Dauerhaft fehlgeschlagen

Die automatische Datenabfrage kann nicht wie vorgesehen weitergeführt werden.

**Was sollten Sie tun?**
Prüfen Sie die angezeigten Fehlerinformationen und die Erreichbarkeit des angebundenen Systems. Wenn der Fehler bestehen bleibt, wenden Sie sich an die zuständige Unterstützung.

### Deaktiviert

Für diesen Erfassungszeitraum ist aktuell keine automatische Datenabfrage aktiv.

Das kann je nach Zustand des Erfassungszeitraums ein normaler Zustand sein.

**Wichtig:** Ein deaktiviertes Polling ist nicht automatisch ein Fehler.

## Status einzelner Datenpunkte

Die Tabelle der empfangenen Daten besitzt zusätzlich Statusanzeigen für einzelne Datenpunkte.

Ein **Datenpunkt** ist dabei ein vom System empfangener Datensatz beziehungsweise ein Datenpaket. Er ist nicht mit einem einzelnen Herzfrequenz- oder Temperaturmesswert gleichzusetzen.

Der Datenpunktstatus beschreibt, wie weit die Verarbeitung dieses Datensatzes fortgeschritten ist.

### Ausstehend

Der Datenpunkt wurde empfangen beziehungsweise steht für die weitere Verarbeitung bereit.

**Was sollten Sie tun?**
Normalerweise nichts.

### Verarbeitet

Der Datenpunkt wurde im watchReceiver erfolgreich verarbeitet.

Dies bedeutet noch nicht zwingend, dass er bereits an alle nachgelagerten Zielsysteme weitergegeben wurde.

### Hochgeladen

Der Datenpunkt wurde erfolgreich in die dafür vorgesehene EDC-Übertragung aufgenommen und nach erfolgreicher Übertragung entsprechend gekennzeichnet. Es sollte eine Zusammenfassung in der Arbeitsliste des IS-H zu dem Patient vorliegen.

**Wichtig:** Dieser Status bezieht sich auf die EDC-Weitergabe und darf nicht mit **„Auf Remote übertragen“** beim Erfassungszeitraum verwechselt werden.

### Abruf fehlgeschlagen

Der Datenpunkt konnte nicht wie vorgesehen abgerufen werden.

Je nach Fehler kann das System einen weiteren Versuch durchführen.

### Entschlüsselung fehlgeschlagen

Die empfangenen Daten konnten nicht erfolgreich für die weitere Verarbeitung aufbereitet werden.

**Was sollten Sie tun?**
Bei einem vorübergehenden Zustand zunächst abwarten. Wenn der Fehler dauerhaft bestehen bleibt, wenden Sie sich an die zuständige Unterstützung.

## URZ-Status

Der URZ-Status zeigt die Erreichbarkeit des angebundenen Remote-Systems.

Er beschreibt **nicht**, ob alle dort vorhandenen Daten aktuell oder vollständig sind.

### URZ-Status: online

Das angebundene System konnte erfolgreich erreicht werden.

**Was sollten Sie tun?**
Nichts.

### URZ-Status: nicht erreichbar

Das angebundene System konnte bei der Prüfung nicht erreicht werden.

**Was sollten Sie tun?**
Warten Sie zunächst und prüfen Sie den Status später erneut.

Wenn der Zustand längere Zeit bestehen bleibt und dadurch notwendige Aktionen nicht möglich sind, wenden Sie sich an die zuständige Unterstützung.

### URZ-Status: unbekannt

Die Erreichbarkeit konnte noch nicht bestimmt werden beziehungsweise es liegt aktuell noch kein verlässliches Prüfergebnis vor.

**Was sollten Sie tun?**
In der Regel zunächst abwarten beziehungsweise die normale Aktualisierung des watchReceivers verwenden.

> **Offener Punkt für Review:** Die fachliche Langform von „URZ“ vor Veröffentlichung festlegen oder die Abkürzung ausschließlich so verwenden, wie sie im Frontend erscheint.

## Typische Kombinationen

### Neuer Erfassungszeitraum

**Erfassungszeitraum:** Ausstehend

Das bedeutet:

Der Erfassungszeitraum wurde im watchReceiver angelegt, aber noch nicht für die aktive Erfassung im Remote-System bereitgestellt.

**Nächster Schritt:**
**„Auf Remote übertragen“**

### Laufende Erfassung

**Erfassungszeitraum:** Aktiv
**Automatische Datenabfrage:** Geplant oder Läuft
**URZ-Status:** Online

Das ist eine typische Kombination während einer regulär laufenden Erfassung.

Normalerweise ist keine Aktion erforderlich.

### Vorübergehendes Verbindungsproblem

**Erfassungszeitraum:** Aktiv
**Automatische Datenabfrage:** Warte auf Wiederholung
**URZ-Status:** Nicht erreichbar

Der Erfassungszeitraum kann weiterhin aktiv sein, obwohl das Remote-System momentan nicht erreichbar ist.

**Was sollten Sie tun?**
Zunächst abwarten. Der watchReceiver kann weitere Abfrageversuche vorsehen.

Eine kurzfristige Nichterreichbarkeit bedeutet nicht automatisch, dass bereits erfasste Daten verloren sind.

### Beendeter Erfassungszeitraum

Der Erfassungszeitraum kann nach seinem Abschluss beispielsweise als **gesperrt**, **vom Benutzer deaktiviert** oder **wegen Ablauf deaktiviert** angezeigt werden.

Die automatische Datenabfrage kann anschließend ebenfalls beendet beziehungsweise deaktiviert sein.

**Was sollten Sie tun?**
Prüfen Sie bei Bedarf, ob die erwarteten Daten vorhanden sind. Starten Sie keine erneute Erfassung innerhalb desselben abgeschlossenen Erfassungszeitraums.

## Farben der Badges

Farben helfen bei der schnellen Orientierung. Die genaue Bedeutung ergibt sich jedoch immer aus dem **Text des Badges**.

Verlassen Sie sich deshalb nicht ausschließlich auf die Farbe.

Grundsätzlich können Farben beispielsweise verwendet werden, um zu unterscheiden zwischen:

* normalem beziehungsweise erfolgreichem Zustand,
* laufendem Vorgang,
* Warnung,
* Fehler und
* neutralem beziehungsweise abgeschlossenem Zustand.

> **Wichtig:** Die tatsächlichen Farben werden zentral durch den watchReceiver festgelegt und können sich je nach Status unterscheiden. Die Beschriftung des Badges ist maßgeblich.

## Wann muss ich selbst etwas tun?

| Anzeige                             | Typische Reaktion                                        |
| ----------------------------------- | -------------------------------------------------------- |
| **Ausstehend**                      | Erfassungszeitraum auf Remote übertragen                 |
| **Aktiv**                           | Normalerweise keine Aktion                               |
| **Wird übertragen**                 | Warten                                                   |
| **Polling: Geplant**                | Keine Aktion                                             |
| **Polling: Läuft**                  | Warten                                                   |
| **Polling: Warte auf Wiederholung** | Zunächst abwarten                                        |
| **URZ: nicht erreichbar**           | Später erneut prüfen                                     |
| **Dauerhafter Fehler**              | Unterstützung kontaktieren                               |
| **Gesperrt / deaktiviert**          | Normalerweise keine weitere Erfassung in diesem Zeitraum |

## Wenn ein Status unerwartet bleibt

Wenn ein Status über längere Zeit unverändert oder unerwartet erscheint:

1. Laden Sie die Detailansicht erneut.
2. Prüfen Sie den URZ-Status.
3. Prüfen Sie die zuletzt angezeigten Zeitpunkte der automatischen Datenabfrage.
4. Lesen Sie gegebenenfalls die dazugehörige Fehlermeldung.
5. Führen Sie keine Debug- oder Wartungsaktion aus, die nicht Teil der normalen Benutzeroberfläche ist.
6. Wenden Sie sich bei einem dauerhaft ungewöhnlichen Zustand an die zuständige Unterstützung.

Weitere Hinweise finden Sie unter [[29 - Fehler und Problemlösung|29-Fehler-und-Problemloesung]]
