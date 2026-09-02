# Fehler und Problemlösung im watchReceiver

Diese Seite hilft Ihnen, häufige Probleme zu beheben, wenn Sie den watchReceiver nutzen. Klicken Sie auf die Situation, die Ihrem Problem entspricht.

---

## 🚫 BadGateway
**Bedeutung**  
Die watchReceiver Anwendung ist nicht erreichbar.

**Was sieht der Benutzer?**  
<img width="1000" height="350" alt="Screenshot 2026-09-02 at 17 02 17" src="https://github.com/user-attachments/assets/78c2db27-4b0e-469a-9bed-fa5b5736138e" />

> **Wichtig:** Diese Meldung kann an vielen Stellen auftauchen, bedeutet aber immer, dass die watchReceievr Anwendung nicht erreichbar ist

**Was kann ich tun?**
1. Wenn das Problem nicht nach wenigen Minuten verschwindet wenden Sie sich an den Support.

---

## 🔐 Authentifizierung und Anmelden

### Ich sehe die Meldung „Authentifizierung fehlgeschlagen"

**Was sieht der Benutzer?**  
Auf der Anmelde-Seite erscheint die Meldung „Authentifizierung fehlgeschlagen" (evtl. mit einer zusätzlichen Fehlerbeschreibung).

**Bedeutung**  
Der API-Schlüssel wurde nicht akzeptiert. Das System konnte Ihre Identität nicht bestätigen.

**Was kann ich tun?**
1. Überprüfen Sie, dass Sie den **richtigen API-Schlüssel** eingegeben haben
   - Kopieren Sie den Schlüssel erneut, um Tippfehler auszuschließen
2. Stellen Sie sicher, dass der Schlüssel **nicht abgelaufen** ist
3. Kontaktieren Sie Ihren Administrator, wenn:
   - Der Schlüssel gerade generiert wurde und immer noch nicht akzeptiert wird
   - Sie nicht wissen, welcher Schlüssel gültig ist
   - Sie vermuten, dass der Schlüssel reaktiviert werden muss

---

### Ich sehe die Meldung „Ihre Sitzung ist abgelaufen"

**Was sieht der Benutzer?**  
Diese Meldung erscheint, wenn Sie versuchen, eine Aktion durchzuführen (z. B. Erfassungszeitraum speichern).

**Bedeutung**  
Ihre Anmeldung ist nicht mehr gültig. Sie müssen sich neu anmelden.

**Was kann ich tun?**
1. Laden Sie die Seite neu (F5 oder Browser-Aktualisierungs-Button)
2. Sie werden automatisch zur Anmelde-Seite weitergeleitet
3. Melden Sie sich mit Ihrem API-Schlüssel an
4. Versuchen Sie Ihre Aktion erneut
5. ODER Schließen Sie das Fenster und öffnen es erneut

**Wenn das Problem bestehen bleibt**  
Dies ist normalerweise kein Fehler. Sitzungen laufen nach einer bestimmten Inaktivitätsdauer ab. Wenn Sie sich gerade angemeldet haben und die Meldung sofort wieder erscheint, kontaktieren Sie den Support.

---

## 👤 Patienten und Anmeldung

### Ich sehe die Meldung „Für die angegebene Fall-ID wurde kein Patient gefunden"

**Was sieht der Benutzer?**  
Diese Meldung erscheint beim Versuch, einen Patienten zu registrieren oder zu laden.

**Bedeutung**  
Die Fall-ID (Patient ID) existiert nicht im entfernten System oder ist ungültig.

**Was kann ich tun?**
1. Überprüfen Sie die **Fall-ID auf Tippfehler**
   - Achten Sie auf Großbuchstaben und Zahlen
   - Vergleichen Sie mit der Quelle (z. B. Patientenakte)
   - Warten Sie einige Minuten und versuchen er erneut
2. Vergewissern Sie sich, dass die Fallnummer nicht abgelaufen ist 


**Wenn das Problem bestehen bleibt**  
- Überprüfen Sie, dass Sie die richtige Fall-ID haben

---

## 📋 Erfassungszeiträume erstellen und verwalten

### Ich kann keinen Erfassungszeitraum erstellen

**Was sieht der Benutzer?**  
Der Button „Erfassungszeitraum erstellen" ist grau/deaktiviert, oder es erscheint die Meldung „Der Erfassungszeitraum konnte nicht erstellt werden".

**Bedeutung**  
Es gibt ein Hindernis, das die Erstellung blockiert. Dies kann mehrere Ursachen haben.

**Was kann ich tun?**

**Wenn der Button grau ist:**
1. **Überprüfen Sie, ob ein anderer aktiver Erfassungszeitraum existiert**
   - Ein Patient darf nicht zwei aktive Erfassungszeiträume gleichzeitig haben
   - Der vorherige Erfassungszeitraum muss beendet oder deaktiviert sein
