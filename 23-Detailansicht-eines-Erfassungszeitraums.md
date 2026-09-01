# Detailansicht eines Erfassungszeitraums

Diese Seite erklärt sämtliche Informationsbereiche, die in der Detailansicht eines aktiven oder abgeschlossenen Erfassungszeitraums angezeigt werden.

> **Info**: Die Bedienung der verfügbaren Aktionsbuttons wird auf der Seite [Erfassungszeitraum-Aktionen](Erfassungszeitraum-Aktionen.md) dokumentiert.

---

## Überblick

![Placeholder: Screenshot der Detailansicht eines Erfassungszeitraums mit nummerierten Informationsbereichen](images/questionnaire-detail-overview.png)

Die Detailansicht gibt Ihnen einen umfassenden Überblick über einen Erfassungszeitraum und dessen Datenerfassungsprozess.

**Inhalte:**
1. [Identifikation und Status](#identifikation-und-status)
2. [Patient und ClinicalWear-Uhr](#patient-und-clinicalwear-uhr)
3. [Zeitraum](#zeitraum)
4. [Polling-Job & Synchronisation](#polling-job--synchronisation)
5. [Empfangene Daten](#empfangene-daten)
6. [Verfügbare Aktionen](#verfügbare-aktionen)

---

## Identifikation und Status

Am Anfang der Detailansicht finden Sie eine Übersichtskarte mit den wesentlichen Identifikationsmerkmalen.

### UUID

Die **UUID** ist die eindeutige Identifikationsnummer des Erfassungszeitraums im gesamten System. Sie können diese UUID anklicken, um sie in die Zwischenablage zu kopieren.

### Status

Der **Status** zeigt den aktuellen lokalen Zustand des Erfassungszeitraums an. Die genaue Bedeutung aller Statuswerte finden Sie unter [Statusanzeigen und Badges](Statusanzeigen-und-Badges.md).

Häufige Statuswerte sind:
- **PENDING**: Der Erfassungszeitraum wurde erstellt, aber noch nicht auf das Gerät übertragen
- **ACTIVE**: Der Erfassungszeitraum ist aktiv und sammelt Daten
- **LOCKED**: Der Erfassungszeitraum ist gesperrt und akzeptiert keine neuen Daten
- **COMPLETED**: Die Datenerfassung ist abgeschlossen
- **DELETED**: Der Erfassungszeitraum wurde gelöscht

### Datenerfassungsgerät

Das **Datenerfassungsgerät** zeigt, welche ClinicalWear-Uhr diesem Erfassungszeitraum zugeordnet ist. Hier wird der Geräte-Benutzername angezeigt (z. B. der Uhr-Identifikator).

### Zuletzt aktualisiert

Das Feld **Zuletzt aktualisiert** zeigt den Zeitstempel der letzten Änderung an diesem Erfassungszeitraum an.

---

## Patient und ClinicalWear-Uhr

Die Patientensection enthält alle Informationen zur Person, deren Daten erfasst werden.

### Patient-Identifikation

- **UUID**: Eindeutige Identifikationsnummer des Patienten im System (kopierbar)
- **Vorname**: Der Vorname des Patienten
- **Nachname**: Der Nachname des Patienten

### Patienten-Bezugsdaten

- **Fallnummer**: Eindeutige Referenznummer für den Behandlungsfall (kopierbar, falls vorhanden)
- **Patienten-ID**: Eindeutige Patientenkennung im klinischen System (kopierbar, falls vorhanden)

---

## Zeitraum

Die Zeitraumsection definiert das Datenerfassungsfenster.

- **Startzeit**: Der Zeitpunkt, ab dem der Erfassungszeitraum aktiv wurde oder werden soll
- **Endzeit**: Der Zeitpunkt, an dem die Datenerfassung endet oder endete

> **Info**: Der Erfassungszeitraum wird in der Regel nicht länger als 7 Tage nach dem Startzeitpunkt verlängert. Weitere Informationen finden Sie unter [Erfassungszeitraum verlängern](Erfassungszeitraum-Aktionen.md#erfassungszeitraum-verlängern).

---

## Polling-Job & Synchronisation

Der **Polling-Job** ist der zentrale Mechanismus zur automatischen Datenabfrage von der ClinicalWear-Uhr. Dieser Bereich zeigt den Status und die Historie der Datenabfrageversuche.

### Polling-Job-Status

Der Status zeigt den aktuellen Zustand des Polling-Jobs an:

- **Aktiv**: Der Polling-Job läuft gerade oder wird regelmäßig ausgeführt
- **Geplant**: Der nächste Polling-Versuch ist geplant
- **Warte auf Wiederholung**: Nach einem fehlgeschlagenen Versuch wartet das System vor dem nächsten Versuch
- **Abgeschlossen**: Der Polling-Job hat seine Arbeit beendet
- **Fehlgeschlagen (dauerhaft)**: Der Polling-Job ist mit einem nicht behebbaren Fehler gestoppt

Detaillierte Erklärungen zu allen Polling-Status-Werten finden Sie unter [Statusanzeigen und Badges](Statusanzeigen-und-Badges.md#polling-status).

### Polling-Statistiken

- **Anzahl Läufe**: Die Gesamtanzahl der Polling-Versuche für diesen Erfassungszeitraum
- **Aufeinanderfolgende Fehler**: Die Anzahl der hintereinander fehlgeschlagenen Polling-Versuche. Wenn dieser Wert größer als 0 ist, deutet dies auf ein Problem hin, das Aufmerksamkeit erfordert

### Polling-Zeitstempel

- **Nächste Abfrage um**: Der geplante Zeitpunkt des nächsten Polling-Versuchs
- **Zuletzt gestartet**: Der Zeitpunkt, zu dem der letzte Polling-Versuch begonnen hat
- **Zuletzt abgeschlossen**: Der Zeitpunkt, zu dem der letzte erfolgreiche Polling-Versuch endete

### Fehlerinformationen

Wenn der Polling-Job einen Fehler verursacht hat:

- **Zuletzt fehlgeschlagen**: Der Zeitpunkt des letzten fehlgeschlagenen Polling-Versuchs
- **Fehlercode**: Ein technischer Code, der die Art des Fehlers beschreibt
- **Fehlermeldung**: Eine ausführliche Beschreibung des aufgetretenen Fehlers

### Kein Polling-Job

Wenn noch kein Polling-Job für diesen Erfassungszeitraum existiert, wird stattdessen eine Meldung angezeigt. Dies ist normal für neu erstellte Erfassungszeiträume.

---

## Empfangene Daten

Die **Datenpunkttabelle** zeigt alle von der ClinicalWear-Uhr empfangenen Datenpakete.

### Datenpunktspalten

| Spalte | Beschreibung |
|--------|-------------|
| **Status** | Der aktuelle Verarbeitungsstatus des Datenpunkts (siehe [Status-Werte](#datenpunkt-status-werte)) |
| **Payload-Schema** | Der Datentyp, den dieser Datenpunkt enthält (z. B. `wear_os_clinical_data_batch` für Wear-OS-Gesundheitsdaten) |
| **Erstellt** | Der Zeitpunkt, an dem dieser Datenpunkt auf der Uhr erstellt wurde |
| **Aktualisiert** | Der Zeitpunkt der letzten Änderung an diesem Datenpunkt |
| **Fehlercode** | Falls vorhanden: Ein Code, der anzeigt, welcher Fehler bei der Verarbeitung aufgetreten ist |

### Datenpunkt-Status-Werte

Die genaue Bedeutung aller Status-Werte finden Sie unter [Statusanzeigen und Badges - Datenpunkt-Status](Statusanzeigen-und-Badges.md#datenpunkt-status).

Häufige Status:
- **Wird geladen**: Der Datenpunkt wird gerade von der Uhr abgerufen
- **Wird entschlüsselt**: Der Datenpunkt wird nach dem Erhalt entschlüsselt
- **Ausstehend**: Der Datenpunkt wartet auf Verarbeitung
- **Verarbeitet**: Der Datenpunkt wurde lokal verarbeitet
- **Übertragen**: Der Datenpunkt wurde erfolgreich ins System hochgeladen
- **Abruf fehlgeschlagen**: Der Datenpunkt konnte nicht von der Uhr abgerufen werden
- **Entschlüsselung fehlgeschlagen**: Der Datenpunkt konnte nicht entschlüsselt werden

### Datenpunkt-Details

Klicken Sie auf einen Datenpunkt in der Tabelle, um die detaillierten Daten anzuzeigen:

- Rohe Daten (im JSON-Format)
- Spezifische Messwerte (z. B. Herzfrequenz, Schritte, Blutsauerstoff, Hauttemperatur)
- Metadaten wie Batch-ID, lokale ID und Zeitstempel

### Daten visualisieren

Mit dem Button **Daten visualisieren** können Sie alle verfügbaren Messwerte grafisch darstellen:

- Herzfrequenzkurven
- Tägliche und stundenweise Schritte
- Blutsauerstoff-Messwerte
- Hauttemperatur-Verlauf

---

## Verfügbare Aktionen

Die Aktionssection enthält die wichtigsten Funktionen zur Verwaltung des Erfassungszeitraums.

> **Detaillierte Anleitungen**: Die genaue Bedienung jeder Aktion finden Sie auf der Seite [Erfassungszeitraum-Aktionen](Erfassungszeitraum-Aktionen.md).

### Hauptaktionen

- **Auf Remote übertragen**: Sendet den Erfassungszeitraum zum konfigurierten Gerät/zur Middleware
- **Hochladen in EDC**: Überträgt die erfassten Daten direkt ins externe Datenerfassungssystem
- **Dauer verlängern**: Verlängert das Enddatum des Erfassungszeitraums
- **Remote deaktivieren**: Stoppt die Datenerfassung auf dem Gerät (nicht rückgängig zu machen)
- **Lokal sperren**: Sperrt den Erfassungszeitraum lokal (nur vor dem Übertragen möglich)
- **Lokal löschen**: Markiert den Erfassungszeitraum als gelöscht (nur nach Sperrung möglich)

### Synchronisationsaktionen

- **Daten synchronisieren**: Manueller Abruf von Daten von der Uhr
- **Automatisches Polling jetzt ausführen**: Startet einen sofortigen manuellen Polling-Versuch (neben dem automatischen Polling-Schedule)

Welche Aktionen verfügbar sind, hängt vom aktuellen Status des Erfassungszeitraums ab. Einige Aktionen sind nur in bestimmten Zuständen aktiviert.

---

## Verwandte Seiten

- [Statusanzeigen und Badges](Statusanzeigen-und-Badges.md) — Erklärung aller Status-Werte und visuellen Indikatoren
- [Erfassungszeitraum-Aktionen](Erfassungszeitraum-Aktionen.md) — Detaillierte Anleitungen für alle Aktionsbuttons
- [Einen Erfassungszeitraum anlegen](Einen-Erfassungszeitraum-anlegen.md) — Wie man einen neuen Erfassungszeitraum erstellt
- [Patientenansicht](Patientenansicht.md) — Übersicht über Patientendaten
