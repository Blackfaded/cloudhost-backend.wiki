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


# Backend

## Setup
Siehe [Setup](https://git.hsrw.eu/cloudhost/cloudhost-backend/wikis/Setup)

## Traefik (reverse Proxy)

Traefik ist ein reverse Proxy, der dynamisch zur Laufzeit konfiguriert werden kann.
Seine Aufgabe im Cloudhost System ist es, die verschiedenen Services zu verwalten und Nutzercontainer öffentlich verfügbar zu machen.  

Traefik kann Docker-Container zur Laufzeit über [Docker-Labels](https://docs.docker.com/engine/reference/builder/#label), die die Metadaten des Containers darstellen, aus dem Internet verfügbar machen. 

### Beispiel
```yaml
   - 'traefik.enable=true' # Der Container wird von Traefik erkannt und seine Labels werden verarbeitet
   - 'traefik.backend=cloudhost-API' # Name des Services im Traefik UI
   - 'traefik.docker.network=traefik' # Der Container wird zum Dockernetzwerk 'traefik' hinzugefügt um mit anderen Services in diesem Netzwerk zu kommunizieren
   - 'traefik.frontend.rule=Host:api.cloudhost.hsrw.eu' # Öffentlich verfügbare Adresse des Containers. (Traefik macht diesen Container unter der URL 'api.cloushost.hsrw.eu' verfügbar
   - 'traefik.port=3000' # Interner Port des Containers. Traefik leitet die öffentliche Adresse auf diesen Port im Container weiter
```


##Login/Authentication

### Login Flow:

![Copy_of_Login.svg](uploads/dbf9e56cee6b33c281be41e849adfa33/Copy_of_Login.svg)
Der Login des Systems ist entkoppelt und kann gegen jede Gitlab-Instanz vorgenommen werden, sofern sie in der entsprechenden Umgebungsvariable festgelegt ist.  
Der Client sendet seine Anmeldedaten an das Backend, diese werden dann mit dem OAuth2 `passwort_grant` Typ an die Gitlab Instanz gesendet und gegen ebendiesen Server authentifiziert. Sofern die Anmeldedaten korrekt sind bekommt das Backend einen Access-Token als Antwort zurück. Mit diesem werden die Nutzerdaten von Gitlab geholt und mitsamt Access-Token in der Datenbank gespeichert sofern der Nutzer noch nicht im Cloudhost-System erfasst ist. Ist der Nutzer erfasst werden die Daten aktualisiert.  
Anschließend generiert das Backend einen JWT, der die Email-Adresse des Nutzers beinhaltet und sendet diesen an den Client.  
Der Client speichert den JWT in einem Cookie und sendet diesen bei jedem Request an die Cloudhost Services mit.

### Passport

[Passport](http://www.passportjs.org/) ist eine Middleware für Express, die die Authentifizierung des Nutzers übernimmt. Bei jedem Request, der eine Route aufrufen möchte, die geschützt ist wird die implementierte Passport JWT Strategie aufgerufen.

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
                                // Wenn der Nutzer das Flag active hat wird das Nutzerobjekt während dieses Requests unter req.user verfügbar sein.
				if (user.active) {
					return done(null, user);
				}
                                // Wenn der Nutzer nicht das Flag active besitzt wird dieser Request mit dem HTTP Statuscode 401 beendet (der zweite Parameter 'false' gibt an, dass die Anfrage nicht autorisiert ist)
				return done(null, false);
			} catch (error) {
                                // Bei einem Fehler wird ebenfalls eine 401 an den Client gesendet
				return done(null, false);
			}
		})
	);
};
```

    * Gitlabs OAuth2
    * Passport (JWT)
    * MongoDB
    * Docs
    * Portainer
* Gitlab
* Docker
    * Dockerfile for usercontainers
    * Images
    * Netzwerke
* Applikationen
* Datenbank
* Logs (winston)


Frontend

* http requests


* Server startup

* Local development requirements
    * etc/hosts file
    * variables


