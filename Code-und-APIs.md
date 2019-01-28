# Code

Einer der wichtigsten Bestandteile unseres Codes sind Promises, da wir auf bestimmte Ergebnisse warten müssen.
Um die Übersicht über unseren Code zu behalten ( hat nicht geklappt ) haben wir den Code aufgeteilt und als Modul/Klasse in die Express App importiert.
Die Daten ( Routen und Point of Interests ) werden als lokale JSON Dateien gespeichert.

# API

Die erste API ist die von opencagedata und ermöglicht es Ortsnamen in Längen/- und Breitengrade umzuwandeln.
Mit diesen Daten können wir von der openrouteservice API eine Route zwischen 2 Punkten berechnen lassen.
Beide APIs stellen noch weitere Informationen zur Verfügung die sehr nützlich sind.