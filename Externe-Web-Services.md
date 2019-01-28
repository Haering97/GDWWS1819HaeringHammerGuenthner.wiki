[Home](https://github.com/Haering97/GDWWS1819HaeringHammerGuenthner/wiki)

## Openrouteservice

Da eine Route berechnet werden soll, die man selbst auswählen kann, benötigt man einen externen Web Map Service. Dieser berechnet die Distanz, die Höhen - und Tiefenmeter, die Luftlinie und gibt Auskunft über die Points of Interest, die in einem bestimmten Radius auf der Route liegen. Hier wurde der Service Openrouteservice implementiert, der auf OpenStreetMap basiert. Das Projekt OpenStreetMap hat das Ziel eine freie Weltkarte zu erschaffen, die jeder weiter vergrößern und aktualisieren kann.  Die Daten darf jeder lizenzkostenfrei einsetzen und beliebig weiterverarbeiten, ein Vorteil für unser Projekt. Zudem gibt es speziell Karten für Wanderer und Reiter, die sich auf Waldgebiete konzentrieren. Des Weiteren bietet OpenStreetMap die Geodaten und somit können die Karten individuell verändert und flexibel genutzt werden, es ist adäquat für unser Projekt. 


## Opencagedata

Um zu ermöglichen, dass der User jeweils den Startpunkt und den Endpunkt der Route in Form von Strings eingeben kann, und nicht in Form von Geo Koordinaten, nutzen wir den Service Opencagedata. Hier werden die geographischen Koordinaten in Orte, Gebiete und Städte transformiert, sodass der User diese einfach eingeben kann. Somit ist diese API relevant für unser Projekt und stellt die kostengünstige Variante dar.


## Accuweather

Weil wir die aktuellen Wetterdaten ausgeben wollen, die das Wetter für die ausgewählte Route anzeigen, müssen wir auch hier einen externen Web Service implementieren. Es wird Accuweather genutzt, das Wetterdaten auch explizit für Points of Interest anbietet. Zudem werden immer Daten zu den aktuellen Bedingungen, Warnungen und stündlichen Berichten bereitgestellt. 