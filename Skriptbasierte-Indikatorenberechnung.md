#

Die Berechnung von Indikatoren kann anhand von Berechnungsskripten automatisiert werden. Diese Berechnungsskripte werden in der Programmiersprache JavaScript verfasst und haben einen standardisierten Aufbau. Neue Berechnungen können auf Basis der räumlichen Daten angelegt werden, die bereits in KomMonitor integriert wurden, d. h. sowohl Indikatoren als auch Georessourcen (Punkt-, Linien- oder Flächendaten) sind hierfür nutzbar. Eine Reihe generischer Skripte kann bereits direkt in der Administrationsoberfläche im Bereich Skriptverwaltung als Vorlage ausgewählt und für neue Berechnungen verwendet werden. Für darüberhinausgehende, komplexere Berechnungen oder methodisch abweichende Ansätze muss hingegen eigener Code geschrieben werden. Neben der technischen Dokumentation, in der die vorhandenen Berechnungsmethoden erläutert werden, werden nachfolgend zwei inhaltliche Beispiele ausgeführt, die ein exemplarisches Vorgehen veranschaulichen.

## Indikatoren subtrahieren

Als Beispiel wird die **Natürliche Bevölkerungsentwicklung** aus dem Themenfeld _Demografie_ berechnet:

```Markdown
Natürliche Bevölkerungsentwicklung = Geburtenzahl - Sterbefälle
```

Um die Berechnung per Skript durchführen zu lassen, muss zunächst ein [neuer Indikator angelegt](https://github.com/KomMonitor/KomMonitor-Docs/wiki/Adminoberfl%C3%A4che---Verwaltung-von-Indikatoren#anlegen-eines-neuen-indikators) werden, der als **Zielindikator** für das Berechnungsergebnis verwendet werden kann. Zur Subtraktion sowie weitere Rechenoperationen kann auf Vorlagen[verlinken] zurückgegriffen werden.

## Indikatoren aus Georessourcen ableiten
