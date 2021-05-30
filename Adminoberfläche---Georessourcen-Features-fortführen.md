<p align="justify">Georessourcen können über einen bestimmten Gültigkeitszeitraum verfügen. Gibt es Veränderungen im räumlichen Datensatz, beispielsweise wenn neue Standorte hinzugekommen sind, so kann dies mithilfe der Funktion ‚Features fortführen‘ <img src="https://user-images.githubusercontent.com/57705514/98670079-714b9000-2352-11eb-84e9-052b5f3242cf.png"> in KomMonitor übertragen werden. Der Nutzer erhält in dieser Funktion zunächst eine Übersicht der Features der ausgewählten Georessource. Im nächsten Schritt erfolgt das Mapping, bei dem Angaben über den aktualisierten räumlichen Datensatz, aus dem die Features importiert werden, gemacht werden. Die Gültigkeitszeiträume, die in diesem Schritt angelegt werden, bestimmen ab wann die neue aktualisierte Version der Georessource in KomMonitor angezeigt wird. So wird ermöglicht, zeitliche Veränderungen von Punkt-, Linien-, und Flächendaten darzustellen und zu monitoren.</p>

# Fortführen mehrerer Georessourcen (Batch-Update)

Ein gängiger Anwendungsfall ist die Fortführung einer Vielzahl an Georessourcen mit oft ähnlichen Parametern (Quellformat, Datentyp, Gültigkeitszeitraum, usw.). KomMonitor bietet speziell hierfür eine eigene Funktion mit dem Ziel, den Zeitaufwand der Konfiguration zu verringern. Anstatt dieselben Einstellungen für jede Georessource vorzunehmen ist dies gebündelt in einer eigenen Tabelle möglich. Die Fortführung erfolgt dann nacheinander für alle Georessourcen, also als Stapelprozess (Batch).

Die Funktion ist über die Schaltfläche `Batch-Update` in der oberen rechten Ecke der Ansicht `Verwalten der Geodaten` aufrufbar. Die Funktion öffnet sich in einem eigenen Fenster.

Wie auch bei der Fortführung einer Georessource ist die zentrale Aufgabe die Eingabe der Mapping-Parameter. Beim Batch-Update erfolgt dies in Form einer Tabelle. Jede Zeile entspricht einer Georessource. Die Tabellenspalten orientieren sich größtenteils an den Eingabefeldern, die vom Erstellen/Fortführen einzelner Georessourcen bekannt sind (siehe <a href="https://github.com/KomMonitor/KomMonitor-Docs/wiki/Adminoberfl%C3%A4che---Georessourcen-Anlegen-einer-neuen-Georessource">"Anlegen einer neuen Georessource"</a>). Zusätzliche Felder sind im Folgenden beschrieben:

* `Name*`
  Der Name der Georessource, für die in dieser Zeile Einstellungen getroffen werden. Die Auswahl erfolgt über eine Dropdown-Liste. Bei geöffneter Liste kann die aktuelle Position auch durch Tastatureingaben gesteuert werden, ähnlich wie eine Suchfunktion.
* `Mappingtabelle`
  * Bietet die Option eine zuvor exportierte Mappingtabelle zu importieren um die Felder dieser Zeile automatisch auszufüllen.
* `Speichern`
  * Ermöglicht es, die aktuellen Einstellungen dieser Zeile in eine Mappingtabelle zu exportieren.


Pflichtfelder sind durch ein * gekennzeichnet. Einige Tabellenspalten sind erst sichtbar, wenn in einer anderen Spalte bei mindestens einer Zeile der entsprechende Wert gewählt wurde. Zum Beispiel sind die Spalten `separator*`, `yCoordColumn*` und `xCoordColumn*` nur sichtbar, wenn in der Spalte `Geodaten-Quellformat*` mindesten einmal der Wert `csvLatLon` steht.

Neue Zeilen lassen sich über die entsprechende Schaltfläche unter der Tabelle hinzufügen. Um Zeilen zu löschen müssen diese zunächst über die Checkbox auf der linken Seite der Tabelle ausgewählt werden.

Es ist auch möglich die gesamte Batch-Liste zu exportieren und importieren. Dies geschieht über die Schaltflächen in der unteren linken Ecke.

<b>Sowohl beim Import einer Batch-Liste als auch beim Import der Mappingtabelle gibt es eine Einschränkung. Sofern als `Datenquelltyp*` eine lokale Datei verwendet wird, kann diese die Auswahl dieser Datei aus Sicherheitsgründen nur durch den Benutzer erfolgen. Bei einem Import kann dieses Feld daher nicht programmatisch verändert werden. Daher ist, auch bei einem Import, die Spalte `Datei*` manuell auszufüllen.
Beim Import einer Batch-Liste gilt dies genau genommen auch für die Spalte `Mappingtabelle`, wobei diese für ein Update nicht zwingend erforderlich ist.</b>

Über die Standardwert-Funktion unterhalb der Tabelle ist es möglich Standardwerte für nahezu alle Tabellenspalten zu setzen. Sofern die Checkbox aktiviert ist, wird der Wert für alle Zeilen gesetzt, unabhängig davon, ob zuvor etwas in dieser Zeile stand.
Ist sie deaktiviert, werden nur leere Tabellenfelder überschrieben, sodass bereits eingetragene Werte erhalten bleiben. Die Eingabe ist nur möglich, wenn die entsprechende Spalte angezeigt wird und für mindestens eine Zeile der Tabelle nicht gesperrt (ausgegraut) ist.

Das Update kann erst ausgeführt werden, wenn bestimmte Bedingungen erfüllt sind. Diese sind unten aufgelistet und werden auch angezeigt, wenn Sie mit der Maus über die Update-Schaltfläche fahren.

* Die Spalte `Name*` muss für alle Zeilen gesetzt sein.
* Die Spalte `Geodaten-Quellformat*` muss für alle Zeilen gesetzt sein.
* Die Spalte `Datenquelltyp*` muss für alle Zeilen gesetzt sein.
* Die Spalte `Datei*` muss für alle Zeilen gesetzt sein, in denen die Spalte `Datenquelltyp*` auf `FILE` gesetzt ist.
* Die Spalte `URL*` muss für alle Zeilen gesetzt sein, in denen die Spalte `Datenquelltyp*` auf `HTTP` gesetzt ist.
* Die Spalte `Payload*` muss für alle Zeilen gesetzt sein, in denen die Spalte `Datenquelltyp*` auf `INLINE` gesetzt ist.


Sind alle Bedingungen erfüllt lässt sich das Update ausführen. Dabei wird versucht, die einzelnen Georessourcen bzw. Zeilen nacheinander zu aktualisieren. Sollte ein Fehler auftreten, so beschränkt sich dieser auf die entsprechende Zeile, sodass die nachfolgenden Zeilen unabhängig davon aktualisiert werden können. Sobald für alle Zeilen ein Update versucht wurde erscheint ein Ergebnisfenster.

<img src="Images/batch-update-ergebnis-georessourcen.png" style="display: block; margin-left: auto; margin-right: auto; width: 60%; border: solid #ddd 1px;">
<br />

Durch Mausklick auf die rote Schaltfläche kann die Fehlermeldung angezeigt werden. Das Ergebnisfenster ist über die Schaltfläche `Ergebis anzeigen` erneut aufgerufen werden.