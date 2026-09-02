# Aktionen eines Erfassungszeitraums

In der Detailansicht eines Erfassungszeitraums stehen verschiedene Aktionen zur Verfügung.

Welche Aktion verwendet werden kann, hängt vom aktuellen Status des Erfassungszeitraums ab. Eine Aktion kann deshalb sichtbar, aber momentan nicht verfügbar beziehungsweise ausgegraut sein.

Im normalen Benutzerbereich sind folgende Aktionen relevant:

1. **Auf Remote übertragen**
2. **Lokal sperren**
3. **Dauer verlängern**
4. **Remote deaktivieren**
5. **Hochladen in EDC**
6. **Lokal löschen**

> **Wichtig:** Ähnlich klingende Aktionen können völlig unterschiedliche Auswirkungen haben. Insbesondere sind **„Auf Remote übertragen“** und **„Hochladen in EDC“** sind zwei getrennte Vorgänge.

<img width="1000" height="140" alt="Screenshot 2026-09-02 at 15 55 32" src="https://github.com/user-attachments/assets/0bc3269e-059a-48a3-9a20-04afbaf479d9" />

> Aktionen eines Erfassungszeiraums

## Aktionen auf einen Blick

| Aktion                    | Wofür wird sie verwendet?                                                                    |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| **Auf Remote übertragen** | Einen neu angelegten Erfassungszeitraum im angebundenen Remote-System bereitstellen          |
| **Lokal sperren**         | Einen **noch nicht übertragenen** Erfassungszeitraum im watchReceiver sperren                    |
| **Dauer verlängern**      | Das Ende eines aktiven Erfassungszeitraums nach hinten verschieben                           |
| **Remote deaktivieren**   | Einen aktiven Erfassungszeitraum im angebundenen Remote-System **UND** Lokal vor ablauf beenden                       |
| **Hochladen in EDC**      | Bereits erfasste Daten an das EDC übertragen (manuell)                                                 |
| **Lokal löschen**         | Einen nicht mehr benötigten **inaktiven** Erfassungszeitraum im watchReceiver lokal als gelöscht behandeln |

## Auf Remote übertragen

### Wofür ist die Aktion gedacht?

Ein neu angelegter Erfassungszeitraum existiert zunächst im watchReceiver.

Mit **„Auf Remote übertragen“** wird dieser Erfassungszeitraum an das angebundene Remote-System übertragen, damit er dort für die weitere Verwendung bereitgestellt werden kann.

Dieser Schritt ist erforderlich, bevor der neu angelegte Erfassungszeitraum den normalen aktiven Zustand erreichen kann.

### Wann verwende ich die Aktion?

Verwenden Sie diese Aktion direkt nach dem erfolgreichen Anlegen eines neuen Erfassungszeitraums.

Die Aktion kann außerdem erneut verfügbar sein, wenn ein vorheriger Übertragungsversuch nicht erfolgreich abgeschlossen wurde und das System einen erneuten Versuch zulässt.

### Warum kann die Aktion ausgegraut sein?

Mögliche Gründe sind:

* der Erfassungszeitraum befindet sich nicht in einem dafür geeigneten Zustand,
* das angebundene Remote-System ist momentan nicht erreichbar,
* dessen Erreichbarkeit konnte noch nicht festgestellt werden oder
* eine andere Aktion für diesen Erfassungszeitraum wird gerade ausgeführt.
* der Zeitraum ist breits im Remote-System aktiv

### Was passiert nach dem Anklicken?

Der watchReceiver versucht, den Erfassungszeitraum an das Remote-System zu übertragen.

Während der Ausführung sollte keine weitere Aktion für denselben Erfassungszeitraum gestartet werden.

### Muss ich die Aktion bestätigen?

Nein. Die Übertragung wird direkt gestartet.

### Woran erkenne ich Erfolg?

Nach erfolgreicher Übertragung:

* erscheint eine entsprechende Rückmeldung,
* wird die Detailansicht aktualisiert und
* der Status des Erfassungszeitraums wechselt in den für die aktive Erfassung vorgesehenen Zustand.

<img width="1000" height="750" alt="Screenshot 2026-09-02 at 15 17 59" src="https://github.com/user-attachments/assets/93ef2c71-5c19-4b6f-93b4-06b00f45656d" />

> Erfassungszeitraum nach erfolgreicher Übertragung

### Was tun bei einem Fehler?

Prüfen Sie zunächst den anschließend angezeigten Status.

Klicken Sie die Aktion nicht mehrfach unmittelbar hintereinander an. Bei einem Verbindungsproblem kann zunächst unklar sein, ob die vorherige Anfrage im Remote-System bereits verarbeitet wurde.

