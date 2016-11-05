# Verwendete Bibliotheken/Ressourcen
In diesem Abschnitt werden die wichtigsten Bibliotheken & Ressourcen erläutert welche wir in diesem Projekt verwendet haben. Alle aufzulisten würde den Rahmen sprengen und keinen Mehrwert für den Leser liefern.

## JDK 1.8.0_101
Wir haben uns zu Projektanfang für die aktuellste Java-Version entschieden und somit den JDK mit der Versionsnummer 1.8.0_101 genutzt.<br>
JDK : http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

## Junit-4.12 + Junit-4.12-javadoc / hamcrest-junit-2.0.0.0 + org.hamcrest.core_1.3.0
Um unser die Anforderungen zu erfüllen welche wir zu Anfang des Projekts gesetzt hatten bezüglich des Whitebox-Testings, haben wir die Bibliotheken Junit/Junit-Javadoc und Hamcrest-Junit implementiert. Diese sind dafür zuständig die JUnit Tests durchführen zu können und zusätzlich eine Javadoc generieren zu können.<br>
Junit : https://github.com/junit-team/junit4/releases <br>
Hamcrest : http://search.maven.org/#search|gav|1|g:"org.hamcrest"a:"hamcrest-core"

## Apache Tomcat Server
Da eine Https Verbindung zum Datenbankserver gegeben sein muss, haben wir uns für die Bibliothek des Apaches entschieden. Hierfür nutzen wir einen Tomcat Server um mit dem Datenbankserver kommunizieren zu können. Die Verbindung wurde mit einem Web Service Client implementiert.
Apache : https://commons.apache.org/proper/commons-logging/download_logging.cgi

## Dropbox-Core-SDK
Unsere Applikation unterstützt die API von Dropbox. Somit ist es verständlich, dass wir deren Bibliothek ebenfalls eingebunden haben.
Dropbox Core : https://www.dropbox.com/developers-v1/core/sdks/java

## JFoenix
Wir haben sehr viel Wert auf gutes Design und gute Benutzerfreundlichkeit gelegt. Um dies gewährleisten zu können ohne allzu übertriebenem Aufwand, entschieden wir uns die Bibliothek jfoenix.jar mit in die GUI-Entwicklung einzubinden.
JFoenix : https://github.com/jfoenixadmin/JFoenix