2. **Prüfen Sie, dass ein gültiges Datenerfassungsgerät konfiguriert ist**
   - Gehen Sie zum Dashboard und überprüfen Sie die verfügbaren Geräte
   - Ein deaktiviertes Gerät kann nicht verwendet werden

**Wenn eine Fehlermeldung erscheint:**
1. **Überprüfen Sie die Eingabedaten:**
   - Startdatum: muss in der Vergangenheit oder Gegenwart liegen
   - Enddatum: muss nach dem Startdatum liegen und darf nicht mehr als 7 Tage nach dem Startdatum sein
2. **Überprüfen Sie die verfügbaren Geräte:**
   - Wenn die Meldung besagt, dass das Gerät bereits verwendet wird, wählen Sie ein anderes Gerät aus
3. **Warten Sie kurz** und versuchen Sie es erneut

**Wenn das Problem bestehen bleibt**  
Kontaktieren Sie den Support und teilen Sie mit:
- Die Fall-ID des Patienten
- Die Fehlermeldung (falls vorhanden)

---

### Ein Button ist grau (Aktion ist deaktiviert)

**Was sieht der Benutzer?**  
Ein Button (z. B. „Dauer verlängern", „Lokal löschen", „Hochladen in EDC") ist grau und reagiert nicht.

**Bedeutung**  
Die Aktion ist für diesen Erfassungszeitraum nicht möglich. Es gibt einen Grund, warum die Aktion derzeit nicht ausgeführt werden kann.

**Was kann ich tun?**
1. **Hover über den Button** (mit der Maus) — es sollte ein Hinweis erscheinen, warum der Button deaktiviert ist
2. Lesen Sie den Hinweis und überprüfen Sie die beschriebene Bedingung

**Häufige Gründe:**

| Button | Grund | Lösung |
|--------|-------|--------|
| **Dauer verlängern** | Der Erfassungszeitraum ist nicht aktiv | Der Erfassungszeitraum muss im entfernten System aktiv sein |
| **Hochladen in EDC** | Der Erfassungszeitraum ist nicht aktiv | Der Erfassungszeitraum muss im entfernten System aktiv sein |
| **Lokal löschen** | Der Erfassungszeitraum ist noch aktiv remote | Deaktivieren Sie den Erfassungszeitraum zuerst im entfernten System |
| **Lokal löschen** | Der Erfassungszeitraum ist bereits gelöscht | Es gibt nichts mehr zu löschen |
| **Auf Remote übertragen** | Das Gerät wird bereits verwendet | Wählen Sie ein anderes Gerät aus oder beenden Sie den anderen Erfassungszeitraum |
| **Verschiedene Aktionen** | Clinical Exchange ist nicht erreichbar | Siehe [Das entfernte System ist nicht erreichbar](#das-entfernte-system-ist-nicht-erreichbar) |

---

### Ich kann den Erfassungszeitraum nicht löschen

**Was sieht der Benutzer?**  
Der Button „Lokal löschen" ist grau, oder es erscheint die Meldung „Der Erfassungszeitraum ist noch aktiv" oder „Der Erfassungszeitraum kann im aktuellen Status nicht gelöscht werden".

**Bedeutung**  
Der Erfassungszeitraum ist im entfernten System noch aktiv und muss erst deaktiviert werden.

**Was kann ich tun?**
1. Klicken Sie auf den Button „**Remote deaktivieren**"
   - Dies stoppt die Datenerfassung auf dem Gerät
   - **Achtung:** Diese Aktion ist nicht umkehrbar
2. Warten Sie, bis der Status aktualisiert wurde
3. Der Button „Lokal löschen" sollte jetzt verfügbar sein
4. Klicken Sie auf „Lokal löschen", um den Erfassungszeitraum aus der Anwendung zu entfernen

---

### Ich sehe die Meldung „Das ausgewählte Enddatum ist ungültig"

**Was sieht der Benutzer?**  
Diese Meldung erscheint, wenn Sie versuchen, den Erfassungszeitraum zu verlängern.

**Bedeutung**  
Das neue Enddatum erfüllt nicht die Anforderungen.

**Was kann ich tun?**
1. **Überprüfen Sie, dass das neue Enddatum nach dem aktuellen Enddatum liegt**
2. **Überprüfen Sie die maximale Dauer:**
   - Ein Erfassungszeitraum darf maximal 7 Tage nach seinem Startdatum laufen
   - Wenn Sie diese Grenze erreicht haben, können Sie nicht mehr verlängern
3. **Überprüfen Sie das Format:**
   - Vergewissern Sie sich, dass Datum und Uhrzeit korrekt eingegeben wurden

---

## 🔄 Daten-Synchronisation

### Ich sehe die Meldung „Die Erfassungszeitraumdaten konnten nicht synchronisiert werden"

**Was sieht der Benutzer?**  
Diese Meldung erscheint, wenn Sie auf „Daten synchronisieren" klicken.

**Bedeutung**  
Die Synchronisation der Messdaten zwischen dem Gerät und dem System ist fehlgeschlagen.

**Was kann ich tun?**
1. **Warten Sie kurz** (5–10 Sekunden) und versuchen Sie es erneut
2. **Überprüfen Sie die Verbindung zum entfernten System** (siehe [Das entfernte System ist nicht erreichbar](#das-entfernte-system-ist-nicht-erreichbar))
3. Versuchen Sie, ein paar Minuten zu warten und dann erneut zu synchronisieren
4. **Laden Sie die Seite neu** und versuchen Sie es erneut

**Wenn das Problem bestehen bleibt**  
Die Synchronisierung schlägt möglicherweise wegen eines Datenfehlers fehl. Kontaktieren Sie den Support.

---

### Ich sehe die Meldung „Der EDC-Upload konnte nicht abgeschlossen werden"

**Was sieht der Benutzer?**  
Diese Meldung erscheint, wenn Sie auf „Hochladen in EDC" klicken.

**Bedeutung**  
Die Daten konnten nicht ins EDC-System übertragen werden. Die Ursachen können vielfältig sein (fehlende Daten, Verbindungsprobleme, Validierungsfehler).

**Was kann ich tun?**
1. **Überprüfen Sie, dass der Erfassungszeitraum aktiv ist**
2. **Vergewissern Sie sich, dass Messdaten vorhanden sind**
   - Gehen Sie zur Detailansicht des Erfassungszeitraums
   - Klicken Sie auf „Daten visualisieren"
   - Überprüfen Sie, dass es Messwerte gibt
3. **Synchronisieren Sie die Daten zuerst** (Button „Daten synchronisieren")
4. **Versuchen Sie es nach kurzer Wartezeit erneut**

**Wenn das Problem bestehen bleibt**  
- Die Messdaten erfüllen möglicherweise die EDC-Anforderungen nicht
- Kontaktieren Sie den Support und teilen Sie die ID des Erfassungszeitraums mit

---

### Ich sehe die Meldung „Der Polling-Lauf konnte nicht abgeschlossen werden"

**Was sieht der Benutzer?**  
Diese Meldung erscheint beim automatischen oder manuellen Polling.

**Bedeutung**  
Das automatische Abrufen von Daten vom Gerät ist fehlgeschlagen.

**Was kann ich tun?**
1. **Überprüfen Sie, dass das Gerät erreichbar ist** und noch Daten erfasst
2. **Warten Sie** und versuchen Sie es erneut
3. **Überprüfen Sie die Verbindung zum entfernten System** (siehe [Das entfernte System ist nicht erreichbar](#das-entfernte-system-ist-nicht-erreichbar))

---

## 🌐 Remote-System und Clinical Exchange

### Das entfernte System ist nicht erreichbar

**Was sieht der Benutzer?**  
Im Dashboard oder bei Aktionen auf einem Erfassungszeitraum sehen Sie die Meldung „**URZ-Status: nicht erreichbar**" oder „**Clinical Exchange ist derzeit nicht erreichbar**". Einige Buttons sind deaktiviert.

**Bedeutung**  
Die Anwendung kann sich nicht mit dem entfernten System (Clinical Exchange) verbinden. Dies kann bedeuten:
- Das System ist offline
- Es gibt ein Netzwerkproblem
- Der Dienst wird gewartet

**Was kann ich tun?**
1. **Warten Sie 1–2 Minuten** — die Verbindung sollte automatisch wiederhergestellt werden
2. **Laden Sie die Seite neu** (F5)
3. **Überprüfen Sie Ihre Internetverbindung**
4. Wenn mehrere Benutzer arbeiten, **fragen Sie sie, ob sie auch Probleme haben**
5. **Versuchen Sie es nach kurzer Zeit erneut**

**Das ist normal, wenn:**
- Der Administrator gerade Wartungsarbeiten durchführt
- Zeitlich begrenzte Systemausfälle auftreten

---

## 📊 Daten und Visualisierung

### Es werden noch keine Daten angezeigt

**Was sieht der Benutzer?**  
Bei „Daten visualisieren" oder auf der Detailseite erscheint die Meldung „Für diesen Erfassungszeitraum sind noch keine unterstützten Wear-OS-Klinikmessungen verfügbar" oder „Keine Daten".

**Bedeutung**  
Die Anwendung hat noch keine Messdaten vom Gerät abrufen können. Dies kann normal sein, wenn:
- Der Erfassungszeitraum gerade erst erstellt wurde
- Das Gerät noch keine Daten erfasst hat
- Die Synchronisation noch nicht durchgeführt wurde

**Was kann ich tun?**
1. **Warten Sie**, bis das Gerät Daten erfasst hat (kann einige Minuten dauern)
2. **Klicken Sie auf „Daten synchronisieren"** oder warten Sie auf die nächste automatische Synchronisation
3. **Laden Sie die Detailseite neu** (F5)

**Wenn das Problem länger als 1 Stunde andauert:**
1. Überprüfen Sie, dass der Erfassungszeitraum **aktiv** ist
2. Überprüfen Sie, dass das Gerät **funktioniert** und **Daten erfasst**
3. Kontaktieren Sie den Support, wenn das Gerät defekt sein könnte

---

### Ich sehe die Meldung „Einige Übertragungen wurden übersprungen"

**Was sieht der Benutzer?**  
Bei der Datenvisualisierung erscheint eine Warnung mit der Anzahl übersprungener Datenpunkte.

**Bedeutung**  
Einige Messdaten konnten nicht visualisiert werden. Dies kann verschiedene Gründe haben (ungültige Daten, fehlende Verschlüsselung, etc.). Die verbleibenden Daten sind aber korrekt dargestellt.

**Was kann ich tun?**
1. **Keine Aktion erforderlich** — die gültigen Daten werden angezeigt
2. Die übersprungenen Daten sind möglicherweise beschädigt oder im falschen Format

**Wenn viele Daten übersprungen werden:**
Kontaktieren Sie den Support.

---

## ⚙️ Geräte und Konfiguration

### Ich sehe die Meldung „Das ausgewählte Datenerfassungsgerät wird bereits von einem anderen Erfassungszeitraum verwendet"

**Was sieht der Benutzer?**  
Diese Meldung erscheint beim Erstellen eines Erfassungszeitraums.

**Bedeutung**  
Das Gerät wird bereits für einen anderen aktiven Erfassungszeitraum verwendet. Jedes Gerät kann nur einen aktiven Erfassungszeitraum gleichzeitig bedienen.

**Was kann ich tun?**
1. **Wählen Sie ein anderes Gerät aus** — falls verfügbar
2. **Oder beenden Sie den anderen Erfassungszeitraum:**
   - Suchen Sie den Erfassungszeitraum, der das Gerät noch nutzt
   - Deaktivieren Sie ihn im entfernten System
   - Warten Sie, bis der Status aktualisiert wurde
   - Erstellen Sie dann Ihren neuen Erfassungszeitraum

---

### Ich sehe die Meldung „Geräte konnten nicht geladen werden"

**Was sieht der Benutzer?**  
Im Dashboard oder beim Erstellen eines Erfassungszeitraums erscheint eine Fehlermeldung beim Laden der Geräte.

**Bedeutung**  
Die verfügbaren Datenerfassungsgeräte konnten nicht geladen werden.

**Was kann ich tun?**
1. **Laden Sie die Seite neu** (F5)
2. **Warten Sie kurz** und laden Sie erneut
3. **Überprüfen Sie die Verbindung zum entfernten System** (siehe [Das entfernte System ist nicht erreichbar](#das-entfernte-system-ist-nicht-erreichbar))

**Wenn das Problem bestehen bleibt:**
Es gibt möglicherweise ein Problem mit der Konfiguration. Kontaktieren Sie den Administrator.

---

## ❓ Wann sollte ich den Support kontaktieren?

Kontaktieren Sie den Support, wenn:

✅ **Das Problem weiterhin nach dem Ausprobieren der Lösungsschritte besteht**

✅ **Sie eine Fehlermeldung sehen, die in diesem Handbuch nicht aufgeführt ist**

✅ **Das System längere Zeit nicht ansprechbar ist** (z. B. eine ganze Stunde)

✅ **Mehrere Benutzer das gleiche Problem haben**

✅ **Ein Erfassungszeitraum bei kritischen Aktionen feststeckt**

✅ **Sie vermuten, dass ein Gerät defekt ist**

✅ **Datenverlust möglich ist**

### Informationen für den Support bereitstellen

Um das Problem schneller zu beheben, teilen Sie mit:

- **Fehlermeldung:** Kopieren Sie die genaue Meldung aus der Anwendung
- **Erfassungszeitraum-ID** oder Patient-ID (falls relevant)
- **Zeitpunkt:** Wann ist das Problem aufgetreten?
- **Reproduzierbarkeit:** Tritt das Problem jedes Mal auf?
- **Ihr Benutzername oder Gerätname**
- **Schritte, die Sie bereits versucht haben**

---
