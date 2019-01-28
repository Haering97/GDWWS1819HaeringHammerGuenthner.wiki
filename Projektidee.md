[Home](https://github.com/Haering97/GDWWS1819HaeringHammerGuenthner/wiki)

# Projektidee V1.0

Die Grundidee war ein Dienst für Wanderer, Jogger, Fahrradfahrer und weitere, der mehrere Geo Koordinaten als Input einliest und darauf basierend eine geeignete Route ausgibt. Die Route soll weitere Informationen ausgeben, wie zum Beispiel den Standort der Sitzgelegenheiten, die auf der Route liegen. Diese Infos sollen dem User während der Wanderung zur Verfügung stehen, um eine mögliche Pause bei einer Sitzbank einzulegen. Zusätzlich sollten die Wetterdaten für die jeweilige Route für den User verfügbar sein. Der Hauptfokus war auf den Sitzgelegenheiten. Diese sollten noch weitere Infos bieten: 

Zu den Sitzgelegenheiten stehen noch weitere Informationen zur Verfügung:
* Ein Bild von der Aussicht
* Bild der Sitzgelegenheit 
* ob eine Überdachung vorhanden ist oder nicht
* ob Mülleimer vorzufinden sind
* Zustand der Bank
* Größe der Bank 
* Status der Bank: frei oder besetzt 



# ## Projektidee V2.0

Aus dem Grund, dass wir keine Daten zu den Bänken haben, haben wir unseren Fokus geändert. Dieser liegt jetzt auf der Domäne der Wanderer. Der Wanderer kann seinen Startpunkt und seinen gewünschten Zielpunkt eingeben, anschließend wird die geeignete Route berechnet. Weil Koordinaten in Längen- und Breitengrad angegeben sind, wollen wir eine API einbinden, welche zu Städtename die passenden Längen- und Breitengrad ausgibt. Die Route soll sich auf Wanderwege in Waldgebieten konzentrieren. Zudem gibt es Points of Interest, die dem Nutzer Orte anzeigen, die für ihn vielleicht interessant sind. Das können Aussichtspunkte, Naturschutzgebiete, Denkmäler, Touristen Attraktionen, Parks und weiteres sein. Diese Orte kann der Wanderer oder eine Wandergruppe besuchen, um dort eine Pause einzulegen oder etwas Interessantes anschauen zu können. Es werden nur die Point of Interest angezeigt, die auf der Route in einem bestimmten Radius liegen. Es wird für jede einzelne Koordinate, die auf der Route liegt, geprüft, ob es POI´s in einem bestimmten Radius gibt. 
