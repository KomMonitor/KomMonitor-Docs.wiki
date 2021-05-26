<p align="justify">Neue Indikatoren können mithilfe des Buttons !<img src="https://user-images.githubusercontent.com/57705514/98667429-abb32e00-234e-11eb-849c-9f002fb8f19a.png"> im System angelegt werden. Ein Klick auf diesen Button führt den Nutzer zu einer Oberfläche, in der zunächst die Metadaten der Indikatoren angegeben werden müssen. Ist ein ähnlicher Indikator bereits vorhanden, kann man sich mit dem Ex- und Import der Metadaten die Arbeit erleichtern.

<p align="justify">Sind alle Metadaten eingetragen, so kann im nächsten Fenster die Themenhierarchie des Indikators bestimmt werden. Dabei muss mindestens das Hauptthema gewählt werden. Vorhandene Unterthemen erscheinen nach Auswahl eines Hauptthemas. Insgesamt sind bis zu vier Themen-Ebenen erlaubt. Das Aufklappen der darunterliegenden Box ermöglicht die Verwaltung des Themenkatalogs, sodass gegebenenfalls neue Themen oder Unterthemen angelegt werden können.

<p align="justify">Ist der Indikator dem richtigen Thema zugeordnet, können im nächsten Schritt Referenzen zu Indikatoren oder Georessourcen festgelegt werden. Dieser Schritt ist optional, falls keine Referenzen bestehen. Hier werden Angaben über assoziierte Indikatoren und Georessourcen getätigt. Die Auswahl der zu verknüpfende Indikatoren oder Georessourcen kann durch eine Suchfunktion oder der Auswahl in einer List-box erfolgen. Die Verknüpfungen eignen sich dazu, im System Querverbindungen zwischen Indikatoren und Georessourcen darzustellen. Diese Querverbindungen können in der Portaloberfläche bei der Indikatorenauswahl unter ‚Verknüpfte Georessourcen‘ eingesehen werden. So wird dem Nutzer so die Möglichkeit zu geben, einen Themenkomplex, der durch mehrere Datensätze abgebildet wird, besser zu verstehen. Die untenstehende Abbildung "Indikatorenreferenzen" zeigt das Fenster zur Auswahl eines Referenzindikators.

![908px-Indikatorenreferenzen](https://user-images.githubusercontent.com/57705514/98680212-62200e80-2361-11eb-966f-cefbaef71018.png)

<p align="justify">Im nächsten Schritt zur erfolgreichen Einspielung eines Indikators werden Klassifizierungsoptionen festgelegt. Hier können Angaben über die Standard-Klassifizierung des Indikators sowie zu Darstellungsoptionen gemacht werden. Dabei kann die Farbpalette ausgewählt werden. Aktuell stehen die Farbskalen des Colorbrewers (Link) zur Verfügung. Es empfiehlt sich, spezifischen Themenfeldern feste Farbskalen zuzuweisen.

<p align="justify">Sind alle Metadaten eingetragen, Themen ausgewählt, Referenzen verknüpft und Klassifizierungsoptionen festgelegt, so kann nun schließlich das Mapping angelegt werden. Die folgende Übersicht bietet eine Erläuterung aller Felder zum Mapping eines Indikators. Damit sind alle Einstellungsparameter gemeint, die zum Importieren der Daten erforderlich sind. Die mit einem Sternchen (*) markierten Felder sind Pflichtangaben, die zur erfolgreichen Einspielung eines Indikators in das System zwingend notwendig sind.

- Geodaten-Quellformat*:
  - Mithilfe des Dropdown-Menüs können unterschiedliche Quellformate ausgewählt werden, aus denen das System die Attribute zur Einspielung des Indikators ausliest. Folgende Formate werden unterstützt:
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
  - Hier kann in einer Dropdown-Liste ausgewählt werden, aus welcher Datenquelle der Indikator importiert werden soll.
    - File:
      - Auszuwählen, wenn der Indikator in einer lokalen Datei vorliegt. Die Daten kann im darunterliegenden Fenster ausgewählt werden
    - http:
      - Auszuwählen, wenn der Indikator im Web vorliegt. Die URL muss in das darunterliegende Fenster kopiert werden.
    - INLINE:
      - Hier kann der vollständige Code als INLINE eingefügt werden
- Ziel-Raumebene*
  - Auswahl der Raumebene, auf der der Indikator vorliegt.
- ID Attributname der Raumeinheiten-Features*:
  - Name des Attributs, welches den eindeutigen Namen der Raumebene enthält. Hiermit kann beispielsweise ein Feld mit den Namen von Stadtteilen gewählt werden. Dieser muss identisch sein mit den Feature-IDs der selektierten Raumebene. Es ist folglich wichtig, dass für jede jeweilige Raumeinheit nur eine ID-Kennzeichnung genutzt wird. Es empfiehlt sich hier eine numerische ID anstelle von textbasierten Klarnamen der Raumeinheiten zu verwenden, da bei letzterem oft unterschiedliche Schreibweisen oder Probleme mit Umlauten zu einer fehlerhaften Aktualisierung führen.
- Attributname der Indikatorwerte*:
  - Name des Attributs oder der Spalte, in dem die Indikatorenwerte liegen.
- Zeitstempel (direkte Angabe) *:
  - Angabe, zu welchem Zeitpunkt der Indikator vorliegt. Das Datum muss im Format YYYY-MM-DD eingetragen werden oder über den Kalender-Picker ausgewählt werden
- Attributname des Zeitstempels:
  - Alternativ kann der Zeitstempel auch aus einem Attribut entnommen werden, falls dies im Datensatz vorliegt. Dazu muss der entsprechende Name in das Feld eingetragen werden, sodass KomMonitor die Zeitstempel automatisch ausliest.
- Fehlende/NULL Werte beibehalten (als NoData)
  - Angabe, ob leere Attributwerte (NULL-Werte) übernommen werden. Diese werden wie NoData-Werte behandelt. Bei deaktivierter Option wird bei einem solchen Fall ein Fehler geworfen.

<p align="justify"> Die angegebenen Informationen zum Mapping eines Indikators können zudem sowohl exportiert als auch impoertiert werden. Näheres dazu finden sie unter:<a href="https://github.com/KomMonitor/KomMonitor-Docs/wiki/Mapping-Export-&-Import"> Mapping Export & Import</a>