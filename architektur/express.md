# Express

Das Backend aus einem Node.js Server mit dem Express Framework. Es stellt eine API bereit auf die vom Frontend aus zugegriﬀen werden kann. Die API wird über Routen bereitgestellt, welche auf serverseitige Controller zugreifen um logische Operationen auszulagern und repetetiven Code auszuschließen.  

### Routen

Zur vollständigen Dokumentation der Controller geht es [hier](dokumentation#api)

![routes](uploads/9c36cce5407d8cda5ad31c6ffe431814/routes.png)


### Controller

Zur vollständigen Dokumentation der Controller geht es [hier](dokumentation#controller)

![controller](uploads/e50e269c2aa99813586ae5eb107144b1/controller.png)

### Sockets

Zudem stellt der API Server verschiedene Socketverbindungen bereit um dem Client Echtzeitdaten bereitzustellen. So sieht der Nutzer z.B. seinen Fortschritt bei der Erstellung einer Applikation. 

![logs](uploads/6df9628aeabe03a95149e789680c8f06/logs.png)

![logs2](uploads/cc1098859e1a77fc160dde75fdc6845f/logs2.png)


### Authentifikation

Die API stellt zudem Routen für die Authentifizierung mit Traefik bereit. Siehe [Authentifikation](archirektur/authentification)