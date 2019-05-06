# Staging-Umgebung

## SSH
Über ssh muss man sich zunächst mit dem jeweiligen Server verbinden.  
Die Adresse für den Staging Server lautet `staging.cloudhost.hsrw.eu`,
Das Passwort muss bei Herrn Prof. Richter erfragt werden.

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
BACKEND=http://api.cloudhost.hsrw.eu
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