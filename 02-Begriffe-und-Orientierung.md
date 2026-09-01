# Begriffe und Orientierung

ClinicalWear und watchReceiver verwenden einige feste Begriffe. Diese Seite erklärt die wichtigsten davon kurz aus Anwendersicht.

Die genauen Arbeitsschritte und Aktionen werden auf den jeweiligen Wiki-Seiten beschrieben.

## Patient

Ein **Patient** ist die Person, für die Daten erfasst werden.

Im watchReceiver können zu einem Patienten beispielsweise Name, Geburtsdatum, **Fallnummer** und **Patienten-ID** angezeigt werden. Zu einem Patienten können mehrere Erfassungszeiträume gehören.

**Wichtig:**

* **Patient** = die Person
* **Erfassungszeitraum** = ein zeitlich begrenzter Abschnitt, in dem Daten für diese Person erfasst werden

## Fallnummer

Die **Fallnummer** ist eine Kennung, über die ein Patient im klinischen Umfeld zugeordnet werden kann (aus dem IS-H / Patientenetikett).

Im watchReceiver wird die Fallnummer insbesondere verwendet, um einen Patienten beziehungsweise den zugehörigen Fall aufzurufen.

**Wichtig:**

* **Patient** = die Person
* **Fallnummer** = Kennung eines klinischen Falls

## Patienten-ID

Die **Patienten-ID** ist eine weitere Kennung des Patienten.

Im watchReceiver können sowohl **Fallnummer** als auch **Patienten-ID** angezeigt werden. Beide dienen der Zuordnung, haben jedoch unterschiedliche Bedeutungen.

Welche Kennung für einen bestimmten Arbeitsschritt benötigt wird, erkennen Sie an der jeweiligen Eingabemaske.

## Erfassungszeitraum

Ein **Erfassungszeitraum** legt fest, in welchem Zeitraum für einen Patienten Daten mit einer ClinicalWear-Uhr erfasst werden sollen.

Zu einem Erfassungszeitraum gehören unter anderem:

* ein Patient,
* ein Beginn,
* ein Ende,
* eine zugeordnete ClinicalWear-Uhr und
* ein aktueller Status.

Ein Patient kann im Laufe der Zeit mehrere Erfassungszeiträume haben, aber niemals **mehrere gleichzeitig!**

**Wichtig:**

* **Patient** = für wen Daten erfasst werden
* **Erfassungszeitraum** = wann die Datenerfassung stattfindet

Weitere Informationen finden Sie unter [[22 - Einen Erfassungszeitraum anlegen|22-Einen-Erfassungszeitraum-anlegen]]

## ClinicalWear-Uhr / Datenerfassungsgerät

Die **ClinicalWear-Uhr** ist das Gerät (GalaxyWatch), das einem Erfassungszeitraum zugeordnet wird und für die Datenerfassung verwendet wird.

Im watchReceiver kann dafür auch die Bezeichnung **Datenerfassungsgerät** verwendet werden.

Vor dem Anlegen eines Erfassungszeitraums sollte geprüft werden, dass das richtige Gerät ausgewählt wurde (**Geräte weisen ihren Namen auf dem Display aus**).

## Aktiv

Der Begriff **aktiv** kann an verschiedenen Stellen im watchReceiver auftreten. Seine genaue Bedeutung hängt davon ab, worauf sich der Status bezieht.

### Aktiver Erfassungszeitraum

Ein aktiver Erfassungszeitraum befindet sich in der laufenden Erfassungsphase. Während dieses Zustands können weiterhin dafür vorgesehene Datenerfassungs- und Verwaltungsaktionen möglich sein.

### Aktiver Patient

Bei einem Patienten beschreibt der Status, ob dieser im watchReceiver aktuell für die normale Verwendung zur Verfügung steht.

Welche Aktionen bei einem bestimmten Status möglich sind, wird unter [[25 - Statusanzeigen und Badges|25-Statusanzeigen-und-Badges]] genauer erklärt.

## Gesperrt

**Gesperrt** bedeutet bei einem Erfassungszeitraum, dass dieser nicht mehr wie ein normal aktiver Erfassungszeitraum weiterbearbeitet werden kann.

Wichtig ist die Unterscheidung zwischen dem **Status „Gesperrt“** und der Aktion **„Lokal sperren“**.

Ein gesperrter Status bedeutet nicht automatisch, dass zuvor ausschließlich die Aktion „Lokal sperren“ ausgeführt wurde. Auch andere Abschlussabläufe können dazu führen, dass ein Erfassungszeitraum anschließend als gesperrt angezeigt wird.

Die Unterschiede zwischen den einzelnen Abschlussaktionen werden unter [[28 - Deaktivieren, Sperren und Löschen|28-Deaktivieren-Sperren-und-Loeschen]] erläutert.

## Deaktiviert

**Deaktiviert** kann abhängig vom Zusammenhang unterschiedliche Bedeutungen haben.

### Datenerfassungsgerät

