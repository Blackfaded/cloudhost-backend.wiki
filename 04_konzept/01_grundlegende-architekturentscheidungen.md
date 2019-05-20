# Auswahl des Technologiestacks

Zu Beginn des Projektes wurde evaluiert, welche Anforderungen das Projekt hat und dementsprechend ein Stack ausgewählt und zusammengestellt um die Anforderungen zu realisieren.

Folgende Technologien wurden benötigt:
- Statischer Fileserver, der die Frontend-Dateien ausliefert
- Dynamisches Backend als API Schnittstelle
- Datenbank zur persistenten Speicherung von Daten
- Reverse Proxy um Dienste unter einer Domain verfügbar und die Nutzercontainer erreichbar zu machen
- Virtualisierung des Systems um dieses auf allen Hosts deployen zu können



Resultierend besteht das Cloudhost System aus fünf Docker-Services und einem zusätzlichen externen Service (Gitlab), der vom System entkoppelt gehostet werden kann.  

* [NGINX (liefert statisches Frontend aus)](05_implementierung/06_frontend)
* [Express Server (API)](05_implementierung/07_express)
* [MySQL Datenbank](05_implementierung/05_datenbank)
* [Traefik (reverse Proxy)](05_implementierung/04_traefik)
* [Portainer (Dient der Verwaltung von Docker-Containern)](architektur/portainer)

## Kommunikation der Services untereinander

Die URLs der Nutzerapplikationen, sowie die des Cloudhosts selber werden von Traefik aufgelöst und an die jeweiligen Dienste weitergeleitet.  
Bei Aufruf von [https://cloudhost.hsrw.eu](https://cloudhost.hsrw.eu) liefert ein NGINX-Server das statische Frontend aus.  
Das Frontend kann mit der dem Express-Server über [https://cloudhost.hsrw.eu/api](https://cloudhost.hsrw.eu/api) kommunizieren.  
Das Backend kommuniziert mit dem [HSRW Gitlab-Server](https://git.hsrw.eu) um den Nutzer zu authentifizieren.   
Bei Aufruf von [https://cloudhost.hsrw.eu/portainer](https://cloudhost.hsrw.eu/portainer) liefert Traefik den Portainer-Service aus, der sich gegen das Cloudhost-Backend autentifiziert. 
Nutzercontainer werden von Traefik über die URL `https://cloudhost.hsrw.eu/username/appname` erreichbar gemacht. 

![Service_Communication](uploads/ecbed610d4017890df3bea2d79a2b43f/Service_Communication.png)





Siehe [Traefik](architektur/traefik)

## Gitlab

Das Cloudhost System setzt eine externe Gitlab Instanz vorraus. Diese dient zur Authentifizierung des Nutzers und zum Hosten der Nutzer Repositories. Die Applikationen, die im Cloudhost gehostet werden können müssen alle in einem Gitlab Repository liegen, da das System sich die Applikationen von dort holt und anschließend baut.


