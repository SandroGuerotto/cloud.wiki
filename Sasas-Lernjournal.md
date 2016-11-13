# Lernjournal von Markovic Sasa
##Inhaltsverzeichnis
###Infos über Entwickler
###Einführung ins Modul 426
* Definition Modul 426
* Besonderheit des Modules
* Kompetenzen (Kompetenzraster)

###Einführung in die agile Projektmanagementsmethode Scrum
* Beschreibung Scrum
* Agiles Manifest
* Rollen
* Artefakte
* Meetings
* Prinzipien und Regeln
* Mein Bezug in der Praxis
* Meine Meinung

###Projektvision
* Beschreibung
* Spezifikation

###Projekt
* Definieren des Projektes
* Systemvoraussetzungen
* Projektmitglieder & Rollen
* Sprint 1
* Sprint 2
* Sprint 3

###Reflexion
* Sprint 1
* Sprint 2
* Sprint 3
* Ganzes Projekt
* Tabelle: Was mache ich nächstes Mal besser?
* Tabelle: Was muss das Team mit mir zusammen nächstes Mal besser machen?

<hr>

## Infos über Entwickler
|||
| ------------- | ------------- |
| Entwickler  | Sasa Markovic  |
| Scrumteam  | Businesslayer  |
| Umgebung  | Eclipse Neon 2.1 |
| Java Version  |Java 8 |
| API  | Dropbox Core API  |
| PMTool | Targetprocess |

##Einführung ins Modul 426
###Definition Modul 426
In diesem Modul geht es darum, die Projektmanagementmethode "SCRUM" kennenzulernen und es in einem Projekt einzusetzen. Das Modul wird mithilfe eines Projektes abgeschlossen. Das Projekt wird sein, eine Cloud-Software zu realisieren, die die eigenen Daten verschlüsseln kann und entschlüsseln, damit man eine gewisse Sicherheit auch auf einer Cloud-Ebene hat.
###Besonderheit des Moduls
Das Modul ist noch relativ neu und wir sind die ersten, die es absolvieren werden. Dazu ist das erstes Mal, dass man ein Modul über eine agile Projektmanagementmethode macht.
###Kompetenzen
https://bscw.tbz.ch/bscw/bscw.cgi/21619051?op=preview&back_url=21221677
##Einführung in die agile Projektmanagementsmethode Scrum

###Beschreibung Scrum

###Agiles Manifest
„Wir suchen nach besseren Wegen, Produkte zu entwickeln, indem wir es selbst praktizieren und anderen dabei helfen, dies zu tun.“
* Individuen und Interaktionen haben Vorrang vor Prozessen und Werkzeugen.
* Funktionsfähige Produkte haben Vorrang vor ausgedehnter Dokumentation.
* Zusammenarbeit mit dem Kunden hat Vorrang vor Vertragsverhandlungen.
* Das Eingehen auf Änderungen hat Vorrang vor strikter Planverfolgung.

Wir erkennen dabei sehr wohl den Wert der Dinge auf der rechten Seite an, wertschätzen jedoch die auf der linken Seite noch mehr.

###Rollen

####Scrum-Master
Agile Prozesse zeichnen sich - deshalb auch diese Bezeichnung - durch eine hohe Dynamik aus. Damit der Prozeß zielgerichtet verläuft und aus Dynamik nicht Chaos wird, gibt es den ScrumMaster. Er ist sozusagen die Seele des Prozesses und sorgt dafür, daß die Regeln eingehalten werden.
Aufgaben:
* Trägt die Verantwortung für den Scrum-Prozess und dessen korrekte Implementation
* Ist ein Vermittler und Unterstützer
* Strebt maximalen Nutzen und ständige Optimierung an
* Beseitigt Hindernisse
* Sorgt für Informationsfluss zwischen Product Owner und Team
* Moderiert die Scrum-Meetings
* Hat Aktualität der Scrum-Artefakte (PB, SB, BC) im Blick.
* Schützt das Team vor unberechtigten Eingriffen während des Sprints.

