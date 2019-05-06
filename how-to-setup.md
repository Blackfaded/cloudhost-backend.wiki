# Generelles


## Vorraussetzungen

Um das Cloudhost in Betrieb zu nehmen müssen folgende Tools installiert sein:
* [Docker und Docker-compose](https://www.docker.com/)
* [Node.js und npm](https://nodejs.org/en/url)
* [Git](https://git-scm.com/)

## Struktur

Das Cloudhost-System ist in drei Komponenten unterteilt
* [Reverse Proxy (Traefik)](https://git.hsrw.eu/cloudhost/cloudhost-docker)
* [Frontend](https://git.hsrw.eu/cloudhost/cloudhost-backend)
* [Backend ](https://git.hsrw.eu/cloudhost/cloudhost-frontend)


Zum Inbetriebnehmen des Cloudhosts müssen die Komponenten separat gestartet werden.  
Die Reihenfolge spielt dabei keine Rolle, es empfiehlt sich jedoch die Dienste in der Reihenfolge wie oben angegeben zu starten.  
Wie die Dienste gestartet werden wird weiter unten nach der Einrichtung aller Dienste beschrieben.

Wie die verschiedenen Umgebungen aufgesetzt werden ist hier zu sehen:

* [Development](how-to-setup/Development)
* [Staging](how-to-setup/Staging)
* [Production](how-to-setup/Production)