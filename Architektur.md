# Services

Das Cloudhost System besteht aus drei Services und einem zusätzlichen externen Service (Gitlab), der vom System entkoppelt gehostet werden kann.  
* Traefik (reverse Proxy)
* NGINX (liefert statisches Frontend aus)
* Express Server (API)


Bei Aufruf von [https://cloudhost.hsrw.eu](https://cloudhost.hsrw.eu) liefert NGINX das Frontend aus.  
Das Frontend kann mit der dem Express-Server über [https://api.cloudhost.hsrw.eu](https://api.cloudhost.hsrw.eu) kommunizieren.  
Das Backend kommuniziert mit dem [HSRW Gitlab-Server](https://git.hsrw.eu) um den Nutzer zu authentifizieren.  

![Service_Communication](uploads/ecbed610d4017890df3bea2d79a2b43f/Service_Communication.png)


Die URLs werden von Traefik aufgelöst und an die jeweiligen Dienste weitergeleitet.
![traefik-architecture.svg](uploads/902c70c46cd72c38c25ba59f6eea8c71/traefik-architecture.svg) 


# Setup
Siehe [Setup](https://git.hsrw.eu/cloudhost/cloudhost-backend/wikis/Setup)

# Traefik (reverse Proxy)

Traefik ist ein reverse Proxy, der dynamisch zur Laufzeit konfiguriert werden kann.
Seine Aufgabe im Cloudhost System ist es, die verschiedenen Services zu verwalten und Nutzercontainer öffentlich verfügbar zu machen.  

Traefik kann Docker-Container zur Laufzeit über [Docker-Labels](https://docs.docker.com/engine/reference/builder/#label), die die Metadaten des Containers darstellen, aus dem Internet verfügbar machen. 

## Beispiel
```yaml
   - 'traefik.enable=true' # Der Container wird von Traefik erkannt und seine Labels werden verarbeitet
   - 'traefik.backend=cloudhost-API' # Name des Services im Traefik UI
   - 'traefik.docker.network=traefik' # Der Container wird zum Dockernetzwerk 'traefik' hinzugefügt um mit anderen Services in diesem Netzwerk zu kommunizieren
   - 'traefik.frontend.rule=Host:api.cloudhost.hsrw.eu' # Öffentlich verfügbare Adresse des Containers. (Traefik macht diesen Container unter der URL 'api.cloushost.hsrw.eu' verfügbar
   - 'traefik.port=3000' # Interner Port des Containers. Traefik leitet die öffentliche Adresse auf diesen Port im Container weiter
```


# Login/Authentication

## Login Flow:

![Copy_of_Login.svg](uploads/dbf9e56cee6b33c281be41e849adfa33/Copy_of_Login.svg)

Der Login des Systems ist entkoppelt und kann gegen jede Gitlab-Instanz vorgenommen werden, sofern sie in der entsprechenden Umgebungsvariable festgelegt ist.  
Der Client sendet seine Anmeldedaten an das Backend, diese werden dann mit dem OAuth2 `passwort_grant` Typ an die Gitlab Instanz gesendet und gegen ebendiesen Server authentifiziert. Sofern die Anmeldedaten korrekt sind bekommt das Backend einen Access-Token als Antwort zurück. Mit diesem werden die Nutzerdaten von Gitlab geholt und mitsamt Access-Token in der Datenbank gespeichert sofern der Nutzer noch nicht im Cloudhost-System erfasst ist. Ist der Nutzer erfasst werden die Daten aktualisiert.  
Anschließend generiert das Backend einen JWT, der die Email-Adresse des Nutzers beinhaltet und sendet diesen an den Client.  
Der Client speichert den JWT in einem Cookie und sendet diesen bei jedem Request an die Cloudhost Services mit.

## Passport

[Passport](http://www.passportjs.org/) ist eine Middleware für Express, die die Authentifizierung des Nutzers übernimmt. Bei jedem Request, der eine Route aufrufen möchte, die geschützt ist wird die implementierte Passport JWT Strategie aufgerufen.

`routes/api/v1/index.js` 
```js
router.use('/auth', auth);

router.use(passport.authenticate('jwt', { session: false }));

router.use('/users', users);
router.use('/repositories', repositories);
router.use('/applications', applications);
router.use('/database', database);
router.use('/docs', docs);
```

Die Strategie sieht folgendermaßen aus:
`config/passport.js` 
```js
const passport = require('passport');
const { Strategy: JwtStrategy } = require('passport-jwt');
const config = require('../config/connections');

const { findUserByEmail } = require('../controllers/user');

module.exports = (app) => {
	app.use(passport.initialize()); // initialisiert Passport

	const opts = {};
        // Hilfsfunktion, die den JWT aus dem express Request-Objekt parst
	opts.jwtFromRequest = (req) => {
		try {
			return req.cookies.jwt;
		} catch (error) {
			return null;
		}
	};
	opts.secretOrKey = config.jwt.secret; // Secret um den JWT zu verifizieren und zu decoden

	passport.use(
		new JwtStrategy(opts, async (jwt_payload, done) => {
			try {
                                // Suche den Nutzer mit der Email des JWTs in der Datenbank
		      		const user = (await findUserByEmail(jwt_payload.email)).get({ plain: true });
				user.userName = user.email.split('@')[0]; // eslint-disable-line
                                /* Wenn der Nutzer das Flag active hat wird das Nutzerobjekt während dieses 
                                 * Requests unter req.user verfügbar sein. */
				if (user.active) {
					return done(null, user);
				}
                                /* Wenn der Nutzer nicht das Flag active besitzt wird dieser Request mit dem
                                 * HTTP Statuscode 401 beendet (der zweite Parameter 'false' gibt an, dass die 
                                 * Anfrage nicht autorisiert ist) */
				return done(null, false);
			} catch (error) {
                                // Bei einem Fehler wird ebenfalls eine 401 an den Client gesendet
				return done(null, false);
			}
		})
	);
};
```
## Mongo DB

Die Mongo Datenbank des Nutzers wird über ein Docker Netzwerk geschützt.  
Da das Cloudhost System für jeden Nutzer ein eigenes Netzwerk anlegt und sich in diesem nur seine Applikationen, seine Mongo-Datenbank und die Mongo-Express App befindet ist diese von äußeren Anfragen nicht erreichbar. Nur die Nutzerapplikationen und der Mongo-Express Service haben Zugriff auf die Mongo Datenbank des Nutzers

### Authentifizierung des Mongo-Express Services

Der Mongo-Express Service befindet sich neben dem Nutzer-Netzwerk auch im Traefik Netzwerk, damit der Service nach außen erreichbar ist. Daher muss dieser Service über eine Authentifizierung verfügen um ungewollten Zigriff auf die Mongo Datenbank zu verhindern.  
Damit nicht jeder Nutzer auf jede Datenbank über Mongo-Express zugreifen kann wird die Authentifizierung dieses Services über Traefik vorgenommen. Dies hat den Vorteil, dass der Nutzer sich nicht erneut für die Mongo Datenbank neue Credentials anlegen muss. MongoDB bietet nämlich nicht die Möglichkeit sich gegen LDAP oder über OAuth zu authentifizieren.  
Wenn ein Nutzer auf seine Mongo-Express Instanz über [https://cloudhost.hsrw.eu/mongo/username](https://cloudhost.hsrw.eu/mongo/username) zugreifen möchte unterbricht Traefik den Request und möchte diesen gegen einen Endpunkt in der Cloudhost API authentifizieren.  
Dies wird über folgende Labels konfiguriert:
```js
'traefik.enable': 'true',
'traefik.backend': '/mongo/john.doe',
'traefik.docker.network': 'traefik',
'traefik.frontend.rule': 'Host:cloudhost.hsrw.eu;PathPrefix:/mongo/john.doe', // Mongo-Express Service ist erreichbar unter cloudhost.hsrw.eu/mongo/username,
'traefik.frontend.auth.forward.address': 'api.cloudhost.hsrw.eu/auth/mongoexpress', // Service wird nur erreicht, wenn dieser Endpunkt einen HTTP Statuscode mit 2xx zurück gibt. Ansonsten wird Traefik den Request abbrechen und eine 401 an den Client zurücksenden
'traefik.port': '8081'
```

Das Backend handelt folgendermaßen mit der Authentifizierungsanfrage:
```js
// passport liest den Nutzer aus dem Cookie (siehe Passport)
router.get('/mongoexpress', passport.authenticate('jwt', { session: false }), (req, res) => {
	try {
                // Nutzername des Clients der anfragt
		const user = req.user.userName;
                /* Nutzername des angefragenten Nutzers. Die URL, die angefragt wurde wird von Traefik in den 
                 * x-forwarded-uri Header geschrieben, z.B.: cloudhost.hsrw.eu/mongo/john.doe
                 * in der Variablen accessedUser steht nun 'john.doe' */
		const accessedUser = req.headers['x-forwarded-uri'].split('/')[2];
                // Wenn die Nutzernamen übereinstimmen wird ein HTTP Statuscode 200 gesendet.
		if (user === accessedUser) {
			return res.status(200).send();
		}
                /* Bei Nichtübereinstimmung wird eine 401 gesendet und Traefik leitet diesen weiter an den Client, 
                 * der nun keinen Zugriff auf den Mongo-Express Service bekommt */
		return res.boom.unauthorized();
	} catch (error) {
                // Tritt ein Fehler auf wird der Request ebenfalls nicht weiter ausgeführt
		return res.boom.unauthorized();
	}
});
```

## Dokumentation

Die Dokumentation ist nicht frei zugänglich und kann nur von Administratoren im Cloudhost System eingesehen werden.

`cloudhost-backend/routes/api/v1/docs.js`
```js
// Swagger Docs sind über api.cloudhost.hsrw.eu/docs/api verfügbar
router.use('/api', isAdmin, swaggerUi.serve, swaggerUi.setup(specs));

// Controller Docs sind über api.cloudhost.hsrw.eu/docs/controller verfügbar
router.use('/controller', isAdmin, express.static(path.join(__dirname, '../../../docs')));
```

`cloudhost-backend/middlewares/roles.js`
```js
async function isAdmin(req, res, next) {
	try {
                /* Sofern das Nutzerobjekt die Rolle 'admin' hat wird der Request weitergeleitet, 
                 * ansonsten wird eine 403 gesendet */
		if (req.user.roles.some((role) => role.name === 'admin')) {
			next();
		} else {
			res.boom.forbidden("You don't have the required role");
		}
	} catch (error) {
		res.boom.badImplementation();
	}
}
```


## Portainer
Portainer ist ebenfalls nicht frei zugänglich und nur für Cloudhost Administratoren nutzbar. Dies ist sehr wichtig, da über diesen Service alle dockerspezifischen Einstellungen vorgenommen werden können. Der Service wird im Backend über die Schnittstelle /auth/portainer authentifiziert.

`cloudhost-docker/docker-compose.yml` 
```yaml
- 'traefik.frontend.rule=Host:cloudhost.hsrw.eu;PathPrefixStrip:/portainer'
- 'traefik.frontend.auth.forward.address=http://api.cloudhost.hsrw.eu/auth/portainer'
```

`cloudhost-backend/routes/api/v1/index.js`
```js
// Zuerst wird über passport.authenticate der Nutzer authentifiziert und über die Middleware 'isAdmin' geprüft, ob dieser Berechtigt ist auf die Portainer Instanz zuzugreifen.
router.get('/portainer', passport.authenticate('jwt', { session: false }), isAdmin, (req, res) => {
	try {
		return res.status(200).send();
	} catch (error) {
		return res.boom.unauthorized();
	}
});
```



## Gitlab

Das Cloudhost System setzt eine externe Gitlab Instanz vorraus. Diese dient zur Authentifizierung des Nutzers und zum Hosten der Nutzer Repositories. Die Applikationen, die im Cloudhost gehostet werden können müssen alle in einem Gitlab Repository liegen, da das System sich die Applikationen von dort holt und anschließend baut.

## Docker

Docker nimmt einen Großen Anteil im Cloudhost System ein.  
Für jede Nutzerapplikation wird ein Dockercontainer erstellt und nach außen über Traefik verfügbar gemacht.  
Die Mongo Datenbank und der Mongo-Express Service des Nutzers sind ebenfalls in Dockercontainern gehostet.  
Dies hat den Vorteil, dass Nutzernetzwerke erstellt, Applikationen gecached und eine einheitliche Umgebung geschaffen werden können.
Das Front- und Backend des Cloudhost-Systems, Portainer und Traefik selber sind ebenfalls in Dockercontainern bereitgestellt um einheitlich auf verschiedenen Systemen deployed werden zu können.

### Zusammenspiel der Compose-Files des Cloudhosts


### Images

### Netzwerke

Docker Netzwerke ermöglichen eine Einschränkung der Kommunikation zwischen Containern auf einem Hostsystem.
Damit die Nutzerapps nicht auf die Cloudhost Datenbank, oder Nutzer auf die Datenbanken anderer Nutzer zugreifen können, sind diese kritischen Services jeweils nur dem Netzwerk zugewiesen, welches auch Zugriff darauf braucht.

Die MySQL Datenbank des Cloudhost Systems ist im Netzwerk `app`. In diesem Netz befindet sich lediglich die Cloudhost Datenbank und das Cloudhost Backend.  
Jeder Nutzer bekommt ein eigenes Netz zugewiesen, in dem er ebenfalls nur seine eigene Datenbank erreichen kann.  

Alle Container, die über das Internet erreichbar sein sollen müssen dem `traefik` Netzwerk zugewiesen werden um die Auflösung der URLs durch Traefik zu ermöglichen.

![Cloudhost_Network__4_.svg](uploads/60ea25d384b4b0a47de7a8207348037a/Cloudhost_Network__4_.svg)



### User Dockerfile

Die Dockerfiles, aus denen die Nutzercontainer erstellt werden, werden dynamisch erzeugt.
Ein Controller im Backend erzeugt dieses Dockerfile (siehe Controller Dokumentation) dynamisch.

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

## Datenbank (MySQL)

* Applikationen

### Logs

* (Winston)




* Server startup


# Frontend

* http requests
