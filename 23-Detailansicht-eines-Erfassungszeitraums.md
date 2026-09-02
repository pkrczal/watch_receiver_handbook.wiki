# Detailansicht eines Erfassungszeitraums

Die Detailansicht zeigt alle wichtigen Informationen zu einem einzelnen Erfassungszeitraum.

Hier können Sie kontrollieren:

* für welchen Patienten die Erfassung durchgeführt wird,
* welche ClinicalWear-Uhr zugeordnet ist,
* wann der Erfassungszeitraum beginnt und endet,
* welchen Status er aktuell besitzt,
* ob Daten im watchReceiver eingegangen sind **und diese Visualisieren**
* welche Aktionen im aktuellen Zustand zur Verfügung stehen,
* und ob diese Daten ins IS-H geladen wurden.

<img width="1000" height="850" alt="Screenshot 2026-09-02 at 15 28 18" src="https://github.com/user-attachments/assets/a821c15c-5b0b-4373-9801-576f5165c5ec" />

> Ansicht einer vom Benutzer beendeten Umfrage 

## Zusammenfassung und Status

Im oberen Bereich finden Sie die wichtigsten Angaben zum Erfassungszeitraum.

Dazu gehören insbesondere:

* aktueller Status,
* zugeordnete ClinicalWear-Uhr,
* Kennung beziehungsweise UUID und
* Zeitpunkt der letzten Aktualisierung.

### Status

Der Status zeigt, in welchem Zustand sich der Erfassungszeitraum aktuell im watchReceiver befindet.

Mögliche Anzeigen sind beispielsweise:

* **Ausstehend**
* **Aktiv**
* **Gesperrt**

Abhängig vom Status können unterschiedliche Aktionen verfügbar oder deaktiviert sein.

Die genaue Bedeutung aller Statusanzeigen finden Sie unter [[25 - Statusanzeigen und Badges|25-Statusanzeigen-und-Badges]]

### UUID

Die UUID ist eine eindeutige Kennung des Erfassungszeitraums.

Sie kann beispielsweise für die eindeutige Zuordnung bei Rückfragen oder bei der Fehlersuche hilfreich sein. Wenn neben der UUID ein Kopiersymbol angezeigt wird, kann sie darüber in die Zwischenablage übernommen werden.

Für die normale Bedienung müssen Sie sich die UUID nicht merken.

## Automatische Datenabfrage

Während eines laufenden Erfassungszeitraums fragt der watchReceiver regelmäßig neue Informationen und Daten über das angebundene Remote-System ab.

Im Frontend kann dieser Bereich als **Polling** beziehungsweise **Polling-Job** bezeichnet werden.

Für die normale Bedienung müssen Sie die technische Funktionsweise nicht kennen.

Wichtig ist vor allem zu erkennen:

* ob die automatische Abfrage weiterhin vorgesehen ist,
* wann zuletzt eine Abfrage durchgeführt wurde,
* ob dabei wiederholt Fehler aufgetreten sind und
* ob eine weitere Abfrage geplant ist.

<img width="937" height="304" alt="Screenshot 2026-09-02 at 15 31 28" src="https://github.com/user-attachments/assets/6e59ca0e-5933-42f3-b9d9-0c63de7d6435" />

> Ansicht eines aktiven Jobs

### Anzahl der Abfragen

Die Anzeige zur Anzahl der Läufe zeigt, wie oft die automatische Datenabfrage bereits ausgeführt wurde.

Eine hohe Anzahl ist für sich genommen kein Fehler.

### Aufeinanderfolgende Fehler

Diese Anzeige zeigt, ob mehrere Abfragen hintereinander nicht erfolgreich waren.

Ein einzelner Fehler muss nicht automatisch bedeuten, dass ein Eingreifen erforderlich ist. Wiederholen sich Fehler jedoch dauerhaft und gehen keine neuen Daten mehr ein, beachten Sie die Hinweise unter [[29 - Fehler und Problemlösung|29-Fehler-und-Problemloesung]]

### Zeitangaben

Je nach Zustand können beispielsweise folgende Zeitpunkte angezeigt werden:

* nächste geplante Abfrage,
* zuletzt gestartete Abfrage,
* zuletzt abgeschlossene Abfrage und
* letzter fehlgeschlagener Versuch.

Diese Angaben helfen dabei einzuschätzen, ob die automatische Aktualisierung weiterhin stattfindet.

### Abgeschlossene automatische Datenabfrage

Wenn der Erfassungszeitraum beendet wurde, kann auch die automatische Datenabfrage einen abgeschlossenen Zustand erreichen.

Das ist nicht automatisch ein Fehler.

Der Status der automatischen Datenabfrage und der Status des Erfassungszeitraums sind zwei unterschiedliche Anzeigen.

Weitere Informationen finden Sie unter [Statusanzeigen und Badges](25-Statusanzeigen-und-Badges.md).

## Empfangene Daten

Im Bereich der empfangenen Daten sehen Sie, welche Datenpakete für diesen Erfassungszeitraum im watchReceiver eingegangen sind.

<img width="1000" height="310" alt="Screenshot 2026-09-02 at 15 33 31" src="https://github.com/user-attachments/assets/ee4e44dd-38b1-453b-8366-522d3bc5180b" />

> Liste empfangener Datenpunkte

Je nach aktueller Oberfläche werden beispielsweise angezeigt:

