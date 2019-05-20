# Staging Umgebung

Zum Hosten der Staging Umgebung wurde durch die Hochschul-IT ein virtueller Server mit folgenden Spezifikationen angelegt:
- Hostname: kam-999-037
- Public IP: 193.175.200.236
- CPU: 2x
- RAM: 8GB
- HDD: 40GB
- OS: Ubuntu 18.04. Server
- Username: hsrwadmin
- PW: Bei Prof. Richter erfragen

Auf diesen kann sich mittels SSH verbunden werden. In Unix-System geschieht dies mit dem Befehlt `ssh hsrwadmin@193.175.200.236` oder mit `ssh hsrwadmin@staging.cloudhost.hsrw.eu`

Die Domains `staging.cloudhost.hsrw.eu` und `api.staging.cloudhost.hsrw.eu` verweisen beide auf die IP `193.175.200.236`.

Die Ports 80 und 443 sind aus dem Internet aus erreichbar. Der Port 22 zum Verbinden des SSH-Clients ist bis zum 18.06.2019 geöffnet. Anschließend ist ein Zugriff nur noch über VDI Access der Hochschule möglich.

Auf dem frisch aufgesetzten Staging-Server wurden folgende Dienste installiert:
* [Docker v18+ und Docker-compose v1.23+](https://www.docker.com/)
* [Node.js 10+ und npm 6.4.1+](https://nodejs.org/en/url)
* [Git](https://git-scm.com/)

Diese Dienste sind Notwendung um das Cloudhost-System in Betrieb zu nehmen.  
Bei einem Hostwechsel müssen diese Dienste also neu installiert werden.