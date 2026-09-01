# Statusanzeigen und Badges

Diese Seite erklärt die verschiedenen Status-Badges in watchReceiver und hilft Ihnen zu verstehen, was diese bedeuten und welche Maßnahmen Sie ergreifen können.

## Überblick über Statusarten

watchReceiver verwendet mehrere unabhängige Status-Systeme, die jeweils unterschiedliche Aspekte des Datenflusses abbilden:

1. **Erfassungszeitraum-Status** – Lebenszyklus und Remote-Synchronisierungszustand des Erfassungszeitraums
2. **Polling-Status** – Zustand der automatischen Datenabfrage von der ClinicalWear-Uhr
3. **Datenpunkt-Status** – Verarbeitungszustand einzelner Messwerte (z.B. Herzfrequenz)
4. **URZ-Status** – Erreichbarkeit des Clinical Exchange Systems (Remote-Zielort)

⚠️ **Wichtig**: Der Polling-Status beschreibt *nicht* den Zustand des gesamten Erfassungszeitraums. Ein Erfassungszeitraum kann z.B. "AKTIV" sein, während das Polling gerade "LÄUFT" (aktive Datenabfrage) oder "FEHLGESCHLAGEN" ist.

---

## 1. Erfassungszeitraum-Status

Der Erfassungszeitraum-Status zeigt den aktuellen Lebenszyklus und Synchronisierungszustand mit dem Remote-System an.

| Badge | Status | Bedeutung | Muss ich etwas tun? | Mögliche Aktionen |
|-------|--------|-----------|---------------------|-------------------|
| 🟢 Aktiv | `ACTIVE` | Der Erfassungszeitraum läuft. Die ClinicalWear-Uhr kann weiterhin Daten erfassen und übertragen. Alles funktioniert normal. | Nein | Erweitern, Daten synchronisieren, Abfrage ausführen, abmelden |
| 🔵 Gesperrt | `LOCKED` | Der Erfassungszeitraum ist gesperrt. Neue Daten werden nicht mehr erfasst, aber die bisherigen Daten können noch abgerufen und synchronisiert werden. | Nein (optional Daten abrufen) | Daten synchronisieren, lokal löschen |
| 🟢 Abgeschlossen | `COMPLETED` | Der Erfassungszeitraum wurde erfolgreich mit dem Remote-System synchronisiert und ist beendet. | Nein | Daten synchronisieren (zur Kontrolle), lokal löschen |
| ⚪ Ausstehend | `PENDING` | Der Erfassungszeitraum wurde gerade erstellt, existiert aber noch nicht auf dem Remote-System. | Ja – Erfassungszeitraum zum Remote übertragen | Zum Remote übertragen, sperren |
| 🔵 Wird übertragen | `PUSHING` | Der Erfassungszeitraum wird gerade zum Remote-System übertragen. Warten Sie, bis dies abgeschlossen ist. | Nein (warten) | Keine (Übertragung läuft) |
| 🟠 Push fehlgeschlagen (wiederholbar) | `PUSH_FAILED_RETRYABLE` | Der Versuch, den Erfassungszeitraum zum Remote zu übertragen, ist fehlgeschlagen, kann aber wiederholt werden. Häufig ist das Remote-System kurzzeitig nicht erreichbar. | Ja – Erneut versuchen | Erneut zum Remote übertragen |
| 🔴 Push fehlgeschlagen (dauerhaft) | `PUSH_FAILED_PERMANENT` | Der Versuch, den Erfassungszeitraum zum Remote zu übertragen, ist endgültig fehlgeschlagen. Der Remote-Status ist unklar. | Ja – Support kontaktieren | Lokal löschen (nicht empfohlen ohne Support) |
| 🟠 Push-Ergebnis unbekannt | `PUSH_OUTCOME_UNKNOWN` | Der Status der letzten Remote-Übertragung ist unklar. Dies kann z.B. nach einem Netzwerkabbruch auftreten. | Ja – Status klären durch erneute Synchronisierung | Daten synchronisieren, Erneut zum Remote übertragen |
| ⚪ Gelöscht | `DELETED` | Der Erfassungszeitraum wurde auf dem Remote-System gelöscht. | Nein (normalerweise) | Lokal löschen, Daten synchronisieren (zur Kontrolle) |
| ⚪ Vom Benutzer deaktiviert | `DEACTIVATED_BY_USER` | Der Erfassungszeitraum wurde vom Benutzer beendet. Neue Daten werden nicht mehr erfasst. | Nein (optional) | Daten synchronisieren, lokal löschen |
| ⚪ Vom System deaktiviert (abgelaufen) | `DEACTIVATED_BY_SYSTEM_EXPIRED` | Der Erfassungszeitraum ist abgelaufen. Das System hat ihn automatisch beendet (z.B. nach Erreichen der geplanten Endzeit). | Nein | Daten synchronisieren, lokal löschen |

