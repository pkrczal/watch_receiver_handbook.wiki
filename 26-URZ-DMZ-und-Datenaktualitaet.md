# URZ, DMZ und Datenaktualität

## Was bedeuten die Systemanzeigen?

Der watchReceiver zeigt verschiedene Informationen über die Verbindung zu entfernten Systemen an. Diese Seite erklärt, was Sie in der Benutzeroberfläche sehen und wie Sie die Informationen praktisch nutzen können.

## URZ-Status

### Was ist der URZ-Status?

Der URZ-Status zeigt, ob der watchReceiver das entfernte System (Clinical Exchange / URZ) bei der letzten Prüfung erreichen konnte. Dieses System ist verantwortlich für die Verwaltung von Erfassungszeiträumen und anderen klinischen Daten.

### Status-Anzeigen

Der URZ-Status wird in der oberen rechten Ecke des watchReceivers angezeigt (Cloud-Symbol mit Farbcode):

| Status | Bedeutung | Aktion |
|--------|-----------|--------|
| **URZ-Status: online** (grün) | Das entfernte System ist erreichbar | Alles funktioniert normal |
| **URZ-Status: nicht erreichbar** (rot) | Das entfernte System konnte nicht erreicht werden | Prüfen Sie die Netzwerkverbindung oder warten Sie |
| **URZ-Status: unbekannt** (grau) | Der Status wurde noch nie überprüft | System startet gerade oder keine Überprüfung möglich |

### Wo wird der Status angezeigt?

![Bildplatzhalter: URZ-Status-Anzeige in der oberen rechten Ecke der Anwendung. Das Cloud-Symbol und die farbige Statusanzeige sollten sichtbar sein.](./assets/urz-status-display.png)

Die Anzeige befindet sich in der Kopfzeile (App Bar) oben rechts neben dem Benutzernamen.

## DMZ- und Remote-Erreichbarkeit

Der watchReceiver prüft regelmäßig, ob entfernte Systeme erreichbar sind. Dies geschieht automatisch **alle 15 Sekunden**.

### Wie funktioniert die Überprüfung?

Der watchReceiver sendet automatisch eine kleine „Lebenszeichen"-Nachricht (Heartbeat) an das entfernte System. Wenn die Antwort kommt, wird der Status auf "online" aktualisiert. Wenn keine Antwort kommt, wird der Status auf "nicht erreichbar" gesetzt.

**Dies geschieht vollständig automatisch — Sie müssen nichts tun.**

## Wie aktuell sind die angezeigten Informationen?

### Datenverzögerung (Latenz)

Die angezeigten Informationen können zeitverzögert sein:

| Information | Aktualität | Grund |
|-------------|-----------|-------|
| **URZ-Status** | Bis zu **15 Sekunden verzögert** | System überprüft alle 15 Sekunden |
| **Frontend-Anzeige** | Bis zu **5 Sekunden verzögert** | Browser aktualisiert Anzeige alle 5 Sekunden |
| **Gesamtverzögerung** | **Bis zu 20 Sekunden** | Kombination der obigen Faktoren |

### Was bedeutet das praktisch?

- Der angezeigte Status ist **der zuletzt bekannte Zustand** — nicht der aktuelle Zustand in diesem Moment.
- Ein kurzfristiger Netzwerkausfall wird möglicherweise erst nach bis zu 20 Sekunden angezeigt.
- Das System ist nicht echtzeitfähig, funktioniert aber für praktische Zwecke zuverlässig.

## Zeitstempel in den Details

Wenn Sie auf eine Erfassung oder einen Datenpunkt klicken, können Sie folgende Zeitstempel sehen:

### URZ-Überprüfungszeitstempel

| Zeitstempel | Bedeutung |
|-------------|-----------|
| **Zuletzt geprüft** | Der Zeitpunkt der letzten Überprüfung, ob das entfernte System erreichbar ist |
| **Zuletzt erfolgreich geprüft** | Der Zeitpunkt, wann das System zuletzt erreichbar war |

### Beispiel

```
Zuletzt geprüft: vor 3 Sekunden
Zuletzt erfolgreich geprüft: vor 8 Minuten
```

