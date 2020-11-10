Die Geodatenverwaltung der Indikatoren stellt eine Übersicht der im Portal hinterlegten Indikatoren dar und bietet Möglichkeiten, diese zu editieren sowie neue Indikatoren anzulegen oder Bestehende zu löschen.

## Indikatoren Metadaten
Sowohl zur transparenten Dokumentation als auch zur einwandfreien technischen Zuordnung sowie zur späteren automatischen Prozessierung benötigen Indikatoren in KomMonitor einige Information über ihre Quellen, Maßeinheiten, räumlichen Zuordnung und vielen weiteren Metadaten. Die folgende Übersicht bietet eine Erläuterung aller Felder zu den Metadaten eines Indikators. Die mit einem Sternchen (*) markierten Felder sind Pflichtangaben, die zur erfolgreichen Einspielung eines Indikators in das System zwingend notwendig sind. 

- Indikatorname*:
	- Name des Indikators, wie er in der Auswahl von Indikatoren in KomMonitor angezeigt wird. Das Tupel aus 'Indikatorname', 'Indikatoren-Typ' und optionaler 'Merkmalsausprägung' muss eindeutig sein.
- Kürzel/Kennzeichen:
	- Optionales Kürzel des Indikators, falls vorhanden.
- Indikatoren-Typ*:
	- Typ des Indikators. Folgende Typen stehen dabei zur Auswahl:
		- Status Indikator (absolut): Indikator liegt in absoluten Werten für einen bestimmten Zeitpunkt vor
		- Status Indikator (relativ): Indikator liegt in relativen Werten einen bestimmten Zeitpunkt vor
		- Dynamik Indikator (absolut): Indikator liegt in absoluten Werten für ein Zeitintervall vor (Bsp: Veränderung X im Vergleich zum Zeitpunkt vor 5 Jahren)
		- Dynamik Indikator (relativ): Indikator liegt in relativen Werten für ein Zeitintervall vor (Bsp: Prozentuale Veränderung X im Vergleich zum Zeitpunkt vor 5 Jahren in Prozent)
			- Wichtige Anmerkung: Hierbei ist es irrelevant, ob die Maßeinheit des Indikators in Prozent vorliegt. Wenn ein Indikator zum Zeitpunkt 1 bei 20% liegt und zum Zeitpunkt2 bei 40%, so erhält man eine absolute Zunahme von 20% aber eine relative Zunahme von 100%!
		- Status Indikator (standardized): Standardisierte Version eines absoluten Status Indikators
		- Dynamik Indikator (standardized): Standardisierte Version eines absoluten Status Indikators
- Merkmalsausprägung:
	- Angabe, wenn mehrere Indikatoren mit gleichen Namen, aber unterschiedlichen Merkmals angelegt werden sollen (bspw. Einwohnerzahl männlich, Einwohnerzahl weiblich, Einwohnerzahl diverse)
- Einheit*:
	- Einhält Informationen zur Maßeinheit, in der der Indikator vorliegt. Diese kann in einem Dropdown-Menü ausgewählt werden. Enthält die Auswahlliste nicht das gewünschte Element, so kann '-- Freitext --' ausgewählt werden, um einen Freitext einzugeben
- Methodik:
	- Gibt Hinweise über die Berechnungsvorschrift des Indikators
- Interpretation*:
	- Gibt Hinweise, um die Verständlichkeit der Werteverteilung des Indikators zu erhöhen.
		- Beispiel: Positive Werte deuten darauf hin, dass…; Hohe Werte stehen für eine…
- Tags:
	- KomMonitor verfügt in der Indikatorenauswahl über einen Stichwortfilter. Tags sind mit diesem Stichwortfilter verknüpft und können dazu genutzt werden, um die Suche nach einem bestimmten Indikator zu erleichtern. Die Eingabe erfolgt als Freitext wobei ein Komma als Trennzeichen fungiert
- Leitindikator*:
	- Angabe, ob der Indikator ein Leitindikator ist. Leitindikatoren aggregieren in der Regel Subindikatoren zu einer höherwertigen Aussage und werden in KomMonitor gesondert dargestellt.
- Fortführungstyp*:
	- Auswahl, wie der Indikator in KomMonitor fortgeführt wird.
		- 'manuell' bedeutet, dass die Zeitreihenfortführung manuell durch den Anwender durchgeführt werden muss.
		- 'automatisierte Berechnung durch KomMonitor' bedeutet, dass die Zeitreihenfortführung mittels eines Skript-Mechanismus semi-automatisiert von KomMonitor durchgeführt werden kann.
- Beschreibung*:
	- Die Beschreibung des Indikators taucht im Kartenbild über der Legende auf und enthält eine detailliertere Beschreibung des Indikators.
