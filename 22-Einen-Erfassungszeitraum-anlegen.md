# Einen Erfassungszeitraum anlegen

Diese Anleitung beschreibt den normalen Ablauf vom Aufrufen eines Patienten über die Fallnummer bis zu einem neuen aktiven Erfassungszeitraum.

> **Wichtig:** Das Anlegen eines Erfassungszeitraums im watchReceiver und die anschließende Aktivierung für die ClinicalWear-Uhr sind zwei getrennte Schritte.

## Voraussetzungen

Bevor Sie beginnen, benötigen Sie:

1. eine aktive Anmeldung am watchReceiver,
2. die Fallnummer des gewünschten Patienten und
3. eine ClinicalWear-Uhr

**Außerdem** darf kein bestehender Erfassungszeitraum die Erstellung eines neuen Zeitraums für diesen Patienten oder das gewünschte Gerät verhindern.

## Schritt 1: Patient über die Fallnummer aufrufen

Öffnen Sie zunächst den Bereich zum Registrieren beziehungsweise Aufrufen eines Patienten.

1. Geben Sie die **Fallnummer** des gewünschten Patienten ein.
2. Wählen Sie **„Patient registrieren / öffnen“** Aktion.
3. Warten Sie, bis die Patientendaten geladen wurden.

<img width="631" height="523" alt="Screenshot 2026-09-02 at 14 53 30" src="https://github.com/user-attachments/assets/72107f6c-e5e3-4446-9470-711239cb2515" />

Wenn die Fallnummer nicht verarbeitet werden kann, beachten Sie die angezeigte Meldung. Prüfen Sie insbesondere, ob die Fallnummer korrekt eingegeben wurde, oder **warten Sie ein paar Minuten** und versuchen es erneut.

## Schritt 2: Patientendaten prüfen

Nach erfolgreichem Laden öffnet sich automatisch die zugehörige Patientenansicht [[21 - Patientenansicht|21-Patientenansicht]]

Prüfen Sie vor dem Anlegen des Erfassungszeitraums mindestens:

* Vorname,
* Nachname,
* Geburtsdatum,
* Fallnummer und
* Patienten-ID (optional).

**Wichtig:** Stellen Sie sicher, dass die angezeigten Daten zum gewünschten Patienten gehören, bevor Sie fortfahren.

## Schritt 3: Neuen Erfassungszeitraum starten

Suchen Sie in der Patientenansicht den Bereich **Erfassungszeitraum**.

Wenn für diesen Patienten ein neuer Erfassungszeitraum erstellt werden kann, steht dort die Aktion:

**„Erfassungszeitraum erstellen“** zur Verfügung.

Wählen Sie diese Aktion, um die Eingabemaske zu öffnen.

<img width="1189" height="702" alt="Screenshot 2026-09-02 at 14 41 12" src="https://github.com/user-attachments/assets/57a6ed31-24a0-46d1-9618-b72959e8c7a7" />

> Patient ohne aktiven Erfassungszeitraum

## Schritt 4: ClinicalWear-Uhr auswählen

Wählen Sie im Feld **Datenerfassungsgerät** die ClinicalWear-Uhr aus, die für diesen Patienten verwendet werden soll.

Ein Erfassungszeitraum benötigt eine zugeordnete Uhr.

<img width="958" height="663" alt="Screenshot 2026-09-02 at 15 00 41" src="https://github.com/user-attachments/assets/9f835cf1-2c7a-48f4-944a-f129d152656e" />


**Prüfen Sie die Geräteauswahl sorgfältig.**
Die ausgewählte Uhr wird anschließend diesem Erfassungszeitraum zugeordnet. Wenn Sie sich unsicher sind, welches physische Gerät das richtige ist: Der Gerätename wird immer auf dem WatchFace angezeigt. Mehr Informationen finden Sie dazu unter [[11 - Ansichten und Messungen|11-Ansichten-und-Messungen]]

Wenn keine geeignete ClinicalWear-Uhr ausgewählt werden kann, kann der Erfassungszeitraum nicht wie vorgesehen angelegt werden.

## Schritt 5: Start und Ende festlegen

Legen Sie nun den gewünschten Zeitraum fest.

Erforderlich sind:

* **Startdatum und -zeit**
* **Enddatum und -zeit**

Achten Sie darauf, dass der Endzeitpunkt nach dem Startzeitpunkt liegt.

<img width="923" height="1391" alt="Screenshot 2026-09-02 at 15 08 33" src="https://github.com/user-attachments/assets/dfb30632-5357-447c-bfcd-1d549a4714d3" />

> Erstellung eines neuen Zeitraums mit geöffneten Datumsdialog

