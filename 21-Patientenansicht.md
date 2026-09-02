# Patientenansicht

Die Patientenansicht zeigt die wichtigsten Informationen zu einem Patienten und die zugehörigen Erfassungszeiträume.

Von hier aus können Sie einen bestehenden Erfassungszeitraum öffnen oder – sofern dies aktuell möglich ist – einen neuen Erfassungszeitraum anlegen.

<img width="1000" height="850" alt="Screenshot 2026-09-02 at 11 28 39" src="https://github.com/user-attachments/assets/302f81d4-303e-475a-b4a6-a6ba2e3dbcd1" />

> Patientenübersicht, ohne aktiven Erfassungszeitraum

## Patientenansicht öffnen

Öffnen Sie zunächst die **Patientenliste** des watchReceivers.

1. Wählen Sie in der Seitenleiste den Bereich für Patienten.

<img width="237" height="206" alt="Screenshot 2026-09-02 at 11 32 35" src="https://github.com/user-attachments/assets/26dfc261-2555-45e2-b366-fd174b2bbcc5" />

> Schnellauswahl über Seitenleiste

**ODER** direkt von dem Dashboard [[20 - Dashboard|20-Dashboard]] über Schaltfläche "+ Neuer Patient"

<img width="1226" height="115" alt="Screenshot 2026-09-02 at 11 34 56" src="https://github.com/user-attachments/assets/34b244e9-3cdc-42a3-9886-70219c6743d6" />

> Schnellauswahl über Dashboard

**ODER** über die Schnellauswahl einer Uhr auf dem Dashboard [[20 - Dashboard|20-Dashboard]], bei der keine Erfassung aktiv ist

<img width="390" height="257" alt="Screenshot 2026-09-02 at 11 38 58" src="https://github.com/user-attachments/assets/3fa54b5b-8ba2-492e-82b6-f24b474e7908" />

> Schnellauswahl für UHr ohne Erfassungszeitraum

2. Suchen Sie den gewünschten Patienten.

<img width="1000" height="350" alt="Screenshot 2026-09-02 at 11 43 38" src="https://github.com/user-attachments/assets/81e28b56-55f2-473d-8bba-15ca3b7e7456" />

> Suche über Fallnummer / Nachname

3. Öffnen Sie den entsprechenden Eintrag.

<img width="1000" height="310" alt="Screenshot 2026-09-02 at 11 45 37" src="https://github.com/user-attachments/assets/30892e45-bfac-4f33-ad91-3e1e269f4892" />

> Auswahlmöglichkeiten des Gefundenen Eintrags

Anschließend wird die Detailansicht des Patienten angezeigt.

## Patienteninformationen

Im oberen Bereich sehen Sie die im watchReceiver hinterlegten Informationen zum Patienten.

Dazu gehören:

| Angabe                        | Bedeutung                                                                |
| ----------------------------- | ------------------------------------------------------------------------ |
| **Vorname und Nachname**      | Name des Patienten                                                       |
| **Geburtsdatum**              | Geburtsdatum des Patienten                                               |
| **Fallnummer**                | Kennung des zugehörigen klinischen Falls                                 |
| **Patienten-ID**              | Weitere Kennung des Patienten                                            |
| **Patientenstatus**           | Aktueller Zustand des Patienten im watchReceiver                         |
| **PMS-Aktualität**            | Information darüber, wie aktuell die übernommenen Patientendaten sind    |
| **Letzte PMS-Aktualisierung** | Zeitpunkt der letzten Aktualisierung der Patientendaten                  |
| **PMS gültig bis**            | Zeitpunkt, bis zu dem die vorliegenden Patientendaten als aktuell gelten |

Zusätzlich können technische Identifikationsmerkmale wie eine interne ID oder UUID angezeigt werden. Für den normalen Arbeitsablauf sind diese in der Regel weniger wichtig als Name, Geburtsdatum und Fallnummer.

<img width="1000" height="300" alt="Screenshot 2026-09-02 at 14 17 45" src="https://github.com/user-attachments/assets/f9a8479a-1b81-4c16-a97b-3814aeb4caea" />

> Stammdaten im Detail 

## Fallnummer

Die **Fallnummer** dient dazu, den zugehörigen klinischen Fall zu identifizieren (analog zur IS-H Fallnummer) und die passenden Patientendaten abzurufen.

Achten Sie insbesondere beim Anlegen eines Patienten darauf, die richtige Fallnummer zu verwenden (Mit Patientenetikett abgleichen!)

Nach dem Laden der Patientendaten sollten Sie prüfen, ob die angezeigten Angaben zum gewünschten Patienten gehören.

**Wichtig:** Die Fallnummer und die Patienten-ID sind unterschiedliche Kennungen.

Weitere Informationen finden Sie unter [[02 - Begriffe und Orientierung|02-Begriffe-und-Orientierung]]

## Aktueller Erfassungszeitraum

Wenn für den Patienten aktuell ein aktiver Erfassungszeitraum vorhanden ist, wird dies deutlich angezeigt:

