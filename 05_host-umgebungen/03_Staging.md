# Staging-Umgebung

Zum Hosten der Staging Umgebung wurde durch die Hochschul-IT ein virtueller Server mit folgenden Spezifikationen angelegt:
- Hostname: kam-999-037
- Public IP: 193.175.200.236
- CPU: 2x
- RAM: 8GB
- HDD: 40GB
- OS: Ubuntu 18.04. Server
- Username: hsrwadmin
- PW: Bei Prof. Richter erfragen

Die Ports 80 und 443 sind aus dem Internet aus erreichbar. Der Port 22 zum Verbinden des SSH-Clients ist bis zum 18.06.2019 geöffnet. Anschließend ist ein Zugriff nur noch über VDI Access der Hochschule möglich.


Auf dem frisch aufgesetzten Staging-Server wurden folgende Dienste installiert:
* [Docker v18+ und Docker-compose v1.23+](https://www.docker.com/)
* [Node.js 10+ und npm 6.4.1+](https://nodejs.org/en/url)
* [Git](https://git-scm.com/)

Diese Dienste sind Notwendung um das Cloudhost-System in Betrieb zu nehmen.  
Bei einem Hostwechsel müssen diese Dienste also neu installiert werden.

## ssh
Auf den Server kann sich mittels SSH verbunden werden. In Unix-System geschieht dies mit dem Befehlt `ssh hsrwadmin@193.175.200.236` oder mit `ssh hsrwadmin@staging.cloudhost.hsrw.eu`

Die Domains `staging.cloudhost.hsrw.eu` und `api.staging.cloudhost.hsrw.eu` verweisen beide auf die IP `193.175.200.236`.


## Konfiguration des Hosts Files
Damit der Server die Subdomains von `hsrw.org` auflösen kann muss das Hostfile des System konfiguriert werden.   

Dieses befindet sich auf dem System unter `/etc/hosts`.
Mit `sudo nano /etc/hosts` kann die Datei bearbeitet und folgende Einträge ergänz werden, sofern diese nicht vorhanden sind:

```
# Staging Server
10.2.16.53 git.hsrw.eu
10.2.16.58 staging.cloudhost.hsrw.eu
```


Anschließend ist der Git-Dienst auf dem Server erreichbar und es müssen die Repositories gepullt werden.
```bash
cd ~
mkdir cloudhost
git clone https://git.hsrw.eu/cloudhost/cloudhost-docker.git
git clone https://git.hsrw.eu/cloudhost/cloudhost-backend.git
git clone https://git.hsrw.eu/cloudhost/cloudhost-frontend.git
```


## Umgebungsvariablen
In den Projekten [Frontend](https://git.hsrw.eu/cloudhost/cloudhost-frontend) und [Backend](https://git.hsrw.eu/cloudhost/cloudhost-backend) muss jeweils eine `.env.staging` Datei angelegt werden. Es liegt bereits eine `.env.example` Datei in den Verzeichnissen, die mit `cm .env.example .env.staging` kopiert werden kann.  
Anschließend müssen die jeweiligen Variablen befüllt werden.

### Beispiel Backend
```bash
## STAGING ENV FILE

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

# JWT signing secret
JWT_SECRET=secret

# FRONTEND URL
FRONTEND=http://cloudhost.hsrw.eu
# BACKEND URL
BACKEND=http://cloudhost.hsrw.eu/api
```

### Beispiel Frontend
```bash
## STAGING ENV FILE

# BACKEND URL
VUE_APP_BACKEND_URL=https://staging.cloudhost.hsrw.eu/api

# FRONTEND URL
VUE_APP_DOMAIN=https://staging.cloudhost.hsrw.eu
```

In Projekt [Docker](https://git.hsrw.eu/cloudhost/cloudhost-docker) liegt ebenfalls eine `.env` Datei, die beschrieben werden muss. Diese muss jedoch nicht kopiert werden und kann direkt beschrieben werden.

### Beispiel Docker
```bash
## ENV FILE

FRONTEND_URL=staging.cloudhost.hsrw.eu
BACKEND_URL=staging.cloudhost.hsrw.eu/api
PROTOKOL=https
```