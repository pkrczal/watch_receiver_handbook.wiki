# Deaktivieren, Sperren und Löschen

Diese Seite erklärt die Unterschiede zwischen drei ähnlich klingenden Aktionen, die die Verwaltung von Erfassungszeiträumen beeinflussen. Diese sind **nicht identisch** und haben sehr unterschiedliche Auswirkungen auf Ihr System.

---

## Schnelle Übersicht

| Aktion | Was passiert? | Wann verwenden? | Rückgängig möglich? | Betrifft |
|--------|---------------|-----------------|---------------------|---------| 
| **Lokal sperren** | Der Erfassungszeitraum wird lokal als **LOCKED** markiert. Die Datenerfassung auf der Uhr wird NICHT beeinflusst. | Bevor Sie einen Erfassungszeitraum lokal löschen möchten, oder um ihn vor Änderungen zu schützen | ⚠️ Nur mit manueller Backend-Unterstützung | **Nur lokales System** |
| **Remote deaktivieren** | Der Erfassungszeitraum wird auf dem **Gerät (Remote-Middleware) deaktiviert**. Die Datenerfassung stoppt. Nicht synchronisierte Daten gehen verloren. | Wenn die Datenerfassung beendet werden soll und keine weiteren Daten mehr gesammelt werden sollen | ❌ **NICHT reversible** | **Remote-System + Gerät** |
| **Lokal löschen** | Der Erfassungszeitraum wird lokal als **DELETED** markiert. Er verschwindet aus der Liste. Der Eintrag bleibt in der Datenbank. Das Remote-System wird NICHT beeinflusst. | Um einen lokalgelöschten oder gesperrten Erfassungszeitraum aus der Ansicht zu entfernen | ✅ Ja (Datenbankzeile existiert noch) | **Nur lokales System** |

---

## Lokales Sperren

### Zweck

Ein Erfassungszeitraum wird **lokal gesperrt**, um ihn vorübergehend vor versehentlichen Änderungen zu schützen oder um die Voraussetzung für das lokale Löschen zu schaffen.

### Was ändert sich lokal?

- Der **Zustand des Erfassungszeitraums wird auf `LOCKED`** gesetzt
- Der Erfassungszeitraum kann nicht mehr für neue Push- oder Extend-Operationen verwendet werden
- Der Erfassungszeitraum wird **weiterhin in der normalen Liste angezeigt**
- Der Erfassungszeitraum **kann lokal gelöscht werden** (Voraussetzung)

### Was passiert auf dem Remote-System?

- **Nichts.** Die Sperraktion ist rein lokal
- Die Datenerfassung auf der Uhr/dem Gerät läuft **unverändert weiter**
- Das Remote-System ist sich der lokalen Sperre nicht bewusst
- Remote-Synchronisierungen können weiterhin stattfinden

### Wann diese Aktion nutzen?

- Sie möchten einen Erfassungszeitraum vorübergehend einfrieren, bevor Sie weitere Aktionen durchführen
- Sie bereiten einen Erfassungszeitraum auf das lokale Löschen vor
- Sie möchten verhindern, dass neue Daten zu einem Erfassungszeitraum hinzugefügt werden

### Voraussetzungen

- Der Erfassungszeitraum muss im Status **`PENDING`** sein
- Dies ist **nur eine lokale Aktion** – keine Netzwerkverbindung erforderlich

### Folgen für weitere Aktionen

| Aktion | Möglich nach Sperren? |
|--------|---------------------|
| Auf Remote übertragen (Push) | ❌ Nein |
| Dauer verlängern (Extend) | ❌ Nein |
| Remote deaktivieren | ✅ Ja (bei Status `LOCKED`) |
| Lokal löschen | ✅ Ja – dies ist oft der nächste Schritt |
| Daten synchronisieren | ✅ Ja |

### So sperren Sie einen Erfassungszeitraum