Bei einem Datenerfassungsgerät bedeutet ein deaktivierter Zustand, dass das Gerät aktuell nicht für eine neue Zuordnung zur Verfügung steht.

### Erfassungszeitraum

Bei einem Erfassungszeitraum gibt es die Aktion **„Remote deaktivieren“**.

Damit wird die Deaktivierung des Erfassungszeitraums im angebundenen Remote-System angestoßen. Dies ist eine andere Aktion als das lokale Sperren eines Erfassungszeitraums.

**Wichtig:**

**Lokal sperren** und **Remote deaktivieren** sind nicht dasselbe.

Die genauen Voraussetzungen, Auswirkungen und möglichen Folgeschritte werden unter [[28 - Deaktivieren, Sperren und Löschen|28-Deaktivieren-Sperren-und-Loeschen]] beschrieben.

## Lokal

**Lokal** bedeutet in diesem Handbuch: im watchReceiver selbst.

Beispiele sind:

* **Lokal sperren**
* **Lokal löschen**

Eine lokale Aktion betrifft zunächst den Zustand, den der watchReceiver für den Erfassungszeitraum verwaltet.

Sie bedeutet nicht automatisch, dass dieselbe Aktion auch im angebundenen Remote-System durchgeführt wurde.

Das ist insbesondere bei **lokalem Löschen** und **Remote-Deaktivierung** wichtig.

Lokale Aktionen sind **nur dann verfügbar** wenn:

1. Der Erfassungszeitraum nicht auf das Remote-System übertragen wurde
2. Der Erfassungszeitraum abgelaufen ist / auf dem Remote-System explizit vor Ablauf deaktiviert wurde

## Remote-System

**Remote** bezeichnet ein angebundenes System außerhalb des watchReceivers, mit dem Informationen ausgetauscht werden.

Im watchReceiver können beispielsweise folgende Bezeichnungen auftreten:

* **Auf Remote übertragen**
* **Remote deaktivieren**
* **Remote laden**
* **Remote-Daten laden**
* **Remote-Status**

Eine lokale Aktion im watchReceiver und eine Aktion im Remote-System sind nicht automatisch dasselbe.

## Remote-Status

Der **Remote-Status** beschreibt den zuletzt im angebundenen Remote-System beobachteten Zustand eines Erfassungszeitraums.

Dieser Status ist vom lokalen Status des Erfassungszeitraums zu unterscheiden.

Das bedeutet beispielsweise:

* Der **lokale Status** beschreibt den Zustand im watchReceiver.
* Der **Remote-Status** beschreibt den zuletzt bekannten Zustand im angebundenen Remote-System.

Diese Unterscheidung ist wichtig, wenn Informationen zwischen mehreren Systemen abgeglichen werden.

## Datenaktualität

Die **Datenaktualität** beschreibt, wie aktuell bestimmte im watchReceiver angezeigte Informationen sind.

Bei Patientendaten können beispielsweise Angaben wie folgende angezeigt werden:

* **PMS-Aktualität**
* **Letzte PMS-Aktualisierung**
* **PMS gültig bis**

An diesen Informationen können Sie erkennen, wann die Patientendaten zuletzt aktualisiert wurden beziehungsweise wie lange sie noch als aktuell gelten.

**Wichtig:** Die Datenaktualität ist nicht dasselbe wie die aktuelle Erreichbarkeit eines anderen Systems.

Ein System kann beispielsweise erreichbar sein, obwohl bestimmte angezeigte Informationen aus einer früheren Aktualisierung stammen.

Weitere Informationen finden Sie unter [[26 - URZ, DMZ und Datenaktualität|26-URZ-DMZ-und-Datenaktualitaet]]

## URZ-Status

Im watchReceiver wird ein **URZ-Status** angezeigt. Je nach aktuellem Zustand können dort beispielsweise Werte wie **online**, **nicht erreichbar** oder **unbekannt** erscheinen.

Der URZ-Status gibt dem Benutzer einen Hinweis darauf, ob der zugehörige entfernte Dienst bei der letzten beziehungsweise aktuellen Prüfung erreichbar war.

Ein Status wie **„nicht erreichbar“** bedeutet nicht automatisch, dass Daten verloren gegangen sind.

Die Bedeutung der einzelnen Anzeigen und sinnvolle Schritte bei einer Störung werden auf der Seite [[26 - URZ, DMZ und Datenaktualität|26-URZ-DMZ-und-Datenaktualitaet]] genauer beschrieben.

## EDC

**EDC** bezeichnet ein weiteres Zielsystem für die erfassten Daten, welches diese dann in das IS-H hochläd (IMI-EDC)

## Gerätename

Im watchReceiver wird die einem Erfassungszeitraum zugeordnete ClinicalWear-Uhr über einen Gerätenamen beziehungsweise eine Gerätebezeichnung dargestellt.

Diese Bezeichnung hilft dabei, die richtige Uhr einem Patienten beziehungsweise einem Erfassungszeitraum zuzuordnen.

Technische Kennungen des Geräts sind für die normale Bedienung nicht relevant.
