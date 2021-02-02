
<p align="justify">Die Geodatenverwaltung der Raumeinheiten stellt eine Übersicht der im Portal hinterlegten Raumeinheiten dar und bietet Möglichkeiten, diese zu editieren sowie neue Raumeinheiten anzulegen oder Bestehende zu löschen. Die untenstehende Abbildung zeigt die Portaloberfläche zur Verwaltung von Raumeinheiten.

## Raumeinheiten Metadaten

<p align="justify">Die in KomMonitor verwendeten Raumeinheiten verfügen zur genauen Zuordnung wie die Indikatoren auch über Metadaten. Die folgende Übersicht bietet eine Erläuterung aller Felder zu den Metadaten einer Raumeinheit. Die mit einem Sternchen (*) markierten Felder sind Pflichtangaben, die zur erfolgreichen Einspielung einer Raumeinheit in das System zwingend notwendig sind.

- Name der Raumeinheit:*
  - Eindeutiger Name der Raumeinheit
- Hierarchie: nächst niedrigere Ebene*:
  - In diesem Feld wird jene Raumeinheit ausgewählt, die sich unterhalb der gewählten Raumeinheit befindet respektive jene Raumeinheit, die kleinräumiger ist
- Hierarchie: nächst höhere Ebene*:
  - In diesem Feld wird jene Raumeinheit ausgewählt, die sich oberhalb der gewählten Raumeinheit befindet respektive jene Raumeinheit, die größere Gebietszuschnitte aufweist
- Beschreibung*:
  - Kurze Beschreibung des Datensatzes
- Datenbasis:
  - Optionale Beschreibung etwaiger grundlegender Daten, die zur Erzeugung des Datensatzes beitragen
- Datenquelle*:
  - Beschreibung der Datenquelle
- Datenhalter und Kontakt*:
  - Beschreibung des Datenhalters und etwaiger Kontaktinformationen
- Aktualisierungszyklus*:
  - Bestimmt das zeitliche Intervall, in der die Raumeinheit fortgeführt wird. Wird mithilfe einer Dropdown-Liste ausgewählt. Es kann zwischen jährlich, halbjährlich, vierteljährlich, monatlich, wöchentlich, täglich sowie unregelmäßig gewählt werden. In der Regel werden Raumeinheiten nicht regelmäßig fortgeführt respektive verändert.
- Datum der letzten Aktualisierung*:
  - Angabe zur letzten Aktualisierung des Datensatzes
- Literatur
  - Optionale Angaben zu Literatur
- Bemerkung

<p align="justify">Metadaten können in KomMonitor zudem exportiert und importiert werden. Näheres finden Sie unter: [Metadaten exportieren und importieren](../wiki/Metadaten-exportieren-und-Importieren)

## Anlegen einer neuen Raumeinheit