####Product Owner
Immer, wenn Software entwickelt wird - egal ob im Kundenprojekt oder für ein Standardprodukt - gibt es einen Auftraggeber, der die fachliche Sicht vertritt, Anforderungen stellt und die spätere Umsetzung seiner Wünsche im Hinblick auf Funktionalität, Benutzbarkeit (Usability), Performanz und Qualität beurteilt. In Scrum ist das der Product Owner.
Aufgaben:
* Pflege des Product Backlogs
* Vertritt die fachliche Auftraggeber Seite und somit sämtliche Stakeholders
* priorisiert die Product Backlog Items so, daß der Business Value des Produkts maximal wird und die Möglichkeit     früher Releases von Kernfunktionalität besteht, um einen schnellen Return on Investment zu erreichen
* Wohnt nach Möglichkeit den Daily Scrums bei, um sich zu informieren (passiv).
* Steht für Rückfragen des Teams bereit.

####Team
Das Scrum-Team, meistens kürzer einfach Team genannt, steht im Zentrum des Scrum-Prozesses, weil es für die Umsetzung der Anforderungen in Produktfunktionalität sorgt. Das Team insgesamt ist einer von drei Managern in Scrum.

###Artefakte

####Product Backlog
Das Product Backlog ist eine Liste von Anforderungen an das Produkt. Es ist dynamisch und wird ständig weiterentwickelt. Alle Arbeiten die das Team tätigt, kommen vom Ursprung aus dem Product Backlog. Der Product Owner ist für die Pflege verantwortlich. Dazu priorisiert er alle Einträge dazu.
Zu Beginn des Projektes enthält es nur Standard Anforderungen und wird im Laufe des Projektes abgefüllt. Die Priorisierung der Einträge erfolgt durch viele Gesichtspunkte wie: wirtschaftler Nutzen, Risiko und Notwendigkeit. Die Einträge mit den höchsten Priorisierungen werden im erst nächsten Sprint umgesetzt. 

#####Product Backlog Item
Ein Product Backlog Item ist ein Eintrag im Product Backlog. Das Item kann wie folgt diese verschiedenen Dinge sein: Use Cases, Epics, User Stories oder sogar auch Bugs und Verpflichtungen (chores). Hier ist ein Beispiel der Daten im Item:
* Beschreibung: Ziel des Items.
* Schätzung: das Team muss schätzen, wie viel Aufwand dieses Item benötigt, um es zu vollenden.
* Ordnung: Priorisierung des Items. Sprint Backlog
Das Sprint Backlog ist die aktuelle Liste, von den zu erledigenden Aufgaben. Sie enthält die Items aus dem Product Backlog, die für den Sprint ausgewählt wurden und die dafür nötigen Aufgaben (Entiwcklung, Test, Doku). Das Sprint Backlog wird laufend nach der Erledigung der Aufgaben vom Team aktualisiert.

####Sprint Burndown Chart
Ist eine grafische Darstellung für den verbleibenden Aufwand eines Projektes.

####Product / Release Burndown Chart
Product Burndown Chart zeigt die Story Points der jeweiligen User Stories an, ob sie neu sind, noch zu erledigen sind oder auch gelöscht wurden.

####Userstories
Product Backlog Items, die so im Scrum-Board definiert worden sind, dass man jeweils verschiedene Tasks daraus bielden kann.

###Meetings

####Sprint Planning
Zu Beginn jedes Sprints findet als Kick-Off das Sprint Planning Meeting statt. Es dauert einen Tag (Time-Box 8 Std.) und dient dazu, die Arbeit für das Scrum-Team um darauffolgenden Sprints zu definieren. Ein Planning besteht immer aus zwei Meetings, in einem wird das "was" definiert und im anderen das "wie".

####Sprint Execution
Sprint Execution ist die Zeit, in welcher man die man braucht u malle Features zu erledigen.

####Daily Scrum
Das Daily Scrum Meeting findet an jedem Arbeitstag statt. Es dauert nicht länger als 15 Minuten (Time-Box) und dient zum Informationsaustausch.

