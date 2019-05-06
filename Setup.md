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

# Entwicklungsumgebung


Zunächst müssen die Repositories gepullt werden.
```bash
mkdir cloudhost
git clone https://git.hsrw.eu/cloudhost/cloudhost-docker.git
git clone https://git.hsrw.eu/cloudhost/cloudhost-backend.git
git clone https://git.hsrw.eu/cloudhost/cloudhost-frontend.git
```

## Umgebungsvariablen

In den [Cloudhost Backend](https://git.hsrw.eu/cloudhost/cloudhost-backend) und [Cloudhost Frontend](https://git.hsrw.eu/cloudhost/cloudhost-frontend) Projekten liegt jeweils eine `.env.example` Datei, die als Template für ein `.env.development` File dient.  
Im root Verzeichnis muss eine `.env.development` Datei erstellt werden und der Inhalt der `.env.example` Datei in diese Datei kopiert werden. Hier werden alle benötigten Umgebungsvariablen festgelegt.
Im Projekt [Cloudhost Docker](https://git.hsrw.eu/cloudhost/cloudhost-docker) liegt eine `.env` Datei, die ebenfalls ausgefpllt werden muss.

### Beispiel Backend
```bash
## DEVELOPMENT ENV FILE

# the gitlab instance domain WITH trailing slash
GITLAB_DOMAIN=https://git.hsrw.eu/

# the cloudhost app id privided by gitlab
GITLAB_APP_ID=12345 

# the cloudhost app secret provided by gitlab
GITLAB_APP_SECRET=secret

# mysql data
MYSQL_ROOT_PASSWORD=admin
MYSQL_DATABASE=cloudhost
MYSQL_USER=cloudhost
MYSQL_PASSWORD=cloudhost

JWT_SECRET=secret


FRONTEND=http://cloudhost.localhost
BACKEND=http://192.168.16.4:3000 # Zur Ermittlung der IP muss lokal mit 'docker inspect cloudhost-backend' die IP des Backend Containers ermittelt werden. In der Produktivumgebung ist dies nicht notwendig, da das Backend über das Internet erreichbar sein wird
```

### Beispiel Frontend
```bash
## DEVELOPMENT ENV FILE

# the backend url
VUE_APP_BACKEND_URL=http://api.cloudhost.locahost

VUE_APP_DOMAIN=http://cloudhost.localhost
```

### Beispiel Docker
```bash
FRONTEND_URL=cloudhost.localhost
BACKEND_URL=cloudhost.localhost/api
PROTOKOL=http
```

## Konfiguration des Hosts Files
Damit der Dienst lokal erreichbar ist muss das Hostfile des System konfiguriert werden.  
Dies hängt vom `.env` File ab. Damit der Browser das Cloudhost lokalisieren kann muss in diesem File die lokale Cloudhost-Adresse auf die localhost IP gemappt werden.  

Unter Windows befindet sich die Datei in `C:\Windows\System32\drivers\etc\hosts` und unter Unix Systemen unter `/etc/hosts`. Der Editor muss als Administrator ausgeführt werden, damit Schreibrechte vorhanden sind (Unter Unix System mit sudo, unter Windows mit Rechtsklick und als Administrator ausführen).

### Beispiel der Hostsdatei mit oben beschriebenem `.env.development` File
```bash
# ... In der Datei stehen wahrscheinlich schon Einträge. Dann einfach folgendes hinten ran hängen
127.0.0.1 cloudhost.localhost
127.0.0.1 api.cloudhost.localhost
```


## Inbetriebnahme in der Entwicklungsumgebung

Zum Inbetriebnehmen muss zunächst in das `cloudhost-docker` Projekt navigiert werden und der Befehl `docker-compose up` ausgeführt werden. Dies fährt den Reverse-Proxy(Traefik) und Portainer hoch.  
Anschließend navigiert man zum `cloudhost-backend` Projekt und führt `npm run docker:dev` aus.  
Danach navigiert man zum `cloudhost-front` Projekt und führt ebenfalls `npm run docker:dev` aus.


Das Frontend ist nun unter `cloudhost.localhost` und das Backend unter `cloudhost.localhost/api` verfügbar


# Produktiv- und Staging-Umgebung

## SSH
Über ssh muss man sich zunächst mit dem jeweiligen Server verbinden.  
Die Adresse für den Staging Server lautet `staging.cloudhost.hsrw.eu`,
die Adresse für den Production Server lautet `cloudhost.hsrw.eu`.  
Das Passwort muss bei Herrn Prof. Richter erfragt werden.

## Konfiguration des Hosts Files
Damit der Dienst lokal erreichbar ist muss das Hostfile des System konfiguriert werden.  
Dies hängt vom `.env` File ab. Damit der Browser das Cloudhost lokalisieren kann muss in diesem File die lokale Cloudhost-Adresse auf die localhost IP gemappt werden.  

Unter Windows befindet sich die Datei in `C:\Windows\System32\drivers\etc\hosts` und unter Unix Systemen unter `/etc/hosts`. Der Editor muss als Administrator ausgeführt werden, damit Schreibrechte vorhanden sind (Unter Unix System mit sudo, unter Windows mit Rechtsklick und als Administrator ausführen).
Anschließend müssen die Repositories gepullt werden.
```bash
cd ~
mkdir cloudhost
git clone https://git.hsrw.eu/cloudhost/cloudhost-docker.git
git clone https://git.hsrw.eu/cloudhost/cloudhost-backend.git
git clone https://git.hsrw.eu/cloudhost/cloudhost-frontend.git
```


## Umgebungsvariablen

Auch hier muss eine neue Datei namens `.env.production` oder `.env.staging` angelegt werden und der Inhalt der `.env.example` Datei in diese kopiert werden.

### Beispiel Backend
```bash
## PRODUCTION ENV FILE

# the gitlab instance domain WITH trailing slash
GITLAB_DOMAIN=https://git.hsrw.eu/

# the cloudhost app id privided by gitlab
GITLAB_APP_ID=12345 

# the cloudhost app secret provided by gitlab
GITLAB_APP_SECRET=secret

# mysql data
MYSQL_ROOT_PASSWORD=admin
MYSQL_DATABASE=cloudhost
MYSQL_USER=cloudhost
MYSQL_PASSWORD=cloudhost

JWT_SECRET=secret


FRONTEND=http://cloudhost.hsrw.eu
BACKEND=http://api.cloudhost.hsrw.eu
```

### Beispiel Frontend
```bash
## DEVELOPMENT ENV FILE

# the backend url
VUE_APP_BACKEND_URL=http://api.cloudhost.hsrw.eu

VUE_APP_DOMAIN=http://cloudhost.hsrw.eu
```