Aktualisieren Sie deshalb zunächst den Zustand des Erfassungszeitraums beziehungsweise warten Sie auf die entsprechende Rückmeldung.

Bleibt die Übertragung wiederholt erfolglos, wenden Sie sich an die zuständige Unterstützung.

## Lokal sperren

### Wofür ist die Aktion gedacht?

Mit **„Lokal sperren“** kann ein Erfassungszeitraum gesperrt werden, solange er noch nicht erfolgreich an das Remote-System übertragen wurde.

Die Aktion betrifft den Zustand im **watchReceiver**.

Sie ist nicht dasselbe wie **„Remote deaktivieren“**.

### Wann verwende ich die Aktion?

Die Aktion ist für einen neu angelegten, noch nicht remote aktivierten Erfassungszeitraum vorgesehen.

Sie kann beispielsweise verwendet werden, wenn der Erfassungszeitraum nicht weiter verwendet werden soll, bevor die Remote-Übertragung erfolgt ist.

### Warum kann die Aktion ausgegraut sein?

Die Aktion steht nicht mehr zur Verfügung, wenn:

* der Erfassungszeitraum den dafür vorgesehenen Ausgangszustand bereits verlassen hat oder
* gerade eine andere Aktion ausgeführt wird.

### Was passiert nach dem Anklicken?

Der Erfassungszeitraum wird im watchReceiver gesperrt.

Danach kann er nicht mehr wie ein normal neu angelegter Erfassungszeitraum an das Remote-System übertragen werden.

### Muss ich die Aktion bestätigen?

Im aktuellen normalen Ablauf gibt es hierfür keinen zusätzlichen Bestätigungsdialog.

### Woran erkenne ich Erfolg?

Der Status des Erfassungszeitraums wird anschließend als **gesperrt** angezeigt.

**Wichtig:** Durch das lokale Sperren wird keine Remote-Deaktivierung durchgeführt.

## Dauer verlängern

### Wofür ist die Aktion gedacht?

Mit **„Dauer verlängern“** können Sie das geplante Ende eines noch aktiven Erfassungszeitraums nach hinten verschieben.

Damit kann die Erfassung länger fortgeführt werden, ohne einen neuen Erfassungszeitraum anzulegen.

### Wann kann ich die Aktion verwenden?

Die Verlängerung ist nur bei einem **aktiven Erfassungszeitraum** möglich.

Zusätzlich gibt es eine maximale zulässige Laufzeit. Das neue Enddatum darf nicht später als sieben Tage nach dem ursprünglichen Anlegen des Erfassungszeitraums liegen.

### Warum kann die Aktion ausgegraut sein?

Mögliche Gründe:

* der Erfassungszeitraum ist nicht mehr aktiv,
* das Remote-System kann momentan nicht erreicht werden oder
* eine andere Aktion wird gerade ausgeführt.

### Wie verlängere ich den Erfassungszeitraum?

1. Wählen Sie **„Dauer verlängern“**.
2. Ein Dialog für den neuen Endzeitpunkt wird geöffnet.
3. Wählen Sie einen späteren zulässigen Endzeitpunkt.
4. Prüfen Sie die Angabe.
5. Wählen Sie **„Verlängerung speichern“**.

<img width="608" height="360" alt="Screenshot 2026-09-02 at 16 01 50" src="https://github.com/user-attachments/assets/94edd93a-1388-4a7b-91cb-ab2bb6884e7c" />

> Dialog zur Verlängerung eines Erfassungszeitraums

### Welche Zeit kann ich auswählen?

Der neue Endzeitpunkt muss:

* nach dem bisherigen Endzeitpunkt liegen und
* innerhalb der vom System erlaubten maximalen Laufzeit liegen.

Unzulässige Zeitpunkte werden vom watchReceiver abgelehnt.

### Woran erkenne ich Erfolg?

Nach erfolgreicher Verlängerung:

* erscheint eine entsprechende Rückmeldung und
* in der Detailansicht wird der neue Endzeitpunkt angezeigt.

Der Erfassungszeitraum bleibt weiterhin aktiv.

## Remote deaktivieren

### Wofür ist die Aktion gedacht?

Mit **„Remote deaktivieren“** wird ein aktiver Erfassungszeitraum im angebundenen Remote-System beendet.

Diese Aktion ist für den Abschluss einer bereits aktivierten Erfassung vorgesehen, wenn diese **früher als geplant** beendet werden soll.

Sie ist nicht dasselbe wie:

* **Lokal sperren**
* **Lokal löschen**
* **Hochladen in EDC**

### Wann kann ich die Aktion verwenden?

Die Aktion steht zur Verfügung, wenn sich der Erfassungszeitraum in einem Zustand befindet, in dem eine Remote-Deaktivierung noch zulässig ist.