1. Öffnen Sie den Erfassungszeitraum in der Detailansicht
2. Klicken Sie auf den Button **„Lokal sperren"**
3. Die Sperre wird sofort angewendet
4. Der Status ändert sich zu `LOCKED`

**Bildplatzhalter:**
> 🖼️ Screenshot: Button „Lokal sperren" in der Erfassungszeitraum-Detailansicht

---

## Remote Deaktivieren

### Zweck

Ein Erfassungszeitraum wird **auf dem Gerät/der Remote-Middleware deaktiviert**, um die Datenerfassung zu beenden. Dies ist eine **endgültige Aktion** und kann nicht rückgängig gemacht werden.

### Was ändert sich auf dem Remote-System?

- Der Erfassungszeitraum wird auf dem Gerät deaktiviert
- Der Zustand ändert sich zu **`DEACTIVATED_BY_USER`**
- **Die Datenerfassung auf der Uhr/dem Wearable stoppt**
- Remote-Uploads werden **deaktiviert**

### Was passiert lokal?

- Der lokale Zustand wird auf **`DEACTIVATED_BY_USER`** aktualisiert (nach erfolgreicher Synchronisierung)
- Der Erfassungszeitraum bleibt in der normalen Liste sichtbar
- Der Erfassungszeitraum kann weiterhin aus der Liste entfernt werden (lokal gelöscht)
- Der lokale Datenbankeintrag bleibt **unverändert**

### Wichtig: Nicht synchronisierte Daten gehen VERLOREN!

⚠️ **Achtung:** Wenn auf der Uhr/dem Gerät noch Daten warten, die nicht synchronisiert wurden:
- Diese Daten werden **gelöscht** und sind **nicht wiederherstellbar**
- Eine Synchronisierung nach der Deaktivierung ist möglich, aber es werden nur die Daten abgerufen, die bereits auf dem Remote-System sind
- Sie sollten eine manuelle Synchronisierung durchführen, **bevor** Sie deaktivieren

### Wann diese Aktion nutzen?

- Sie möchten die Datenerfassung auf der Uhr beenden
- Die Erfassungsperiode ist vorbei
- Der Patient/das Gerät hat keine weiteren Daten zu liefern
- Sie möchten keine neuen Daten mehr einsammeln

### Voraussetzungen

- Der Erfassungszeitraum muss im Status **`ACTIVE`**, **`COMPLETED`** oder **`LOCKED`** sein
- Das Remote-System (Clinical Exchange / Middleware) muss **erreichbar** sein
- Für `PENDING` oder `PUSHING` Status ist eine Deaktivierung **nicht möglich** (um Mehrdeutigkeiten zu vermeiden)

### Rückgängig machen

**Diese Aktion ist NICHT reversible.** Sie können einen deaktivierten Erfassungszeitraum nicht wieder aktivieren. Wenn Sie versehentlich deaktiviert haben, müssen Sie einen **neuen Erfassungszeitraum erstellen**.

### Ablauf der Deaktivierung

1. Öffnen Sie den Erfassungszeitraum in der Detailansicht
2. Klicken Sie auf den Button **„Remote deaktivieren"**
3. Ein Bestätigungsdialog erscheint
4. Überprüfen Sie die Warnungen sorgfältig
5. Klicken Sie **„Erfassungszeitraum deaktivieren"**
6. Das System sendet die Deaktivierung an die Remote-Middleware
7. Der Status wird aktualisiert (ggf. nach Synchronisierung)

### Bestätigungsdialog

**Bildplatzhalter:**
> 🖼️ Screenshot: Bestätigungsdialog für Remote-Deaktivierung mit Warnhinweisen

Der Dialog zeigt folgende Informationen:

- **Titel:** „Remote-Erfassungszeitraum deaktivieren"
- **Hauptmeldung:** „Sie sind dabei, einen nicht beendeten Erfassungszeitraum in der Remote-Middleware zu deaktivieren."
- **Warnungen:**
  - Remote-Uploads werden deaktiviert
  - Automatisches Polling kann gemäß Backend-Verhalten deaktiviert werden
  - **Nicht synchronisierte Daten auf der Uhr gehen verloren und können nicht mehr gesichert werden**
  - Eine manuelle End-Synchronisierung kann weiterhin möglich sein, solange Remote-Daten vorhanden sind

