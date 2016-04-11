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

2. Erklären Sie das Konzept von Auszeichnungssprachen (Markup Landtages)!

3. Was versteht man unter Marshalling?

4. Erklären Sie die Rolle und Bedeutung von Schemasprachen für den Datenaustausch im Web!

5. Erklären Sie den Unterschied zwischen Wohlgeformtheit und Gültigkeit von XML Dokumenten!

6. Was ist ein Element in einem XML Dokument?

7. Erklären Sie das Konzept der namespaces!

8. Erklären Sie den folgenden regulären Ausdruck recipe (title,date,ingredient*,preparation,comment?,  nutrition,related*)!

9. Entwerfen Sie eine XML Sprache für Fahranweisungen. Als Beispiel für Fahranweisungen mag driving.txt dienen. Auch wenn grob-granulare Lösungen möglich sind, sollte hier eine fein-granulare Lösung entwickelt werden, damit eine automatische Verarbeitung etwa durch einen "Navigationsasssistenten" möglich wäre. Konvertieren Sie driving.txt in die von Ihnen entwickekte XML Sprache!

10. Entwerfen Sie eine Schemasprache für die in der vorigen Aufgabe entwickelte XML Sprache!

11. Schreiben Sie ein gültiges Instanzdokument für das Schema movies.xsd, das jedes deklarierte Element mindestens einmal verwendet!

12. Betrachten Sie die XML Schema Definition der Sprache XSLT 2.0 (Auch wenn eine Auseinandersetzung mit der Sprache XSLT in diesem Kapitel sinnvoll wäre, ist ein Verständnis von XSLT zur Bearbeitung der Übungsaufgabe nicht erforderlich)!

13. Erklären Sie die Definition des comment Elements inklusive der Typen auf die die Definition Bezug nimmt!

14. Erklären Sie das Inhaltsmodell des function Elements!

15. XMLLösungenSoSe15 Lösungen zu den Konstruktiven XML Aufgaben