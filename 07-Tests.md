# Testing
Wir legen viel Wert auf eine reibungslose, erste Benutzererfahrung mit unserer Applikation. Um dies zu gewährleisten führen wir sowohl ein Whitebox/- als auch ein Blackbox/-Testing parallel mit. Zusätzlich achten wir darauf das Prinzip des Test-Driven-Development zu nutzen.

## JUnit
Da wir sieben Entwickler sind und die Implementierungsarbeiten einerseits sehr voneinander getrennt sind, ist paradoxerweise auch genau das gegenteil der Fall. Dies geschieht wenn sich mehrere Klassen miteinander kreuzen. Um "beim anderem rumbasteln/reparieren" zu verhindern, muss jedes Mitglied immer zu jeder Klasse eine JUnit Klasse mit-implementieren.

## Blackbox (GUI)
Da eine grafische Benutzeroberfläche schwer mit JUnit Tests getestet werden kann, haben wir uns hier für das Blackboxtesting entschieden. Es werden alle möglichen Benutzereingaben in einem Protokoll vorgegeben und verschiedene Benutzer müssen dies durchführen und abweichende Ergebnisse aufschreiben.