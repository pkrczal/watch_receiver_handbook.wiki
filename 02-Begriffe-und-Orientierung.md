# Begriffe und Orientierung

ClinicalWear / Watch Receiver verwendet einige feste Begriffe. Diese Seite erklärt sie kurz aus Anwendersicht. Sie hilft beim Verstehen der Oberfläche. Die genauen Arbeitsschritte werden auf anderen Wiki-Seiten beschrieben.

## Patient

Ein **Patient** ist die Person, für die Daten erfasst werden.

Im System sehen Sie zu einem Patienten zum Beispiel Name, Geburtsdatum, **Fallnummer** und **Patienten-ID**. Ein Patient kann mehrere Erfassungszeiträume haben, aber nicht beliebig viele gleichzeitig laufende.

**Wichtig:** Ein Patient ist die Person. Ein Erfassungszeitraum ist nur ein zeitlich begrenzter Abschnitt für diese Person.

## Fallnummer

Die **Fallnummer** ist ein Kennzeichen, mit dem ein Patient im klinischen Umfeld gefunden oder zugeordnet wird.

In ClinicalWear wird ein Patient über die Fallnummer registriert oder geöffnet. Die Fallnummer ist also **nicht** der Patient selbst, sondern ein Identifikationsmerkmal zu diesem Patienten.

**Wichtig:**  
Patient = die Person  
Fallnummer = eine Kennung zu dieser Person

## Patienten-ID

Die **Patienten-ID** ist eine weitere Kennung des Patienten.

Im Frontend sind sowohl **Fallnummer** als auch **Patienten-ID** sichtbar. Beide dienen zur Zuordnung, sind aber nicht dasselbe.

**Wichtig:** Verwechseln Sie die Patienten-ID nicht mit der Fallnummer. Welche Kennung Sie verwenden, hängt von der jeweiligen Oberfläche oder Arbeitsanweisung ab.

## Erfassungszeitraum

Ein **Erfassungszeitraum** ist der Zeitraum, in dem für einen Patienten Daten mit einer ClinicalWear-Uhr erfasst werden sollen.

Zu einem Erfassungszeitraum gehören unter anderem:
- ein Patient
- eine Startzeit
- eine Endzeit
- eine zugeordnete Uhr
- ein Status

Ein Patient kann mehrere Erfassungszeiträume haben, zum Beispiel nacheinander. Der Erfassungszeitraum ist also **nicht** der Patient, sondern ein Abschnitt innerhalb der Betreuung.

**Wichtig:**  
Patient = wer erfasst wird  
Erfassungszeitraum = wann Daten für diesen Patienten erfasst werden

## ClinicalWear-Uhr

Die **ClinicalWear-Uhr** ist das Datenerfassungsgerät des Patienten.

Im Frontend erscheint sie als **Datenerfassungsgerät**. Über diese Uhr werden Messdaten gesammelt. Ein Erfassungszeitraum wird einer Uhr zugeordnet.

## aktiv

**Aktiv** bedeutet aus Anwendersicht: Der Patient oder der Erfassungszeitraum ist derzeit in Benutzung.

Bei einem **aktiven Erfassungszeitraum** läuft die Erfassung noch oder der Zeitraum gilt noch als offen. Für aktive Erfassungszeiträume sind bestimmte Aktionen möglich, zum Beispiel Verlängern oder EDC-Upload.

Bei einem **aktiven Patientenstatus** bedeutet der Status, dass der Patient nicht gesperrt ist.

## gesperrt

**Gesperrt** bedeutet: Etwas ist im Watch Receiver nicht mehr frei weiterbearbeitbar.

Bei einem **gesperrten Erfassungszeitraum** ist wichtig: Das ist eine **lokale** Sperre im Watch Receiver.

## deaktiviert

**Deaktiviert** bedeutet im Frontend je nach Kontext etwas anderes:

Bei einem **Datenerfassungsgerät** bedeutet es, dass die Uhr für die Nutzung nicht aktiv bereitsteht.

