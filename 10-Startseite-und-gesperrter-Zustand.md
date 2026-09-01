# Startseite und gesperrter Zustand

## Was sehe ich nach dem Öffnen der App?

Wenn Sie die ClinicalWear-App öffnen und aktuell kein Erfassungszeitraum auf der Uhr aktiviert ist, wird die **gesperrte Ausgangsansicht** angezeigt.

In dieser Ansicht sehen Sie insbesondere:

* den Titel der Anwendung,
* den aktuellen Zustand **„GESPERRT“** und
* die Schaltfläche **„Anmelden“**.

Über die Schaltfläche „Anmelden“ kann die Uhr prüfen, ob ein Erfassungszeitraum für sie bereitsteht.

<img width="813" height="830" alt="Screenshot 2026-09-01 at 16 16 51" src="https://github.com/user-attachments/assets/62262a49-26dc-464a-be25-3e09be772158" />

## Was bedeutet „gesperrt“?

Der Zustand **„GESPERRT“** beschreibt einen Zustand innerhalb der ClinicalWear-App.

In diesem Zustand ist aktuell kein Erfassungszeitraum in der App zur normalen Verwendung geöffnet. Die Mess- und Arbeitsansichten eines aktiven Erfassungszeitraums stehen deshalb noch nicht zur Verfügung.

### Wichtig: Nicht mit der Bildschirmsperre verwechseln

Der Zustand **„GESPERRT“ in ClinicalWear** ist nicht dasselbe wie eine gesperrte Wear-OS-Uhr oder ein ausgeschaltetes Display.

Wenn während eines aktiven Erfassungszeitraums lediglich das Display ausgeht oder die Uhr gesperrt wird, bedeutet dies nicht automatisch, dass der Erfassungszeitraum beendet wurde.

Das Verhalten beim Sperren und erneuten Entsperren der Uhr wird auf der Seite [[13 - Sperren, Entsperren und Hintergrundverhalten|13-Sperren-Entsperren-und-Hintergrundverhalten]] genauer beschrieben.

## Wie starte ich die Verwendung der App?

Tippen Sie in der gesperrten Ausgangsansicht auf **„Anmelden“**.

ClinicalWear versucht anschließend, die für diese Uhr benötigten Informationen abzurufen. **Wichtig:** Es muss eine Internetanbindung bestehen.

Wenn ein passender aktiver Erfassungszeitraum verfügbar ist, wechselt die Anwendung in die für die Datenerfassung vorgesehenen Ansichten.

## Was kann ich nach erfolgreicher Anmeldung tun?

Nach erfolgreicher Anmeldung stehen die Ansichten des aktiven Erfassungszeitraums zur Verfügung.

Dort können – abhängig vom aktuellen Stand der Anwendung – unter anderem:

* Informationen zum aktiven Erfassungszeitraum angezeigt werden,
* erfasste Werte eingesehen werden und
* vorgesehene manuelle Messungen gestartet werden.

Zu den manuellen Messmöglichkeiten gehören insbesondere die vorgesehenen Messungen für Sauerstoffsättigung und Temperatur.

Die einzelnen Ansichten und ihre Bedienung werden ausführlich auf der Seite [[11 - Ansichten und Messungen|11-Ansichten-und-Messungen]]erklärt.

## Wie komme ich wieder in den gesperrten Zustand?

Während eines aktiven Erfassungszeitraums stellt ClinicalWear eine Möglichkeit zum **Sperren** der Anwendung bereit.

Verwenden Sie diese Funktion nur für den dafür vorgesehenen Arbeitsablauf. Das Sperren innerhalb der ClinicalWear-App ist von der normalen Bildschirmsperre der Uhr zu unterscheiden.

Welche Auswirkungen das Sperren auf einen laufenden Erfassungszeitraum hat, wird unter [[13 - Sperren, Entsperren und Hintergrundverhalten|13-Sperren-Entsperren-und-Hintergrundverhalten]] genauer beschrieben.

## Wenn die Anmeldung nicht funktioniert

Kann ClinicalWear den benötigten Erfassungszeitraum nicht laden, bleibt die Anwendung im gesperrten Zustand oder zeigt einen entsprechenden Hinweis an.

Prüfen Sie in diesem Fall zunächst:

1. **ob die richtige ClinicalWear-Uhr verwendet wird,**
2. ob im watchReceiver ein passender Erfassungszeitraum für diese Uhr eingerichtet wurde und
3. welche Meldung auf der Uhr angezeigt wird.

Versuchen Sie die Anmeldung anschließend erneut.

Wenn weiterhin eine Fehlermeldung erscheint, beachten Sie die Hinweise unter [[14 - Meldungen und Problemlösung|14-Meldungen-und-Problemloesung]]

## Zusammenfassung

| Zustand                                | Bedeutung                                                                                        |
| -------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **GESPERRT in ClinicalWear**           | Aktuell steht in der App kein Erfassungszeitraum zur normalen Verwendung bereit.                 |
| **Aktiver Erfassungszeitraum**         | Die zugehörigen Ansichten und vorgesehenen Messfunktionen stehen zur Verfügung.                  |
| **Display aus / Wear-OS-Uhr gesperrt** | Dies ist ein Zustand der Uhr und nicht automatisch das Ende eines laufenden Erfassungszeitraums. |

**Merke:** Der ClinicalWear-Zustand **„GESPERRT“** und die normale **Bildschirmsperre der Uhr** sind zwei unterschiedliche Dinge.
