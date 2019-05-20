# Server startup

Wenn das Cloudhost-System das erste mal gestartet wird müssen einige Vorbereitungen getroffen werden.  
Es müssen z.B. benötigte Docker-Images heruntergeladen werden.
Desweiteren müssen alle Nutzercontainer nach einem Serverneustart neu hochgefahren und gestartet werden, sodass der Zustand, der vor dem Neustart gegeben war wiederhergestellt wird.

Die Aufgabe des `Initializer`-Controllers (`cloudhost-backend/controllers/initialize/index.js`) ist es bei jedem Neustart des Systems zu prüfen, ob alle Docker-Images geladen sind und alle Anwendungen der Nutzer laufen, sofern diese vor dem Neustart liefen.


```js
/** Helper class that initializes server startup
 * It fetches needes images and starts all app and mongoDB containers
 */
class Initializer {
	/**
	 * Initializes images and containers
	 * @returns {Promise}
	 */
	async init() {
		await imageController.getImage('mvertes/alpine-mongo:4.0.5-0');
		await imageController.getImage('mongo-express:0.49');

		await containerController.startAllMongoContainers();
		await containerController.startAllRunningUserContainers();
	}
}
```

```js
		/**
	 * Starts all application containers that have the running flag
	 * in the database but are not running as docker container
	 * @returns {Promise}
	 */
	async startAllRunningUserContainers() {
		// get all running applications
		const applications = await applicationController.findAllRunningContainers();
		// eslint-disable-next-line
		return applications.reduce(async (promise, application) => {
			await promise;

			// extract name of the app and the users ID
			const { appName, user_id, running } = application; // eslint-disable-line

			// get users name
			const userName = userController.getUserName(user_id);

			// get containerName
			const containerName = this.getContainerName({ userName }, appName);
			try {
				// get container of users app
				const foundContainer = await docker.getContainer(containerName);
				// see if the container is running
				const inspectedContainer = await foundContainer.inspect();
				// if not running start it
				if (!inspectedContainer.State.Running) {
					await foundContainer.start();
					appLogger.info(`started container ${containerName}`);
				} else {
					appLogger.info(`container ${containerName} is already running`);
				}
			} catch (error) {
				if (error.statusCode === 404) {
					// if application has flag running but it not found on system delete it from db
					appLogger.info(
						`Container with id ${containerName} found in Database, but not as a container.
						 Removing application from Database`
					);
					// remove not existing containers from DB
					await applicationController.destroyByContainerName(user_id, appName);
					Promise.resolve();
				} else {
					Promise.reject();
				}
			}
		}, Promise.resolve());
	}
```

```js
	async startAllMongoContainers() {
		// find all mongo containers
		const users = await userController.findAllMongoContainers();
		// eslint-disable-next-line
		return users.reduce(async (promise, user) => {
			await promise;

			try {
				// get mongo containers Name
				const mongoContainerName = this.getContainerName(
					{ userName: userController.getUserName(user) },
					'mongoDB'
				);

				// get mongo container
				const foundMongoContainer = await docker.getContainer(mongoContainerName);
				const inspectedMongoContainer = await foundMongoContainer.inspect();
				// see if container is running, if not start it
				if (!inspectedMongoContainer.State.Running) {
					await foundMongoContainer.start();
					appLogger.info(`started mongo container from user ${user.email}`);
				} else {
					appLogger.info(`mongo container from user ${user.email} is already running`);
				}

				// get mongo-express containers Name
				const mongoExpressContainerName = this.getContainerName(
					{ userName: userController.getUserName(user) },
					'mongoExpress'
				);

				// get mongo-express container
				const foundMongExpressContainer = await docker.getContainer(mongoExpressContainerName);
				const inspectedMongoExpressContainer = await foundMongExpressContainer.inspect();
				// see if container is running, if not start it
				if (!inspectedMongoExpressContainer.State.Running) {
					await foundMongExpressContainer.start();
					appLogger.info(`started mongo-express container from user ${user.email}`);
				} else {
					appLogger.info(`mongo-express container from user ${user.email} is already running`);
				}
			} catch (error) {
				// if container was not found remove flag from db
				if (error.statusCode === 404) {
					await userController.updateUserFieldsByEmail(user.email, { hasMongoDB: false });
					appLogger.info(
						'Found mongo container in database but no container was found. Removing mongoDB from database'
					);
					Promise.resolve();
				} else {
					Promise.reject();
				}
			}
		}, Promise.resolve());
	}
}
```