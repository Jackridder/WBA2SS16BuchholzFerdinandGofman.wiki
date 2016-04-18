#Aufgaben für die nächsten Termine
Auf dieser Seite sind die Ergebnisse, der einzelnen Aufgaben die für den nächsten G#-Termin benötigt werden.

## Aufgaben für G1:

1. Erklären Sie die fünf wesentlichen Elemente des frühen Web, die immer noch die Kernelemente des modernen Web sind!
 * URL (Uniform Resource Locator), identifiziert eine bestimmte Quelle im WWW
 * HTTP (Hyper Text Transfer Protocol), beschreibt wie Requests und Responses arbeiten
 * HTML (Hyper Text Markup Language, um Dokumente zu erstellen und zu veröffentlichen
 * Browser, um die HTTP Requests zu senden und Responses zu erhalten und HTML Dokumente anzuzeigen
 * Web-Server, der auf die Requests eines Browsers mit einem Response antworten kann
2. Beschreiben Sie Vor- und Nachteile von Browser-basierten Anwendungen im Vergleich zu installierten Anwendungen!
 * Vorteile: Erreichbar von allen Internet-fähigen Geräten, Plattformübergreifend, Roll-out von Updates, geringerer
   Sicherheitsaufwand (alle Daten an einem Ort)
 * Nachteile: Aktive Internetverbindung benötigt, private Daten in der Cloud, anderer Browser - andere Optik/Funktion, 
  Plug-In-Sperre (iOS - Adobe Flash)
3. Was versteht man unter dem Begriff Request for Comments (RFC)?
 * RFC steht für Request For Comments und gemeint ist damit eine Sammlung von Internet und WWW Protokollen, Konzepten und Standards. Zum Beispiel das Hyper Text Transfer Protocol (HTTP), dass zum Datenaustausch zwischen z.B. Server und Clients dient. Bis heute werden dort neue Standards veröffentlicht. 
4. Was versteht man unter dem Client/Server Paradigma der Interaktion? Wie ist es vom peer-to-peer Paradigma abzugrenzen?
 * Bei dem Client/Server Paradigma gibt es fest verteilte Rollen zwischen Server und Client. Der Server besitzt bestimmte Dateien bzw. Dokumente und ist in ständiger Bereitschaft diese Daten an berechtigte Clients zu liefern. Der Server kann verschiedene Rollen einnehmen und gibt dann nur spezifische Daten raus. Beispielsweise verteilt ein Webserver nur Daten, die relevant für Webseiten sind (HTML, JavaScript, CSS, etc.) und ein Datenbankserver verwaltet Daten und liefert diese auf Anfrage für andere Server. Ein Server zeichnet sich außerdem dadurch aus, dass er immer möglichst 24/7 erreichbar ist.
Ein Client baut immer eine Verbindung zum Server auf nach dem Requests / Response Prinzip bei dem der Client zuerst ein Dokument anfordert und bei gültiger Berechtigung diese Daten mit einer Antwort vom Server erhält.
 * Im Kontrast dazu gibt es beim Peer-to-Peer Paradigma keine feste Rollenverteilung. Ein Peer-to-Peer Netzwerk besteht immer aus mindestens 2 Clients die immer gleichberechtigt sind. Diese können also immer Runter oder Hochladen und müssen auch nicht immer aktiv sein sondern können beliebig an/aus oder online/offline sein.

5. Beschreiben Sie Aufbau und Rolle des Uniform Ressource Locator!
 * URL besteht aus: „subdomain.www.testdomain.com“ es können unbegrenzt viele Subdomains existieren
 * „subdomain" = Fourth-Level-Domain
 * „www" = Third-Level-Domain
 * „testdomain" = Second-Level-Domain
 * „com" = Top-Level-Domain
 * Top-Level-Domain -> Fourth-Level-Domain
 * allgemein -> spezifisch
6. Was versteht man unter dem Begriff Ressource?
 * Ressourcen sind unter anderem Dateien und Netzwerkdienste, die bereitgestellt werden z.B. über Server. Des Weiteren sind Ressourcen auch Informationsquellen.
7. Was versteht man unter URL, URN, URI?
 * URL:  s. Antwort 5
 * URN: Uniform Ressource Name - Bezeichnet Objekte mit einem eindeutigen Namen einer Online-Ressource
 * URI: Uniform Ressource Identifier - Identifiziert eine Ressource eindeutig
 * URN + URL = URI
8. Was ist die Rolle und sind die Vorteile des Domain Name System?
 * DNS (Domain Name System) ist eine „Liste“ in der zu jedem Domain-Namen eine IP-Adresse zugeordnet ist. Da sich Menschen
   IP-Adressen nicht gut merken können, gibt es Namen
9. Beschreiben Sie die wesentlichen Schritte des domain name address resolution process!
 * Ein Client der eine Webseite über eine Domain aufrufen möchte wird zuerst an einen im System eingetragenen DNS Server  weitergeleitet. Dieser DNS Server verwaltet Listen wo jeder Domain IP Adressen zugewiesen sind. Kommt nun eine Anfrage von einem Client wird dieser Server die zu einer Domain gehörigen IP Adresse zurück geben. Mit der IP Adresse des Servers kann nun der Client auf den jeweiligen Service zugreifen.
10. Wie viele request Operationen werden zum Anzeigen einer einzelnen Web Seite ausgeführt?
 * Es ist wenigstens 1 Request erforderlich.
11. Erklären Sie den Unterschied zwischen statischen und dynamischen Web Seiten!
 * Statische Seiten (HTML) haben einen bestimmten Inhalt der beim Aufruf der Seite geladen wird. Seiten mit PHP können
   Inhalt dynamisch Anpassen und nachladen wenn ein entsprechender Request erfolgt. 
12. Erklären sie die Begriffe Anwendungslogik und Präsentationslogik!
 * Anwendungslogik trennt die Logik eines Softwaresystems von der technischen Implementierung, Präsentationslogik beschreibt
   die Darstellung der Informationen
13. Erklären Sie das Konzept der HTTP Status Codes!
 * Die HTTP Status Codes werden bei dem Response des Servers zurückgegeben und sind außerdem Integerwerte. Sie beschreiben den Status des Requests. Gemeint ist damit, ob die Anfrage erfolgreich war (Codes mit 2XX) oder ob irgendwelche Fehler aufgetreten sind (z.B. Client-Fehler 4XX). 
14. Was versteht man unter einem Servlet?
 * Servlets sind Java Klassen die auf einem Webserver laufen und Anfragen von Clients entgegen nehmen und bearbeiten. Die Antwort des Servlets kann entweder ein statisches Dokument sein oder Dynamisch vom Programm in der Laufzeit erstellt werden.



## Aufgaben für G2:

1. Erklären Sie die Unterschiede geläufiger Standards für Zeichensätze im Web!

* ASCII
  * Tabelle mit maximal 256 Zeichen bzw 128 für 7 Bit pro Byte
  * Ein Zeichen pro Byte
  * Englischer Zeichensatz - Keine deutschen Umlaute
  * Bei Kommunikation Extra Aufwand mit unterschiedlichen Tabellen (z. B. Englisch <-> Russisch)

* ISO
  * 256 unterschiedliche Zeichen
  * Ersten 128 Zeichen von ASCII (0-127)
  * In HTML Darstellung durch Zeichen-Entities (z. B. &uuml für u umlaut)
  * Jede Region eigene ISO Tabelle für eigenen Sprachraum

* Unicode
  * Löst sämtliche Koderirungsprobleme bei Kommunikation im Internet
  * Über 100000 Zeichen
  * UTF-8 am häufigsten verwendet (8 Bit = 1 Byte)
  * Ersten 127 Zeichen identisch mit ASCII
  * Einfache Sortierung von UTF-8 Zeichen  

2. Erklären Sie das Konzept von Auszeichnungssprachen (Markup Landtages)!
 * Auszeichnungssprachen sind für Maschinen lesbare Sprachen, welche beschreibt, wie Texte und andere Daten „aussehen“. Bei
   Texten im speziellen wie sie formatiert und gegliedert sind. Die bekannteste Auszeichnungssprache ist HTML


3. Was versteht man unter Marshalling?
 * Marshalling bezeichnet das überführen von Requests (von Clients) oder Responses (von Servern) vom systemspezifischen Format in ein definiertes Übertragungsformat.

4. Erklären Sie die Rolle und Bedeutung von Schemasprachen für den Datenaustausch im Web!
 * Schemasprachen sind eine Art Grammatik für den Aufbau bestimmter Dateien. Um die Gültigkeit (syntaktische Korrektheit) von XML Dateien zu überprüfen, gibt es spezielle XML-Schemata. Wenn die Datei das angegebene Schema erfüllt (wohlgeformt), gilt die Datei als gültig. Die Wohlgeformtheit von Dateien zum Datenaustausch im Internet ist wichtig, da sowohl die Quelle als auch das Ziel der Informationen eine gemeinsame Sprache sprechen müssen, damit der Empfänger (bspw. ein Client) die erhaltenen Informationen auswerten und verarbeiten kann. Ist diese gemeinsame Sprache gegeben, kann ein Informationsaustausch stattfinden. 

5. Erklären Sie den Unterschied zwischen Wohlgeformtheit und Gültigkeit von XML Dokumenten!
 * Ein XML Dokument ist wohlgeformt, wenn ein Dokument die Regeln von XML korrekt einhält. Beispiele für Regeln: 
 *          Alle Elemente müssen in korrekter Reihenfolge geschlossen werden
 *          Es gibt genau ein Wurzelknoten
 * Ein XML Dokument ist valide, wenn es einer bestimmten Grammatik folgt. Das kann zum Beispiel über ein XSD Schema oder einer Dokumenttypdefinition (DTD) definiert sein.


6. Was ist ein Element in einem XML Dokument?
Elemente in XML werden durch folgende notation dargestellt: <element>…</element>
In der DTD (Document Type Definition) können für Elemente Typen definiert werden, dabei werden Name und mögliche Inhalte des Elements festgelegt.
Elemente sind beliebig tief verschachtelbar und in der Regel gibt es auch nur ein Wurzelelement und viele Unterelemente. Beispiel:

```
<person>
	<name>Max</name>
	<geburtsdatum>
		<tag>7</tag>
		<monat>11</monat>
		<jahr>1994</jahr>
	</geburtsdatum>
</person>
```
7. Erklären Sie das Konzept der namespaces!
 * Namespaces sind eine Methode um Namenkonflikte in der Programmierung vorzubeugen. Die namespaces sind vergleichbar mit einem Ordner. In zwei Unterschiedlichen Ordnern können Dateien mit demselben Namen liegen, aber nicht beide Dateien in einem Ordner. Dadurch wird gewährleistet, dass die vergebenen Namen eindeutig sind und es keine Konflikte beim Datenaustausch gibt.


8. Erklären Sie den folgenden regulären Ausdruck recipe (title,date,ingredient*,preparation,comment?,  nutrition,related*)!
 * Titel: Einem Titel
 * Date: Einem Datum
 * Ingredient: Keine oder eine endliche Menge von Zutaten
 * Präparation: Eine Zubereitung
 * Comment: Optionales Kommentar
 * Nutrition: Eine Nährwertliste
 * Related: Keine oder eine endliche Menge verwandter Rezepte

9. Entwerfen Sie eine XML Sprache für Fahranweisungen. Als Beispiel für Fahranweisungen mag driving.txt dienen. Auch wenn grob-granulare Lösungen möglich sind, sollte hier eine fein-granulare Lösung entwickelt werden, damit eine automatische Verarbeitung etwa durch einen "Navigationsasssistenten" möglich wäre. Konvertieren Sie driving.txt in die von Ihnen entwickekte XML Sprache!
```
<driveassistent>
	<start>
		<address>
			<street></street>
			<city></city>
			<zipcode></zipcode>
			<state></state>
		</address>
	</start>
	<destination>
		<address>
			<street></street>
			<city></city>
			<zipcode></zipcode>
			<state></state>
		</address>
	</destination>
	<directions>
		<id></id>
		<action></action>
		<street></street>
		<description></description>
		<length></length>
	</direction>
</driveassistent>
```
10. Entwerfen Sie eine Schemasprache für die in der vorigen Aufgabe entwickelte XML Sprache!

11. Schreiben Sie ein gültiges Instanzdokument für das Schema movies.xsd, das jedes deklarierte Element mindestens einmal verwendet!

12. Betrachten Sie die XML Schema Definition der Sprache XSLT 2.0 (Auch wenn eine Auseinandersetzung mit der Sprache XSLT in diesem Kapitel sinnvoll wäre, ist ein Verständnis von XSLT zur Bearbeitung der Übungsaufgabe nicht erforderlich)!
 * Erklären Sie die Definition des comment Elements inklusive der Typen auf die die Definition Bezug nimmt!
 * Erklären Sie das Inhaltsmodell des function Elements!
```
<xs:element name=„comment" substitutionGroup="xsl:instruction">
	<xs:complexType>
		<xs:complexContent mixed="true">
			<xs:extension base="xsl:sequence-constructor">
				<xs:attribute name="select" 	
				type="xsl:expression"/>
			</xs:extension>
		</xs:complexContent>
	</xs:complexType>
</xs:element>
```

Es wird ein complextype erstellt mit einem gemischten complexcontent. In diesem Content  gibt es eine Sequenz von Kommentaren die angegeben werden können.
Beispiel anwendung:
`<xs:comment>Kommentar</xs:comment>`


```
<xs:element name="function" substitutionGroup="xsl:declaration">
	<xs:complexType>
		<xs:complexContent mixed="true">
			<xs:extension base=„xsl:versioned-element-type">
				<xs:sequence>
					<xs:element ref="xsl:param" minOccurs=„0" maxOccurs="unbounded"/>
					<xs:group ref=„xsl:sequence-constructor-group" minOccurs="0" maxOccurs="unbounded"/>
				</xs:sequence>
				<xs:attribute name="name" type="xsl:QName" use="required"/>
				<xs:attribute name="override" type="xsl:yes-or-no" default="yes"/>
				<xs:attribute name="as" type="xsl:sequence-type" default="item()*"/>
			</xs:extension>
		</xs:complexContent>
	</xs:complexType>
</xs:element>
```

Das function element kann mit dem Namespace fn: aufgerufen werden.
Beispiel:
`fn:function-name($parameter-name as parameter-type, ...) as return-type`
Dabei gibt es verschiedene Datentypen, unter anderem xs:string für Zeichenketten oder xs:integer für ganzzahlen.