# MVC & Layers
Unsere Implementation orientiert sich nach dem MVC-Prinzip und hat sich somit in 3 Layers aufgeteilt.
* Data / Model
* Business Logic / Controller
* GUI / View

## Softwarestruktur
**Controller**
Hier werden alle Controller reingelegt welche effektiv an der Business-Logik teilnehmen.
**Exception**
Hier werden alle Exceptionklassen eingepflegt welche von uns kreiert werden.
**Handler**
Im Package Handler werden alle Eventhandler abgelegt welche auf Benutzereingaben reagieren GUI
**Message**
Hier werden alle Klassen für die Übermittlung von Feedback-Informationen an den Benutzer abgelegt.
**Model**