Prüfen Sie die Zeitangaben vor dem Erstellen noch einmal sorgfältig. Ein Zeitraum kann um max. 7 Tag nach ursptünglichem Enddatum verlängert werden. Mehr dazu finden Sie unter [[24 - Aktionen eines Erfassungszeitraums|24-Aktionen-eines-Erfassungszeitraums]]

## Schritt 6: Erfassungszeitraum erstellen

Kontrollieren Sie vor dem Absenden noch einmal:

1. Ist der richtige Patient geöffnet?
2. Ist die richtige ClinicalWear-Uhr ausgewählt?
3. Stimmen Start- und Endzeitpunkt?

Wählen Sie anschließend:

**„Erfassungszeitraum erstellen“**

Der watchReceiver prüft die Angaben und legt den Erfassungszeitraum an.

Nach erfolgreicher Erstellung wird die Detailansicht des neuen Erfassungszeitraums geöffnet [[23 - Detailansicht eines Erfassungszeitraums|23-Detailansicht-eines-Erfassungszeitraums]]

## Schritt 7: Erfassungszeitraum auf Remote übertragen

**Die erfolgreiche Erstellung im watchReceiver allein reicht noch nicht aus, damit der Erfassungszeitraum auf der ClinicalWear-Uhr verwendet werden kann.**

Der neu erstellte Erfassungszeitraum befindet sich zunächst in einem vorbereitenden Zustand.

<img width="1000" height="750" alt="Screenshot 2026-09-02 at 15 12 55" src="https://github.com/user-attachments/assets/49249aa8-f3ac-4581-8176-b7e6cde59ff6" />

> Erfassungszeitrum im Zustand "Ausstehend"

Wenn alle Daten korrekt sind, wählen Sie die Aktion:

**„Auf Remote übertragen“**

Erst durch diesen zusätzlichen Schritt wird der Erfassungszeitraum an das angebundene Remote-System übertragen.

## Schritt 8: Status „Aktiv“ prüfen

Nach erfolgreicher Übertragung prüfen Sie den Status des Erfassungszeitraums.

Für die normale Datenerfassung sollte der Erfassungszeitraum anschließend als **aktiv** angezeigt werden.

<img width="1000" height="750" alt="Screenshot 2026-09-02 at 15 17 59" src="https://github.com/user-attachments/assets/b4af55c4-b3f6-40f2-9949-28c53cf7f15b" />

> Ansicht einer aktiven Umfrage

Erst jetzt sollte die zugeordnete ClinicalWear-Uhr für diesen Erfassungszeitraum verwendet werden [[10 - Startseite und gesperrter Zustand|10-Startseite-und-gesperrter-Zustand]]

### ClinicalWear-Uhr bereits belegt

Eine Uhr, die bereits einem anderen relevanten Erfassungszeitraum zugeordnet ist, kann möglicherweise nicht erneut verwendet werden.

Wählen Sie ein anderes verfügbares Gerät oder prüfen Sie zunächst den bestehenden Erfassungszeitraum.

### Neuer Erfassungszeitraum für den Patienten nicht möglich

Ein bereits vorhandener Erfassungszeitraum kann das Anlegen eines weiteren Zeitraums verhindern.

Öffnen Sie den vorhandenen Erfassungszeitraum und prüfen Sie dessen Status, und beenden Sie einen nicht benötigten Zeitraum [[24 - Aktionen eines Erfassungszeitraums|24-Aktionen-eines-Erfassungszeitraums]] 

Versuchen Sie nicht, die Einschränkung durch einen anderen Erstellungsweg zu umgehen.

### Start- oder Endzeitpunkt ungültig

Prüfen Sie:

* ob beide Zeitpunkte angegeben wurden und
* ob der Endzeitpunkt nach dem Startzeitpunkt liegt.

## Der gesamte Ablauf auf einen Blick

```text
Fallnummer eingeben
        ↓
Patientendaten laden
        ↓
Patientendaten prüfen
        ↓
Erfassungszeitraum erstellen
        ↓
ClinicalWear-Uhr auswählen
        ↓
Start und Ende festlegen
        ↓
Lokal erstellen
        ↓
Auf Remote übertragen
        ↓
Status „Aktiv“ prüfen
        ↓
ClinicalWear-Uhr verwenden
```

**Merke:** Ein im watchReceiver angelegter Erfassungszeitraum ist nicht automatisch bereits auf der ClinicalWear-Uhr aktiv. Prüfen Sie nach der Erstellung immer die erfolgreiche Remote-Übertragung und anschließend den Status. Bei Fehlern gehen Sie zu [[29 - Fehler und Problemlösung|29-Fehler-und-Problemloesung]]