Dies bedeutet: Die letzte Überprüfung war vor 3 Sekunden, aber das System war zuletzt vor 8 Minuten online. Die Verbindung ist derzeit unterbrochen.

## Wann sollte ich aktualisieren?

### Manuelle Aktualisierung

Sie können die Seite manuell aktualisieren, indem Sie auf den **Refresh-Button** klicken (Symbol mit Pfeilen):

- **Klicken Sie auf Refresh**, wenn:
  - Sie vermuten, dass eine Netzwerkstörung behoben wurde
  - Der Status länger als erwartet "nicht erreichbar" anzeigt
  - Sie die absolut aktuellsten Informationen benötigen

- **Sie brauchen nicht auf Refresh zu klicken**, wenn:
  - Der Status normal "online" ist — das System aktualisiert sich automatisch
  - Sie geduldig ein paar Sekunden warten können

### Automatische Aktualisierung

Das System aktualisiert sich automatisch:
- **URZ-Status**: Alle 15 Sekunden
- **Frontend-Anzeige**: Alle 5 Sekunden

Sie müssen nicht manuell aktualisieren, wenn Sie warten können.

## Was tun bei einer Störung?

### Das System zeigt "nicht erreichbar"

**Schritt 1: Warten Sie kurz**
- Warten Sie 20–30 Sekunden, um sicherzustellen, dass dies kein kurzfristiger Fehler ist.
- Das System überprüft ständig automatisch.

**Schritt 2: Klicken Sie auf Refresh**
- Klicken Sie auf den **Refresh-Button**, um eine sofortige Überprüfung zu erzwingen.
- Der Status sollte sich innerhalb weniger Sekunden ändern.

**Schritt 3: Prüfen Sie die Netzwerkverbindung**
- Haben Sie eine stabile Internetverbindung?
- Funktioniert der Browser normal?
- Kann der watchReceiver auf andere Seiten zugreifen?

**Schritt 4: Kontaktieren Sie den Support**
- Wenn der Status länger als ein paar Minuten "nicht erreichbar" bleibt, ist es wahrscheinlich ein Serverproblem.
- Kontaktieren Sie den Support (siehe Hilfe-Menü in der Anwendung).

### Das System zeigt "unbekannt"

- Der Status wurde noch nie überprüft (normaler bei Systemstart).
- Warten Sie 30 Sekunden, der Status sollte sich dann aktualisieren.
- Falls er "unbekannt" bleibt, kontaktieren Sie den Support.

### Ich sehe keine Zeitstempel

- Das bedeutet, dass noch keine Überprüfung durchgeführt wurde.
- Warten Sie ein paar Minuten, dann sollten die Zeitstempel erscheinen.
- Falls nicht, können Sie auf **Refresh** klicken.

## Zusammenfassung

| Punkt | Antwort |
|-------|---------|
| **Wie oft wird überprüft?** | Automatisch alle 15 Sekunden |
| **Wie aktuell ist der Status?** | Bis zu 20 Sekunden verzögert |
| **Kann ich manuell aktualisieren?** | Ja, mit dem Refresh-Button |
| **Muss ich die Seite neu laden?** | Nein, nur den Refresh-Button klicken |
| **Was bedeutet "online"?** | Das System war bei der letzten Überprüfung erreichbar |
| **Was bedeutet "nicht erreichbar"?** | Das System konnte bei der letzten Überprüfung nicht erreicht werden |
| **Was sollte ich tun, wenn es lange "nicht erreichbar" ist?** | Warten, Refresh klicken, Netzwerkverbindung prüfen, ggf. Support kontaktieren |

## Technische Details (optional)

Für technisch interessierte Benutzer:
- Das System verwendet regelmäßige Heartbeat-Abfragen, um die Verfügbarkeit zu prüfen.
- Der Status wird in der Datenbank gespeichert und vom Frontend alle 5 Sekunden abgerufen.
- Die Überprüfungsintervalle und Verzögerungen sind für den jeweiligen Einsatzzweck konfiguriert.
- Automatische Überprüfungen erfolgen im Hintergrund, ohne dass der Benutzer aktiv werden muss.
