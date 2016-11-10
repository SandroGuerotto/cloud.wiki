#Toshikis Lernjorunal
##Info
Dieses Dokument beschreibt die wichtigsten Komponenten vom Lernprozess Toshiki Hennigs während des Moduls 426 an der Technischen Berufsschule Zürich. In diesem Modul wurde mit dem Vorgehensmodell Scrum gearbeitet (Agile Softwareentwicklung).

|||
| ------------- | ------------- |
| Entwickler  | Toshiki Hennig  |
| Scrumteam  | GUI  |
| Umgebung  | Eclipse Luna |
| Java Version  |Java 8 |
| Content Cell  | Content Cell  |
| Java GUI  | JavaFX, JFoenix  |

##23.08.2016
###Modulbeginn
An diesem Tag fing das Modul 426 an. Als erstes wurde uns das Vorgehensmodell Scrum für die agile Softwareentwicklung vorgestellt. Danach bekamen wir Dokumente, in denen Scrum ausführlich erklärt wurde, welche wir lesen mussten, dass wir nachher die Fragen beantworten konnten. Diese waren sehr detailliert beschrieben. Da Scrum für die meisten eher neu war, genügte die Zeit nicht um das Dokument durchzulesen. Danach gab es ein Wahr/Falsch Quiz, durch welches alles verständlicher wurde. Später gab es dann ein Kennenlernen in der Klasse, wo wir untereinander unseren persönlichen Antworten zu vorgegeben Fragen geben mussten. Zum Schluss gab es dann noch ein Scrambling, welches im Rugby durchgeführt wird. Ich verstand den Sinn und Zweck hinter des Scramblings nicht genau und fand es ein wenig unnötig.

##30.08.2016
###Teambildung und Planung
Am Anfang der Stunde mussten wir uns in zwei Gruppen unterteilen. Da etwa gleich viel C# sowie Java programmieren, teilten wir uns auch so auf. Ich war froh, dass ich mit Sandro Guerotto, Burim Cakolli und Tim Meier arbeiten durfte, da ich mich sehr gut mit ihnen verstehe und sie auch bei Schwierigkeiten helfen können. Danach musste entschieden werden, wer die App und wer das Desktopprogramm entwickelt. Innerst kürzester Zeit wurde entschieden, dass die Java-Entwickler das Deskopprogramm erstellen. Burim Cakolli übernahm dann noch die Rolle des Scrummasters, mit dem wir alle zufrieden waren, da er seine Arbeit immer sehr gut macht.

##06.09.2016
###Anfang des Projektes
An diesem Tag wurde das erste Sprint Planning durchgeführt. In diesem sogenannten Sprints gibt es zwei Teile. Der erste Teil besteht darin, dass der Product Owner einige Features vorstellt, wobei die Teammitglieder Fragen stelle, sodass sie es ausreichend Verstehen, um dem Product Owner einige der Features zu versprechen.
Im zweiten Teil geht es darum, im Team einen groben Entwurf für die Features zu erstellen. Zudem werden dann im Sprint Backlog die Features in Aufgaben festgehalten. 

Sandro erstellte auf Github das Repository des Projektes und lud uns alle ein. Ich konnte das Repository ohne Probleme klonen, wobei andere ein bisschen Mühe hatten. Damit das commiten, pushen und pullen nicht via Kommandozeile erfolgen musste, lud ich mir Tortoise Git runter, eine grafische Benutzeroberfläche, bei der die wichtigsten Funktionen einfach auffindbar und durchführbar sind. 

##20.09.2016
###Die ersten Entwürfe
Als erstes erstellte Sandro Guerotto die ganzen Architekturstruktur unseres Projektes. Da Olivia Pawlowitz, Sandro Guerotto und ich das Gui-Team bildeten, teilten wir auf, wer welches Fenster erstellt inklusive der Events. Ich übernahm den Homescreen inklusive Anzeigen des Logins von Dropbox. Nach der Aufteilung der Arbeit erstellten Sandro und ich Mockups, wie die Fenster etwa aussehen sollten und versuchten auch noch einige unserer eigenen Ideen zu implementieren. 
Danach war die Stunde fertig.

##26.09.2016
###Die ersten Implementationen
Heute fing ich mit den ersten Implementationen an. Da ich noch nicht genau wusste, wie ich das Ganze aufbauen sollte, das heisst, was ich als HauptPane verwenden sollte etc. erstellte ich als erstes einige Zeichnungen, die mir Helfen, das Mockup umzusetzen. Danach implementierte ich die ganzen Elemente in das FXML-File, welches Sandro letzte Woche erstellte. Da er schon die ganze Architektur teilte und das aufrufen der GUIs sehr gut implementierte war das Aufrufen meines GUIs kein grosses Problem mehr. So konnte ich schnell testen, wie es nachher aussehen würde. 