- Datenbasis:
	- Optionale Beschreibung etwaiger grundlegender Daten, die zur Erzeugung des Datensatzes beitragen.
- Datenquelle*:
	- Beschreibung der Quelle des Indikators.
- Datenhalter und Kontakt*:
	- Beschreibung des Datenhalters und etwaiger Kontaktinformationen
- Aktualisierungszyklus*:
	- Bestimmt das zeitliche Intervall, in der der Indikator fortgeführt wird. Wird mithilfe einer Dropdown-Liste ausgewählt. Es kann zwischen jährlich, halbjährlich, vierteljährlich, monatlich, wöchentlich, täglich sowie unregelmäßig gewählt werden. 
- Datum der letzten Aktualisierung*:
	- Angabe zur letzten Aktualisierung des Datensatzes
- Literatur
	- Optionale Angaben zu Literatur
- Bemerkung
	- Optionale Bemerkung

## Indikatoren: Metadaten exportieren & importieren
Das Adminportal von KomMonitor verfügt über eine Funktion, mit der eingespielte Metadaten exportiert werden können. Diese können somit im Format GeoJson abgespeichert werden und für zukünftige Implementierungen genutzt werden. Der Export kann über folgenden Button abgerufen werden: ![MetadatenExportButton](https://user-images.githubusercontent.com/57705514/98665771-63930c00-234c-11eb-8ff8-fbb6d8d9940b.png) . Eine Vorlage zur Struktur der GeoJson kann im Portal heruntergeladen werden oder hier eingesehen werden:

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
Die Metadaten eines Indikators können durch einen Klick auf ![MetadatenImportButton](https://user-images.githubusercontent.com/57705514/98665773-642ba280-234c-11eb-9faf-4ac066dbd1e0.png) neben der jeweiligen Raumeinheit editiert werden. Dort können sämtliche oben dargestellte Metadaten verändert oder ergänzt werden. Auch hier besteht die Möglichkeit, Metadaten zu exportieren respektive zu importieren. 

## Anlegen eines neuen Indikators
Neue Indikatoren können mithilfe des Buttons Buttonerstellen.pngim System angelegt werden. Ein Klick auf diesen Button führt den Nutzer zu einer Oberfläche, in der zunächst die Metadaten der Indikatoren angegeben werden müssen. Sind alle Metadaten eingetragen, so kann im nächsten Fenster die Themenhierarchie des Indikators bestimmt werden. Dabei muss mindestens das Hauptthema gewählt werden. Vorhandene Unterthemen erscheinen nach Auswahl eines Hauptthemas. Insgesamt sind bis zu vier Themen-Ebenen erlaubt. Das Aufklappen der darunterliegenden Box ermöglicht die Verwaltung des Themenkatalogs, sodass gegebenenfalls neue Themen oder Unterthemen angelegt werden können. Ist der Indikator dem richtigen Thema zugeordnet, können im nächsten Schritt Referenzen zu Indikatoren oder Georessourcen festgelegt werden. Dieser Schritt ist optional, falls keine Referenzen bestehen. Hier werden Angaben über assoziierte Indikatoren und Georessourcen getätigt. Die Auswahl der zu verknüpfende Indikatoren oder Georessourcen kann durch eine Suchfunktion oder der Auswahl in einer List-box erfolgen. Die Verknüpfungen eignen sich dazu, im System Querverbindungen zwischen Indikatoren und Georessourcen darzustellen. Diese Querverbindungen können in der Portaloberfläche bei der Indikatorenauswahl unter ‚Verknüpfte Georessourcen‘ eingesehen werden. So wird dem Nutzer so die Möglichkeit zu geben, einen Themenkomplex, der durch mehrere Datensätze abgebildet wird, besser zu verstehen. Die untenstehende Abbildung "Indikatorenreferenzen" zeigt das Fenster zur Auswahl eines Referenzindikators. 

![908px-Indikatorenreferenzen](https://user-images.githubusercontent.com/57705514/98680212-62200e80-2361-11eb-966f-cefbaef71018.png)

Im nächsten Schritt zur erfolgreichen Einspielung eines Indikators werden Klassifizierungsoptionen festgelegt. Hier können Angaben über die Standard-Klassifizierung des Indikators sowie zu Darstellungsoptionen gemacht werden. Dabei kann die Farbpalette ausgewählt werden. Aktuell stehen die Farbskalen des Colorbrewers (Link) zur Verfügung. Es empfiehlt sich, spezifischen Themenfeldern feste Farbskalen zuzuweisen. Sind alle Metadaten eingetragen, Themen ausgewählt, Referenzen verknüpft und Klassifizierungsoptionen festgelegt, so kann nun schließlich das Mapping angelegt werden. Die folgende Übersicht bietet eine Erläuterung aller Felder zum Mapping eines Indikators. Die mit einem Sternchen (*) markierten Felder sind Pflichtangaben, die zur erfolgreichen Einspielung eines Indikators in das System zwingend notwendig sind. 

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
	- Name des Attributs, welches den eindeutigen Namen der Raumeinheit enthält. Hiermit kann beispielsweise ein Feld mit den Namen von Stadtteilen gewählt werden. Dieser muss identisch sein mit den Feature-IDs der selektierten Raumebene. Es ist folglich wichtig, dass für jede jeweilige Raumeinheit nur eine ID-Kennzeichnung genutzt wird. Es empfiehlt sich hier eine numerische ID anstelle von textbasierten Klarnamen der Raumeinheiten zu verwenden, da bei letzterem oft unterschiedliche Schreibweisen oder Probleme mit Umlauten zu einer fehlerhaften Aktualisierung führen.
- Attributname der Indikatorwerte*:
	- Name des Attributs oder der Spalte, in dem die Indikatorenwerte liegen.
- Zeitstempel (direkte Angabe) *:
	- Angabe, zu welchem Zeitpunkt der Indikator vorliegt. Das Datum muss im Format YYYY-MM-DD eingetragen werden.
- Attributname des Zeitstempels:
	- Alternativ kann der Zeitstempel auch aus einem Attribut entnommen werden, falls dies im Datensatz vorliegt. Dazu muss der entsprechende Name in das Feld eingetragen werden, sodass KomMonitor die Zeitstempel automatisch ausliest.
- Fehlende/NULL Werte beibehalten (als No
	- Angabe, ob leere Attributwerte (NULL-Werte) übernommen werden. Diese werden wie NoData-Werte behandelt. Bei deaktivierter Option wird bei einem solchen Fall ein Fehler geworfen.

## Mapping Export & Import
Mithilfe des Buttons ![Button_Mappingexport](https://user-images.githubusercontent.com/57705514/98669642-ebc7e000-2351-11eb-9000-7fa75ab223db.png) können die Angaben über den Indikator in einem GeoJson exportiert und für zukünftige Implementierungen genutzt werden. 
Liegt zu einem Indikator ein GeoJson mit der für KomMonitor benötigten Struktur vor, so kann mithilfe des Buttons: ![Button_Mappingimport](https://user-images.githubusercontent.com/57705514/98669647-ecf90d00-2351-11eb-8e67-d5694a06a598.png) die gesamten Mapping-Informationen eines Indikators per Klick importiert werden. Sämtliche Felder der zu den Angaben des Indikators werden somit aus dem GeoJson ausgelesen und automatisch im Portal ausgefüllt. 

## Indikatoren: Features fortführen
Indikatoren können in KomMonitor sowohl skriptbasiert automatisch als auch manuell fortgeführt werden. Die manuelle Fortführung kann mithilfe der Funktion ‚Features fortführen‘ (![Feature_fortführen](https://user-images.githubusercontent.com/57705514/98670079-714b9000-2352-11eb-84e9-052b5f3242cf.png)) angesteuert werden. Der Nutzer erhält in dieser Funktion zunächst eine Übersicht der Features des ausgewählten Indikators. Hier besteht zudem die Möglichkeit, die Features des Indikators für eine bestimmte Raumeinheit zu löschen. Im nächsten Schritt erfolgt das Mapping, bei dem Angaben über den aktualisierten Indikator, aus dem die Features importiert werden, gemacht werden. Eine Übersicht der dort benötigten Schritte und Angaben kann in #Anlegen eines neuen Indikators eingesehen werden. 

## Löschen eines Indikators
Indikatoren können durch einen Klick auf den Button ![Löschen](https://user-images.githubusercontent.com/57705514/98670184-9d671100-2352-11eb-9e6a-a37276c1807c.png) gelöscht werden. Anschließend öffnet sich ein Fenster, in dem der zu löschende Indikator entweder durch Auswahl in der Listbox oder durch Eingabe in den Stichwortfilter ausgewählt werden kann. Zudem kann der Nutzer die Auswahl treffen, ob der gesamte Indikator oder nur einzelne Zeitschnitte oder einzelne Raumeinheiten des Indikators gelöscht werden sollen. Einzelne Zeitschnitte oder einzelne Raumeinheiten können per Klick selektiet werden. Wird der gesamte Indikator gelöscht, so werden auch sämtliche Indikatoren-Referenzen und Georessourcen-Referenzen auf den betroffene Indikator dauerhaft aus dem System entfernt. Etwaige Skripte, in denen der betroffene Indikator als Berechnungsgrundlage verwendet werden, werden ebenfalls ungültig und daher aus dem System gelöscht. Aus diesem Grund sind die etwaigen betroffenen Georessourcen-Referenzen, Indikatoren-Referenzen sowie Skripte zusätzlich in diesem Menü aufgeführt. 





