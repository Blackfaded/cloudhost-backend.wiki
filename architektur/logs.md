# Winston

Winston ist ein Logger für Node.js, der es ermöglicht mehrere Loglevel zu konfigurieren.  
Das heißt es können Debug-Logs in der Entwicklungsumgebung ausgegeben, Info-Logs in der Production-Umgebung.  
Während der Entwicklung werden Logs zudem in die Console geloggt um einfach nachvollziehen zu können, wo ein Problem auftrat.

Die Error-Logs werden auf dem Staging server in der Datei `~/cloudhost/cloudhost-backend/logs/app-errors.logs` gespeichert, die Info-Logs in der Datei `~/cloudhost/cloudhost-backend/logs/app.logs`.

![winstonapp](uploads/effe9f5c0a6b39e96ac6c161b5b99c76/winstonapp.png)

Desweiteren gibt es einen Winston Transporter, der die HTTP-Logs ebenfalls in eine Datei speichert. So ist nachvollziehbar welche Route mit welcher HTTP-Requestmethode wann angefragt wurde.
Die HTTP-Logs befinden sich in der Datei `~/cloudhost/cloudhost-backend/logs/http.log` 

![winstonhttp](uploads/0b3f84988cddd0257cf71e3368790790/winstonhttp.png)

Der Logger muss zunächst in ein Modul eingebunden werden und kann anschließend folgendermaßen aufgerufen werden:

![winstonexample](uploads/a7a59ce50cca25c4c8606066f4460301/winstonexample.png)