* Status des Datenpunkts,
* Zeitpunkt des Eingangs beziehungsweise der Verarbeitung,
* Zeitpunkt der letzten Aktualisierung und
* gegebenenfalls Hinweise auf einen Verarbeitungsfehler.

### Status eines Datenpunkts

Auch einzelne Datenpunkte können einen eigenen Status besitzen.

Dieser Status ist **nicht** mit dem Status des gesamten Erfassungszeitraums gleichzusetzen.

Er beschreibt vielmehr, wie weit die Verarbeitung beziehungsweise Weitergabe dieses einzelnen Datenpunkts fortgeschritten ist.

Beispiele können sein:

* Datenpunkt wartet auf weitere Verarbeitung,
* Datenpunkt wurde erfolgreich verarbeitet,
* Datenpunkt wurde erfolgreich weitergegeben oder
* bei der Verarbeitung ist ein Fehler aufgetreten.

Die genaue Bedeutung der sichtbaren Datenpunkt-Statuswerte wird unter [[25 - Statusanzeigen und Badges|25-Statusanzeigen-und-Badges]] beschrieben.

### Technische Details

Beim Öffnen eines einzelnen Datenpunkts können die enthaltenen Daten einer Übertragung angezeigt werden.

<img width="1000" height="310" alt="Screenshot 2026-09-02 at 15 33 31 copy" src="https://github.com/user-attachments/assets/f4455f8a-8a51-4969-b5f7-dc25c8620c59" />


## Messdaten visualisieren

Über die Funktion **„Daten visualisieren“** können die für den Erfassungszeitraum vorhandenen Messdaten grafisch dargestellt werden.

Abhängig von den tatsächlich vorhandenen Messdaten werden dort folgende Bereiche dargestellt:

* Herzfrequenz (kontinuierlich)

<img width="1000" height="320" alt="Screenshot 2026-09-02 at 15 38 27" src="https://github.com/user-attachments/assets/a2bff875-0cc5-4892-a4e3-3c5d960630ad" />


* Schritte,

<img width="1000" height="320" alt="Screenshot 2026-09-02 at 15 39 47" src="https://github.com/user-attachments/assets/0e1da011-56e1-49c2-8e1b-eb147aa26ac3" />


* Sauerstoffsättigung (SpO₂)

<img width="1000" height="320" alt="Screenshot 2026-09-02 at 15 40 31" src="https://github.com/user-attachments/assets/1ef62a1d-bfe9-499c-8e4f-e7ee22cfad34" />


* Hauttemperatur

<img width="1000" height="320" alt="Screenshot 2026-09-02 at 15 41 11" src="https://github.com/user-attachments/assets/3d20df1a-b61b-44c2-95a7-fc9cf12cf1ab" />

Die Visualisierung hilft dabei, die eingegangenen Daten über den zeitlichen Verlauf zu betrachten.

Fehlen einzelne Messarten, bedeutet dies nicht automatisch, dass die gesamte Datenerfassung fehlgeschlagen ist. Nicht jede Messart muss zu jedem Zeitpunkt einen Messwert besitzen.

## Aktionen

Im Bereich **Aktionen** finden Sie die Funktionen, die im aktuellen Zustand des Erfassungszeitraums zur Verfügung stehen.

Dazu können beispielsweise gehören:

* **Auf Remote übertragen**
* **Dauer verlängern**
* **Daten synchronisieren**
* **Hochladen in EDC**
* **Remote deaktivieren**
* **Lokal sperren**
* **Lokal löschen**

Nicht jede Aktion ist in jedem Zustand möglich. Eine Schaltfläche kann deshalb sichtbar, aber deaktiviert sein.

**Wichtig:** Ähnlich klingende Aktionen können unterschiedliche Auswirkungen haben.

Insbesondere sind:

* **Auf Remote übertragen**
* **Hochladen in EDC**
* **Remote deaktivieren**
* **Lokal sperren**

unterschiedliche Vorgänge.

Die genaue Bedeutung, die Voraussetzungen und die Folgen jeder Aktion werden unter [[24 - Aktionen eines Erfassungszeitraums|24-Aktionen-eines-Erfassungszeitraums]] beschrieben.

## Was sollte ich auf dieser Seite normalerweise prüfen?

Für die tägliche Arbeit reichen häufig wenige Kontrollen:

1. **Ist der richtige Patient angezeigt?**
2. **Ist die richtige ClinicalWear-Uhr zugeordnet?**
3. **Stimmen Beginn und Ende des Erfassungszeitraums?**
4. **Welchen Status besitzt der Erfassungszeitraum?**
5. **Sind Daten eingegangen?**
6. **Gibt es wiederholte Fehler bei der Datenaktualisierung?**

Technische Kennungen und Detailinformationen benötigen Sie normalerweise nur bei einer gezielten Fehlersuche.

## Weitere Informationen

* [[24 - Aktionen eines Erfassungszeitraums|24-Aktionen-eines-Erfassungszeitraums]]
* [[25 - Statusanzeigen und Badges|25-Statusanzeigen-und-Badges]]
* [[22 - Einen Erfassungszeitraum anlegen|22-Einen-Erfassungszeitraum-anlegen]]
* [[21 - Patientenansicht|21-Patientenansicht]]
* [[29 - Fehler und Problemlösung|29-Fehler-und-Problemloesung]]
