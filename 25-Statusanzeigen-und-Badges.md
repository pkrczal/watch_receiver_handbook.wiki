# Statusanzeigen und Badges

Im watchReceiver werden verschiedene Statusanzeigen verwendet. Sie zeigen nicht alle dasselbe an.

Ein Status kann sich beispielsweise beziehen auf:

1. den **Erfassungszeitraum**,
2. die **automatische Datenabfrage**,
3. einen **einzelnen empfangenen Datenpunkt**,
4. die **Erreichbarkeit eines angebundenen Systems** oder
5. den **Status Ihrer aktuellen watchReceiver-Sitzung**.

> **Wichtig:** Diese Statusinformationen sind voneinander unabhängig. Ein aktiver Erfassungszeitraum kann beispielsweise gleichzeitig eine fehlgeschlagene Datenabfrage haben. Ebenso bedeutet eine gültige watchReceiver-Sitzung nicht automatisch, dass das URZ erreichbar ist.

## Status des Erfassungszeitraums

Dieser Status beschreibt den aktuellen Zustand des gesamten Erfassungszeitraums im watchReceiver.

### Ausstehend

Der Erfassungszeitraum wurde im watchReceiver angelegt, aber noch nicht erfolgreich an das angebundene Remote-System übertragen.

**Was sollten Sie tun?**
Verwenden Sie **„Auf Remote übertragen“**, wenn der Erfassungszeitraum aktiviert werden soll.

Weitere Informationen finden Sie unter [[22 - Einen Erfassungszeitraum anlegen|22-Einen-Erfassungszeitraum-anlegen]].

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

Dieser Status zeigt an, dass eine Deaktivierung des Erfassungszeitraums durch einen Benutzer beziehungsweise den vorgesehenen Benutzerablauf erfolgt ist.

Der Erfassungszeitraum befindet sich anschließend nicht mehr in der normalen aktiven Erfassungsphase.

Weitere Informationen zum entsprechenden Ablauf auf der Uhr finden Sie unter [[11 - Ansichten und Messungen|11-Ansichten-und-Messungen]].

### Wegen Ablauf deaktiviert

Dieser Status zeigt an, dass der Erfassungszeitraum aufgrund seines zeitlichen Ablaufs nicht mehr aktiv ist.

**Was sollten Sie tun?**
Normalerweise ist keine erneute Aktivierung dieses Erfassungszeitraums erforderlich. Prüfen Sie bei Bedarf, ob alle erwarteten Daten eingegangen sind.

### Gelöscht

Der Erfassungszeitraum wird im watchReceiver lokal als gelöscht behandelt und ist anschließend in der normalen Ansicht nicht mehr sichtbar.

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
Prüfen Sie die angezeigten Fehlerinformationen und die Erreichbarkeit des angebundenen Systems.

Wenn der Fehler bestehen bleibt, wenden Sie sich an die zuständige Unterstützung.

### Deaktiviert

Für diesen Erfassungszeitraum ist aktuell keine automatische Datenabfrage aktiv.

Das kann je nach Zustand des Erfassungszeitraums ein normaler Zustand sein.

> **Wichtig:** Ein deaktiviertes Polling ist nicht automatisch ein Fehler.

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

Der Datenpunkt wurde erfolgreich in die dafür vorgesehene EDC-Übertragung aufgenommen und nach erfolgreicher Übertragung entsprechend gekennzeichnet.

Es sollte anschließend eine entsprechende Zusammenfassung in der Arbeitsliste des IS-H zum Patienten vorliegen.

> **Wichtig:** Dieser Status bezieht sich auf die EDC-Weitergabe und darf nicht mit **„Auf Remote übertragen“** beim Erfassungszeitraum verwechselt werden.

### Abruf fehlgeschlagen

Der Datenpunkt konnte nicht wie vorgesehen abgerufen werden.

Je nach Fehler kann das System einen weiteren Versuch durchführen.

### Entschlüsselung fehlgeschlagen

Die empfangenen Daten konnten nicht erfolgreich für die weitere Verarbeitung aufbereitet werden.

**Was sollten Sie tun?**
Bei einem vorübergehenden Zustand zunächst abwarten.

Wenn der Fehler dauerhaft bestehen bleibt, wenden Sie sich an die zuständige Unterstützung.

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

## Sitzungsinformationen

Die **Sitzungsinformationen** zeigen den aktuellen Anmeldestatus im watchReceiver.

Sie sind vom **URZ-Status** zu unterscheiden:

* **URZ-Status** = Ist das angebundene Remote-System erreichbar?
* **Sitzungsinformationen** = Ist Ihre aktuelle Anmeldung am watchReceiver noch gültig?

### Aktive Sitzung

Wenn eine aktive Sitzung besteht, sind Sie erfolgreich am watchReceiver angemeldet und können die für Ihren Benutzer vorgesehenen Funktionen verwenden.

Falls in diesem Bereich ein Benutzername angezeigt wird, können Sie daran erkennen, mit welcher Anmeldung Sie aktuell arbeiten.

**Was sollten Sie tun?**
Normalerweise nichts.

### Sitzung abgelaufen oder nicht mehr gültig