Im normalen Arbeitsablauf betrifft dies einen aktiven Erfassungszeitraum.

### Warum kann die Aktion ausgegraut sein?

Mögliche Gründe:

* der Erfassungszeitraum ist nicht aktiv beziehungsweise bereits abgeschlossen,
* das Remote-System ist momentan nicht erreichbar oder
* eine andere Aktion wird gerade ausgeführt.

### Was passiert nach dem Anklicken?

Zunächst wird ein Bestätigungsdialog angezeigt.

<img width="599" height="550" alt="Screenshot 2026-09-02 at 16 03 44" src="https://github.com/user-attachments/assets/c673eedc-6b9d-4b22-be74-0e5721650b32" />

> Dialog "Remote deaktivieren"

Nach der Bestätigung startet der Abschlussvorgang.

Der watchReceiver führt die erforderlichen Schritte aus, um den Erfassungszeitraum im Remote-System zu deaktivieren. Dabei können noch vorhandene, für die Übertragung vorgesehene Daten verarbeitet werden, bevor der Abschluss vollständig durchgeführt wird.

Warten Sie deshalb auf die abschließende Rückmeldung des watchReceivers.

### Ist die Aktion rückgängig zu machen?

Die Remote-Deaktivierung ist als Abschlussaktion vorgesehen.

Wenn der Bestätigungsdialog darauf hinweist, dass die Aktion nicht rückgängig gemacht werden kann, sollten Sie vor der Bestätigung insbesondere prüfen:

* den Patienten,
* die zugeordnete ClinicalWear-Uhr und
* den ausgewählten Erfassungszeitraum.

### Woran erkenne ich Erfolg?

Nach erfolgreichem Abschluss:

* erscheint eine entsprechende Erfolgsmeldung,
* die Detailansicht wird aktualisiert und
* der Erfassungszeitraum befindet sich anschließend nicht mehr im normalen aktiven Zustand.

Die genaue Bedeutung des anschließend angezeigten Status wird unter [Statusanzeigen und Badges](25-Statusanzeigen-und-Badges.md) erläutert.

### Was tun bei einem Fehler?

Starten Sie die Aktion nicht mehrfach unmittelbar hintereinander.

Prüfen Sie zunächst den anschließend angezeigten Status und die Erreichbarkeit des Remote-Systems.

Wenn der Abschluss wiederholt nicht durchgeführt werden kann, wenden Sie sich an die zuständige Unterstützung.

## Hochladen in EDC

### Wofür ist die Aktion gedacht?

Mit **„Hochladen in EDC“** werden die dafür vorgesehenen, bereits erfassten Daten an das angebundene EDC übertragen.

**Diese Aktion ist nicht dasselbe wie „Auf Remote übertragen“.**

Der Unterschied:

* **Auf Remote übertragen** → überträgt den **Erfassungszeitraum**, damit die Erfassung überhaupt aktiviert werden kann.
* **Hochladen in EDC** → überträgt **bereits erfasste Daten** an das EDC.

### Wann kann ich die Aktion verwenden?

Der normale EDC-Upload ist für einen **aktiven Erfassungszeitraum** vorgesehen.

### Warum kann die Aktion ausgegraut sein?

Mögliche Gründe:

* der Erfassungszeitraum ist nicht aktiv,
* die Voraussetzungen für einen EDC-Upload sind momentan nicht erfüllt oder
* eine andere Aktion wird gerade ausgeführt.

### Was passiert nach dem Anklicken?

Der watchReceiver startet die Übertragung der aktuell dafür vorbereiteten Daten an das EDC.

Daten, die bereits erfolgreich in das EDC übertragen wurden, sollen dabei nicht erneut als neue Übertragung behandelt werden.

### Muss ich die Aktion bestätigen?

Nein. Der normale EDC-Upload wird direkt gestartet.

### Woran erkenne ich Erfolg?

Nach erfolgreichem Upload erscheint eine entsprechende Rückmeldung.

Die lokal gespeicherten Informationen werden anschließend aktualisiert, sodass erfolgreich übertragene Daten nicht erneut als noch ausstehend behandelt werden.

### Was tun bei einem Fehler?

Ein fehlgeschlagener EDC-Upload bedeutet nicht automatisch, dass die auf der Uhr beziehungsweise im watchReceiver vorhandenen Messdaten verloren sind.

Versuchen Sie nicht, durch wiederholtes schnelles Anklicken mehrere Uploads gleichzeitig zu starten.

Wenn der Upload wiederholt nicht erfolgreich ist, wenden Sie sich an die zuständige Unterstützung.

## Lokal löschen

### Wofür ist die Aktion gedacht?

