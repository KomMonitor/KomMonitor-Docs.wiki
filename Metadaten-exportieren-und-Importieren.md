
<p align="justify"> Das Adminportal von KomMonitor verfügt über eine Funktion, mit der eingespielte Metadaten exportiert werden können. Diese können somit im Format Json abgespeichert werden und für zukünftige Implementierungen genutzt werden. Der Export kann über folgenden Button abgerufen werden: ![MetadatenExportButton](https://user-images.githubusercontent.com/57705514/98665771-63930c00-234c-11eb-8ff8-fbb6d8d9940b.png). Eine Vorlage zur Struktur der Json kann im Portal heruntergeladen werden oder hier eingesehen werden:</p>

```JSON{
 "metadata": {
  "note": "an optional note",
  "literature": "optional text about literature",
  "updateInterval": "YEARLY|HALF_YEARLY|QUARTERLY|MONTHLY|ARBITRARY",
  "sridEPSG": 4326,
  "datasource": "text about data source",
  "contact": "text about contact details",
  "lastUpdate": "YYYY-MM-DD",
  "description": "description about spatial unit dataset",
  "databasis": "text about data basis"
 },
 "nextLowerHierarchyLevel": "Name of lower hierarchy level",
 "spatialUnitLevel": "Name of spatial unit dataset",
 "nextUpperHierarchyLevel": "Name of upper hierarchy level"
}
```

<p align="justify">Liegt zu einer Georessource, einem Indikator oder Raumeinheit ein GeoJson mit der für KomMonitor benötigten Struktur vor, so kann mithilfe des Buttons: ![MetadatenImportButton](https://user-images.githubusercontent.com/57705514/98665773-642ba280-234c-11eb-9faf-4ac066dbd1e0.png)
 die gesamten Metadaten einer Georessource per Klick importiert werden. Sämtliche Felder der Metadaten werden somit aus dem GeoJson ausgelesen und automatisch im Portal ausgefüllt.</p>
