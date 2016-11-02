# Throw throw application to User
Da unsere Applikation einer "Pullmethodik" folgt und anhand von Benutzereingaben entsprechend reagiert, werden die entstandenen Fehler innerhalb der Applikation unverzüglich gemeldet, dies geschieht benutzerfreundlich und informierend.

## Try & Catch
Wir arbeiten mit vielerlei Try & Catch Methoden und gewährleisten somit eine erfolgreiche Abschlusslieferung einer oder mehrerer Funktionen. Hierfür werfen wir eigene Exception-Klassen mit einem Parameter welcher die Art der Meldung klassifiziert.

* s -> Success/Erfolg
* i -> Info/Info
* w -> Warning/Warnung
* e -> Error/Fehler

## Exceptionklassen
Unsere Exceptionklassen erben von der normalen Exceptionklasse und verfügen über einen Text welcher den aufgetretenen Fehler/Fall genauer beschreiben. Diese werden von den genutzten Objekten weiter nach oben geworfen bis Sie das GUI abfangen kann. Somit können auch Klassen untereinander eventuelle Fehler frühzeitig erkennen und reagieren. 

## Die Message Klasse
Das GUI verfügt somit über die Möglichkeit mit der Messageklasse inklusive Exceptionklasse benutzerfreundliche Meldungen anzuzeigen. 