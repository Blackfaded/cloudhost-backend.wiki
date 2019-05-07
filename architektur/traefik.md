# Traefik (reverse Proxy)

Traefik ist ein reverse Proxy, der dynamisch zur Laufzeit konfiguriert werden kann.
Seine Aufgabe im Cloudhost-System ist es, die verschiedenen Services zu verwalten und Nutzercontainer öffentlich verfügbar zu machen.  

![traefik-architecture.svg](uploads/902c70c46cd72c38c25ba59f6eea8c71/traefik-architecture.svg) 



Traefik kann Docker-Container zur Laufzeit über [Docker-Labels](https://docs.docker.com/engine/reference/builder/#label), die die Metadaten des Containers darstellen, aus dem Internet verfügbar machen. 

## Beispiele

### Cloudhost Backend
```yaml
   - 'traefik.enable=true' # Der Container wird von Traefik erkannt und seine Labels werden verarbeitet
   - 'traefik.backend=cloudhost-API' # Name des Services im Traefik UI
   - 'traefik.docker.network=traefik' # Der Container wird zum Dockernetzwerk 'traefik' hinzugefügt um mit anderen Services in diesem Netzwerk zu kommunizieren
   - 'traefik.frontend.rule=Host:cloudhost.hsrw.eu;PathPrefix:/api' # Öffentlich verfügbare Adresse des Containers. (Traefik macht diesen Container unter der URL 'cloudhost.hsrw.eu/api' verfügbar
   - 'traefik.port=3000' # Interner Port des Containers. Traefik leitet die öffentliche Adresse auf diesen Port im Container weiter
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

### Nutercontainer Dockerfile
```bash
    LABEL traefik.enable=true
    LABEL traefik.backend="${mountPath}"
    LABEL traefik.docker.network="traefik"
    # host beinhaltet die baseURL cloudhost.hsrw.eu, der mountPath beinhaltet z.B. /username/appname
    # Traefik macht den Container dann unter cloudhost.hsrw.eu/username/appname verfügbar
    LABEL traefik.frontend.rule="Host:${host};PathPrefixStrip:/${mountPath}"
    LABEL traefik.port="8080"
```