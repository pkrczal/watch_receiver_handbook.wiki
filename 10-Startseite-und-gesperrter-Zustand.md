# Startseite und gesperrter Zustand

## Was sehe ich nach dem Öffnen der App?

Wenn du die Clinical Wear App zum ersten Mal öffnest oder nach einem Neustart, landest du auf der **Startseite im gesperrten Zustand**. Dies ist der Standardzustand der Anwendung.

Die Anzeige zeigt:

- **App-Titel**: „WatchReceiver v1.0" (oben)
- **Zustandsanzeige**: „Zustand: GESPERRT" (Mitte)
- **Aktivierungsschaltfläche**: Ein Button mit der Beschriftung „Anmelden" (unten)

🖼️ **Bildplatzhalter**: Screenshot der Wear-OS-Anwendung direkt nach dem Öffnen im gesperrten Ausgangszustand. Zentral positioniert sind der Titel „WatchReceiver v1.0", die Zustandsanzeige „Zustand: GESPERRT" und der blaue Button „Anmelden". Alle Texte sind weiß auf dunklem Hintergrund.

## Was bedeutet „gesperrt"?

Der **gesperrte Zustand** ist der Ruhezustand der Anwendung. In diesem Modus:

- **Keine aktive Datenerfassung**: Die Uhr erfasst keine Gesundheitsdaten (Herzfrequenz, Schritte, Temperatur, Sauerstoffsättigung).
- **Keine Patientenzuordnung**: Es ist kein Patient aktiv. Die App wartet auf die Anmeldung eines Benutzers.
- **Keine Synchronisierung**: Daten werden nicht automatisch mit dem Server synchronisiert.
- **Minimale Ressourcennutzung**: Die App verbraucht minimal Batterie und Speicher.

Dies ist der sichere Ausgangszustand, bevor du die App zum Erfassen von Gesundheitsdaten verwendest.

## Was kann ich in diesem Zustand tun?

In der gesperrten Ansicht stehen dir folgende Optionen zur Verfügung:

### 1. Anmelden (App aktivieren)
Tippe auf den Button „Anmelden". Die App wird dann:
- Eine Verbindung zum Server herstellen
- Deinen Patienten laden und aktivieren
- Die Datenerfassung starten
- Dich zur **Arbeitsansicht** weiterleiten

### 2. Nur Anschauen
Du kannst die gesperrte Ansicht einfach betrachten, ohne etwas zu tun. Die App bleibt gesperrt und inaktiv, bis du bewusst die Aktivierung auslöst.

## Was ist nicht möglich?

Diese Aktionen sind im gesperrten Zustand **bewusst deaktiviert**:

- **Keine Messung von Gesundheitsdaten**: Keine Herzfrequenz-, Temperatur- oder Sauerstoffmessungen
- **Keine Datenbetrachtung**: Du kannst keine erfassten Daten anschauen (da keine vorhanden sind)
- **Keine Einstellungen**: Die Einstellungsoptionen sind nicht sichtbar oder zugänglich
- **Keine Daten-Synchronisierung**: Keine Verbindung zum Netzwerk für Datentransfer

Diese Einschränkungen schützen vor versehentlichen Aktivierungen und Datenschutzproblemen.

## Wie geht es weiter?

### Übergang zum aktivierten Zustand

Sobald du den Button „Anmelden" drückst, passiert folgende Sequenz:

1. **Autorisierungsanfrage**: Die App stellt eine Verbindung zum Server her und lädt die Patienteninformationen
2. **Datenerfassung startet**: Die Uhr aktiviert alle verfügbaren Sensoren
   - Herzfrequenz-Überwachung (im Hintergrund)
   - Schritteverfolger
   - Weitere Vitaldaten
3. **Ansicht wechselt**: Du siehst jetzt eine neue Bildschirmseite mit mehreren Reitern

### Die Arbeitsansicht (aktiviert)

Nach erfolgreichem „Anmelden" erhältst du Zugriff auf **4 verschiedene Bildschirme**, zwischen denen du wischend navigieren kannst:

#### Bildschirm 1: Patientendatenverwaltung
- Ermöglicht das Löschen aller Patientendaten von der Uhr
- Mit Sicherheitsbestätigung durch längeres Drücken

#### Bildschirm 2: Herzfrequenz- und Aktivitätsüberwachung
- Zeigt deine aktuellen Schritte an
- Displays aggregierte Herzfrequenzdaten
- **Enthält einen „Sperren"-Button**: Damit kannst du jederzeit zur gesperrten Ansicht zurückkehren

#### Bildschirm 3: Schnellmessung
- Zeigt den aktuell angemeldeten Patienten an
- Button „SpO2 / Temp – Messen" für manuelle Messungen von Sauerstoffsättigung und Körpertemperatur
- Während der Messung: Anzeige „Messung erfolgt…" mit animierter Punktliste

#### Bildschirm 4: Synchronisierungsplaner
- Zeigt den aktuellen Synchronisationsstatus
- Nächste geplante Synchronisierungszeit
- Anzahl der Synchronisierungsversuche
- Debug-Option zum Zurücksetzen des Synchronisierungsplans

### Navigation in der Arbeitsansicht

- **Wischen**: Wische von rechts nach links oder links nach rechts, um zwischen den 4 Bildschirmen zu navigieren
- **Navigationsmarkierungen**: Unten auf dem Bildschirm siehst du Punkte, die anzeigen, auf welchem Bildschirm du dich befindest
- **Rückkehr zum gesperrten Zustand**: Gehe zu Bildschirm 2 und tippe den Button „Sperren"

## Wenn die Anzeige anders aussieht

### Fehler beim Anmelden

Wenn das Anmelden fehlschlägt, siehst du möglicherweise eine **Fehlermeldung**:

- **Netzwerkfehler**: „Es ist keine Internetverbindung verfügbar"
- **Serverfehler**: „Der Server ist nicht erreichbar!" oder „Ungültige Antwort vom Server"
- **Authentifizierungsfehler**: Kontaktiere dein Support-Team (IMI)

Nach einer Fehlermeldung bleibst du im **gesperrten Zustand**. Du kannst es erneut versuchen, indem du wieder „Anmelden" drückst.

### Unterschied zwischen gesperrt und aktiv

| Eigenschaft | Gesperrt | Aktiv |
|---|---|---|
| **Angezeigter Zustand** | „GESPERRT" | Mehrere Bildschirme mit Daten |
| **Schaltfläche** | „Anmelden" | „Sperren" (auf Bildschirm 2) |
| **Sichtbare Daten** | Keine | Schritte, Herzfrequenz, Patient, Synchronisierungsstatus |
| **Datenerfassung** | Inaktiv | Aktiv |
| **Mögliche Aktionen** | Nur Aktivierung | Messung, Datenansicht, Sperrung |