---

## 2. Polling-Status

Der Polling-Status beschreibt die automatische Datenabfrage von der ClinicalWear-Uhr. Dieser Status ist **unabhängig** vom Erfassungszeitraum-Status.

| Badge | Status | Bedeutung | Muss ich etwas tun? | Nächste Schritte |
|-------|--------|-----------|---------------------|-----------------|
| ⚪ Deaktiviert | `DISABLED` | Die automatische Datenabfrage ist deaktiviert. Die Uhr wird nicht abgefragt. | Nein (sofern gewünscht) | Manuell Daten abrufen, wenn benötigt |
| 🔵 Geplant | `SCHEDULED` | Die nächste Datenabfrage ist geplant. Das System wartet auf den nächsten Termin. | Nein | Abwarten, oder manuell sofort abrufen |
| 🟢 Läuft | `RUNNING` | Die Datenabfrage wird gerade ausgeführt. Die Uhr wird aktuell abgefragt. | Nein | Abwarten, bis abgeschlossen |
| 🟠 Warte auf Wiederholung | `RETRY_WAIT` | Eine Datenabfrage ist fehlgeschlagen. Das System wartet, bevor es erneut versucht. | Nein (warten) | Abwarten, oder Netzwerk/URZ überprüfen |
| 🟢 Abgeschlossen | `COMPLETED` | Die Datenabfrage war erfolgreich abgeschlossen. Neue Daten wurden vom Remote importiert. | Nein | Datenpunkte überprüfen oder weitere Abfragen durchführen |
| 🔴 Fehlgeschlagen (dauerhaft) | `FAILED_PERMANENT` | Die Datenabfrage ist endgültig fehlgeschlagen (z.B. URZ nicht erreichbar). Automatische Abfragen werden eingestellt. | Ja – Fehler überprüfen | URZ-Status überprüfen, Support kontaktieren |

---

## 3. Datenpunkt-Status

Der Datenpunkt-Status zeigt die Verarbeitung einzelner Messwerte (z.B. Herzfrequenzmessungen, Schritte). Diese sind Teil der Datenabfrage.

