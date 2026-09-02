# Anmeldung und abgelaufene Sitzung

Diese Seite erklärt, wie Sie sich am watchReceiver anmelden und was zu tun ist, wenn Ihre Sitzung nicht mehr gültig ist.

## Anmeldung

Wenn Sie den watchReceiver ohne gültige Sitzung öffnen, wird die Anmeldungsseite angezeigt.

<img width="555" height="444" alt="Screenshot 2026-09-02 at 16 44 39" src="https://github.com/user-attachments/assets/6dd1927e-55a4-4af7-b7f2-bbf15df891d2" />

> Oberfläche zum Anmelden

## Mit API-Key anmelden

Für die Anmeldung benötigen Sie einen gültigen **API-Key**.

1. Tragen Sie Ihren API-Key in das dafür vorgesehene Eingabefeld ein.
2. Wählen Sie **„Session erstellen“** beziehungsweise die aktuell angezeigte Anmeldeschaltfläche.
3. Warten Sie, bis die Anmeldung geprüft wurde.

Während der Anmeldung kann die Schaltfläche anzeigen, dass die Anfrage gerade verarbeitet wird.

Nach erfolgreicher Anmeldung gelangen Sie in den geschützten Bereich des watchReceivers.

Sie sehen dann das Dashboard [[20 - Dashboard|20-Dashboard]]

### Was kann ich machen, wenn die Anmeldemaske nicht sichtbar ist?

Klicken Sie der linken oberen Ecke des Bilschirms auf das "neu laden" Symbol **ORDER** einfach `F5` auf der Tastatur drücken

<img width="202" height="36" alt="Screenshot 2026-09-02 at 16 48 21" src="https://github.com/user-attachments/assets/059b029f-032f-48be-b371-19146fe1682c" />

> Seite neu laden

## Schließen des Fensters und öffnen

Wenn die Anwendung korrekt auf dem klinischen Arbeitspatz eingerichtet wurde, reicht das schließen und neue öffnen des Fensters. Die Anwendung ist in der Taskleiste angeheftet und kann durch das weiße "CW" auf blauem Hintergrund erkannt werden.

## API-Key sicher verwenden

Der API-Key dient zur Anmeldung am watchReceiver und sollte wie ein Zugangsschlüssel behandelt werden.

Beachten Sie deshalb:

* Geben Sie Ihren API-Key nicht an andere Personen weiter.
* Verwenden Sie keine fremden API-Keys.
* Zeigen Sie den API-Key nicht in Screenshots oder Dokumentationen.
* Kopieren Sie ihn nur in das dafür vorgesehene Anmeldefeld.

Nach erfolgreicher Anmeldung verwendet der watchReceiver die erstellte Sitzung für weitere Aktionen. Der API-Key muss deshalb nicht bei jeder einzelnen Aktion erneut eingegeben werden.

## Wenn die Anmeldung nicht funktioniert

Kann keine Sitzung erstellt werden, zeigt der watchReceiver eine entsprechende Fehlermeldung an.

Mögliche Ursachen können beispielsweise sein:

* der API-Key wurde falsch eingegeben,
* der API-Key ist nicht mehr gültig beziehungsweise nicht für die Anmeldung freigegeben oder
* der watchReceiver kann momentan nicht wie vorgesehen erreicht werden (Bad Gateway).

### Was sollten Sie tun?

1. Prüfen Sie zunächst Ihre Eingabe.
2. Geben Sie den API-Key erneut ein.
3. Versuchen Sie die Anmeldung noch einmal.
4. Wenn die Anmeldung mit dem vorgesehenen API-Key wiederholt nicht möglich ist, wenden Sie sich an die zuständige Unterstützung.

> **Wichtig:** Verwenden Sie nicht versuchsweise einen anderen API-Key, der für eine andere Person oder einen anderen Zweck vorgesehen ist.

## Sitzungsinformationen

Nach erfolgreicher Anmeldung besteht eine aktive **watchReceiver-Sitzung**.

Die Sitzungsinformationen sind von anderen Statusanzeigen zu unterscheiden.

Insbesondere gilt:

* **Sitzung aktiv** = Ihre Anmeldung am watchReceiver ist gültig.
* **URZ online** = das angebundene Remote-System ist erreichbar.

Beide Zustände sind unabhängig voneinander.

Eine gültige Sitzung bedeutet also nicht automatisch, dass das URZ erreichbar ist. Ebenso kann das URZ weiterhin erreichbar sein, obwohl Ihre persönliche watchReceiver-Sitzung abgelaufen ist.

Weitere Informationen zu den verschiedenen Statusanzeigen finden Sie unter [[25 - Statusanzeigen und Badges|25-Statusanzeigen-und-Badges]].

## Abgelaufene Sitzung

Eine Anmeldung am watchReceiver ist nicht unbegrenzt gültig.

Wenn Ihre Sitzung abgelaufen oder aus einem anderen Grund nicht mehr gültig ist, können geschützte Seiten oder Aktionen nicht mehr wie gewohnt verwendet werden.


## Wo erhalte ich meinen API-Key?

In der Aktivierungsmail. Keine E-Mail erhalten? Wenden Sie sich an den Support.

## Wenn Sie Ihren API-Key nicht mehr haben

Wenn Ihnen der für Sie vorgesehene API-Key nicht mehr zur Verfügung steht, versuchen Sie nicht, einen Schlüssel einer anderen Person zu verwenden.

Wenden Sie sich an die zuständige Stelle für den watchReceiver-Zugang.

## Wann sollte ich Unterstützung anfordern?

Wenden Sie sich an die zuständige Unterstützung, wenn:

* die Anmeldung mit dem vorgesehenen API-Key wiederholt fehlschlägt,
* Ihr API-Key nicht mehr verfügbar ist,
* Sie nicht wissen, welchen API-Key Sie verwenden sollen,
* der watchReceiver nach erfolgreicher Anmeldung unmittelbar wieder die Anmeldungsseite zeigt oder
* Sie nach einer abgelaufenen Sitzung nicht mehr auf die benötigten Bereiche zugreifen können.

## Kurz zusammengefasst

| Situation                                    | Was sollten Sie tun?                                                |
| -------------------------------------------- | ------------------------------------------------------------------- |
| **Keine aktive Sitzung**                     | Mit dem vorgesehenen API-Key anmelden                               |
| **Anmeldung erfolgreich**                    | Normal im watchReceiver weiterarbeiten                              |
| **Anmeldung fehlgeschlagen**                 | Eingabe prüfen und erneut versuchen                                 |
| **Sitzung abgelaufen**                       | Erneut mit dem API-Key anmelden                                     |
| **API-Key nicht vorhanden**                  | Zuständige Stelle kontaktieren                                      |
| **URZ nicht erreichbar, Sitzung aber aktiv** | Keine erneute Anmeldung erforderlich; URZ-Status separat betrachten |
| **Sitzung abgelaufen, URZ online**           | Erneut anmelden; URZ-Erreichbarkeit ist davon unabhängig            |
