# Winston

Winston ist ein Logger für Node.js, der es ermöglicht mehrere Loglevel zu konfigurieren.  
Das heißt es können Debug-Logs in der Entwicklungsumgebung ausgegeben werden, Info-Logs in der Production-Umgebung.  
Während der Entwicklung werden Logs zudem in die Console geloggt um einfach nachvollziehen zu können, wo ein Problem auftrat.

Die Error-Logs werden auf dem Staging server in der Datei `~/cloudhost/cloudhost-backend/logs/app-errors.logs` gespeichert, die Info-Logs in der Datei `~/cloudhost/cloudhost-backend/logs/app.logs`.

```js
function configFileTransport(filename, level) {
	return new transports.File({
		level,
		filename: `${appRoot}/logs/${filename}.log`,
		handleExceptions: true,
		json: true,
		maxsize: 5242880, // 5MB
		maxFiles: 5,
		colorize: false
	});
}

/**
 * @returns {object} Winstron console transporter
 */
function configConsoleTransport() {
	return new transports.Console({
		level: 'debug',
		format: combine(
			timestamp(),
			colorize(),
			printf((info) => {
				const { timestamp, level, message, ...extra } = info; // eslint-disable-line
				const ts = timestamp.slice(0, 19).replace('T', ' ');
				return `${ts} [${level}]: ${message}`;
			})
		)
	});
}
```

Desweiteren gibt es einen Winston Transporter, der die HTTP-Logs ebenfalls in eine Datei speichert. So ist nachvollziehbar welche Route mit welcher HTTP-Requestmethode wann angefragt wurde.
Die HTTP-Logs befinden sich in der Datei `~/cloudhost/cloudhost-backend/logs/http.log` 

```js
const httpTransports = [configFileTransport('http', 'info')];
if (process.env.NODE_ENV === 'development') {
	httpTransports.push(configConsoleTransport());
}

/**
 * @returns {object} Winstron logger
 */
const httpLogger = expressWinston.logger({
	transports: httpTransports,
	format: combine(json()),
	meta: true,
	expressFormat: true,
	colorize: false
});
```

Der Logger muss zunächst in ein Modul eingebunden werden und kann anschließend folgendermaßen aufgerufen werden:

![winstonexample](uploads/a7a59ce50cca25c4c8606066f4460301/winstonexample.png)
