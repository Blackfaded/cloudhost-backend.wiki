## Docker

Docker nimmt einen Großen Anteil im Cloudhost System ein.  
Für jede Nutzerapplikation wird ein Dockercontainer erstellt und nach außen über Traefik verfügbar gemacht.  
Die Mongo Datenbank und der Mongo-Express Service des Nutzers sind ebenfalls in Dockercontainern gehostet.  
Dies hat den Vorteil, dass Nutzernetzwerke erstellt, Applikationen gecached und eine einheitliche Umgebung geschaffen werden können.
Das Front- und Backend des Cloudhost-Systems, Portainer und Traefik selber sind ebenfalls in Dockercontainern bereitgestellt um einheitlich auf verschiedenen Systemen deployed werden zu können.