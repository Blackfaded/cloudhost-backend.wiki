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

![Cloudhost_Network.svg](uploads/91b4eb8c3d935d20a2c18a8ff349c808/Cloudhost_Network.svg)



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
    ${/* baut das Image auf ein leichgewichtiges Node Image auf */}
    FROM node:carbon-alpine 
    ${/* setzt das Arbeitsverzeichtnis auf /app */}
    WORKDIR /app 
    ${/* fügt das heruntergeladene Gitlab Repository Archiv hinzu und entpackt dieses */}
    ADD ${archive} . 
    ${/* Kopiert die entpackten Daten in das aktuelle Verzeichnis ('/app') */}
    RUN cp -r */. . 
    ${/* installiert die node_modules */}
    RUN npm install 
    ${/* falls der Methode ein Build Script zum Bauen der Nutzerapp mitgegeben wurde wird dieses hier ausgeführt */}
    ${buildScriptString} 
    ${/* Setzt die Umgebungsvariable PORT im Container auf 8080 */}
    ENV PORT=8080 
    ${/* Macht den Port 8080 nach außen erreichbar */}
    EXPOSE 8080 
    ${/* Container wird von Traefik registriert */}
    LABEL traefik.enable=true 
    ${/* Container bekommt einen Namen für das Traefik UI */} 
    LABEL traefik.backend="${mountPath}" 
    ${/* Container wird dem Traefik Netzwerk hinzugefügt */}
    LABEL traefik.docker.network="traefik" 
    ${/* Mounted die App auf dem Pfad 'cloudhost.hsrw.eu/username/appname' */}
    LABEL traefik.frontend.rule="Host:${host};PathPrefixStrip:/${mountPath}" 
    ${/* Traefik leitet intern auf den Port 8080 weiter */}
    LABEL traefik.port="8080" 
    ${/* App wird gestartet */}
    CMD ["npm", "run", "${runScript}"] 
    ${/* Setzt den Nutzer des Containers auf node, damit der Nutzer keine Root Rechte hat */}
    USER node`;
	}
```