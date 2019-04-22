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









Backend

* Setup
    * Environment variables
* Traefik (reverse Proxy)
* Login/Authentication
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