##27.09.2016
###Implementation der ersten Events und des initialize
An diesem Tag fügte ich die Webview hinzu. Eine Webview ist ein ELement, in der man eine Webseite anzeigen kann. Damit das anzeigen der Webview besser aussieht wurde eine FadeTransition implementiert, die das ganze Fenster verblässen lässt, bis das alles geladen wurde.
````private FadeTransition fadeIn = new FadeTransition(
    Duration.millis(1000)
);````
Dies war das erste Mal, dass ich mit Effekten in Java arbeitete. Dies war einfacher als ich dachte und ich weiss nun, wie dies funktioniert.
##03.10.2016
###Zeit anzeigen
An diesem Tag erstellte ich zuerst eine Methode, welche die Zeit immer anzeigte. Für dies musste ich SimpleDateFormat und Calendar von Java benutzen. Damit sich die Zeit auch immer aktualisiert, erstellte ich einen Timer im initialize, welcher sich alle zwei Sekunden aktualisiert fügte einen Platform.runlater hinzu, da es sonst zu Exceptions im GUI kommen würde. Nachdem dies funktionierte, lagerte ich das ganze in eine eigene Klasse aus, damit der Code übersichtlicher und schöner wird. Die Klasse ist findet man hier: https://github.com/SandroGuerotto/cloud/commit/c0bd4ffff76be3efedad406f66910cb312c2b578
Nach der Implementation wollte ich einen commit und einen push durchführen. Zum ersten Mal im Projekt bekam ich einen Konflikt, da jemand anderes noch etwa in meiner Klasse änderte. Damit sich der Konflikt auflöste, musste ich alles aller erstes einen merge ausführen, bei dem GitHub die beiden branches zusammenfügt. Somit lernte ich, wie man einen Konflikt lösen kann, falls zwei Personen gleichzeitig an der Klasse was ändern.
##04.10.2016
###ProgressIndicator
Damit auch eine Person weiss, dass etwas geschieht, wenn er auf einen Button klickt, musste ich einen Ladekreis hinzufügen, der solange lädt, bis die Webview die Seite fertig geladen hat. Ich erstellte einen ProgressIndicator, der sich die ganze Zeit drehen sollte. Damit er nicht weiterhin sichtbar ist, nachdem die Webview geschlossen wird, musste ich diesen Code hinzufügen:
```
webEngine.getLoadWorker().stateProperty().addListener(
      	       new ChangeListener<State>() {
      	           public void changed(ObservableValue ov, State oldState, State newState) {
      	              if (newState == State.SUCCEEDED) {
      	                	pane_login.setVisible(true);
      	               	fadeIn.play();
      	                	progress.setVisible(false);
      	                	
      	             }
      	       }
   });
```

Dies ist ein ChangeListener der WebEngine, welcher schaut, ob sich was verändert hat bzw. ob die Seite fertig lud. Dies war das erste Mal, dass ich so einen benutzte und musste ein wenig herumspielen, bis es so funktionierte, wie ich wollte.
##10.10.2016
###verschiedene Hintergrundbilder
Sandro Guerotto und ich überlegten uns, dass es ein tolles Feature wäre, wenn sich der Hintergrund stetig ändern würde. als erstes brauchte ich einige Bilder, diese nummerierte ich dann von 1-15 durch. Danach erstellte ich einen Zufallsgenerator, der mir eine Zahl von 1-15 ausgeben sollte und nachher das Bild mit der zufälligen Nummer als Bild darstellen soll:
```
Random r = new Random();
    int low = 1;
    int high = 15;
    int result = r.nextInt(high-low) + low;
    Image image = new Image("images/" +result+".jpg"); 
```
Leider war dies immer ein wenig komisch formatiert. Nach einiger Suche fand ich heraus, dass ich die Grösse automatisch festlegen musste:
````BackgroundSize size = new BackgroundSize(BackgroundSize.AUTO, BackgroundSize.AUTO, false, false, false, true);````
Das ganze musste ich dann nur noch als Background festlegen:
```` Background background = new Background(new BackgroundImage(image, BackgroundRepeat.NO_REPEAT, BackgroundRepeat.NO_REPEAT, BackgroundPosition.CENTER, size));````