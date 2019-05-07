# Docker

Docker nimmt einen großen Anteil im Cloudhost-System ein.  
Für jede Nutzerapplikation wird ein Dockercontainer erstellt und nach außen über Traefik verfügbar gemacht.  
Die Mongo Datenbank und der Mongo Express Service des Nutzers sind ebenfalls in Dockercontainern gehostet.  
Dies hat den Vorteil, dass Nutzernetzwerke erstellt, Applikationen gecached und eine einheitliche Umgebung geschaffen werden können.
Das Front- und Backend des Cloudhost-Systems, Portainer und Traefik selber sind ebenfalls in Dockercontainern bereitgestellt um einheitlich auf verschiedenen Systemen deployed werden zu können.


## Netzwerke

Docker Netzwerke ermöglichen eine Einschränkung der Kommunikation zwischen Containern auf einem Hostsystem.
Damit die Nutzerapps nicht auf die Cloudhost Datenbank, oder Nutzer auf die Datenbanken anderer Nutzer zugreifen können, sind diese kritischen Services jeweils nur dem Netzwerk zugewiesen, welches auch Zugriff darauf braucht.

Die MySQL Datenbank des Cloudhost Systems ist im Netzwerk `app`. In diesem Netz befindet sich lediglich die Cloudhost Datenbank und das Cloudhost Backend.  
Jeder Nutzer bekommt ein eigenes Netz zugewiesen, in dem er ebenfalls nur seine eigene Datenbank erreichen kann.  

Alle Container, die über das Internet erreichbar sein sollen müssen dem `traefik` Netzwerk zugewiesen werden um die Auflösung der URLs durch Traefik zu ermöglichen.

![Cloudhost_Network__4_.svg](uploads/60ea25d384b4b0a47de7a8207348037a/Cloudhost_Network__4_.svg)



## Nutzerimages und -container

Die Dockerfiles, aus denen die Nutzerimages und Nutzercontainer erstellt werden, werden dynamisch erzeugt.
Ein Controller im Backend erzeugt dieses Dockerfile (siehe Controller Dokumentation) dynamisch.
Nachdem ein Image und ein Container erstellt wurden wird das temporäre Dockerfile wieder vom System gelöscht.  
Nachzulesen in `routes/api/v1/application` unter `post:/appName`

`cloudhost-backend/controllers/docker/dockerfile.js`
```js
const { host } = require('../../config/connections');

populateDockerfile({ archive, runScript, mountPath, buildScript }) {
    const buildScriptString = buildScript ? `RUN npm run ${buildScript}` : '';
    return `\
    FROM node:carbon-alpine ${/* baut das Image auf ein leichgewichtiges Node Image auf */}
    WORKDIR /app ${/* setzt das Arbeitsverzeichtnis auf /app */}
    ADD ${archive} . ${/* fügt das heruntergeladene Gitlab Repository Archiv hinzu und entpackt dieses */}
    RUN cp -r */. . ${/* Kopiert die entpackten Daten in das aktuelle Verzeichnis ('/app') */}
    RUN npm install ${/* installiert die node_modules */}
    ${buildScriptString} ${/* falls der Methode ein Build Script zum Bauen der Nutzerapp mitgegeben wurde wird dieses hier ausgeführt */}
    ENV PORT=8080 ${/* Setzt die Umgebungsvariable PORT im Container auf 8080 */}
    EXPOSE 8080 ${/* Macht den Port 8080 nach außen erreichbar */}
    LABEL traefik.enable=true ${/* Container wird von Traefik registriert */}
    LABEL traefik.backend="${mountPath}" ${/* Container bekommt einen Namen für das Traefik UI */} 
    LABEL traefik.docker.network="traefik" ${/* Container wird dem Traefik Netzwerk hinzugefügt */}
    LABEL traefik.frontend.rule="Host:${host};PathPrefixStrip:/${mountPath}" ${/* Mounted die App auf dem Pfad 'cloudhost.hsrw.eu/username/appname' */}
    LABEL traefik.port="8080" ${/* Traefik leitet intern auf den Port 8080 weiter */}
    CMD ["npm", "run", "${runScript}"] ${/* App wird gestartet */}
    USER node`; // Setzt den Nutzer des Containers auf node, damit der Nutzer keine Root Rechte hat
	}
```