<img width="1000" height="550" alt="Screenshot 2026-09-02 at 14 26 32" src="https://github.com/user-attachments/assets/58cdbbfd-4611-4497-8041-bb52f86f19fe" />

> Ansicht für Patient, wenn bereits Erfassungszeitraum vorhanden

Je nach Ansicht können Sie dort beispielsweise sehen:

* den aktuellen Status,
* Beginn und Ende des Erfassungszeitraums,
* eine Kennung des Erfassungszeitraums und
* eine Aktion zum Öffnen der Detailansicht.

Der Status zeigt an, in welchem Zustand sich der Erfassungszeitraum aktuell befindet.

Die genaue Bedeutung der einzelnen Statusanzeigen wird unter [[25 - Statusanzeigen und Badges|25-Statusanzeigen-und-Badges]] erläutert.

## Frühere Erfassungszeiträume

Unterhalb des aktuellen Erfassungszeitraums werden frühere Erfassungszeiträume des Patienten angezeigt.

Diese Übersicht hilft dabei, bereits beendete oder nicht mehr aktive Erfassungen nachzuvollziehen und die darin enthaltenen Daten zu sehen.

In der Patientenansicht sind dabei folgende Informationen sichtbar:

* Kennung beziehungsweise UUID,
* Status,
* Startzeitpunkt und
* Endzeitpunkt.

Über einen Eintrag können Sie die zugehörige Detailansicht öffnen.

<img width="1000" height="280" alt="Screenshot 2026-09-02 at 14 33 35" src="https://github.com/user-attachments/assets/1d9bbe5a-d7a7-4d76-970d-f873baf681cd" />

> Liste der nicht aktiven Erfassungszeiträume eines Patienten

### Aktueller und früherer Erfassungszeitraum

Die Patientenansicht unterscheidet zwischen dem aktuell relevanten Erfassungszeitraum und früheren Erfassungen.

Ein früherer Erfassungszeitraum ist nicht automatisch „gelöscht“. Sein genauer Zustand ergibt sich aus dem angezeigten Status.

Welche Aktionen bei einem früheren Erfassungszeitraum noch möglich sind, hängt ebenfalls von diesem Status ab.

## Einen neuen Erfassungszeitraum anlegen

Die Patientenansicht ist der zentrale Ausgangspunkt, um für einen bereits vorhandenen Patienten einen neuen Erfassungszeitraum anzulegen.

1. Öffnen Sie den gewünschten Patienten.
2. Prüfen Sie die angezeigten Patientendaten.
3. Prüfen Sie, ob bereits ein aktueller Erfassungszeitraum vorhanden ist.
4. Wählen Sie **„Erfassungszeitraum erstellen“**, sofern diese Aktion zur Verfügung steht.
5. Geben Sie im folgenden Dialog die erforderlichen Angaben ein und wählen Sie die vorgesehene ClinicalWear-Uhr aus.

Die vollständige Anleitung finden Sie unter [[22 - Einen Erfassungszeitraum anlegen|22-Einen-Erfassungszeitraum-anlegen]]

<img width="1000" height="630" alt="Screenshot 2026-09-02 at 14 41 12" src="https://github.com/user-attachments/assets/73190668-c943-4ab4-876a-b13f94ffdb5d" />

> Patient ohne aktive Umfrage

### Wenn kein neuer Erfassungszeitraum erstellt werden kann

Die Erstellung kann abhängig vom aktuellen Zustand des Patienten, bestehender Erfassungszeiträume oder der verfügbaren ClinicalWear-Uhren eingeschränkt sein.

Wenn die Schaltfläche nicht zur Verfügung steht oder die Erstellung abgelehnt wird, prüfen Sie zunächst:

* ob bereits ein aktueller Erfassungszeitraum vorhanden ist,
* ob eine geeignete ClinicalWear-Uhr verfügbar ist und
* welchen Status die vorhandenen Einträge besitzen.


## Datenaktualität prüfen

Die Patientenansicht zeigt Informationen dazu, wie aktuell die übernommenen Patientendaten sind.

Achten Sie insbesondere auf:

* **PMS-Aktualität**
* **Letzte PMS-Aktualisierung**
* **PMS gültig bis**

Wenn die Anwendung darauf hinweist, dass die Daten nicht mehr ausreichend aktuell sind, kann der Patient neu über die Fallnummer registriert werden [[20 - Dashboard|20-Dashboard]] oder direkt über die Patientenliste "Patient registrieren / öffnen"

## Daten manuell aktualisieren

Falls die Patientenansicht eine Schaltfläche **„Aktualisieren“** besitzt, können Sie damit die aktuell angezeigten Informationen neu laden.

## Zusammenfassung

Die Patientenansicht beantwortet vor allem vier Fragen:

1. **Habe ich den richtigen Patienten geöffnet?**
2. **Ist die Fallnummer aktuell?**
3. **Gibt es bereits einen aktuellen Erfassungszeitraum?**
4. **Kann ich einen bestehenden Erfassungszeitraum öffnen oder einen neuen anlegen?**

Für den normalen Arbeitsablauf sind insbesondere **Fallnummer**, **Patientendaten**, **aktueller Erfassungszeitraum** und dessen **Status** relevant.