Eine Anmeldung am watchReceiver ist nicht unbegrenzt gültig.

<img width="290" height="49" alt="Screenshot 2026-09-02 at 16 34 17" src="https://github.com/user-attachments/assets/664031cb-5eef-447c-ba4d-894a5e9bd80b" />

> Abgelaufene Sitzung

**Was sollten Sie tun?**
Melden Sie sich erneut mit dem für Sie vorgesehenen API-Key an. Weitere Informationen finden Sie unter [[27 - Anmeldung und abgelaufene Sitzung|27-Anmeldung-und-abgelaufene-Sitzung]]

> **Wichtig:** Eine abgelaufene Sitzung bedeutet nicht, dass das URZ oder ein anderes angebundenes System ausgefallen ist. Umgekehrt kann Ihre Sitzung im watchReceiver weiterhin gültig sein, obwohl der URZ-Status **„nicht erreichbar“** anzeigt.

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
**Sitzung:** Aktiv

Das ist eine typische Kombination während einer regulär laufenden Erfassung.

Normalerweise ist keine Aktion erforderlich.

### Vorübergehendes Verbindungsproblem

**Erfassungszeitraum:** Aktiv
**Automatische Datenabfrage:** Warte auf Wiederholung
**URZ-Status:** Nicht erreichbar
**Sitzung:** Kann weiterhin aktiv sein

Der Erfassungszeitraum kann weiterhin aktiv und Ihre Anmeldung am watchReceiver weiterhin gültig sein, obwohl das Remote-System momentan nicht erreichbar ist.

**Was sollten Sie tun?**
Zunächst abwarten. Der watchReceiver kann weitere Abfrageversuche vorsehen.

Eine kurzfristige Nichterreichbarkeit bedeutet nicht automatisch, dass bereits erfasste Daten verloren sind.

### Sitzung abgelaufen

**Sitzung:** Abgelaufen beziehungsweise nicht mehr gültig
**URZ-Status:** Kann weiterhin Online sein

Das bedeutet:

Ihre persönliche Anmeldung am watchReceiver ist nicht mehr gültig. Dies sagt nichts darüber aus, ob das angebundene Remote-System erreichbar ist.

**Was sollten Sie tun?**
Melden Sie sich erneut mit dem für Sie vorgesehenen API-Key an.

Weitere Informationen finden Sie unter [[27 - Anmeldung und abgelaufene Sitzung|27-Anmeldung-und-abgelaufene-Sitzung]].

### Beendeter Erfassungszeitraum

Der Erfassungszeitraum kann nach seinem Abschluss beispielsweise als **gesperrt**, **vom Benutzer deaktiviert** oder **wegen Ablauf deaktiviert** angezeigt werden.

Die automatische Datenabfrage kann anschließend ebenfalls beendet beziehungsweise deaktiviert sein.

**Was sollten Sie tun?**
Prüfen Sie bei Bedarf, ob die erwarteten Daten vorhanden sind.

Starten Sie keine erneute Erfassung innerhalb desselben abgeschlossenen Erfassungszeitraums.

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

| Anzeige                                    | Typische Reaktion                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------------- |
| **Ausstehend**                             | Erfassungszeitraum auf Remote übertragen                                        |
| **Aktiv**                                  | Normalerweise keine Aktion                                                      |
| **Wird übertragen**                        | Warten                                                                          |
| **Polling: Geplant**                       | Keine Aktion                                                                    |
| **Polling: Läuft**                         | Warten                                                                          |
| **Polling: Warte auf Wiederholung**        | Zunächst abwarten                                                               |
| **URZ: online**                            | Keine Aktion                                                                    |
| **URZ: nicht erreichbar**                  | Später erneut prüfen; bei länger anhaltendem Problem Unterstützung kontaktieren |
| **URZ: unbekannt**                         | Zunächst abwarten beziehungsweise Ansicht aktualisieren                         |
| **Sitzung aktiv**                          | Keine Aktion                                                                    |
| **Sitzung abgelaufen / nicht mehr gültig** | Erneut am watchReceiver anmelden                                                |
| **Dauerhafter Fehler**                     | Unterstützung kontaktieren                                                      |
| **Gesperrt / deaktiviert**                 | Normalerweise keine weitere Erfassung in diesem Zeitraum                        |

## Wenn ein Status unerwartet bleibt

Wenn ein Status über längere Zeit unverändert oder unerwartet erscheint:

1. Laden Sie die Detailansicht erneut.
2. Prüfen Sie den URZ-Status.
3. Prüfen Sie die Sitzungsinformationen.
4. Prüfen Sie die zuletzt angezeigten Zeitpunkte der automatischen Datenabfrage.
5. Lesen Sie gegebenenfalls die dazugehörige Fehlermeldung.
6. Führen Sie keine Debug- oder Wartungsaktion aus, die nicht Teil der normalen Benutzeroberfläche ist.
7. Wenden Sie sich bei einem dauerhaft ungewöhnlichen Zustand an die zuständige Unterstützung.

Weitere Hinweise finden Sie unter [[29 - Fehler und Problemlösung|29-Fehler-und-Problemloesung]]
