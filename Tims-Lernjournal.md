# Tims Lernjournal
* Author: Tim Meier
* Scrumteam: Datalayer
* Targetprocess: https://tbz.tpondemand.com/RestUI/Board.aspx?acid=5D6AC326B4D272C23E446C28586BAF51#page=board/5690235471528931225&appConfig=eyJhY2lkIjoiNUQ2QUMzMjZCNEQyNzJDMjNFNDQ2QzI4NTg2QkFGNTEifQ==
* Umgebung: Eclipse Neon, Windows 8.1 
* Java Version: Java 8, Version 109
* https://tbz.tpondemand.com/RestUI/Board.aspx?acid=5D6AC326B4D272C23E446C28586BAF51#page=board/5690235471528931225&appConfig=eyJhY2lkIjoiNUQ2QUMzMjZCNEQyNzJDMjNFNDQ2QzI4NTg2QkFGNTEifQ== [Zu Targetprocess]
* https://tbz.tpondemand.com/RestUI/Board.aspx?acid=5D6AC326B4D272C23E446C28586BAF51#page=board/5690235471528931225&appConfig=eyJhY2lkIjoiNUQ2QUMzMjZCNEQyNzJDMjNFNDQ2QzI4NTg2QkFGNTEifQ== [Tims Journal]
* Datum: 13.11.2016

## Info
Dieses Dokument beschreibt die wichtigsten Komponenten vom Lern-/Arbeitsprozess von Sandro Guerotto während des Moduls 426 an der Technischen Berufsschule Zürich. In diesem Modul wurde mit dem Vorgehensmodell Scrum entwickelt. (Agile Softwareentwicklung)  
  
Sprint und Reviews gibt es https://github.com/SandroGuerotto/cloud/wiki/Burims-Journal/ [hier]