Bei einem **Erfassungszeitraum** erscheint **„Remote deaktivieren“**. Das bedeutet: Die Erfassung wird im **entfernten System** beendet. Diese Aktion ist laut Oberfläche nicht umkehrbar.

**Wichtig:**  
**Lokal sperren** ist nicht dasselbe wie **remote deaktivieren**.  
- **Lokal sperren** betrifft den Zustand im Watch Receiver für Erfassungszeiträume, welche noch nicht an den Remote übertragen wurden.  
- **Remote deaktivieren** betrifft den Zustand im entfernten System und beendet dort die weitere Erfassung (diese Aktion ist nicht umkehrbar).

## lokal

**Lokal** bedeutet: im Watch Receiver selbst.

Wenn in der Oberfläche von **lokal löschen** oder **lokal sperren** die Rede ist, betrifft das den Zustand, den der Watch Receiver zu diesem Erfassungszeitraum führt.

Ein lokal als gelöscht markierter Erfassungszeitraum verschwindet aus der normalen Liste, bleibt laut Oberfläche aber in der lokalen Datenbank erhalten.

## Remote-System

**Remote** bedeutet: ein entferntes, angebundenes System außerhalb des Watch Receivers.

Im Frontend tauchen zum Beispiel diese Begriffe auf:
- **Auf Remote übertragen**
- **Remote deaktivieren**
- **Remote laden**
- **Remote-Daten laden**
- **Remote-Status**

## Datenaktualität

Die **Datenaktualität** beschreibt, ob angezeigte Informationen noch aktuell sind.

Beim Patienten zeigt das Frontend **PMS-Aktualität**, **Letzte PMS-Aktualisierung** und **PMS gültig bis**. Aus Anwendersicht heißt das: Sie sehen, ob die im Watch Receiver angezeigten Patientendaten noch aktuell sind oder ob eine Aktualisierung erforderlich ist.

Bei der Verbindung zum entfernten System zeigt die Oberfläche außerdem einen Status wie **URZ-Status: online**, **nicht erreichbar** oder **unbekannt**. Auch das hilft einzuschätzen, wie verlässlich der aktuelle Informationsstand ist.

## URZ

**URZ** erscheint im Frontend in der Form **„URZ-Status“** mit Werten wie **online**, **nicht erreichbar** oder **unbekannt**.

Aus Anwendersicht bedeutet das: Die Anwendung zeigt damit an, ob die Verbindung zu einem wichtigen entfernten Dienst aktuell erreichbar ist.

**Offener Punkt für Review:** Soll **URZ** in der Benutzerdokumentation ausgeschrieben oder fachlich genauer erklärt werden?

## EDC

**EDC** erscheint im Frontend in Aktionen wie **„Hochladen in EDC“** oder **„EDC-Upload“**.

Aus Anwendersicht bedeutet das: Erfasste Daten eines aktiven Erfassungszeitraums können in ein weiteres Zielsystem übertragen werden.

## Remote-Benutzername

Der **Remote-Benutzername** ist die Bezeichnung, unter der eine ClinicalWear-Uhr beziehungsweise ein Datenerfassungsgerät im entfernten System geführt wird.

Für Anwender ist er vor allem ein Zuordnungsmerkmal, um das richtige Gerät zu erkennen.

## Merkhilfen für die Oberfläche

**Patient und Fallnummer**  
Der Patient ist die Person. Die Fallnummer ist nur eine Kennung zu dieser Person.

**Patient und Erfassungszeitraum**  
Der Patient ist die Person. Der Erfassungszeitraum ist der zeitliche Abschnitt, in dem Daten für diese Person erfasst werden.

**Lokal und Remote**  
Lokal bedeutet: im Watch Receiver.  
Remote bedeutet: im entfernten System.

**Lokal sperren und Remote deaktivieren**  
Lokal sperren beendet nicht automatisch den Zustand im entfernten System.  
Remote deaktivieren beendet die Erfassung im entfernten System.

🖼️ Bildplatzhalter: [Erfassungszeitraum-Detailansicht mit markierten Bereichen für Status, Patient, Uhr sowie den Aktionen „Lokal sperren“, „Remote deaktivieren“ und „Lokal löschen“]