---

## Lokal Löschen

### Zweck

Ein Erfassungszeitraum wird **lokal aus der Ansicht entfernt**, indem er als **DELETED** markiert wird. Dies ist eine **lokale-only Aktion** und beeinflusst das Remote-System nicht.

### Was ändert sich lokal?

- Der Zustand wird auf **`DELETED`** gesetzt
- Der Erfassungszeitraum **verschwindet aus der normalen Erfassungszeitraum-Liste**
- Der Erfassungszeitraum kann über eine Filterung nach Status `DELETED` noch eingesehen werden
- Der **Datenbankeintrag bleibt erhalten** – die Daten gehen nicht verloren
- Der Erfassungszeitraum ist für weitere lokale Operationen nicht zugänglich

### Was passiert auf dem Remote-System?

- **Absolut nichts.** Das Remote-System wird nicht benachrichtigt
- Wenn der Erfassungszeitraum auf dem Remote-System noch `ACTIVE` ist, bleibt er dort aktiv
- Remote-Daten werden nicht gelöscht
- Der nächste Sync wird lokale und Remote-Zustände nicht in Konflikt bringen (da die lokale Aktion nur die Sichtbarkeit ändert)

### Wann diese Aktion nutzen?

- Sie möchten einen gesperrten oder deaktivierten Erfassungszeitraum aus der normalen Ansicht entfernen
- Sie möchten die Liste übersichtlich halten
- Sie möchten Daten archivieren, aber nicht endgültig löschen
- Sie möchten Fehlerhafte Erfassungszeiträume verbergen, ohne sie zu löschen

### Voraussetzungen

- Der Erfassungszeitraum darf **nicht `ACTIVE` sein**
  - Grund: Ein aktiver Erfassungszeitraum muss zuerst remote deaktiviert werden
- Der Erfassungszeitraum darf **nicht bereits `DELETED`** sein
- Das Ergebnis der letzten Remote-Push-Operation muss **bekannt sein** (nicht `PUSH_FAILED_RETRYABLE` oder `PUSH_OUTCOME_UNKNOWN`)

### Rückgängig machen

**Ja, das ist möglich.** Der Datenbankeintrag bleibt bestehen. Durch Filterung nach Status `DELETED` können Sie den Erfassungszeitraum finden und theoretisch in den ursprünglichen Zustand zurückversetzen. Dies würde jedoch Backend-Support erfordern.

### Ablauf des lokalen Löschens (Einzeln)

1. Öffnen Sie den Erfassungszeitraum in der Detailansicht
2. Klicken Sie auf den Button **„Lokal löschen"**
3. Ein Bestätigungsdialog erscheint
4. Überprüfen Sie die Informationen
5. Klicken Sie **„Lokal löschen"**
6. Der Erfassungszeitraum wird als `DELETED` markiert und verschwindet
7. Eine Benachrichtigung bestätigt die erfolgreiche Aktion
8. Sie werden zur Erfassungszeitraum-Liste zurückgeleitet

### Bestätigungsdialog (Einzeln)

**Bildplatzhalter:**
> 🖼️ Screenshot: Bestätigungsdialog für lokales Löschen mit Warnungen

Der Dialog zeigt:
- **Titel:** „Als gelöscht markieren?"
- **Meldung:** Der Erfassungszeitraum wird in der normalen Watch-Receiver-Liste nicht mehr angezeigt. Der lokale Datenbankeintrag bleibt erhalten. Der Erfassungszeitraum wird nicht im Remote-System deaktiviert.
- **Warnungen:**
  - Der Erfassungszeitraum erscheint nicht mehr in der normalen lokalen Liste
  - Der lokale Datenbankeintrag bleibt erhalten
  - Diese Aktion deaktiviert den Erfassungszeitraum nicht im Remote-System
  - Wenn der Erfassungszeitraum noch aktiv ist, muss er zuerst remote deaktiviert werden

