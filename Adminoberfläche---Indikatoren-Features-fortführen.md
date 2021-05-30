<p align="justify">Indikatoren können in KomMonitor sowohl skriptbasiert automatisch als auch manuell fortgeführt werden. Die manuelle Fortführung kann mithilfe der Funktion ‚Features fortführen‘ (<img src="https://user-images.githubusercontent.com/57705514/98670079-714b9000-2352-11eb-84e9-052b5f3242cf.png">) angesteuert werden. Der Nutzer erhält in dieser Funktion zunächst eine Übersicht der Features des ausgewählten Indikators. Hier besteht zudem die Möglichkeit, die Features des Indikators für eine bestimmte Raumeinheit zu löschen. Im nächsten Schritt erfolgt das Mapping, bei dem Angaben über den aktualisierten Indikator, aus dem die Features importiert werden, gemacht werden. Eine Übersicht der dort benötigten Schritte und Angaben kann in #Anlegen eines neuen Indikators eingesehen werden.</P>

# Fortführen mehrerer Indikatoren (Batch-Update)

Ein gängiger Anwendungsfall ist die Fortführung einer Vielzahl an Indikatoren mit oft ähnlichen Parametern (Quellformat, Datentyp, Gültigkeitszeitraum, usw.). KomMonitor bietet speziell hierfür eine eigene Funktion mit dem Ziel, den Zeitaufwand der Konfiguration zu verringern. Anstatt dieselben Einstellungen für jeden Indikator vorzunehmen ist dies gebündelt in einer eigenen Tabelle möglich. Die Fortführung erfolgt dann nacheinander für alle Indikatoren, also als Stapelprozess (Batch).

Die Funktion ist über die Schaltfläche `Batch-Update` in der oberen rechten Ecke der Ansicht `Verwalten der Indikatoren` aufrufbar. Die Funktion öffnet sich in einem eigenen Fenster.

Wie auch bei der Fortführung eines Indikators ist die zentrale Aufgabe die Eingabe der Mapping-Parameter. Beim Batch-Update erfolgt dies in Form einer Tabelle. Jede Zeile entspricht einem Indikator. Die Tabellenspalten orientieren sich größtenteils an den Eingabefeldern, die vom Erstellen/Fortführen einzelner Indikatoren bekannt sind (siehe <a href="https://github.com/KomMonitor/KomMonitor-Docs/wiki/Adminoberfl%C3%A4che---Indikatoren-Anlegen-eines-neuen-Indikators">"Anlegen eines neuen Indikators"</a>). Zusätzliche Felder sind im Folgenden beschrieben:

* `Name*`
  Der Name des Indikators, für die in dieser Zeile Einstellungen getroffen werden. Die Auswahl erfolgt über eine Dropdown-Liste. Bei geöffneter Liste kann die aktuelle Position auch durch Tastatureingaben gesteuert werden, ähnlich wie eine Suchfunktion.
* `Mappingtabelle`
  * Bietet die Option eine zuvor exportierte Mappingtabelle zu importieren um die Felder dieser Zeile automatisch auszufüllen.
* `Speichern`
  * Ermöglicht es, die aktuellen Einstellungen dieser Zeile in eine Mappingtabelle zu exportieren.
* `Zeitreihen-Mapping*`
  * Das Zeitreihen-Mapping erfolgt für jeden Indikator in einem eigenen Popup-Fenster, das über diese Spalte aufgerufen werden kann.


Pflichtfelder sind durch ein * gekennzeichnet. Einige Tabellenspalten sind erst sichtbar, wenn in einer anderen Spalte bei mindestens einer Zeile der entsprechende Wert gewählt wurde. Zum Beispiel die Spalte `separator*` nur sichtbar, wenn in der Spalte `Datensatz-Quellformat*` mindesten einmal der Wert `csv_onlyIndicator` steht.

Neue Zeilen lassen sich über die entsprechende Schaltfläche unter der Tabelle hinzufügen. Um Zeilen zu löschen müssen diese zunächst über die Checkbox auf der linken Seite der Tabelle ausgewählt werden.

Es ist auch möglich die gesamte Batch-Liste zu exportieren und importieren. Dies geschieht über die Schaltflächen in der unteren linken Ecke.

<b>Sowohl beim Import einer Batch-Liste als auch beim Import der Mappingtabelle gibt es eine Einschränkung. Sofern als `Datenquelltyp*` eine lokale Datei verwendet wird, kann diese die Auswahl dieser Datei aus Sicherheitsgründen nur durch den Benutzer erfolgen. Bei einem Import kann dieses Feld daher nicht programmatisch verändert werden. Daher ist, auch bei einem Import, die Spalte `Datei*` manuell auszufüllen.
Beim Import einer Batch-Liste gilt dies genau genommen auch für die Spalte `Mappingtabelle`, wobei diese für ein Update nicht zwingend erforderlich ist.</b>

Über die Standardwert-Funktion unterhalb der Tabelle ist es möglich Standardwerte für nahezu alle Tabellenspalten zu setzen. Sofern die Checkbox aktiviert ist, wird der Wert für alle Zeilen gesetzt, unabhängig davon, ob zuvor etwas in dieser Zeile stand.
Ist sie deaktiviert, werden nur leere Tabellenfelder überschrieben, sodass bereits eingetragene Werte erhalten bleiben. Die Eingabe ist nur möglich, wenn die entsprechende Spalte angezeigt wird und für mindestens eine Zeile der Tabelle nicht gesperrt (ausgegraut) ist.

Das Update kann erst ausgeführt werden, wenn bestimmte Bedingungen erfüllt sind. Diese sind unten aufgelistet und werden auch angezeigt, wenn Sie mit der Maus über die Update-Schaltfläche fahren.

* Die Spalte `Name*` muss für alle Zeilen gesetzt sein.
* Die Spalte `Datensatz-Quellformat*` muss für alle Zeilen gesetzt sein.
* Die Spalte `Datenquelltyp*` muss für alle Zeilen gesetzt sein.
* Die Spalte `Datei*` muss für alle Zeilen gesetzt sein, in denen die Spalte `Datenquelltyp*` auf `FILE` gesetzt ist.
* Die Spalte `URL*` muss für alle Zeilen gesetzt sein, in denen die Spalte `Datenquelltyp*` auf `HTTP` gesetzt ist.
* Die Spalte `Payload*` muss für alle Zeilen gesetzt sein, in denen die Spalte `Datenquelltyp*` auf `INLINE` gesetzt ist.


Sind alle Bedingungen erfüllt lässt sich das Update ausführen. Dabei wird versucht, die einzelnen Indikatoren bzw. Zeilen nacheinander zu aktualisieren. Sollte ein Fehler auftreten, so beschränkt sich dieser auf die entsprechende Zeile, sodass die nachfolgenden Zeilen unabhängig davon aktualisiert werden können. Sobald für alle Zeilen ein Update versucht wurde erscheint ein Ergebnisfenster.

<img src="Images/batch-update-ergebnis-indikatoren.png" style="display: block; margin-left: auto; margin-right: auto; width: 60%; border: solid #ddd 1px;">
<br />

Durch Mausklick auf die rote Schaltfläche kann die Fehlermeldung angezeigt werden. Das Ergebnisfenster ist über die Schaltfläche `Ergebis anzeigen` erneut aufgerufen werden.