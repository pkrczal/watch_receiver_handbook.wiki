# Anmeldung und abgelaufene Sitzung

Diese Seite beschreibt den Anmeldeprozess im watchReceiver aus Sicht des Anwenders und das Verhalten bei Ablauf einer Sitzung.

## Anmeldung (Login)

### Anmeldungsseite

Beim Öffnen des watchReceivers ohne aktive Sitzung wird die Anmeldungsseite angezeigt.

![Anmeldungsseite des watchReceivers](./assets/login-page-placeholder.png)

**Auf dieser Seite müssen Sie:**
1. Einen API-Key in das Eingabefeld eintragen
2. Auf die Schaltfläche „Session erstellen" (Create session) klicken

### API-Key eingeben

Der API-Key ist ein Authentifizierungscode, den Sie benötigen, um sich anzumelden.

- **Eingabe:** Das Passwort-Feld maskiert die Eingabe (die Zeichen werden nicht in Klartext angezeigt)
- **Format:** Der API-Key wird trimmt (führende und nachfolgende Leerzeichen werden entfernt)
- **Erforderlich:** Das Feld darf nicht leer sein

### Anmeldungsprozess

Nach dem Klick auf „Session erstellen" läuft folgender Prozess ab:

1. **Übermittlung:** Der API-Key wird an den Server übermittelt
2. **Validierung:** Der Server prüft, ob der API-Key autorisiert ist
3. **Session-Erstellung:** Bei erfolgreicher Authentifizierung wird auf dem Server eine Sitzung erstellt
4. **Weiterleitung:** Sie werden automatisch zum Dashboard weitergeleitet

**Während der Validierung** zeigt die Schaltfläche den Status „Checking session…" an.

### Erfolgreiche Anmeldung

Nach erfolgreicher Anmeldung:
- Die Sitzung ist **8 Stunden** gültig
- Sie sehen das **Dashboard** mit Ihrem Benutzernamen
- Die Sitzung wird auf dem Server gespeichert und bleibt aktiv, solange Sie das Fenster nicht schließen oder bis die 8-Stunden-Frist abläuft

### Fehlgeschlagene Anmeldung

Falls die Anmeldung fehlschlägt, wird eine Fehlermeldung angezeigt. Dies kann mehrere Ursachen haben:
- Der API-Key ist nicht autorisiert
- Der API-Key ist deaktiviert
- Ein Fehler bei der Verbindung zum Server

Die Meldung hilft Ihnen, das Problem zu identifizieren. Sie können den API-Key korrigieren und erneut versuchen, sich anzumelden.

---

## Abgelaufene Sitzung

### Woran erkenne ich, dass meine Sitzung abgelaufen ist?

Die Sitzung läuft nach **8 Stunden** automatisch ab. Wenn Sie versuchen, eine Aktion durchzuführen (z.B. Daten laden, ändern oder speichern) und Ihre Sitzung ist abgelaufen, werden Sie erneut zur Anmeldungsseite weitergeleitet.

**Meldung bei abgelaufener Sitzung:**
> Ihre Sitzung ist abgelaufen. Bitte melden Sie sich erneut an.

### Erneute Anmeldung

Wenn Ihre Sitzung abgelaufen ist:
1. Geben Sie Ihren API-Key erneut ein
2. Klicken Sie auf „Session erstellen"
3. Sie werden zum Dashboard oder zur Seite weitergeleitet, auf die Sie zugreifen wollten

Es ist kein zusätzlicher Schritt erforderlich. Der Prozess ist identisch mit der initialen Anmeldung.

### Automatische Weiterleitung

Falls Sie auf eine geschützte Seite zugreifen möchten und keine aktive Sitzung haben, werden Sie automatisch zur Anmeldungsseite weitergeleitet. Nach erfolgreicher Anmeldung gelangen Sie zu der Seite, auf die Sie zugreifen wollten.

---

## 🔑 Wo erhalten Sie Ihren API-Key?

### ⚠️ Offener Punkt für Review

Das Repository zeigt nicht eindeutig, wie und wo ein normaler Anwender seinen API-Key erhält.

**Mögliche Szenarien:**
- Der API-Key wird von einem Administrator generiert und übermittelt
- Der API-Key wird über ein Admin-Interface verwaltet
- Der API-Key ist in einer Konfigurationsdatei oder Datenbank hinterlegt

**Diese Information sollte geklärt und dokumentiert werden.**

### 📝 Hinweis für Administratoren

API-Keys werden in der Datenbank des watchReceivers verwaltet und validiert. Die Verwaltungsoberfläche oder das Verfahren zur Generierung und Verteilung der API-Keys ist außerhalb dieser Benutzerdokumentation.

---

## 🖼️ Bildplatzhalter

### Login-Seite
![Login-Seite des watchReceivers mit API-Key-Feld](./assets/login-page-placeholder.png)

*Bildplatzhalter: Zeigt die Anmeldungsseite mit dem Eingabefeld für den API-Key (eindeutig als Beispiel gekennzeichnet, kein echter Schlüssel).*

### Abgelaufene Sitzung
![Meldung bei abgelaufener Sitzung](./assets/session-expired-placeholder.png)

*Bildplatzhalter: Zeigt die Meldung oder die Umleitung zur Anmeldungsseite, wenn die Sitzung abgelaufen ist.*

---

## Zusammenfassung

| Punkt | Details |
|-------|---------|
| **Anmeldeendpunkt** | Sie melden sich mit Ihrem API-Key an |
| **API-Key-Eingabe** | Passwort-Feld mit Maskierung |
| **Sitzungsdauer** | 8 Stunden |
| **Sitzungsspeicher** | Server-seitig, gesichert durch ein Cookie |
| **Ablauf erkennen** | Automatische Umleitung zur Anmeldungsseite |
| **Erneute Anmeldung** | Gleicher Prozess wie die initiale Anmeldung |
| **API-Key-Verwaltung** | ⚠️ Offener Punkt – siehe oben |

---

**Zuletzt aktualisiert:** 1. September 2026

*Diese Seite beschreibt das Benutzerverhalten und vermeidet technische Details wie Spring Security, WebSessions oder HTTP-Statuscodes.*
