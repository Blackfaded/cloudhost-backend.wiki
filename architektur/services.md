# Services

Das Cloudhost System besteht aus vier Docker-Services und einem zusätzlichen externen Service (Gitlab), der vom System entkoppelt gehostet werden kann.  
* [Traefik (reverse Proxy)](architektur/traefik)
* [NGINX (liefert statisches Frontend aus)](architektur/frontend)
* [Express Server (API)](architektur/express)
* [Portainer](architektur/portainer)

## Kommunikation der Services untereinander

Bei Aufruf von [https://cloudhost.hsrw.eu](https://cloudhost.hsrw.eu) liefert ein NGINX-Server das statische Frontend aus.  
Das Frontend kann mit der dem Express-Server über [https://cloudhost.hsrw.eu/api](https://cloudhost.hsrw.eu/api) kommunizieren.  
Das Backend kommuniziert mit dem [HSRW Gitlab-Server](https://git.hsrw.eu) um den Nutzer zu authentifizieren.   
Bei Aufruf von [https://cloudhost.hsrw.eu/portainer](https://cloudhost.hsrw.eu/portainer) liefert Traefik den Portainer-Service aus, der sich gegen das Cloudhost-Backend autentifiziert.  

![Service_Communication](uploads/ecbed610d4017890df3bea2d79a2b43f/Service_Communication.png)



Die URLs der Nutzerapplikationen, sowie die des Cloudhosts selber werden von Traefik aufgelöst und an die jeweiligen Dienste weitergeleitet.  

Siehe [Traefik](architektur/traefik)

## Gitlab

Das Cloudhost System setzt eine externe Gitlab Instanz vorraus. Diese dient zur Authentifizierung des Nutzers und zum Hosten der Nutzer Repositories. Die Applikationen, die im Cloudhost gehostet werden können müssen alle in einem Gitlab Repository liegen, da das System sich die Applikationen von dort holt und anschließend baut.
