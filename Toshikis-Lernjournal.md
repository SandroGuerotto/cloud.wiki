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

##18.10.2016
###Background auslagern
Damit der Eventhandler nicht unübersichtlich wird und keinen Code beinhaltet, bei dem es sich gar nicht um Aufgaben dessen handeln, lagerte ich das Ganze mit den Hintergrund in eine eigene Klasse aus namens BackgroundWallpaper.java. Diese Klassse enthielt genau denselben Code. Nur wird dieser jetzt vom Eventhandler aufgerufen und nicht mehr ausgeführt.
##03.11.2016
###Passwort und Einstellungen
Damit der User auch die Möglichkeit hat sein Passwort zu ändern und sonstige Einstellungen durchzuführen, wurde das Pane Einstellungen im FXML Code hinzugefügt, welche aufgerufen wird, wenn der User auf den Einstellungsbutton klickt. ZUdem wurde noch ein Pane hinzugefügt, in dem zwei Felder vorhanden sind: einmal für das alte Passwort und einmal für das Neue, welches man setzen will. Die ganze Eventhandlings wurden dann noch im Eventhandler hinzugefügt. Ich möchte hier noch ein Lob an Burim cakolli aussprechen, da ich durch seine Implementation das Passwort ganz einfach ändern konnte:

```private void setPw(){
 	  if (txt_newPw.getText().isEmpty() || txt_oldPw.getText().isEmpty()){
              errorlabel.setText("Beide Felder ausfüllen");
          }else{
             try {
				controller.setUserPw(txt_oldPw.getText(), txt_newPw.getText());
				pane_pwreset.setVisible(false);
			} catch (UpdateUserPwErrorException e) {
				errorlabel.setText("Falsches Passwort");  
			}
             }             
          }```

Wie man sieht, musste ich nur eine Methode aufrufen und zwei Parameter mitgeben, was mir die ganze Arbeit sehr vereinfacht hat. 
Als nächstes erstellte ich eine ListView, in der alle Services des Users angezeigt werden sollten.
##06.11.2016
###Anzeige in der ListView
Ich hatte grosse Mühe mit dem korrekten Anzeigen der Services, da es mit immer nur die Referenz zum Objekt zeigte. Damit dies nicht passierte, setzte ich mich mit Burim zusammen und lösten das Problem. Wir fanden heraus, dass wir dies so lösen konnten:

```cell.setConverter(new StringConverter<CloudService>() {
                public String toString(CloudService cloud) {
                    return cloud.getName();
}```

Danach fügten wir noch Listener hinzu, damit man ganz einfach einen Doppelklick auf einen Service machen kann, und diesen dann bearbeiten konnte. Mit Enter wurde dieser dann geändert(Auch in der Datenbank). Den veränderten Code findet man hier: https://github.com/SandroGuerotto/cloud/commit/e6ed88b996db43f952f0f24cc7866fbcdc46b7ea unter list_services.setOnEditStart.
##07.11.2016
###Grössenänderung des Fensters
Ein weiteres Feature, welches ich Implementieren musste, war das Resizing des ganzen Fenster (Wie sollen sich die einzelnen Elemente verhalten?). Sandro zeigte mir, wie er es bei seinem machte, was richtig simpel war. Man muss bei den GridPanes einfach nur die Grösse in Prozent angeben. Auf jeden Fall dachte ich, es sei einfach. Wie sich herausstellte funktionierte das nur, wenn man als Grundlage ein GridPane hat, jedoch hatte ich ein AnchorPane. Nach langer Recherche fand ich etwas, was mein bei den einzelene GridPanes hinzufügen musste:

```AnchorPane.bottomAnchor="0.0" AnchorPane.leftAnchor="0.0" AnchorPane.rightAnchor="0.0" AnchorPane.topAnchor="0.0"```

Wenn dieser Code in den einzelnen GridPanes hinzugefügt wird, dann wird dies alle Elemente neue formatieren (Resizen).
Nun hatte ich noch das Problem, dass bei den Einstellungen, die ganzen Grössenänderungen nicht durchführte. Ich wusste, dass es an dem StackPane lag, auf das ich mein Einstellungspane hatte. Damit sich dies auch änderte, änderte ich das StackPane in ein GridPane. Nach dieser Änderung funktionierte die ganze Grössenänderung.
##Fazit
Von diesem Modul konnte ich viel neues in Sachen Programmierung kennen lernen und auch anwenden. Ich lernte auch eine neue Art des Managements nämlich Scrum.

Das eigentliche Projekt hätte auch in einem kleineren Team durchgeführt werden können, da einige nicht das lieferten, was sie eigentlich sollten. So kam es auch sehr häufig dazu, dass ich lange Zeit warten musste, bis ich weiter implementieren konnte, da ich Abhängig von diesen Sachen war. Am Schluss übernahm meistens eine andere Person die Aufgaben, sodass wir rechtzeitig fertig werden.

Die Daily-Scrum-Meetings funktionierten besser als gedacht via Skype. Leider waren nur anfangs alle dabei. nach einiger Zeit beschränkte sich die Grösse der Teilnehmer auf die 5 Personen, welche auch wirklich implementiert hatten. 

Was mir noch auffiel war, dass unser Projekt plötzlich über 200MB gross war. Dies lag am Verzeichnis von Github, da wir die ganze Zeit Bilder neu gespeichert wurden und diese immer wieder ins Verzeichnis aufgenommen wurden. Zudem kann man Dieses nicht löschen, da es ein wichtiger Bestandteil von GitHub ist.

Was mir noch auffiel war, dass wir viele externe Jar-Files hatten, welche beim herunterziehen der neuesten Version oder beim Git-Clone immer neu eingebunden werden mussten. Dies war ziemlich mühsam und kostete auch Zeit. Das nächste Mal sollte ein Maven-Projekt erstellt werden, dass dies automatisch heruntergeladen werden, falls man diese als Dependencies angibt. Zudem werden auch die Abhängigkeiten (Falls ein Jar-File von einem anderen aus einer anderen Webseite abhängig ist) automatisch mit heruntergeladen. 

Leider konnte ich zum Schluss nicht mehr alles implementieren was nötig war. So kann man nach dem Öffnen der Webvview zwar seine Anmeldedaten eingeben, jedoch kommt man dann nicht mehr weiter, da ich den Access Token nirgendwo reinschreiben kann. Denn wenn ich die vorgegeben Methode öffne, dann werde ich zum Browser weitergeführt, was eigentlich nicht der Sinn des Ganzen ist. Deshalb fehlt eigentlich der wichtigste Teil. Dies hätte mir jedoch gegeben werden müssen, da ich dies eigentlich nur anzeigen muss. somit ist unser Projekt am Schluss nur halb fertig.