### Bulk-Löschen (Mehrere auf einmal)

Sie können auch mehrere Erfassungszeiträume gleichzeitig lokal löschen.

**Ablauf:**
1. Wechseln Sie zur Erfassungszeitraum-Liste
2. Wählen Sie mehrere Erfassungszeiträume aus (über die Checkboxen)
3. Klicken Sie auf **„Ausgewählte löschen"**
4. Ein Bulk-Bestätigungsdialog erscheint
5. Überprüfen Sie die Anzahl und Warnungen
6. Klicken Sie **„Lokal löschen"**
7. Alle ausgewählten Erfassungszeiträume werden als `DELETED` markiert

### Bestätigungsdialog (Bulk)

**Bildplatzhalter:**
> 🖼️ Screenshot: Bestätigungsdialog für Bulk-Löschen mit Auswahl-Übersicht

Der Dialog zeigt:
- **Titel:** „Als gelöscht markieren?"
- **Anzahl:** Wie viele Erfassungszeiträume ausgewählt sind
- **Meldung:** Ausgewählte Erfassungszeiträume werden nur lokal im Watch Receiver als `DELETED` markiert
- **Warnungen (mit Symbolen):**
  - 💡 **Nur lokale Aktion:** Diese Aktion betrifft nur den lokalen Watch Receiver
  - 🗄️ **Datenbankzeilen bleiben:** Lokale Datenbankzeilen bleiben erhalten
  - 👁️ **Aus Liste verschwunden:** Gelöschte Erfassungszeiträume verschwinden aus der normalen Liste
  - ⚠️ **Aktive brauchen Remote-Deaktivierung:** Aktive Erfassungszeiträume können lokal nicht gelöscht werden und müssen zuerst remote deaktiviert werden

---

## Wichtige Warnungen

### ⚠️ Warnung: Nicht synchronisierte Daten gehen verloren

**Remote Deaktivieren ist NICHT reversible.** Wenn Sie einen Erfassungszeitraum auf der Middleware deaktivieren:
- Daten auf der Uhr, die noch nicht synchronisiert wurden, gehen **verloren**
- Eine Synchronisierung nach der Deaktivierung kann nur noch Daten abrufen, die bereits auf dem Remote-System sind
- **Führen Sie immer eine manuelle Synchronisierung durch, bevor Sie deaktivieren**

### ⚠️ Warnung: Reihenfolge beachten

Wenn ein Erfassungszeitraum noch `ACTIVE` ist:
1. Sie können ihn **nicht lokal löschen**, ohne ihn zuerst zu deaktivieren
2. Sie **müssen zuerst `Remote deaktivieren`** durchführen
3. **Danach** können Sie `Lokal löschen`

### ⚠️ Warnung: Lokales Löschen betrifft die Remote nicht

Das lokale Löschen markiert einen Erfassungszeitraum nur in ClinicalWear als `DELETED`. Es:
- **Löscht keine Daten auf der Remote-Middleware**
- **Stoppt nicht die Datenerfassung** auf der Uhr
- **Beendet Uploads nicht** – Sie müssen zuerst `Remote deaktivieren`

---

## Entscheidungshilfe: Welche Aktion brauche ich?

```
Ich möchte einen Erfassungszeitraum verbergen
  ↓
Welcher Status hat der Erfassungszeitraum?

├─ ACTIVE / COMPLETED
│  ├─ Ich brauche noch die Daten
│  │  → Führen Sie zuerst "Daten synchronisieren" durch
│  └─ Ich bin fertig
│     → 1. Remote deaktivieren
│        2. Lokal löschen
│
├─ PENDING
│  └─ Lokal sperren (optional) → Lokal löschen
│
├─ LOCKED
│  └─ Lokal löschen (direkt)
│
└─ DELETED / DEACTIVATED_BY_USER
   └─ Erfassungszeitraum ist schon aus der Ansicht weg
      (oder wurde bereits gelöscht)
```

