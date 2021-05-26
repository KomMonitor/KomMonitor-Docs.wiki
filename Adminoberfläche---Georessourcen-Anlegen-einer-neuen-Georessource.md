
<p align="justify">Neue Georessourcen können mithilfe des Buttons ![Buttonerstellen](https://user-images.githubusercontent.com/57705514/98667429-abb32e00-234e-11eb-849c-9f002fb8f19a.png) im System angelegt werden. Ein Klick auf diesen Button führt den Nutzer zu einer Oberfläche, in der zunächst die Metadaten der Indikatoren angegeben werden müssen. Sind alle Metadaten eingetragen, so kann im nächsten Fenster die Themenhierarchie der Georessource bestimmt werden. Georessourcen sind, wie Indikatoren in KomMonitor in einem hierarchischen Themenbaum untergleidert. Bei der Themenauswahl muss mindestens das Hauptthema gewählt werden. Vorhandene Unterthemen erscheinen nach Auswahl eines Hauptthemas. Insgesamt sind bis zu vier Themen-Ebenen erlaubt. Das Aufklappen der darunterliegenden Box ermöglicht die Verwaltung des Themenkatalogs, sodass gegebenenfalls neue Themen oder Unterthemen angelegt werden können. Sind alle Metadaten eingetragen und Themen ausgewählt, so kann nun das Mapping angelegt werden. Die folgende Übersicht bietet eine Erläuterung aller Felder zum Mapping einer Georessource. Die mit einem Sternchen (*) markierten Felder sind Pflichtangaben, die zur erfolgreichen Einspielung einer Georessource in das System zwingend notwendig sind.
</p>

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
  - Alle Quellformate benötigen Angaben zum CRS (coordinate reference system). Dieses Koordinatenreferenzsystem wird meist mithilfe von EPSG Codes angegeben
    - Bsp.: EPSG: 4326
- Datenquelltyp:*
  - Hier kann in einer Dropdown-Liste ausgewählt werden, aus welcher Datenquelle die Raumeinheit importiert werden soll.
    - File:
      - Auszuwählen, wenn die Raumeinheit in einer lokalen Datei vorliegt. Die Daten kann im darunterliegenden Fenster ausgewählt werden
    - http:
      - Auszuwählen, wenn die Raumeinheit im Web vorliegt. Die URL muss in das darunterliegende Fenster kopiert werden.
    - INLINE:
      - Hier kann der vollständige Code als INLINE eingefügt werden
- Gültigkeitszeitraum: gültig seit*:
  - Gibt einen Gültigkeitszeitraum für die Georessource an. Es ist möglich, dass bestimmte Georessourcen nur für einen bestimmten Zeitraum gültig sind. Dies ist der Fall, wenn beispielsweise Schulstandorte schließen oder neue Schulen eröffnet werden und ein entsprechend aktualisierter Datensatz vorliegt. Der Eintrag ist immer erforderlich, selbst wenn die räumlichen Features über ein Lebenszeitraum-Attribut verfügen. Bitte beachten Sie die Datumsdefinition bei der Auswahl der Georessourcen in KomMonitor. Liegt das dort gewählte Datum nicht im Gültigkeitszeitraum der Ressource, wird diese nicht angezeigt.
- Gültigkeitszeitraum: gültig bis:
 -Gibt einen Gültigkeitszeitraum für die Georessource an. Im Gegensatz zum Feld „gültig seit“ ist dies keine Pflichtangabe. Wird keine Angabe gesetzt, so handelt es sich um das aktuell gültige Feature.
- ID Attributname*:
  - Name des Attributs, welches eine eindeutige Bezeichnung der Georessource enthält. Es empfiehlt sich hier eine numerische ID anstelle von textbasierten Klarnamen der Raumeinheiten zu verwenden, da bei letzterem oft unterschiedliche Schreibweisen oder Probleme mit Umlauten zu einer fehlerhaften Aktualisierung führen.
- NAME Attributname*:
  - Name des Attributs, welches den eindeutigen Namen der Georessource enthält. Hiermit kann beispielsweise ein Feld mit den Namen von Schulen gewählt werden.
- Lebenszeit-Beginn Attributname:
  - Eintrag nur, falls die räumlichen Features über ein Attribut für den Lebenszeitraum (Beginn) verfügen.
- Lebenszeit-Ende Attributname:
  - Eintrag nur, falls die räumlichen Features über ein Attribut für den Lebenszeitraum (Ende) verfügen.

<p align="justify">Die angegebenen Informationen zum Mapping einer Georessource können zudem sowohl exportiert als auch impoertiert werden. Näheres dazu finden sie unter: [Mapping Export & Import](../wiki/Mapping-Export-&-Import).
</p>