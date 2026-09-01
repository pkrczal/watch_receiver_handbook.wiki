# Patientenansicht

## Patienteninformationen

Die **Patientenansicht** zeigt alle relevanten Informationen zu einem einzelnen Patienten an und ermöglicht die Verwaltung seiner Erfassungszeiträume.

### Öffnen der Patientenansicht

Um die Patientenansicht zu öffnen, gehen Sie folgendermaßen vor:

1. Navigieren Sie zur **Patientenliste** über das Navigationsmenü
2. Klicken Sie auf einen Patienten in der Liste, um dessen **Details** zu öffnen
3. Die Patientenansicht wird angezeigt und zeigt alle Informationen und Erfassungszeiträume für diesen Patienten

### Sichtbare Stammdaten

Die Patientenansicht zeigt folgende Stammdaten des Patienten:

| Feld | Bedeutung |
|------|-----------|
| **ID** | Eindeutige Patienten-ID im System |
| **UUID** | Universally Unique Identifier des Patienten (kann kopiert werden) |
| **Patientenstatus** | Aktueller Status des Patienten (angezeigt als farbiges Badge) |
| **Vorname** | Vorname des Patienten |
| **Nachname** | Nachname des Patienten |
| **Fallnummer** | Eindeutige Fallnummer für die medizinische Fallverwaltung |
| **Patienten-ID** | Weitere Identifikationsnummer des Patienten |
| **Geburtsdatum** | Geburtsdatum des Patienten |
| **PMS-Aktualität** | Status der Daten im Praxis-Management-System (aktuell oder Aktualisierung erforderlich) |
| **Letzte PMS-Aktualisierung** | Zeitstempel der letzten Synchronisation mit dem PMS |
| **PMS gültig bis** | Ablaufdatum der gültigen PMS-Daten |

### Fallnummer – Bedeutung und Verwendung

Die **Fallnummer** ist eine eindeutige Kennung, die einen Patientenfall im System identifiziert. Sie wird verwendet für:

- **Eindeutige Zuordnung**: Die Fallnummer verknüpft einen Patienten mit seinem spezifischen Fall im Praxis-Management-System (PMS)
- **Datensynchronisation**: Die Fallnummer ist erforderlich, um Patientendaten vom PMS abzurufen und zu aktualisieren
- **Registrierung**: Beim Registrieren eines Patienten ist die Fallnummer erforderlich, um die Patientendaten vom PMS zu laden

> **Hinweis**: Falls eine Fallnummer nicht korrekt erkannt wird, warten Sie ca. 1 Minute und versuchen Sie erneut. Der Kommunikationsserver verarbeitet Anfragen sequenziell.

---

## Erfassungszeiträume des Patienten

Ein **Erfassungszeitraum** ist eine zeitlich begrenzte Periode, in der für einen Patienten Daten erfasst werden. Jeder Erfassungszeitraum hat einen definierten Start- und Endzeitpunkt sowie einen Status, der den aktuellen Zustand anzeigt.

### Aktiver Erfassungszeitraum

Der aktive Erfassungszeitraum wird in einem eigenen Bereich angezeigt und bietet schnellen Zugriff auf die laufende Datenerfassung:

- **Anzeige**: Der Erfassungszeitraum wird prominent dargestellt mit seiner ID und seinem Status
- **Start- und Enddatum**: Beide Daten werden angezeigt, um die zeitliche Spanne zu verdeutlichen
- **Status-Anzeige**: Ein farbiges Badge zeigt den aktuellen Status (z.B. laufend, pausiert)
- **Aktion**: Ein Button ermöglicht das schnelle Öffnen des Erfassungszeitraums zum Bearbeiten von Daten

**Wenn kein aktiver Erfassungszeitraum vorhanden ist:**

- Eine leere Ansicht wird angezeigt mit dem Text "Kein laufender Erfassungszeitraum"
- Es wird die Möglichkeit angeboten, einen neuen Erfassungszeitraum zu erstellen
- Ein Button mit dem Label "Erfassungszeitraum erstellen" führt zum Erstellungsdialog

### Frühere Erfassungszeiträume

Frühere (abgeschlossene oder gesperrte) Erfassungszeiträume werden in einer Tabellenansicht angezeigt:

| Spalte | Inhalt |
|--------|--------|
| **UUID** | Eindeutige Kennung des Erfassungszeitraums |
| **Status** | Aktueller Status (beendet, gesperrt, etc.) – dargestellt als farbiges Badge |
| **Startdatum** | Beginn des Erfassungszeitraums |
| **Enddatum** | Ende des Erfassungszeitraums |

**Unterscheidung aktiver und abgeschlossener Erfassungszeiträume:**