## 23.08.2016
### Einführung Scrum
Am Anfang des Modules haben wir eine Einführung in Scrum gemacht. Dafür mussten wir recht viel lesen, denn wir bekamen ein sehr großes PDF Dokument in dem alle Teile von Scrum beschrieben waren. Meiner Meinung nach hatten wir zu wenig Zeit um das alles durchzulesen und zu verstehen, denn für mich waren alle diese Begriffe neu. Ausserdem hat uns die Lehrperson gezeigt, dass Scrum vom Rugby kommt, also haben wir das Scrum aus dem Rugby nachgestellt mit der ganzen Klasse. Gegen Schluss hat uns die Lehrperson Fragen zu Scrum gestellt, die wir gemeinsam beantworten mussten.  
## 06.09.2016
### Zwei Gruppen
Wir haben die Klasse in zwei Gruppen aufgeteilt. Die eine Gruppe programmierte mit C#, die andere mit Java. Ich war direkt in der Java Gruppe, da ich wieder mit Sandra Guerotto, Burim Cakolli und Toshiki Hennig zusammenarbeiten wollte. Allerdings hätte ich lieber mit C# programmiert, da diese Programmiersprache bevorzuge. Allerdings haben die anderen Teammitglieder so gut wie keine Erfahrung mit C#. Zu unserem 4er Team kamen dann noch Sasa Markovic, Olivia Pawlowitz, Floriana Gashi und Florian Becher hinzu. Es war für mich neu mit so einem grossen Team zu arbeiten, aber ich war zuversichtlich, dass es gut kommen wird. Burim wurde dann von uns als Scrummaster gewählt, weil er meiner Meinung nach genau richtig für diesen Job ist.
### Start ins Projekt
Unser Projekt war eine Applikation die die Daten in verschiedenen Cloud Services verschlüsselt heraufladen und dann beim Herunterladen wieder entschlüsselt. Das Ziel war es die Applikation so zu gestaltet, dass der User keinerlei Ahnung von Verschlüsslung haben musste, ausserdem sollte es sehr benutzerfreundlich sein. Zuerst mussten wir uns ein Scrum Tool besorgen, welches unseren Ansprüchen entsprach. Zuerst wollten wir JIRA nehmen, allerdings haben wir uns dann doch für TargetProcess entschieden. Wir haben das ganze Projekt aufgezeichnet damit jeder die Logik dahinter versteht. Als Versionsverwaltungssystem verwenden wir Git, also haben wir direkt ein Repository auf GitHub erstellt, zudem jeder Zugang hat. Wie immer hatten alle Probleme beim Pullen was ich nicht verstehen konnte, da es doch eigentlich simpel ist. Ich benutze GitHub das Programm SourceTree von Atlassian. Ich finde es hat eine schöne grafische Oberfläche, ist sehr simpel, und hat bei mir noch nie zu Problemen geführt. Ausserdem spielt es dann keine Rolle mit welchem Tool ich programmiere, da die GitHub Verwaltung extern passiert.
## 20.09.2016
### Aufgabenaufteilung
Ich musste mich nochmals ein bisschen ins Projekt einarbeiten, da ich letzte Woche krank war. Dann habe ich ein Diagramm erstellt, welches den Ablauf unserer Applikation grob darstellt, damit wir dieses Mal nicht nur auf Papier haben. Dann habe ich mit Burim unsere Aufgaben die wir haben aufgeteilt. Ich übernehme die gesamte Verschlüsselung. Zusammen mit dem anderen Team haben wir uns dann für eine PGP Verschlüsselung entschieden. Zuerst musste ich mich nochmals über PGP informieren, da ich vieles was ich Mal gelernt habe, bereits wieder vergessen habe. Also habe ich angefangen herauszufinden wie man eine PGP Verschlüsselung am besten in Java implementiert.
## 25.09.2016
### Verschiedene PGP Varianten
Ich habe das gesamte Internet nach PGP Lösungen in Java durchsucht. Aber nur sehr wenige haben das geboten was ich suchte. Ich wollte eine Methode fürs Verschlüsseln, eine fürs Entschlüsseln und eine welche zwei neue Schlüssel erstellt. Irgendwann nach langer Suche wurde ich fündig. Eine API welche mir all dies bieten konnte. Sie hatte alle Methoden die ich brauchte und sogar noch viele mehr. Es sah alles sehr simpel aus und ich habe mich schon richtig gefreut. Bis ich dann das gute Stück herunterladen wollte. Dann habe ich plötzlich festgestellt, dass die API kostenpflichtig ist. Und zwar war es fast 100Fr teuer. Also habe ich mich von dieser API verabschiedet und weitergesucht.
## 02.10.2016
### Erste Verschlüsselungs Version
Ich habe im Netz nach alle verschiedenen Java Implementationen von PGP angeschaut und verglichen. Irgendwann hatte ich mir anhand von allen Informationen meine Methoden zusammengeschrieben. Danach habe ich ein Programm heruntergeladen mit dem man PGP Schlüssel erstellen konnte, und natürlich dann auch Dateien ver- und entschlüsseln kann. Denn irgendwie musste ich ja überprüfen ob meine Verschlüsselung auch wirklich funktioniert. Sie funktionierte einwandfrei allerdings gab es noch ein Problem mit den Schlüsseln die ich mit Java erstellt habe, denn diese Schlüssel hatten noch Fehler in sich.
## 04.10.2016
### Skype Meeting
Heute haben wir anstatt in die Schule zu gehen um 9:00 zuerst ein Skype Meeting gemacht. Das Skype Meeting war ein Daily Meeting in der jeder gesagt hat was er gemacht hat, was gut lief und was schiefgelaufen ist. Danach sind wir alle in die Schule gegangen.
### Andere Verschlüsselung
In der Schule habe ich vom anderen Team erfahren, dass eine PGP Verschlüsselung keinen Sinn macht und wir doch viel besser eine AES 256 Bit Verschlüsslung verwenden sollen. Das war keine wirklich tolle Nachricht, da ich ja die PGP Verschlüsselung schon fast fertig hatte. Aber synchrone Verschlüsselung machte wirklich mehr Sinn.
## 09.10.2016
### AES Verschlüsselung
Da wir ja eine neue Verschlüsselung benutzen, musste ich mich wieder informieren wie eine AES 256 Bit Verschlüsselung zu implementieren war. Es gab viel weniger Informationen dazu als zur PGP Verschlüsselung. Allerdings bieten die Java Standard Bibliotheken bereits eine Möglichkeit eine AES Verschlüsselung zu implementieren. Ich habe im Netz ein Beispiel dazu gefunden und mich dann an diesem orientiert wie es ungefähr aussehen könnte.
### Skype Meeting
An diesem Sonntag in den Ferien haben wir ein nochmals ein Skype Meeting gemacht, mit allen die anwesend sein konnten. Wir haben wieder unseren aktuellen Stand ausgetauscht. Es war Schade, dass viele nicht dabei waren, aber irgendwie auch verständlich, da ja Ferien waren.
## 16.10.2016
### Zweite Verschlüsselungs Version
Ich habe angefangen die Methoden für die AES Verschlüsselung eigenhändig zu implementieren. Ich habe mich dabei aus einem Beispiel aus dem Internet inspirieren lassen. Irgendwann hatte ich 4 Methoden. Ich wollte alles für den Benutzer dieser Methoden sehr simpel gestalten. Bei der Verschlüsselung und Entschlüsselung gab es nur 2 Parameter, einer war der Schlüssel und der andere das File. Ich habe, wenn ein File verschlüsselt wurde, automatisch die File Endung .aes hinzugefügt oder wieder entfernt, damit man direkt sieht welches File verschlüsselt ist und welches nicht. Das alte File wurde nicht gelöscht, falls man dieses noch brauchte. Man hatte also am Schluss immer ein verschlüsseltes und ein unverschlüsseltes File. Eine andere Methode war dafür da um einen neuen zufällig generierten Schlüssel zu erstellen und ihn im Ziel Pfad abzulegen. Die vierte Methode liest einen Schlüssel anhand eines Pfades wieder ein und gibt ein char Array mit dem Schlüssel darin zurück. Ich wusste zwar das ich selbst keinen Schlüssel erstellen muss, oder einen aus einem File laden muss, habe diese Methoden aber trotzdem erstellt, falls wir sie trotzdem noch brauchen.
### Schlüssel-Grösse Problem
Die JDK kann standardmässig keine 265 Bit Schlüssel lesen also gab es immer eine Invalid Key Exception. Nach ein paar Minuten googeln habe ich herausgefunden, dass man ein security-police File in der JDK anpassen muss, damit auch 256 Bit Schlüssel erlaubt sind. Danach hat die Verschlüsselung auch einwandfrei funktioniert.
## 23.10.2016
### JUnit Tests
Ich wusste zwar, dass meine Verschlüsselung funktionierte, wollte aber trotzdem noch JUnit Tests erstellen. Denn so konnte ich sichergehen, dass meine Verschlüsselung immer funktionierte. Also habe ich 5 Tests geschrieben die alle nur die Ver- und Entschlüsselung testeten.
Anpassungen an Projekt
Ich habe herausgefunden, dass in unserem Projekt eine Klasse File und eine Klasse Folder existiert, die ich eigentlich nutzen sollte. Also habe ich alles angepasst, dass man meinen Methoden ein File oder ein Folder übergeben kann. Dafür mussten zwei weitere Methoden erstellt werden.
## 24.10.2016
### Erster Commit
Da meine Verschlüsselung unabhängig von den anderen funktionierte, habe ich erst commited, als bei mir alles sauber implementiert war und natürlich auch funktionierte.
### Schlechte Absprache
Als ich gepusht habe, wurde ich von ein paar Personen angesprochen, warum ich die von ihnen erstellten File & Folder Klassen benutzt habe, weil die ja sonst niemand nutzt und eigentlich gelöscht werden können. Das hat mich sehr genervt weil ich jetzt alles nochmals anpassen musste, und meine letzte Anpassung für die Katz war. Denn wenn wir etwas geplant haben, finde ich sollten sich die anderen auch daranhalten und wenn sie es doch anders machen wollen, dann sollen sie das publik machen. Ausserdem hiess es zuerst, dass ich z.B. das unverschlüsselte Original eines verschlüsselten Files behalten soll, aber dann doch wieder, dass es besser gelöscht werden soll. Es war ein hin und her. Ich musste Dinge immer wieder neu anpassen,s nur weil man sich auf einmal nicht mehr einig war.
## 25.10.2016
### Eigene Exceptions implementiert
Unser Team hat sich ja geeinigt, dass wir eigene Exceptions erstellen. Das hat den Vorteil, dass wir dann im GUI direkt eine bestimmte Nachricht ausgeben können, damit der User auch weiss, was schiefgelaufen ist. Also habe ich alle meine Exceptions durch eigene ersetzt, die ich vorher erstellt hatte. 
### 31.10.2016
### Änderungen bei Entschlüsselungs Methode
Ich musste eine kleine Änderung in meiner Entschlüsselungs Methode vornehmen, da Sasa und Sandro gemeint hatten, man müsse den Ort an dem das entschlüsselte File gespeichert wird, manuell eingeben können, also habe ich noch einen zusätzlichen Parameter in dieser Methode erstellt.
Verschlüsselung in Controller eingebaut
Ich habe die Verschlüsselungs Methoden nun in den Controller eingebaut damit sie auch vom Programm benutzt wurden, und ich testen konnte ob sie auch ihren Zweck erfüllte. Zuerst gab es ein paar Fehler, was aber nicht die Schuld meiner Verschlüsselung waren, sondern weil andere Dinge zuerst angepasst werde mussten.
## 03.11.2016
### Konstanten Klasse erstellt
Ich habe für unsere Exceptions eine Klasse mit Konstanten erstellt. Damit man bei einer Exception nicht direkt einen String mitgeben muss wie z.B. «err», damit klar war, dass es eine Error Exception war. Sondern man konnte die Konstanten Klasse aufrufen und dann z.B. die Konstante «EXCEPTION» aufrufen. Das verschönerte den Code und war auch für die Zukunft sehr nützlich. Im Betrieb muss ich das auch immer machen.
### Exceptions angepasst
Ich habe dann alle Exceptions mit meinen Konstanten angepasst und auch die Änderungen die Sandro in der Superklasse gemacht hat in allen Exceptions angepasst.
### Verbesserungen eingeworfen
Ich habe mir die ganze Applikation angeschaut und mir Verbesserungs Punkte aufgeschrieben, die ich dann den anderen mitteilte. Ich denke dieses Feedback war sicher eine gute Sache. Z.B. habe ich Sandro gesagt, er soll doch in der Dateien Anzeige die .aes Endung wegnehmen, das der Benutzer ja keine Ahnung von Verschlüsselung hat, und das ansonsten nur für Verwirrung sorgt.
## 08.11.2016
### JavaDoc erstellt
Nachdem ich alle gezwungen habe, ihre Klassen und Methoden schön zu kommentieren, habe ich das natürlich überprüft und dann die JavaDoc erstellt. Allerdings haben viele im Klassen Header anstatt eine normale Beschreibung der Klasse zuerst den Tag @Description eingefügt. JavaDoc hat diesen nicht erkannt und dadurch fehlt bei vielen Klassen die Beschreibung 
Mündlicher Test zu Scrum
Jeder hat bei der Lehrperson einen mündlichen Test gemacht. Bei dem 4 Fragen zu Scrum gestellt wurden, die man ausführlich beantworten musste. Die Lernziele waren zwar vorgegeben, allerdings wurde mir trotzdem eine Frage gestellt, die ich nicht ganz verstanden habe, da sie meiner Meinung nach nicht in den Lernzielen aufgeführt war. Aber ansonsten bin ich zufrieden.
##  Fazit
Ich finde das Modul war sehr interessant und ich habe viel über Scrum gelernt. Alle Begriffe die für mich am Anfang völlig fremd waren, habe ich am Schluss verstanden. Denn wenn man Dinge praktisch anwendet, lerne ich sie einfach am besten. Ausserdem haben sich dank den viele wöchentlichen Skype Meetings meine Teamfähigkeiten verbessert und ich habe viel über die Implementierungen von Verschlüsselungen gelernt. Was mich sehr gestört hatte, war der grosse Aufwand in der Freizeit. Die gesamte Implementierung fand in der Freizeit statt, weil wir in der Schule nur Zeit für unsere Scrum Meetings hatten. Ein bisschen in der Freizeit für das Modul arbeiten ist ja völlig okay, aber es war diesmal echt sehr viel. Ich denke andere, z.B. die die für das GUI zuständig waren, mussten sogar noch mehr Freizeit opfern als ich. Und wenn dann noch ein paar Personen nicht richtig mitarbeiten, ihre Aufträge nicht, schlecht oder zu spät erledigen, dann ist das sicher sehr ärgerlich für die anderen. Es ist aber sicher auch schwierig, die Arbeit auf einmal unter 9 Personen aufzuteilen. Zum Glück war meine Arbeit sehr eigenständig und ich war nicht auf andere angewiesen. 
