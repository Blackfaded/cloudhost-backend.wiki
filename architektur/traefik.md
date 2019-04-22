# Traefik (reverse Proxy)

Traefik ist ein reverse Proxy, der dynamisch zur Laufzeit konfiguriert werden kann.
Seine Aufgabe im Cloudhost-System ist es, die verschiedenen Services zu verwalten und Nutzercontainer öffentlich verfügbar zu machen.  

Traefik kann Docker-Container zur Laufzeit über [Docker-Labels](https://docs.docker.com/engine/reference/builder/#label), die die Metadaten des Containers darstellen, aus dem Internet verfügbar machen. 

## Beispiel
```yaml
   - 'traefik.enable=true' # Der Container wird von Traefik erkannt und seine Labels werden verarbeitet
   - 'traefik.backend=cloudhost-API' # Name des Services im Traefik UI
   - 'traefik.docker.network=traefik' # Der Container wird zum Dockernetzwerk 'traefik' hinzugefügt um mit anderen Services in diesem Netzwerk zu kommunizieren
   - 'traefik.frontend.rule=Host:api.cloudhost.hsrw.eu' # Öffentlich verfügbare Adresse des Containers. (Traefik macht diesen Container unter der URL 'api.cloushost.hsrw.eu' verfügbar
   - 'traefik.port=3000' # Interner Port des Containers. Traefik leitet die öffentliche Adresse auf diesen Port im Container weiter
```