| Badge | Status | Bedeutung | Muss ich etwas tun? | Nächste Schritte |
|-------|--------|-----------|---------------------|-----------------|
| 🔵 Wird geladen | `FETCHING` | Der Messwert wird gerade von der Uhr abgerufen. | Nein | Abwarten |
| 🔵 Wird entschlüsselt | `DECRYPTING` | Der Messwert wird gerade entschlüsselt. | Nein | Abwarten |
| ⚪ Ausstehend | `PENDING` | Der Messwert steht zur Verarbeitung an. | Nein | Abwarten |
| 🟢 Verarbeitet | `PROCESSED` | Der Messwert wurde erfolgreich verarbeitet. | Nein | Weiterleitung zum Remote prüfen |
| 🟢 Übertragen | `UPLOADED` | Der Messwert wurde erfolgreich zum Remote-System übertragen. | Nein | Datenaustausch abgeschlossen |
| 🟠 Abruf fehlgeschlagen (wiederholbar) | `FETCH_FAILED_RETRYABLE` | Der Abruf des Messwerts ist fehlgeschlagen, wird aber automatisch wiederholt. | Nein (automatisch) | Abwarten und Wiederholung prüfen |
| 🔴 Abruf fehlgeschlagen (dauerhaft) | `FETCH_FAILED_PERMANENT` | Der Abruf ist endgültig fehlgeschlagen. Dieser Messwert kann nicht verarbeitet werden. | Ja – Fehler überprüfen | Logdatei überprüfen, Support kontaktieren |
| 🟠 Entschlüsselung fehlgeschlagen (wiederholbar) | `DECRYPTION_FAILED_RETRYABLE` | Die Entschlüsselung ist fehlgeschlagen, wird aber automatisch wiederholt. | Nein (automatisch) | Abwarten und Wiederholung prüfen |
| 🔴 Entschlüsselung fehlgeschlagen (dauerhaft) | `DECRYPTION_FAILED_PERMANENT` | Die Entschlüsselung ist endgültig fehlgeschlagen. Dieser Messwert kann nicht verarbeitet werden. | Ja – Fehler überprüfen | Verschlüsselungsschlüssel überprüfen, Support kontaktieren |

---

## 4. URZ-Status (Clinical Exchange)

Der URZ-Status zeigt die Erreichbarkeit des Clinical Exchange Systems an. Dieses ist die Remote-Zielplattform für Ihre Patientendaten.

| Badge | Status | Bedeutung | Muss ich etwas tun? |
|-------|--------|-----------|---------------------|
| ⚪ URZ-Status: unbekannt | `UNKNOWN` | Der Status des Clinical Exchange ist noch nicht bekannt. watchReceiver konnte dies noch nicht überprüfen. | Ja – Überprüfung durchführen | 
| 🟢 URZ-Status: online | `REACHABLE` | Das Clinical Exchange System ist erreichbar und antwortet. Alles ist OK. | Nein |
| 🔴 URZ-Status: nicht erreichbar | `UNREACHABLE` | Das Clinical Exchange System ist nicht erreichbar (Netzwerk down, System down, etc.). | Ja – Netzwerk/URZ-Status überprüfen |

---

## Häufige Szenarien

### Szenario 1: Neue Erfassungsperiode erstellt
- **Erfassungszeitraum-Status**: ⚪ Ausstehend (`PENDING`)
- **Was das bedeutet**: Der Erfassungszeitraum existiert lokal, wurde aber noch nicht zum Remote übertragen.
- **Was Sie tun sollten**: Klicken Sie auf "Zum Remote übertragen" um den Erfassungszeitraum zu initialisieren.
- **Polling-Status**: Deaktiviert oder Geplant (abhängig von Ihrer Konfiguration)

### Szenario 2: Datenabfrage läuft
- **Erfassungszeitraum-Status**: 🟢 Aktiv (`ACTIVE`)
- **Polling-Status**: 🟢 Läuft (`RUNNING`)
- **Datenpunkt-Status**: 🔵 Wird geladen (`FETCHING`) bis 🟢 Übertragen (`UPLOADED`)
- **Was das bedeutet**: Die Uhr wird abgefragt, Daten werden geladen und verarbeitet.
- **Was Sie tun sollten**: Abwarten, bis der Abruf abgeschlossen ist.

### Szenario 3: Remote nicht erreichbar
- **URZ-Status**: 🔴 URZ-Status: nicht erreichbar (`UNREACHABLE`)
- **Polling-Status**: 🟠 Warte auf Wiederholung (`RETRY_WAIT`)
- **Erfassungszeitraum-Status**: 🟢 Aktiv (`ACTIVE`)
- **Was das bedeutet**: Das Netzwerk oder das Remote-System ist down. Das System wird die Abfrage später erneut versuchen.
- **Was Sie tun sollten**: Überprüfen Sie Ihre Netzwerkverbindung und den Status des Clinical Exchange Systems. Die automatische Wiederholung sollte die Situation beheben.

