Die Hochschule Rhein-Waal verfügt über eine Hostinglösung für studentische Node.js Projekte, die von Studierenden im Modul Webentwicklung im Wintersemester 2017/2018 angefertigt wurde.  
Dieser Software liegt jedoch ein veraltetes Technologiestack zugrunde, das nicht gut erweiterbar ist.  
Serverseitig werden Templates mit der Templateengine PUG gerendert und an den Client gesendet.  
Möchte der Nutzer nun dynamisch den Content seiner Anwendung ändern indem er z.B. ein Projekt aus einem GitRepository hinzufügt muss der Server die Anfrage verarbeiten und jedes mal die komplette Seite neu an den Client ausliefern. Dies ist sehr ineffizient was die Antwortzeit, sowie die Antwortgröße des Servers betrifft.  
Moderne Technologiestacks nutzen das Prinzip der sogenannten Single Page Applications (SPA).  
Hierbei wird beim initialen Laden der Anwendung das Frontend ausgeliefert und über AJAX Calls werden lediglich Daten, die benötigt oder verändert werden sollen aber das Netzwerk geschickt. So bleibt die Antwortzeit niedriger und es kommt weniger Datenvolumen auf.  
Zudem lassen sich so wiederverwendbare Schnittstellen auf dem Server erstellen um die Redundanz von Programmcode zu eliminieren, da mehrere Frontendservices auf die gleiche Backend-Ressource zugreifen können.  

Desweiteren nutzt besagte Lösung eine nicht relationale Datenbank - MongoDB - die Daten in sogenannten Collections in einer JSON Stuktur speichert. Um relationale Daten, wie z.B. die Projekte eines Nutzers abzubilden werden diese in der Regel mit im Nutzerobjekt gespeichert.  
Möchte man alle Projekte unabhängig eines Nutzers sehen muss durch alle Nutzer samt Projekten iteriert werden.  
Die freie Struktur von nicht-relationalen Datenbanken kann auch die Konsistenz der Daten beeinträchtigen.  


Desweiteren hat die Anwendung kein einheitliches Fehlermanagement implementiert. Einige Fehler werden in der Anwendung bisher sehr rudimentär abgefangen, sodass der Server nicht immer stabil läuft und die Verfügbarkeit des Services stark eingeschränkt sein kann. Hier sollte der Fokus darauf gelegt werden die Anwendung stabil zu halten und das Fehlerlogging zu optimieren.