<p align="justify">Neue Raumeinheiten können mithilfe des Buttons ![Buttonerstellen](https://user-images.githubusercontent.com/57705514/98667429-abb32e00-234e-11eb-849c-9f002fb8f19a.png) im System angelegt werden. Ein Klick auf diesen Button führt den Nutzer zu einer Oberfläche, in der zunächst die Metadaten der Raumeinheit angegeben werden müssen. Sind alle Metadaten eingetragen kann nun das Mapping angelegt werden. Dort müssen Angaben über den räumlichen Datensatz, aus dem die Features importiert werden, gemacht werden. Die folgende Übersicht bietet eine Erläuterung aller Felder zum Mapping einer Raumeinheit. Die mit einem Sternchen (*) markierten Felder sind Pflichtangaben, die zur erfolgreichen Einspielung einer Raumeinheit in das System zwingend notwendig sind.

- Geodaten-Quellformat*:
  - Mithilfe des Dropdown-Menüs können unterschiedliche Quellformate ausgewählt werden, aus denen das System die Attribute zur Einspielung der Raumeinheit ausliest. Folgende Formate werden unterstützt:
    - CSV: Erfolgt der Import aus dem Textformat CSV, so müssen folgende zusätzliche Felder ausgefüllt werden:
      - Seperator:
        - Trennzeichen, welches in der CSV genutzt wird. Dies sind in der Regel Kommata oder Semikolons
      - Spalte der X-Koordinate
        - Bezeichnung der Spalte, in der die X-Koordinaten hinterlegt sind.
      - Spalte der Y-Koordinate
        - Bezeichnung der Spalte, in der die Y-Koordinaten hinterlegt sind.
    - GeoJson
    - Web Feature Service (WFS). Erfolgt der Import aus einem WFS, so müssen folgende zusätzliche Felder ausgefüllt werden:
      - Schema
        - WFS Schema 1.0.0 oder 1.1.0
      - Ort des Anwendungsschemas (SCHEMA-LOCATION)
        - Ort des Anwendungsschemas für den FeatureType, der analysiert werden soll. Kann unausgefüllt bleiben
      - Namespace
        - Namespace des Featuretypes. Kann unausgefüllt bleiben
- CRS*:
  - Alle Quellformate benötigen Angaben zum CRS (coordinate reference system). Dieses Koordinatenreferenzsystem wird meist mithilfe von EPSG Codes angegeben.
    - Bsp.: EPSG: 4326
- Datenquelltyp:*
  - Hier kann in einer Dropdown-Liste ausgewählt werden, aus welcher Datenquelle die Raumeinheit importiert werden soll.
    - File:
      - Auszuwählen, wenn die Raumeinheit in einer lokalen Datei vorliegt. Die Daten kann im darunterliegenden Fenster ausgewählt werden
    - http:
      - Auszuwählen, wenn die Datenquelle im Web vorliegt. Die URL muss in das darunterliegende Fenster kopiert werden.
    - INLINE:
      - Hier kann der vollständige Code als INLINE eingefügt werden
- Gültigkeitszeitraum: gültig seit*:
  - Gibt einen Gültigkeitszeitraum für die Raumeinheit an. Es ist möglich, dass bestimmte Raumeinheiten nur für einen bestimmten Zeitraum gültig sind, beispielsweise wenn sich räumliche Gebietszuschnitte im Laufe der Zeit verändert haben. Der Eintrag ist immer erforderlich, selbst wenn die räumlichen Features über ein Lebenszeitraum-Attribut verfügen.
- Gültigkeitszeitraum: gültig bis:
  - Gibt einen Gültigkeitszeitraum für die Raumeinheit an. Im Gegensatz zum Feld „gültig seit“ ist dies keine Pflichtangabe. Wird keine Angabe gesetzt, so handelt es sich um das aktuell gültige Feature, welches bei der Fortschreibung von Indikatoren als gültige Raumeinheit genutzt wird.
- ID Attributname*:
  - Name des Attributs, welches eine eindeutige Bezeichnung der Raumeinheit enthält. Es empfiehlt sich hier eine numerische ID anstelle von textbasierten Klarnamen der Raumeinheiten zu verwenden, da bei letzterem oft unterschiedliche Schreibweisen oder Probleme mit Umlauten zu einer fehlerhaften Aktualisierung führen.
- NAME Attributname*:
  - Name des Attributs, welches den eindeutigen Namen der Raumeinheit enthält. Hiermit kann beispielsweise ein Feld mit den Namen von Stadtteilen gewählt werden.
- Lebenszeit-Beginn Attributname:
  - Eintrag nur, falls die räumlichen Features über ein Attribut für den Lebenszeitraum (Beginn) verfügen.
- Lebenszeit-Ende Attributname:
  - Eintrag nur, falls die räumlichen Features über ein Attribut für den Lebenszeitraum (Ende) verfügen.

<p align="justify">Die angegebenen Informationen zum Mapping einer Raumeinheit können zudem sowohl exportiert als auch impoertiert werden. Näheres dazu finden sie unter: [Mapping Export & Import](../wiki/Mapping-Export-&-Import).

## Raumeinheiten: Features Fortführen

<p align="justify">Raumeinheiten können über einen bestimmten Gültigkeitszeitraum verfügen. Verändert sich eine Raumeinheit beziehungsweise muss diese ergänzt werden, so kann dies mithilfe der Funktion ‚Features fortführen‘ (![Feature_fortführen](https://user-images.githubusercontent.com/57705514/98670079-714b9000-2352-11eb-84e9-052b5f3242cf.png)) in KomMonitor übertragen werden. Der Nutzer erhält in dieser Funktion zunächst eine Übersicht der Features der ausgewählten Raumeinheit. Im nächsten Schritt erfolgt das Mapping, bei dem Angaben über den aktualisierten räumlichen Datensatz, aus dem die Features importiert werden, gemacht werden. Die Gültigkeitszeiträume, die in diesem Schritt angelegt werden, bestimmen ab wann die neue aktualisierte Version der Raumeinheit in KomMonitor angezeigt wird.

## Löschen einer Raumeinheit

<p align="justify">Soll eine Raumeinheit gelöscht werden, so muss diese zunächst durch einen Klick auf das Selektionsfenster ausgewählt werden. Anschließend kann diese per Klick auf den Button
![Löschen](https://user-images.githubusercontent.com/57705514/98670184-9d671100-2352-11eb-9e6a-a37276c1807c.png) gelöscht werden. Die Auswahl muss anschließend durch einen weiteren Klick bestätigt werden, sodass die Raumeinheit unwiderruflich gelöscht wird. Dabei werden auch sämtliche Indikatoren-Datensätze der angezeigten Raumeinheiten dauerhaft aus dem System entfernt.</p>