####Sprint Review Meeting
Am Ende des Sprints präsentiert das Team dem PO und allen interessierten Stakeholders das Ergebnis seiner Arbeit, live auf einem System und sammelt jedes Feedback. Dieses Meeting dauert 4h (Time-Box).

####Sprint Retrospective Meeting
Das Team diskutiert im Retro rückblickend den zu Ende gegangenen Sprint und überlegt sich, was weshalb gut oder schlecht gelaufen ist und was man tun könnte, um den nächsten Sprint produktiver und angenehmer zu machen.

####Backlog Grooming
Der Zweck des Backlog Refinement ist es, die Product Backlog Items im Product Backlog so vorzubereiten, damit man den nächsten Sprint starten kann. Die Items sind meistens die oberst priorisierten Momentan.

###Prinzipien und Regeln

####eXtreme Programming
Eine Methode, die das Lösen von Programmieraufgaben in den Vordergrund der Softwareentwicklung stellt und dabei ein formalisiertes Vorgehen geringer Bedeutung zumisst (Dokumentationen).

####Test-Driven Development
Die eine testgetriebenen Entwicklung erstellt der Programmierer Software-Test konsequent vor den zu testenden Komponenten.

####Refactoring
Refactoring verlangsamt die Alterung von Software, im Idealfall stoppt es sie sogar. Bereits gereifte Software kann mit Refactoring verjüngt werden. Dies geschieht, indem der Code kontinuierlich „aufgeräumt“ wird. 

####Pair programming
Pair programming bedeutet, dass bei der Erstellung des Quellcodes jeweils zwei Programmierer an einem Rechner arbeiten. Ein Programmierer schreibt den Code, während der andere über die Problemstellungen nachdenkt, den geschriebenen Code kontrolliert so wie Probleme, die ihm dabei auffallen, sofort anspricht.
Eine Voraussetzung für Pair programming ist ein gemeinsam vereinbarte Programmierstill des gesamten Teams.

###Mein Bezug in der Praxis
In der Praxis wende ich Scrum effektiv an, seit dem Anfang des Lehrjahres. Aber in meiner Abteilung wird Scrum nicht 100% genau angewendet, sondern meistens auch bisschen abgewiechen. Wie zum Beispiel, kontrolliert der Abteilungschef, der gleichzeitig auch unser Product Owner ist, meistens die Anzahl Einheiten die wir in einem Projekt gearbeitet haben und drängt uns sogar manchmal mehr oder weniger zu tun. Ich habe mehrmals meinen Praxisausbildner gefragt, wieso wir es nicht knallhart durchführen und er meinte: "Uns sind manchmal auch die Hände gebunden".

###Meine Meinung
Meiner Meinung nach ist Scrum ein recht gescheite Projektmanagementmethode, weil man von einer blassen Fantasie zu einem Produkt kommen kann. Dazu verbessert sich die Produktivität und Zufriedenheit der Mitarbeiter, was heutzutage in einem Grossbetrieb gerne gesehen wird.

##Projektvision

###Beschreibung
Unser Ziel war, in zwei Gruppen, eine Software zu erstellen, die eine gewisse Sicherheit der eigenen Daten in verschiedenen Clouds bereitstellt. Dafür haben wir uns mal spezifisch auf "Dropbox" geeinigt für einen Piloten. Unser Ziel war, eine Desktop-App zu erstellen und eine normale Handy-App zu erstellen. Wir haben uns dafür in zwei Gruppen aufgeteilt.

###Spezifikation
* Desktop-App
* Connection zu Dropbox
* Download & Upload
* Verschlüsselung
* Eine zentrale Datenbank mit den Usern

##Projekt

###Projektmitglieder & Rollen

||||
| ------------- | ------------- | ------------- |
| Entwickler  | Team  | Rolle |
| Burim | Datalayer | Scrum-Master |
| Toshiki | GUI | Team |
| Sasa |Businesslayer | Team |
| Sandro | GUI | Team |
| Olivia | GUI | Team |
| Florian | Businesslayer | Team |
| Floriana | Businesslayer | Team |
| Tim | Datalayer | Team |
| Herr Frey | - | Product Owner |

