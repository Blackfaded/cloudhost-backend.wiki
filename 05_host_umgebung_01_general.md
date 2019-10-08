# Generelles


## Vorraussetzungen

Um das Cloudhost in Betrieb zu nehmen müssen folgende Tools auf dem Host installiert sein:
* [Docker v18+ und Docker-compose v1.23+](https://www.docker.com/)
* [Node.js 10+ und npm 6.4.1+](https://nodejs.org/en/url)
* [Git](https://git-scm.com/)

## Struktur

Das Cloudhost-System ist in drei Docker-Stacks unterteilt
* [Reverse Proxy (Traefik)](https://github.com/Blackfaded/cloudhost-docker)
* [Backend](https://github.com/Blackfaded/cloudhost-backend)
* [Frontend](https://github.com/Blackfaded/cloudhost-frontend)


Zum Inbetriebnehmen des Cloudhosts müssen die Stacks separat gestartet werden.  
Die Reihenfolge spielt dabei keine Rolle, es empfiehlt sich jedoch die Dienste in der Reihenfolge wie oben angegeben zu starten.  
Wie die Dienste gestartet werden wird weiter unten nach der Einrichtung aller Dienste beschrieben.

Wie die verschiedenen Umgebungen aufgesetzt werden ist hier zu sehen:

* [Development](05_host_umgebung_02_development)
* [Staging](05_host_umgebung_03_staging)
* [Production](05_host_umgebung_04_production)