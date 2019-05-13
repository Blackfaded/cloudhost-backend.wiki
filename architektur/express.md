# Express

Das Backend aus einem Node.js Server mit dem Express Framework. Es stellt eine API bereit auf die vom Frontend aus zugegriﬀen werden kann. Die API wird über Routen bereitgestellt, welche auf serverseitige Controller zugreifen um logische Operationen auszulagern und repetetiven Code auszuschließen.  

### Routen

Zur vollständigen Dokumentation der Controller geht es [hier](dokumentation#api).

![routes](uploads/9c36cce5407d8cda5ad31c6ffe431814/routes.png)


### Controller

Zur vollständigen Dokumentation der Controller geht es [hier](dokumentation#controller).

![controller](uploads/e50e269c2aa99813586ae5eb107144b1/controller.png)

### Sockets

Zudem stellt der API Server verschiedene Socketverbindungen bereit um dem Client Echtzeitdaten zur Verfügung zu stellen. So sieht der Nutzer z.B. im Frontend die Logs seiner Container-Anwendung live. 

```js
io.of('/logs').on('connection', (socket) => {
	socket.on('getLogs', logController.sendLogs(socket));
});
```

```js
class LogController {
	sendLogs(socket) {
		return async (data) => {
			try {
				const { token, appName } = data;
				const decoded = jwt.verify(token, config.jwt.secret);
				const userName = userController.getUserName({ email: decoded.email });
				const logStream = await logController.getLogStream(userName, appName);
				logStream.on('data', (chunk) => {
					socket.emit('logs', chunk.toString('utf8'));
				});

				socket.on('disconnect', () => {
					appLogger.info('logstream destroyed');
					logStream.destroy();
				});
			} catch (error) {
				appLogger.error(error);
			}
		};
	}
}
```

### Authentifikation

Die API stellt zudem Routen für die Authentifizierung mit Traefik bereit. Siehe [Authentifikation](archirektur/authentifikation).