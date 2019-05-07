# Services

Das Cloudhost System besteht aus drei Docker-Services und einem zusätzlichen externen Service (Gitlab), der vom System entkoppelt gehostet werden kann.  
* Traefik (reverse Proxy)
* NGINX (liefert statisches Frontend aus)
* Express Server (API)


Bei Aufruf von [https://cloudhost.hsrw.eu](https://cloudhost.hsrw.eu) liefert NGINX das Frontend aus.  
Das Frontend kann mit der dem Express-Server über [https://cloudhost.hsrw.eu/api](https://cloudhost.hsrw.eu/api) kommunizieren.  
Das Backend kommuniziert mit dem [HSRW Gitlab-Server](https://git.hsrw.eu) um den Nutzer zu authentifizieren.  

![Service_Communication](uploads/ecbed610d4017890df3bea2d79a2b43f/Service_Communication.png)



Die URLs der Nutzerapplikationen, sowie die des Cloudhosts selber werden von Traefik aufgelöst und an die jeweiligen Dienste weitergeleitet.
Siehe [Traefik](architektur/traefik)
