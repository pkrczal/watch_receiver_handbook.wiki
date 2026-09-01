# Erste Schritte mit ClinicalWear

## Was ist ClinicalWear?

ClinicalWear unterstützt die Erfassung von Messdaten mit einer Wear-OS-Uhr. Über die watchReceiver-Webanwendung werden die zugehörigen Patienten und Erfassungszeiträume verwaltet und der Verlauf der Datenerfassung kontrolliert.

Ein Erfassungszeitraum gehört zu einem Patienten und einer zugeordneten ClinicalWear-Uhr.

ClinicalWear besteht aus zwei Anwendungen, die zusammenarbeiten:

* der **ClinicalWear-Anwendung auf der Wear-OS-Uhr**
* der **watchReceiver-Webanwendung**


## Welche Anwendungen gehören dazu?

### ClinicalWear auf der Uhr

Die ClinicalWear-Anwendung auf der Uhr übernimmt die Datenerfassung während eines aktiven Erfassungszeitraums. Zusätzlich können bestimmte Messungen direkt über die Uhr durchgeführt werden.

Für einige Aktionen muss die Anwendung auf der Uhr geöffnet werden. ClinicalWear kann dafür unter anderem über die Anzeige auf dem Zifferblatt oder über die App-Liste der Uhr aufgerufen werden.

Weitere Informationen:

* [[11 - Ansichten und Messungen|11-Ansichten-und-Messungen]]
* [[12 - Schnell zur ClinicalWear-App|12-Schnell-zur-ClinicalWear-App]]
* [[13 - Sperren, Entsperren und Hintergrundverhalten|13-Sperren-Entsperren-und-Hintergrundverhalten]]

### watchReceiver

Im watchReceiver werden Patienten und Erfassungszeiträume verwaltet. Hier kann außerdem kontrolliert werden, welcher Status aktuell vorliegt und ob Daten eingegangen sind.

<img width="2000" height="700" alt="Screenshot 2026-09-01 at 14 58 47" src="https://github.com/user-attachments/assets/cb9f9f99-5f72-4fa1-9dd9-a5153ed0ceec" />


## Typischer Ablauf

Der normale Ablauf besteht aus wenigen Schritten:

1. **Patient über die Fallnummer auswählen oder aus PMS laden**
2. **Neuen Erfassungszeitraum für Patient erstellen.**
3. **Eine ClinicalWear-Uhr zuordnen.**
4. **Erfassung auf ClinicalWear-Uhr starten ("Anmelden")**
5. **Status und eingegangene Daten im watchReceiver kontrollieren.**
6. **Den Erfassungszeitraum am Ende über die vorgesehene Dauer laufen lassen**

Welche Aktionen zum Beenden eines Erfassungszeitraums zur Verfügung stehen, hängt von dessen aktuellem Status ab. Die Unterschiede zwischen Sperren, Deaktivieren und Löschen werden deshalb auf einer eigenen Seite erläutert.

Weitere Informationen:

* [[22 - Einen Erfassungszeitraum anlegen|22-Einen-Erfassungszeitraum-anlegen]]
* [[23 - Detailansicht eines Erfassungszeitraums|23-Detailansicht-eines-Erfassungszeitraums]]
* [[24 - Aktionen eines Erfassungszeitraums|24-Aktionen-eines-Erfassungszeitraums]]
* [[25 - Statusanzeigen und Badges|25-Statusanzeigen-und-Badges]]

## Was muss ich auf der Uhr tun?

Während eines aktiven Erfassungszeitraums übernimmt die ClinicalWear-Uhr einen Teil der Datenerfassung selbstständig. Für bestimmte Messungen, beispielsweise Sauerstoff- oder Temperaturmessungen, wird die ClinicalWear-Anwendung auf der Uhr geöffnet und die entsprechende Messansicht verwendet.

Die Anwendung muss dafür nicht dauerhaft sichtbar bleiben. Insbesondere bedeutet ein ausgeschaltetes Display oder eine gesperrte Uhr nicht automatisch, dass ein laufender Erfassungszeitraum beendet wurde.

Wenn Sie ClinicalWear erneut öffnen möchten, können Sie die Anwendung über die ClinicalWear-Anzeige auf dem Zifferblatt oder über die App-Liste der Uhr aufrufen.

<img width="818" height="822" alt="Screenshot 2026-09-01 at 15 51 31" src="https://github.com/user-attachments/assets/8693fec3-f691-4994-b351-0edd162ed2b9" />


Weitere Informationen:

* [[11 - Ansichten und Messungen|11-Ansichten-und-Messungen]]
* [[12 - Schnell zur ClinicalWear-App|12-Schnell-zur-ClinicalWear-App]]
* [[13 - Sperren, Entsperren und Hintergrundverhalten|13-Sperren-Entsperren-und-Hintergrundverhalten]]

## Was muss ich im watchReceiver tun?

Der watchReceiver ist die zentrale Anwendung für die Verwaltung des Erfassungsablaufs.

Hier können Sie:

* einen Patienten über seine Fallnummer aufrufen bzw. registireren,
* einen neuen Erfassungszeitraum erstellen,
* eine ClinicalWear-Uhr zuordnen,
* den aktuellen Status eines Erfassungszeitraums prüfen,
* eingegangene Daten kontrollieren und
* die für den aktuellen Zustand verfügbaren Aktionen ausführen.

Nicht jede Aktion ist zu jedem Zeitpunkt möglich. Schaltflächen können deshalb abhängig vom aktuellen Status deaktiviert sein.

Eine genaue Erklärung der einzelnen Statusanzeigen finden Sie unter:

[[25 - Statusanzeigen und Badges|25-Statusanzeigen-und-Badges]]

Für den Einstieg sind außerdem folgende Seiten hilfreich:

* [[02 - Begriffe und Orientierung|02-Begriffe-und-Orientierung]]
* [[20 - Dashboard|20-Dashboard]]
* [[21 - Patientenansicht|21-Patientenansicht]]
* [[22 - Einen Erfassungszeitraum anlegen|22-Einen-Erfassungszeitraum-anlegen]]
* [[29 - Fehler und Problemlösung|29-Fehler-und-Problemloesung]]