---

## Zusammenfassung der Zustandsübergänge

```
PENDING
  ├─→ Lokal sperren → LOCKED
  │                    └─→ Lokal löschen → DELETED (und verborgen)
  └─→ Remote deaktivieren → DEACTIVATED_BY_USER
                            └─→ Lokal löschen → DELETED (und verborgen)

ACTIVE
  └─→ Remote deaktivieren → DEACTIVATED_BY_USER
                            └─→ Lokal löschen → DELETED (und verborgen)

LOCKED
  └─→ Remote deaktivieren → DEACTIVATED_BY_USER
                            └─→ Lokal löschen → DELETED (und verborgen)
  └─→ Lokal löschen → DELETED (und verborgen)
```

---

## API-Endpoints für Entwickler

| Aktion | Endpoint | Methode | Lokal/Remote |
|--------|----------|---------|------------------|
| Lokal sperren | `/api/questionnaire/lock/{id}` | PUT | Lokal |
| Remote deaktivieren | `/remote/questionnaire/{id}/delete` | POST | Remote |
| Lokal löschen | `/api/questionnaire/{id}/delete` | POST | Lokal |
| Bulk lokal löschen | `/api/questionnaire/bulk-delete` | POST | Lokal |

---

## Weitere verwandte Abschlussaktionen

### Daten synchronisieren

- **Zweck:** Abrufen von Daten vom Remote-System in das lokale System
- **Auswirkung:** Aktualisiert Erfassungszeitraum-Daten, Polling-Jobs, etc.
- **Wichtig:** Sollte vor `Remote deaktivieren` durchgeführt werden, um keine Daten zu verlieren
- **Rückgängig:** Ja (Daten bleiben bestehen)

### Polling-Job ausführen

- **Zweck:** Manuelles Abfragen von Daten vom Gerät auf die Middleware
- **Auswirkung:** Holt neue Daten, wenn vorhanden
- **Wichtig:** Nur bei bestimmten Polling-Job-Status möglich
- **Rückgängig:** Nicht nötig (nur das Abrufen, nicht das Löschen)

### EDC-Upload

- **Zweck:** Hochladen erfasster Daten ins klinische Datenmanagement-System
- **Auswirkung:** Daten verlassen das ClinicalWear-System
- **Wichtig:** Nur für aktive Erfassungszeiträume verfügbar
- **Rückgängig:** Nein (Daten sind am Ziel-System)

---

## Fehlerbehebung

### „Lokales Löschen ist nicht verfügbar"

**Mögliche Gründe:**
- Der Erfassungszeitraum ist noch `ACTIVE` → Sie müssen zuerst `Remote deaktivieren`
- Der Erfassungszeitraum ist bereits `DELETED` → Er ist bereits gelöscht
- Der Remote-Zustand ist unklar (z. B. `PUSH_FAILED_RETRYABLE`) → Eine Synchronisierung durchführen

### „Remote Deaktivieren ist nicht verfügbar"

**Mögliche Gründe:**
- Das Remote-System ist nicht erreichbar
- Der Status ist `PENDING` oder `PUSHING` (mehrdeutig)
- Der Erfassungszeitraum ist bereits `DEACTIVATED_BY_USER` oder `DELETED`

### „Nach dem Deaktivieren fehlen Daten"

**Das ist normal.** Wenn Daten auf der Uhr noch nicht synchronisiert waren:
- Führen Sie `Daten synchronisieren` aus
- Wenn keine Daten mehr auf dem Remote-System sind, sind sie verloren

---

## Siehe auch

- [Erfassungszeitraum-Verwaltung](./Erfassungszeitraum-Verwaltung.md)
- [Datenfluss und Synchronisierung](./Datenfluss-und-Synchronisierung.md)
- [Anmeldung und abgelaufene Sitzung](./Anmeldung-und-abgelaufene-Sitzung.md)
