[Home](https://github.com/Haering97/GDWWS1819HaeringHammerGuenthner/wiki)

Projektidee V1.0
Die Idee für unser Projekt war es einen Dienst bereitzustellen der mehrere GPS Koordinaten als Input bekommt und darauf basierend eine Route ausgibt mit zugehörigen Informationen wie z.B. Wetter Daten, oder ob passende Sitzgelegenheiten auf dem Weg zu finden sind. Auch möglich ist es dazu noch die durchschnittliche Wander- Radfahrzeit anzugeben. 

Zu den Sitzgelegenheiten kann man sich auch noch genauere Information anfordern:
* Ein Bild von der Aussicht
* ob eine Überdachung vorhanden ist oder nicht
* ob Mülleimer vorzufinden sind
* in welchem Zustand sich die Bank befindet
* für wie viele Personen Platz ist


Projektidee V2.0

Aus dem Grund, dass wir keine Daten zu den Bänken haben, haben wir unseren Fokus geändert.
Dieser liegt jetzt auf der Domäne der Wanderer. Hier sollen passende Orte, wie Aussichtspunkte, für die jeweilige Route angezeigt werden, die der Wanderer daraufhin besuchen kann.

Weil Koordinaten in Längen- und Breitengrad angegeben sind wollen wir eine API einbinden, welche zu Städtename die passenden Längen- und Breitengrad ausgibt. Mit diesen soll dann die Route berechnet werden.

Und zu den Einzelnen Koordinaten auf der Route wird gecheckt, ob es POI´s in einem bestimmten Radius gibt.