Daten, die in KomMonitor nicht in Form von Indikatoren dargestellt werden, sind in KomMonitor als Georessourcen zusammengefasst. Hierzu zählen Punktdaten wie Schulstandorte oder ÖPNV-Haltestellen, Liniendaten wie beispielsweise Radwege oder Buslinien sowie Flächendaten wie zum Beispiel Naturschutzgebiete oder Flächennutzungspläne. Die Geodatenverwaltung der Georessourcen stellt eine Übersicht der im Portal hinterlegten Georessourcen dar und bietet Möglichkeiten, diese zu editieren sowie neue Georessourcen anzulegen oder Bestehende zu löschen. Bestehende Georessourcen können zudem fortgeführt werden, falls für einen Indikator neue Werte vorliegen. 

## Georessourcen: Metadaten
Georessourcen verfügen zwecks transparenter Dokumentation sowie zur einwandfreien technischen Zuordnung sowie zur späteren automatischen Prozessierung über ebenfalls über Metadaten. Die folgende Übersicht bietet eine Erläuterung aller Felder zu den Metadaten einer Georessource. Die mit einem Sternchen (*) markierten Felder sind Pflichtangaben, die zur erfolgreichen Einspielung einer Georessource in das System zwingend notwendig sind.

- Name der Georessource*:
	- Eindeutiger Name der Raumeinheit
- Typ*:
	- Typ der Georessource. Es kann zwischen folgenden Typen unterschieden werden
		- Punktdaten. Diese benötigen weitere Angaben zu:
			- Farbe des Punktmarkers*
			- Symbol*
			- Farbe des Punktsymbols*
		- Liniendaten. Diese benötigen weitere Angaben zu:
			- Linienfarbe*
			- Linienbreite*
			- Linienmuster*
		- Flächendaten/ Polygone
			- Objektfarbe
- Beschreibung*:
	- Detaillierte Beschreibung der Georessource
- Datenbasis:
	- Optionale Beschreibung etwaiger grundlegender Daten, die zur Erzeugung des Datensatzes beitragen.
- Datenquelle*:
	- Beschreibung der Quelle der Georessource.
- Datenhalter und Kontakt*:
	- Beschreibung des Datenhalters und etwaiger Kontaktinformationen
- Aktualisierungszyklus*:
	- Bestimmt das zeitliche Intervall, in der die Georessource fortgeführt wird. Wird mithilfe einer Dropdown-Liste ausgewählt. Es kann zwischen jährlich, halbjährlich, vierteljährlich, monatlich, wöchentlich, täglich sowie unregelmäßig gewählt werden. 
- Datum der letzten Aktualisierung*:
	- Angabe zur letzten Aktualisierung des Datensatzes
- Literatur
	- Optionale Angaben zu Literatur
- Bemerkung
	- Optionale Bemerkung

## Geodaten: Metadaten Exportieren & Importieren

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

Liegt zu einer Georessource ein GeoJson mit der für KomMonitor benötigten Struktur vor, so kann mithilfe des Buttons:![MetadatenImportButton](https://user-images.githubusercontent.com/57705514/98665773-642ba280-234c-11eb-9faf-4ac066dbd1e0.png)
 die gesamten Metadaten einer Georessource per Klick importiert werden. Sämtliche Felder der Metadaten werden somit aus dem GeoJson ausgelesen und automatisch im Portal ausgefüllt. 
