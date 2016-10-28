Sandros Lernjournal
==================
Sandro Guerotto
Version 1.0, 28.10.2016
:toc:

== Info
*  Projekt      : http://https://github.com/SandroGuerotto/cloud[PrettySecureCloud]
* Entwickler    : Sandro Guerotto
* Scrumteam     : GUI, Business Logik
* Scrumtool     : https://www.targetprocess.com/[Target Process]
* Umgebung      : IntelliJ, Windows 8
* Java Version  : Java 8 Update 110
* Java GUI      : JavaFX8, JFoenix


== 06.09.2016
=== Init Commit, Repo erstellt

== 20.09.2016
=== Alle xml Files erstellt und die dazugehörigen Eventhandler

== 23.09.2016
=== DataScreen entworfen
Tableview eingefügt und Testdaten +
Dataklasse für TabView, Icons hochgeladen, Für Tabelle ein CustomButton erstellt
-> Download Icon

== 24.09.2016
=== Starter für GUI 
Fullscreen, Knöpfe für Funktionen,
Verstecken wenn nichts ausgewählt wurde

== 26.09.2016
=== Fehler beheben
Logo erstellt und eigene Schriftart eingebunden

== 27.09.2016
=== Einfaches Login
einfaches loginfenster erstellt(Knopft),
Starter für HomeScreen, DataScreen, Login -> gab probleme weil Toshiki und
ich immer die Starterdatei verändert haben um die eigenen GUI zu testen,
allgemeine Verbindung zwischen den GUIs

== 02.10.2016 
=== Nachrichten erstellt
Entschieden Fehlercodes zu bestimmen, CSS
erstellt. Schriftarten, Button behavior

== 03.10.2016
=== Responsive und HomeScreen Improvement
Dunkelblaue icon ->  gleich wie Schriftart, Toshiki geholfen:
Gruss anzeigen nach Zeit, Responsive -> wird zusammengezogen: Dropdown menü,
exception angepasst, CSS für Dropdown und JUnit,jar hochgeladen(wurde
vergessen)

== 04.10.2016
=== Starter überarbeitet
Starter überarbeitet, sodass controller GUI
erstellt und goTo bearbeitet

=== Skype Meeting
product owner, demo, api anbindung,
nachrichten, Info Verschlüsselung

!!!! gemerkt, dass idea/workspace.xml und allgemeint die Editordaten mit
hochgeladen werden und zu Fehler führen. 

== 06.10.2016
=== Daten von Dropbox anzeigen
Processkiller erstellt(Programm wurde nie komplett
beendet), Tableview ladet jetzt daten von dropbox, Anpassung Dateigrösse in
Humansize, bei Nachrichten im DataScreen werden mit einem Icon angezeigt

== 07.10.2016
=== Responsive Tabelle
TableView Spalten responive, Breite in
Prozent -> eigenes GUI element, Downloadfunktion erstellt(Verantwortliche
Person nichts gemacht)

== 09.10.2016
=== Skype Meeting
Responive, demo

== 18.10.2016
=== LoginScreen
Loginscreen erstellt(Verantwortliche Person nichts
gemacht, seit beginn von Modul!!!), neues Design gewählt http://https://github.com/jfoenixadmin/JFoenix[jfoenix.jar]. Zuerst nur Login (kein Register)

=== Skype Meeting
Besprechung Testloginscreen- > jfoenix.
Serverconnector etc. besprochen

== 19.10.2016
=== Login verbunden
Loginscreen mit Methoden verbunden von
Burim. Hat sehr gut geklappt. Burim hat alle Methoden perfekt implementiert und
es gab keinen einzigen Fehler. registrieren hinzugefügt

== 21.10.2016
=== Repository zu gross
Login fertig, mit Nachrichten etc. Bilder
für Homescreen waren ca. 100MB gross. verkleinert.
Blockieren download komplette Ordner(Dbx
kann dass auch nicht), Für Toshiki : Homescreen dynamisch button
erstellen(Service anzeigen)

== 24.10.2016
=== Duplizieren  von Einträge
– neue Bilder, versucht duplizieren von
Einträge zu verhindert(tableview)

=== Skype Meeting
Besprechen vorgehen und allfällige
verbesserungen auf Sprintende, Zusammenfügen des Codes

== 25.10.2016
=== Code clean up
Code clean up und kommentare(Lambda,
intellij erkennt) Zuhause: Problem Duplizieren gefunden:
tableview.observablelist fügt selber die Daten hinzu obwohl die List gelöscht
und neu befüllt wird.

=== Skype Meeting
Sprintplaning, erstellung Tasks, Fragen geklärt

== Fazit
Projekt konnte auch in einem ausgewählten
5er Team realisiert werden, da wir(die die wirklich effizient gearbeitet haben)
immer warten mussten bzw. dann selber die Arbeit erledigten. Die
Teammitglieder, welche nichts/sehr wenig beigetragen haben, nennen wir
Potatoes.

Bei Projektstart direkt das .gitignore
richtig aufsetzen und keine Editordaten hochladen. 

Ressourcen müssen von Anfang an in der
richtigen Grössen hochgeladen werden, wir haben jetzt das Problem, dass des
Repo über 200MB gross ist, da immer wieder die Bilder neu gespeichert wurden.
Tatsächliche src grösse 20MB.