### Sprint 1

#### Sprint Planning 1
Das Sprint Planning 1 bestand darin die Planung selbst zu planen. Das mag sich komisch anhören, ist und war jedoch sehr Sinnvoll. Man beachte, dass wir lediglich 4 Lektionen Zeit pro Woche hatten, gemeinsame Dinge zu besprechen, planen und zu realisieren. Davon gingen immer einpaar Lektionen für allgemeine Informationen drauf und sonstigen Einrichtungen. Somit war es wichtig, Grundlegende Dinge wie die allgemeine Applikationsstruktur im ersten Sprint zu planen. 

#### Sprint 1
Das Sprint 1 dauerte lediglich 2 Wochen und wir konnten innerhalb dieser Zeit alle Einrichtungen mit GutHub, CodeConvensions, Aufgabenaufteilungen und die allgemeine Planung der Applikation realisieren welche wir uns vorgenommen hatten. Nun hatte jedes Mitglied eine klare Vorstellung wie das Endergebnis aussehen konnte.

#### Review
Im Review konnten wir gemeinsam mit dem Product-Owner auf unsere Ergebnisse schauen und diese kritisch hinterfragen und eventuelle Verbesserungsvorschläge eingeben. 

##### Protokoll Sprint 1
**"**
Burim
Datenbank Anbindung hat funktioniert, Verbindung aufgebaut, Login Daten incl Zugangsinformationen zentral abspeichern
Klasse geschrieben, getestet, Login entwickeln und registrieren
Entwurfsplanung zusammen entwickelt, gut gelaufen
Datenhaltung

Tim
API gefunden, welche verschlüsselt, Files wurden ent-und verschlüsselt
Methode welche Keys generiert --> hier gibt es noch Probleme

Florian Becher
API von Dopbox auseinandergesetzt // up-downloads hat aber noch nicht ganz funktioniert
auf den nächsten Sprint sollte dies funktionieren
Businesslogik Codeconventions zuständig

Floriana Gashi
API download versucht zu machen hat eigentlich funktioniert, von Dropbox wurde etwas heruntergeladen wurde in Workspace angezeigt
Pfad sollt noch in einer externen Datei gespeichert werden

Olivia
Login Fenster erstellt ohne Funktionen
Registration Fenster wird noch erstellt, später dann die Funktionen und die Bindung mit der Businesslogik

Sandro
Interface etc wurde fertig gemacht --> sollte noch von Businesslogik implementiert werden
Farben müssen noch angepasst und definiert werden
Code Convention ist fertig
Screen wird funktionieren, nächstes Mal noch einbinden der Controller und dann verbinden miteinander

Sasa
Dropbox Daten von Sandro werden von Sasa übergeben, upload von Floriana und Floriana müssen noch implementiert werden. Sonst fertig
Bis jetzt wird der Tokken die ganze Zeit kopiert vom User..Frage soll hier auch ein Tomcat server benutzt werden?
Mit Sandor, Tim und Toshiki zusammenfügen --> wird noch gemacht //Interface wird benötigt 

Toshiki
HomeScreen--> Alle GUI Elemente sind implementiert und die Zeit wird auch angezeigt.
Im Controller werden noch Dinge angepasst. 
Login von Sasa wird noch benötigt. 
Wird noch ausgelagert.
Pro laufende Applikation gibt es ein geloggten User

Haben wir unser Sprint Ziel erreicht?

Wir haben unsere Tasks nicht mit Target Process nach dem aktuellen Datum gesetzt. Haben erst zu späterem Zeitpunkt unsere Tasks auf "Done" gesetzt.
Haben unsere Tasks nicht in einen Sprint gesetzt. Haben eigentlich schon früher gestartet, deswegen diee Grafik !

