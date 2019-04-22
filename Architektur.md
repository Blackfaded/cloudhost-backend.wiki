# Services

Das Cloudhost System besteht aus drei Services und einem zusätzlichen externen Service (Gitlab), der vom System entkoppelt gehostet werden kann.  
* Traefik (reverse Proxy)
* NGINX (liefert statisches Frontend aus)
* Express Server (API)


Bei Aufruf von [https://cloudhost.hsrw.eu](https://cloudhost.hsrw.eu) liefert NGINX das Frontend aus.  
Das Frontend kann mit der dem Express-Server über [https://api.cloudhost.hsrw.eu](https://api.cloudhost.hsrw.eu) kommunizieren.  
Das Backend kommuniziert mit dem [HSRW Gitlab-Server](https://git.hsrw.eu) um den Nutzer zu authentifizieren.  

![Service_Communication](uploads/ecbed610d4017890df3bea2d79a2b43f/Service_Communication.png)


Die URLs werden von Traefik aufgelöst und an die jeweiligen Dienste weitergeleitet.
![traefik-architecture.svg](uploads/902c70c46cd72c38c25ba59f6eea8c71/traefik-architecture.svg) 


# Backend

## Setup
Siehe [Setup](https://git.hsrw.eu/cloudhost/cloudhost-backend/wikis/Setup)

## Traefik (reverse Proxy)

Traefik ist ein reverse Proxy, der dynamisch zur Laufzeit konfiguriert werden kann.
Seine Aufgabe im Cloudhost System ist es, die verschiedenen Services zu verwalten und Nutzercontainer öffentlich verfügbar zu machen.  

Traefik kann Docker-Container zur Laufzeit über [Docker-Labels](https://docs.docker.com/engine/reference/builder/#label), die die Metadaten des Containers darstellen, aus dem Internet verfügbar machen. 

### Beispiel
```yaml
   - 'traefik.enable=true' # Der Container wird von Traefik erkannt und seine Labels werden verarbeitet
   - 'traefik.backend=cloudhost-API' # Name des Services im Traefik UI
   - 'traefik.docker.network=traefik' # Der Container wird zum Dockernetzwerk 'traefik' hinzugefügt um mit anderen Services in diesem Netzwerk zu kommunizieren
   - 'traefik.frontend.rule=Host:api.cloudhost.hsrw.eu' # Öffentlich verfügbare Adresse des Containers. (Traefik macht diesen Container unter der URL 'api.cloushost.hsrw.eu' verfügbar
   - 'traefik.port=3000' # Interner Port des Containers. Traefik leitet die öffentliche Adresse auf diesen Port im Container weiter
```


##Login/Authentication

![Copy_of_Login.svg](uploads/dbf9e56cee6b33c281be41e849adfa33/Copy_of_Login.svg)
### OAuth2
    * Gitlabs OAuth2
    * Passport (JWT)
    * MongoDB
    * Docs
    * Portainer
* Gitlab
* Docker
    * Dockerfile for usercontainers
    * Images
    * Netzwerke
* Applikationen
* Datenbank
* Logs (winston)


Frontend

* http requests


* Server startup

* Local development requirements
    * etc/hosts file
    * variables


