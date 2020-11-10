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


## Anlegen einer neuen Raumeinheit
Neue Raumeinheiten können mithilfe des Buttons ![Buttonerstellen](https://user-images.githubusercontent.com/57705514/98667429-abb32e00-234e-11eb-849c-9f002fb8f19a.png) im System angelegt werden. Ein Klick auf diesen Button führt den Nutzer zu einer Oberfläche, in der zunächst die Metadaten der Raumeinheit angegeben werden müssen. Mehr Informationen zu de Metadaten von Raumeinheiten finden Sie unter Raumeinheiten: Metadaten. Sind alle Metadaten eingetragen kann nun das Mapping angelegt werden. Dort müssen Angaben über den räumlichen Datensatz, aus dem die Features importiert werden, gemacht werden. Die folgende Übersicht bietet eine Erläuterung aller Felder zum Mapping einer Raumeinheit. Die mit einem Sternchen (*) markierten Felder sind Pflichtangaben, die zur erfolgreichen Einspielung einer Raumeinheit in das System zwingend notwendig sind.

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
			-Auszuwählen, wenn die Raumeinheit in einer lokalen Datei vorliegt. Die Daten kann im darunterliegenden Fenster ausgewählt werden
		- http:
			- Auszuwählen, wenn die Raumeinheit im Web vorliegt. Die URL muss in das darunterliegende Fenster kopiert werden. 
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


## Mapping Import & Export
Mithilfe des Buttons ![Button_Mappingexport](https://user-images.githubusercontent.com/57705514/98669642-ebc7e000-2351-11eb-9000-7fa75ab223db.png) können die Angaben über den räumlichen Datensatz in einem GeoJson exportiert und für zukünftige Implementierungen genutzt werden. 
Liegt zu einer Raumeinheit ein GeoJson mit der für KomMonitor benötigten Struktur vor, so kann mithilfe des Buttons: ![Button_Mappingimport](https://user-images.githubusercontent.com/57705514/98669647-ecf90d00-2351-11eb-8e67-d5694a06a598.png) die gesamten Mapping-Informationen einer Raumeinheit per Klick importiert werden. Sämtliche Felder der zu den Angaben des räumlichen Datensatzes werden somit aus dem GeoJson ausgelesen und automatisch im Portal ausgefüllt. 

## Raumeinheiten: Features Fortführen
Raumeinheiten können über einen bestimmten Gültigkeitszeitraum verfügen. Verändert sich eine Raumeinheit beziehungsweise muss diese ergänzt werden, so kann dies mithilfe der Funktion ‚Features fortführen‘ (![Feature_fortführen](https://user-images.githubusercontent.com/57705514/98670079-714b9000-2352-11eb-84e9-052b5f3242cf.png)) in KomMonitor übertragen werden. Der Nutzer erhält in dieser Funktion zunächst eine Übersicht der Features der ausgewählten Raumeinheit. Im nächsten Schritt erfolgt das Mapping, bei dem Angaben über den aktualisierten räumlichen Datensatz, aus dem die Features importiert werden, gemacht werden. Eine Übersicht der dort benötigten Schritte und Angaben kann in #Anlegen einer neuen Raumeinheit eingesehen werden. Die Gültigkeitszeiträume, die in diesem Schritt angelegt werden, bestimmen ab wann die neue aktualisierte Version der Raumeinheit in KomMonitor angezeigt wird. 

## Löschen einer Raumeinheit

Soll eine Raumeinheit gelöscht werden, so muss diese zunächst durch einen Klick auf das Selektionsfenster ausgewählt werden. Anschließend kann diese per Klick auf den Button 
![Löschen](https://user-images.githubusercontent.com/57705514/98670184-9d671100-2352-11eb-9e6a-a37276c1807c.png) gelöscht werden. Die Auswahl muss anschließend durch einen weiteren Klick bestätigt werden, sodass die Raumeinheit unwiderruflich gelöscht wird. Dabei werden auch sämtliche Indikatoren-Datensätze der angezeigten Raumeinheiten dauerhaft aus dem System entfernt.

