[Home](https://github.com/Haering97/GDWWS1819HaeringHammerGuenthner/wiki)

# Code

Einer der wichtigsten Bestandteile unseres Codes sind Promises, da wir auf bestimmte Ergebnisse warten müssen.
Um die Übersicht über unseren Code zu behalten ( hat nicht geklappt ) haben wir den Code aufgeteilt und als Modul/Klasse in die Express App importiert.
Die Daten ( Routen und Point of Interests ) werden als lokale JSON Dateien gespeichert.
Um die Daten zu speichern benutzen wir das File System Modul von Node.js.
Bisher haben wir : 
* Main App
* Router
* Eine Klasse die sich um das fetchen der URLs kümmert 
* Eine Klasse für unsere Point of Interests