Sprint 2 wird es besser gemacht.
Definition of Done MUSS gemacht werden.
Testplan muss erstellt werden // Bis jetzt hat Burim eine JUnit Testklasse gemacht --> Whitebox testing
Das Verbinden steht im Vordergrund-> Login fertig machen, Daten anzeigen etc.! **"**

#### Reflexion
##### Positiv
* Ich konnte mit Pacal Honegger sehr gut zusammenarbeiten was dazu führte, dass die Datenbank inklusive Datenbankservice schon relativ früh fertig waren.  
* Mit Sandro Guerotto, Tim Meier und Sasa Markovic konnten wir gemeinsam die Applikationsstruktur gemeinsam fertig entwerfen. <br>

##### Negativ 
* Die zu erreichende Userstorys wurden nicht alle abgeschlossen.<br>

##### Verbesserungsvorschläge
* Zwischendurch den Stand kontrollieren um sicherzugehen, dass alle Ihre Aufgaben fertigstellen können. <br>

### Sprint 2
#### Sprint Planning 2
Nun planten wir alle zu implementierenden Funktionen und wiesen diese den Mitgliedern zu. Zusätzlich nutzten wir das planning Poker um die Aufgaben zu bewerten und priorisieren.

#### Sprint 2
Der zweite Sprint erfolgte hauptsächlich während den Schulferien. Wir scheuten uns jedoch nicht davor, ein bis zwei Skypemeetings die Woche zu halten um die Entwicklung voranzutreiben. Ich konnte meine Klassen fertig implementieren und testen. Zusätzlich übergab ich Sandro Guerotto die Methoden für das Login inklusive Registration.

#### Review
Nach den Schulferien führten wir ein Meeting gemeinsam mit unserem Product Owner. Hierbei wurden viele Probleme ersichtlich und man merkte, wer seine Beiträge zum Projekte leistete und wer nicht. Der Product Owner brachte ebenfalls ein Feedback ein.

##### Protokoll
**"** <br>
Insides <br>
-Sasa Markovic: <br>
	-Habe Aufgabe unterschätzt <br>
	-Hardwarestabilität muss besser werden <br>
	+Kommunikation war gut <br>

-Tim Meier <br>
	-Vor Implementation nochmals abklären mit Verwantwortlichen <br>
		

-Toshiki Hennig <br>
	+Kommunikation war besser als erwartet <br>
	+Aufgaben schneller erledigt als geschätzt <br>
	-Mehr Konflikte entstanden als erwartet <br>

-Florian Becher <br>
	-Muss schauen dass Software besser läuft <br>
	-Zuerst "PULLEN" bevor implementation <br>

-Sandro Guerotto <br>
	-Weniger "Testfällcode" schreiben & auskommentieren <br>
	-Toter Code oder nur Temporär achten <br>
	-Besser informieren wenn Klasse des anderen bearbeitet wird <br>
	
-Burim Cakolli <br>
	-Deadlines einhalten <br>
	-Skypemeeting besuchen / früh abmelden <br>
	+Skypemeeting waren FUN <br>
	+Kommentare wurden einigermassen vollzogen <br>
 
-Olivia Pawlowitz <br>
	-Mehr Interagieren <br>
	-Früher Login abgeben <br>
	-Skypemeeting mehr besuchen <br>

-Floriana Gashi <br>
	-Kommunikation untereinander besser (redundante Arbeit) <br>

-André Frey <br>
	+Verbesserung in der Arbeit (Produkt-Output) <br>
	-Definition of Done anpassen und einhalten <br>
	-Einzelheiten abklären  <br>
	-Notfallszenario einplanen für unfertige Arbeiten <br>
	+Skypemeetings durchgeführt äusserst positiv <br>
**"**

#### Reflexion
##### Positiv
* Der Einsatz von Sandro Guerotto bei der Übernahme des Login-GUI's war bemerkenswert. <br>

##### Negativ
* Es wurden erneut nicht alle vorgenommenen Userstorys abgeschlossen. <br>

##### Verbesserungsvorschläge
* Notfallszenarien im Vorfeld einplanen um stets fertige Software bieten zu können <br>

