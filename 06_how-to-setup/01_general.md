# Generelles


## Vorraussetzungen

Um das Cloudhost in Betrieb zu nehmen müssen folgende Tools auf dem Host installiert sein:
* [Docker v18+ und Docker-compose v1.23+](https://www.docker.com/)
* [Node.js 10+ und npm 6.4.1+](https://nodejs.org/en/url)
* [Git](https://git-scm.com/)

## Struktur

Das Cloudhost-System ist in drei Docker-Stacks unterteilt
* [Reverse Proxy (Traefik)](https://git.hsrw.eu/cloudhost/cloudhost-docker)
* [Backend](https://git.hsrw.eu/cloudhost/cloudhost-backend)
* [Frontend](https://git.hsrw.eu/cloudhost/cloudhost-frontend)


Zum Inbetriebnehmen des Cloudhosts müssen die Stacks separat gestartet werden.  
Die Reihenfolge spielt dabei keine Rolle, es empfiehlt sich jedoch die Dienste in der Reihenfolge wie oben angegeben zu starten.  
Wie die Dienste gestartet werden wird weiter unten nach der Einrichtung aller Dienste beschrieben.

Wie die verschiedenen Umgebungen aufgesetzt werden ist hier zu sehen:

* [Development](how-to-setup/02_development)
* [Staging](how-to-setup/03_staging)
* [Production](how-to-setup/04_production)