### Szenario 4: Erfassungszeitraum beendet
- **Erfassungszeitraum-Status**: 🔵 Gesperrt (`LOCKED`) oder ⚪ Vom Benutzer deaktiviert (`DEACTIVATED_BY_USER`)
- **Polling-Status**: ⚪ Deaktiviert (`DISABLED`)
- **Datenpunkt-Status**: Alle verarbeitet und 🟢 Übertragen (`UPLOADED`)
- **Was das bedeutet**: Der Erfassungszeitraum ist aktiv abgeschlossen. Es werden keine neuen Daten mehr erfasst.
- **Was Sie tun sollten**: Optional Daten final synchronisieren, dann den Erfassungszeitraum lokal löschen.

---

## Farbcode-Erklärung

| Farbe | Kategorie | Bedeutung |
|-------|-----------|-----------|
| 🟢 Grün | Erfolg / Aktiv | Status läuft normal oder ist erfolgreich abgeschlossen |
| 🔵 Blau | Info / In Bearbeitung | Prozess läuft oder System wartet |
| 🟠 Orange | Warnung / Wiederholbar | Fehler aufgetreten, aber automatische Wiederholung geplant |
| 🔴 Rot | Fehler / Kritisch | Fehler aufgetreten, manuelle Intervention möglich erforderlich |
| ⚪ Grau/Weiß | Neutral / Inaktiv | Status ist neutral, deaktiviert oder auf etwas wartet |

---

## Bildbeispiele

> 📸 *Placeholder: Sammlung mehrerer Status-Badges aus dem watchReceiver mit anonymisierten Beispieldaten.*
> 
> Die folgende Tabelle zeigt die erwartete visuelle Darstellung der verschiedenen Badges:
> 
> - Aktiv (grün) neben Gesperrt (blau) nebeneinander
> - Wird übertragen (blau) neben Push fehlgeschlagen (orange) neben Abruf fehlgeschlagen (rot)
> - URZ-Status: online (grün) neben URZ-Status: nicht erreichbar (rot)
> - Läuft (grün) neben Warte auf Wiederholung (orange) neben Fehlgeschlagen (rot)

---

## Tipps zur Fehlerbehebung

### Polling wird nicht ausgeführt
1. Überprüfen Sie den **Polling-Status**: Ist er `DISABLED`?
2. Überprüfen Sie den **Erfassungszeitraum-Status**: Ist er `ACTIVE` oder `LOCKED`?
3. Überprüfen Sie den **URZ-Status**: Ist das Clinical Exchange erreichbar?
4. Manuell abrufen: Klicken Sie auf "Jetzt abfragen" um einen sofortigen Abruf zu starten.

### Daten werden nicht übertragen
1. Überprüfen Sie **Datenpunkt-Status**: Sind alle `UPLOADED`?
2. Überprüfen Sie **Erfassungszeitraum-Status**: Ist er in einem aktiven Zustand (ACTIVE, LOCKED, etc.)?
3. Wenn Datenpunkte `FETCH_FAILED_*` oder `DECRYPTION_FAILED_*` sind:
   - Versuchen Sie erneut zu synchronisieren
   - Kontaktieren Sie Support, wenn der Fehler dauerhaft ist
4. Überprüfen Sie **URZ-Status**: Ist das Remote-System erreichbar?

### Erfassungszeitraum bleibt im Status "PENDING"
1. Überprüfen Sie den **URZ-Status**: Muss das Remote-System erreichbar sein?
2. Klicken Sie auf "Zum Remote übertragen" um die Übertragung zu initiieren
3. Wenn die Übertragung fehlschlägt, prüfen Sie die Fehlermeldung und den Remote-Status

---

## Verwandte Ressourcen

- [Erfassungszeiträume verwalten](./Erfassungszeitraeume-verwalten.md)
- [Fehlerbehebung und Support](./Fehlerbehebung.md)
- [Datenfluss verstehen](./Datenfluss.md)