Mit **„Lokal löschen“** wird ein Erfassungszeitraum im watchReceiver lokal als gelöscht behandelt.

Diese Aktion betrifft den watchReceiver.

**Sie führt keine Remote-Deaktivierung durch.**

### Wann kann ich die Aktion verwenden?

Die Aktion ist nur für Erfassungszeiträume vorgesehen, die sich in einem dafür zulässigen, nicht mehr aktiven Zustand befinden.

Ein aktiver Erfassungszeitraum muss zunächst über den dafür vorgesehenen Abschlussablauf beendet werden.

### Warum kann die Aktion ausgegraut sein?

Mögliche Gründe:

* der Erfassungszeitraum ist noch aktiv,
* sein aktueller Zustand erlaubt keine lokale Löschung,
* der Remote-Zustand ist noch nicht ausreichend geklärt oder
* eine andere Aktion wird gerade ausgeführt.

### Was passiert nach dem Anklicken?

Vor der Löschung wird ein Bestätigungsdialog angezeigt.

Prüfen Sie den ausgewählten Erfassungszeitraum sorgfältig und bestätigen Sie die Aktion nur, wenn die lokale Löschung tatsächlich gewünscht ist.

Nach erfolgreicher Durchführung wird der Erfassungszeitraum in der normalen Arbeitsansicht nicht mehr wie ein regulär vorhandener Erfassungszeitraum behandelt.

### Was passiert nicht?

Durch **„Lokal löschen“** wird ein noch vorhandener Erfassungszeitraum im Remote-System nicht automatisch deaktiviert.

Deshalb darf die Aktion nicht als Ersatz für **„Remote deaktivieren“** verwendet werden.

### Woran erkenne ich Erfolg?

Nach erfolgreicher lokaler Löschung:

* erscheint eine entsprechende Rückmeldung und
* der gelöschte Erfassungszeitraum steht anschließend nicht mehr in der normalen Arbeitsansicht zur weiteren Bearbeitung zur Verfügung.

## Warum sind manche Schaltflächen deaktiviert?

Die verfügbaren Aktionen hängen vom aktuellen Zustand des Erfassungszeitraums ab.

Ein deaktivierter Button bedeutet deshalb nicht automatisch, dass ein Fehler vorliegt.

Häufige Gründe sind:

* die Aktion ist im aktuellen Status nicht zulässig,
* das benötigte entfernte System ist momentan nicht erreichbar oder
* eine andere Aktion wird gerade ausgeführt.

Wenn Sie nicht verstehen, warum eine Aktion nicht verfügbar ist, prüfen Sie den aktuellen Status und gegebenenfalls den Hinweis beziehungsweise Tooltip der Schaltfläche.

## Welche Aktion brauche ich?

| Situation                                                        | Typische Aktion           |
| ---------------------------------------------------------------- | ------------------------- |
| Erfassungszeitraum wurde gerade erstellt                         | **Auf Remote übertragen** |
| Noch nicht übertragener Erfassungszeitraum soll verworfen werden | **Lokal sperren**         |
| Aktive Erfassung soll länger laufen                              | **Dauer verlängern**      |
| Aktive Erfassung soll früher beendet werden                     | **Remote deaktivieren**   |
| Bereits erfasste Daten sollen an das EDC übertragen werden       | **Hochladen in EDC**      |
| Bereits beendeter Erfassungszeitraum soll lokal entfernt werden  | **Lokal löschen**         |

## Nicht Teil der normalen Benutzeroberfläche

Technische beziehungsweise für Entwicklung und Diagnose vorgesehene Funktionen gehören nicht zum normalen Anwenderablauf und werden in diesem Handbuch nicht beschrieben.

Dazu gehören insbesondere entsprechende manuelle Debug-, Polling- oder Synchronisationsfunktionen, sofern diese im normalen Benutzer-UI nicht freigeschaltet sind.

## Die wichtigste Unterscheidung

### Auf Remote übertragen

```text
Erfassungszeitraum erstellen
        ↓
Auf Remote übertragen
        ↓
Erfassungszeitraum kann aktiv werden
```

### Hochladen in EDC

```text
Erfassungszeitraum ist aktiv
        ↓
Daten werden erfasst
        ↓
Hochladen in EDC
        ↓
Erfasste Daten werden an das EDC übertragen
```

### Remote deaktivieren

```text
Erfassungszeitraum ist aktiv
        ↓
Remote deaktivieren
        ↓
Erfassungszeitraum wird abgeschlossen
```

**Merke:**
**Remote übertragen**, **EDC-Upload** und **Remote deaktivieren** sind drei unterschiedliche Vorgänge und dürfen nicht miteinander verwechselt werden.
