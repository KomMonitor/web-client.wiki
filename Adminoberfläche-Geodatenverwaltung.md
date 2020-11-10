Die Funktion zur Geodatenverwaltung unterteilt sich in drei Unterfunktionen. Es können Raumeinheiten, Indikatoren und Georessourcen verwaltet werden.

## Verwaltung der Raumeinheiten
Die Geodatenverwaltung der Raumeinheiten stellt eine Übersicht der im Portal hinterlegten Raumeinheiten dar und bietet Möglichkeiten, diese zu editieren sowie neue Raumeinheiten anzulegen oder Bestehende zu löschen. Die untenstehende Abbildung zeigt die Portaloberfläche zur Verwaltung von Raumeinheiten.
![Portaloberfläche_Raumeinheiten](https://user-images.githubusercontent.com/57705514/98664205-5a08a480-234a-11eb-9382-ca7353486dc7.png)

## Raumeinheiten Metadaten
Die in KomMonitor verwendeten Raumeinheiten verfügen zur genauen Zuordnung wie die Indikatoren auch über Metadaten. Die folgende Übersicht bietet eine Erläuterung aller Felder zu den Metadaten einer Raumeinheit. Die mit einem Sternchen (*) markierten Felder sind Pflichtangaben, die zur erfolgreichen Einspielung einer Raumeinheit in das System zwingend notwendig sind.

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

## Raumeinheiten: Metadaten exportieren und importieren
Das Adminportal von KomMonitor verfügt über eine Funktion, mit der eingespielte Metadaten exportiert werden können. Diese können somit im Format GeoJson abgespeichert werden und für zukünftige Implementierungen genutzt werden. Der Export kann über folgenden Button abgerufen werden: ![MetadatenExportButton](https://user-images.githubusercontent.com/57705514/98665771-63930c00-234c-11eb-8ff8-fbb6d8d9940b.png). Eine Vorlage zur Struktur der GeoJson kann im Portal heruntergeladen werden oder hier eingesehen werden:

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

Liegt zu einer Raumeinheit ein GeoJson mit der für KomMonitor benötigten Struktur vor, so kann mithilfe des Buttons:![MetadatenImportButton](https://user-images.githubusercontent.com/57705514/98665773-642ba280-234c-11eb-9faf-4ac066dbd1e0.png)
 die gesamten Metadaten einer Raumeinheit per Klick importiert werden. Sämtliche Felder der Metadaten werden somit aus dem GeoJson ausgelesen und automatisch im Portal ausgefüllt. 