- **Aktiver Erfassungszeitraum**: Wird in einem separaten, hervorgehobenen Bereich mit der Überschrift "Erfassungszeitraum" angezeigt. Dieser Bereich enthält auch eine Warnung, wenn die Erstellung neuer Erfassungszeiträume gesperrt ist.
- **Abgeschlossene Erfassungszeiträume**: Werden in der Tabelle "Vorherige Erfassungszeiträume (beendet/gesperrt)" aufgelistet. Ihre Status-Badges zeigen visuell, dass diese Erfassungszeiträume nicht mehr aktiv sind.

**Pagination**: Falls mehr als 10 frühere Erfassungszeiträume vorhanden sind, wird eine Seitennummerierung angezeigt, um durch die Seiten zu navigieren.

---

## Einen Erfassungszeitraum öffnen

### Aktiven Erfassungszeitraum öffnen

1. Suchen Sie den Bereich **"Erfassungszeitraum"** in der Patientenansicht
2. Klicken Sie auf den Button **"Erfassungszeitraum öffnen"**
3. Der Erfassungszeitraum öffnet sich in der Detailansicht

### Früheren Erfassungszeitraum öffnen

1. Scrollen Sie zum Bereich **"Vorherige Erfassungszeiträume (beendet/gesperrt)"**
2. Klicken Sie auf die gewünschte Zeile in der Tabelle
3. Der Erfassungszeitraum öffnet sich in der Detailansicht

> **Hinweis**: Frühere Erfassungszeiträume können normalerweise nicht bearbeitet werden, können aber zur Ansicht und Überprüfung der erfassten Daten geöffnet werden.

---

## Einen neuen Erfassungszeitraum anlegen

Es gibt zwei Möglichkeiten, einen neuen Erfassungszeitraum anzulegen:

### Aus der Patientenansicht (empfohlen)

1. Öffnen Sie die Patientenansicht des gewünschten Patienten
2. Im Bereich **"Erfassungszeitraum"** wird angezeigt:
   - "Kein laufender Erfassungszeitraum" (wenn noch keiner aktiv ist)
   - "Für diesen Patienten kann ein neuer Erfassungszeitraum erstellt werden."
3. Klicken Sie auf den Button **"Erfassungszeitraum erstellen"**
4. Der Erstellungsdialog wird geöffnet

### Aus dem Dashboard

1. Navigieren Sie zum **Dashboard**
2. Klicken Sie auf den Button **"Erfassungszeitraum erstellen"** im Dashboard
3. Wählen Sie den gewünschten Patienten
4. Der Erstellungsdialog wird geöffnet

**Hinweis zur Erstellung**: Wenn bereits ein nicht gesperrter Erfassungszeitraum für diesen Patienten aktiv ist, wird die Erstellung gesperrt. Es kann immer nur ein aktiver Erfassungszeitraum pro Patient gleichzeitig bestehen. Sie müssen den aktuellen Erfassungszeitraum zunächst beenden, bevor Sie einen neuen anlegen können.

---

## Screenshots

### Vollständige Patientenansicht

🖼️ **Bildplatzhalter**: Screenshot einer vollständigen Patientenansicht mit folgenden Elementen:
- Patienteninformationen (Stammdaten) oben
- Aktiver Erfassungszeitraum in der Mitte
- Liste früherer Erfassungszeiträume darunter
- Anonymisierte Beispieldaten für Demonstration

### Aktiver vs. Abgeschlossener Erfassungszeitraum

🖼️ **Bildplatzhalter** (optional): Detailansicht der Unterschiede zwischen:
- **Aktiver Erfassungszeitraum**: Hervorgehobener Bereich mit Aktionsbutton
- **Abgeschlossene Erfassungszeiträume**: Tabellarische Auflistung mit unterschiedlicher visueller Gestaltung

---

## Hilfreiche Tipps

- **Daten aktualisieren**: Klicken Sie auf den Button "Aktualisieren" oben rechts in der Patientenansicht, um die Daten neu zu laden
- **UUID kopieren**: Die Patienten-UUID kann mit einem Klick auf das Kopiersymbol in die Zwischenablage kopiert werden
- **PMS-Status überprüfen**: Achten Sie auf die PMS-Aktualität – wenn "Aktualisierung erforderlich" angezeigt wird, können Sie die Daten durch die nächste Synchronisation aktualisieren
- **Erfassungszeiträume verwalten**: Verwenden Sie die Tabellenansicht, um schnell einen Überblick über alle früheren Erfassungszeiträume zu erhalten

---

**Weitere Informationen:**
- [Erfassungszeiträume verwalten](Erfassungszeitraum.md)
- [Patienten registrieren](Patientenregistrierung.md)
- [Dashboard](Dashboard.md)
