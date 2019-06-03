# Traefik (reverse Proxy)

Traefik ist ein reverse Proxy, der dynamisch zur Laufzeit konfiguriert werden kann.
Seine Aufgabe im Cloudhost-System ist es, die verschiedenen Services zu verwalten und Nutzercontainer öffentlich verfügbar zu machen.  

![traefik-architecture.svg](uploads/902c70c46cd72c38c25ba59f6eea8c71/traefik-architecture.svg) 



Traefik kann Docker-Container zur Laufzeit über [Docker-Labels](https://docs.docker.com/engine/reference/builder/#label), die die Metadaten des Containers darstellen, aus dem Internet verfügbar machen. 

## Beispiele

### Cloudhost Backend
```yaml
   # Der Container wird von Traefik erkannt und seine Labels werden verarbeitet
   - 'traefik.enable=true' 
   # Name des Services im Traefik UI
   - 'traefik.backend=cloudhost-API'
   # Der Container wird zum Dockernetzwerk 'traefik' hinzugefügt 
   # um mit anderen Services in diesem Netzwerk zu kommunizieren
   - 'traefik.docker.network=traefik'
   # Öffentlich verfügbare Adresse des Containers.
   # (Traefik macht diesen Container unter der URL 'cloudhost.hsrw.eu/api' verfügbar
   - 'traefik.frontend.rule=Host:cloudhost.hsrw.eu;PathPrefix:/api' 
   # Interner Port des Containers. Traefik leitet die öffentliche Adresse auf diesen Port im Container weiter
   - 'traefik.port=3000'
```

### Mongo-Express-Container des Nutzers

```js
labels: {
       'traefik.enable': 'true',
       'traefik.backend': `/mongo/${user.email.split('@')[0]}`,
       'traefik.docker.network': 'traefik',
        // Mongo-Express Service ist erreichbar unter cloudhost.hsrw.eu/mongo/username
       'traefik.frontend.rule': `Host:${host};PathPrefix:/mongo/${user.email.split('@')[0]}`,
	/* Service wird nur erreicht, wenn dieser Endpunkt einen HTTP Statuscode mit 2xx zurück gibt.
	 * Ansonsten wird Traefik den Request abbrechen und eine 401 an den Client zurücksenden.
	 * cloudhost-backend_backend_1 must match the docker container name of the backend api */
	'traefik.frontend.auth.forward.address':
	    'http://cloudhost-backend_backend_1/api/auth/mongoexpress',
	'traefik.port': '8081'
}
```

### Nutzercontainer Dockerfile
```bash
    LABEL traefik.enable=true
    LABEL traefik.backend="${mountPath}"
    LABEL traefik.docker.network="traefik"
    # host beinhaltet die baseURL cloudhost.hsrw.eu, der mountPath beinhaltet z.B. /username/appname
    # Traefik macht den Container dann unter cloudhost.hsrw.eu/username/appname verfügbar
    LABEL traefik.frontend.rule="Host:${host};PathPrefixStrip:/${mountPath}"
    LABEL traefik.port="8080"
```

# TLS

Um alle Anwendungen, die mit Traefik erreichbar gemacht wurden mit TLS zu verschlüsseln wurde beim [DFN](https://www.dfn.de/) ein Zertifikat beantragt und in der Traefik Konfiguration hinterlegt.  

Die Zertifikate für den Staging-Server befinden sich im Ordner `cloudhost/cloudhost-docker/certs`.  
Das Passwort für dieses Zertifikat ist bei Prof. Dr. Thomas Richter zu erfragen.  
In diesem befindet sich das Zertifikat selber (`cert.pem`) und der Key zum entschlüsseln des Zertifikates als passwortgeschützte Variante (`key.pem`) und noch einmal als nicht-passwortgeschützte Variante (`key.unencrypted.pem`).  
Damit Traefik das Zertifikat entschlüsseln und einbinden kann muss der Key als nicht-passwortgeschützte Variante vorliegen.

Mit folgendem Befehl wird der Passwortschutz eines verschlüsselten Keys entfernt und der Key als `key.unencrypted.pem` abgelegt:

```bash
openssl rsa -in key.pem -out key.unencrypted.pem -passin pass:KEY_PASSWORD_HERE
```

Damit diese im Traefik Container erreichbar sind werden diese über Volumes mit in den Container eingebunden:

`cloudhost-docker/docker-compose.staging.yml`
```yaml
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock # So that Traefik can listen to the Docker events
      - ./traefik/traefik.staging.toml:/etc/traefik/traefik.toml # Traefik configuration file      
      - ./certs/cert.pem:/cert.pem # Mount Certificate to Traefik Container
      - ./certs/key.unencrypted.pem:/privkey.pem # Mount unencrypted privatekey to Traefik Container
```

Nach dem Einbinden sind diese im Traefik-Container selber im Rootverzeichnis auffindbar.  

Über die Traefik.staging.toml Datei wird der Traefik-Server konfiguriert diese zu nutzen und jeden HTTP-Request auf einen HTTPS-Request umzuleiten.  

`cloudhost-docker/traefik/traefik.staging.toml`
```toml
defaultEntryPoints = ["http","https"]
logLevel = "DEBUG"

[entryPoints]
  [entryPoints.http]
  address = ":80"
    [entryPoints.http.redirect] # redirect every http request to https
    entryPoint = "https"
  [entryPoints.https]
  address = ":443"
  [entryPoints.https.tls]
    [[entryPoints.https.tls.certificates]] # use certificates
    certFile = "/cert.pem"
    keyFile = "/privkey.pem"

[docker]
# domain = "docker.localhost"
exposedByDefault = false # don't atach every container to traefik unless speciefied
```