###Quelle
Quelle: https://github.com/SandroGuerotto/cloud/wiki/Burims-Journal

##Reflexion

###Sprint 1
####Was lief gut?
Es war der Anfang des Projektes. Am Anfang kann man nicht genau sagen, ob es gut gelaufen ist oder nicht, weil wir alle relativ neu mit Scrum gearbeitet haben.

####Was lief schlecht?
Also was ich bemerkt habe, dass ein paar Mitarbeiter nicht richtig bei der Sache waren. Deshalb viele Userstorys von einer Person bearbeitet worden ist.

####Verbesserungspotential
Mitarbeiter bewusst machen, dass Scrum auch selbstständigkeit beruht, also nicht jeder auf einen Task warten muss, sondern auch selber dafür sorgen sollte, eine neue Verbesserung einzufügen.

###Sprint 2
####Was lief gut?
In diesem Scrum lief es schon eindeutig besser. Alle wussten genau was sie zu tun haben. Dazu haben ich auch mehr über die Methode Scrum kennengelernt. Ich habe mich meistens zusätzlich dazu gekümmert, dass alle Userstorys und Task eine Beschreibung hatten und dass das Scrum-Board gut aussieht. Ich habe auch noch ein paar Dokumente erstellt, die uns dabei weiterhelfen, verschiedene Meetings festzuhalten (Review Dokument).

####Was lief schlecht?
Wie im vorherigen Sprint, hatten wir wieder mal das Problem, dass ein paar Mitarbeiter relativ wenig für das Projekt gearbeitet haben und deswegen wieder verschiedene einzelne Mitarbeiter mehrere Tasks/Userstorys selber beenden mussten, was in meinen Augen nicht der Sinn der Sache wäre. Doch wir mussten uns an den Release-Termin halten. Wir haben wegen diesem Punkt eine zentrale Userstory nicht beenden können.

####Verbesserungspotential
Wie im folgenden Sprint, den anderen bewusst machen, dass nicht nur die, die am besten programmieren können, auch die, die die Projekt erledigen müssen. Sondern alle am gleichen Strang ziehen.
###Sprint 3
####Was lief gut?
Gut lief, dass die Applikation an sich funktioniert. Ich musste zusammen mit Sandro und Toshiki nur gewisse Kleinigkeiten ändern. Ansonsten habe ich mich konzentriert, dass Target Process Board aufzuräumen und gewisse Scrum Dokumente zu erstellen. Dazu habe ich noch ein neues Testingprotokoll erstellt.

####Was lief schlecht?
Schlecht lief, dass die einte Userstory immer noch nicht abgehackt werden kann, weil dieses Feature noch nicht funktioniert, bzw. einfach zu realisieren ist.

####Verbesserungspotential
-
###Ganzes Projekt
####Was lief gut?
Die Projektmanagementmethode an sich lief eigentlich generell gut. Wir haben uns alle darangewöhnt und mögen es auch so zu arbeiten. In meiner Arbeit des Projektes verlief es auch relativ gut. Die Hauptfeatures der Dropbox-Connection hat funktioniert (was auch mein Task war vom 1-2 Sprint). Später im dritten Sprint verlief es für mich eigentlich am besten, alle haben ihren Teil gemacht (Userstorys beschrieben, Tasks beschrieben etc.)
####Was lief schlecht?

Schlecht lief, dass wir gewisse Userstories nicht erledigen konnten. Dazu konnten wir das Burndownchart nicht konstant halten, weil wir alle immer etwa am Samstag-Sonntag die Tasks/Userstories auf eine neue Stufe getan haben.
####Verbesserungspotential

Für das nächste Projekt werde ich persönlich dafür sorgen, dass das Task-Board oder allgemein das PM-Tool mehr gebraucht wird und auch im Fokus von allem steht, weil dort die zentralen Features für den nächsten Release stehen und auch erledigt sein müssen.

###Tabelle: Was mache ich nächstes Mal besser?

###Tabelle: Was muss das Team mit mir zusammen nächstes Mal besser machen?
