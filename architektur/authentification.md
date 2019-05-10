# Login/Authentication

Um sich im Cloudhost-System anmelden zu können ist zwingend ein Account unter [git.hsrw.eu](https://git.hsrw.eu) benötigt. Das System Authentifiziert sich gegen ebendiese Gitlab Instanz.  

## Login Flow:

![Copy_of_Login.svg](uploads/dbf9e56cee6b33c281be41e849adfa33/Copy_of_Login.svg)

Der Login des Systems ist entkoppelt und kann gegen jede Gitlab-Instanz vorgenommen werden, sofern sie in der entsprechenden Umgebungsvariable festgelegt ist.  
Der Client sendet seine Anmeldedaten an das Backend, diese werden dann mit dem OAuth2 `passwort_grant` Typ an die Gitlab-Instanz gesendet und gegen ebendiesen Server authentifiziert. Sofern die Anmeldedaten korrekt sind bekommt das Backend einen Access-Token als Antwort zurück. Mit diesem werden die Nutzerdaten von Gitlab geholt und mitsamt Access-Token in der Datenbank gespeichert, sofern der Nutzer noch nicht im Cloudhost-System erfasst ist. Ist der Nutzer erfasst werden die Daten aktualisiert.  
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

Die Mongo Datenbank des Nutzers wird über ein Docker-Netzwerk geschützt.  
Da das Cloudhost-System für jeden Nutzer ein eigenes Netzwerk anlegt und sich in diesem nur seine Applikationen, seine Mongo-Datenbank und die Mongo-Express-Instanz befindet, ist die Mongo-Datenbank von äußeren Anfragen nicht erreichbar. Nur die Nutzerapplikationen und der Mongo Express Service haben Zugriff auf die Mongo Datenbank des Nutzers.

### Authentifizierung des Mongo-Express-Services

Der Mongo-Express-Service befindet sich neben dem Nutzer-Netzwerk auch im Traefik-Netzwerk, damit der Service nach außen erreichbar ist. Daher muss dieser Service über eine Authentifizierung verfügen um ungewollten Zugriff auf die Mongo-Datenbank zu verhindern.  
Damit nicht jeder Nutzer auf jede Datenbank über Mongo Express zugreifen kann wird die Authentifizierung dieses Services über Traefik vorgenommen. Dies hat den Vorteil, dass der Nutzer sich nicht erneut für die Mongo Datenbank neue Credentials anlegen muss. MongoDB bietet nämlich nicht die Möglichkeit sich gegen LDAP oder über OAuth zu authentifizieren.  
Wenn ein Nutzer auf seine Mongo Express Instanz über [https://cloudhost.hsrw.eu/mongo/username](https://cloudhost.hsrw.eu/mongo/username) zugreifen möchte unterbricht Traefik den Request und möchte diesen gegen einen Endpunkt `cloudhost.hsrw.eu/api/auth/mongoexpress` in der Cloudhost-API authentifizieren.  
Ser Service wird nur erreicht, wenn dieser Endpunkt einen HTTP Statuscode mit 2xx zurück gibt. Ansonsten wird Traefik den Request abbrechen und eine 401 an den Client zurücksenden.  

Dies wird über folgende Labels konfiguriert:
```js
'traefik.enable': 'true',
'traefik.backend': '/mongo/john.doe',
'traefik.docker.network': 'traefik',
'traefik.frontend.rule': 'Host:cloudhost.hsrw.eu;PathPrefix:/mongo/john.doe', // Mongo-Express Service ist erreichbar unter cloudhost.hsrw.eu/mongo/username,
'traefik.frontend.auth.forward.address': 'cloudhost.hsrw.eu/api/auth/mongoexpress',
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

Die API- sowie Controller-Dokumentation ist nicht frei zugänglich und kann nur von Administratoren im Cloudhost-System eingesehen werden. Diese wird durch eine Express Middleware geschützt. Siehe `cloudhost-backend/middlewares/roles.js` in der `isAdmin` Funktion.

`cloudhost-backend/routes/api/v1/docs.js`
```js
// Swagger Docs sind über cloudhost.hsrw.eu/api/docs/api verfügbar
router.use('/api', isAdmin, swaggerUi.serve, swaggerUi.setup(specs));

// Controller Docs sind über cloudhost.hsrw.eu/api/docs/controller verfügbar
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
- 'traefik.frontend.auth.forward.address=http://cloudhost.hsrw.eu/api/auth/portainer'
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