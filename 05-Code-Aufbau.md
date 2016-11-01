# MVC & Layers
Unsere Implementation orientiert sich nach dem MVC-Prinzip und hat sich somit in 3 Layers aufgeteilt.
* Data / Model
* Business Logic / Controller
* GUI / View

## Softwarestruktur
### Controller
Hier werden alle Controller reingelegt welche effektiv an der Business-Logik teilnehmen.
### Exception
Hier werden alle Exceptionklassen eingepflegt welche von uns kreiert werden.
### Handler
Im Package Handler werden alle Eventhandler abgelegt welche auf Benutzereingaben reagieren GUI
### Message
Hier werden alle Klassen für die Übermittlung von Feedback-Informationen an den Benutzer abgelegt.
### Model
Hier werden die Klassen abgelegt welche für die Datenhaltung zuständig sind oder für die Datenmanipulation bzw. Datentransfer.
### org.datacontract.schemas...
Durch die Erstellung des Web Serviceclients wurden 3 Klassen generiert welche die Daten der Datenbank repräsentieren.
### org.tempuri
Die Klassen für die Http-Requests welche notwendig sind für die Kommunikation mit dem Datenbankserver.
### View
Hier kommen alle Klassen und Dateien hinein welche für das GUI nötig sind hinein. (Nur anzeige)
### Whitebox
Im Whitebox-Package kommen alle JUnit Tests hinein.
