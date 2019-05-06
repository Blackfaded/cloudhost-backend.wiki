Die Datenbank hat folgendes Schema:
![db.svg](uploads/571fb8495b2e34eb485e6cdd78049243/db.svg)

Nutzer können mehrere Applikationen besitzen.  
Nutzer können mehrere Rollen haben - Rollen können mehreren Nutzern gehören (dargestellt durch den Table UserRoles).

## Sequelize

[Sequelize](http://docs.sequelizejs.com/) ist ein [ORM](https://de.wikipedia.org/wiki/Objektrelationale_Abbildung) für Node.js, das es ermöglicht ohne Queries zu schreiben mit der der Datenbank zu kommunizieren.  

Beim Start des Servers erden in der Datei `bin/www.js` die Sequelize Models synchronisiert:
```js
// Synchronisiere Datenbank
models.sequelize.sync().then(async () => {
	// Führe Migrations durch
	umzug.up();

	// Initializiere App
	await initializer.init();

	server.listen(port);
	server.on('error', onError);
	server.on('listening', onListening);
});
```

Anschließend wird die App initialisiert und der http-server gestartet.


Jeder datenbankspezifische Code befindet sich im Ordner `database` im Root-Verzeichnis.
Dieser beinhaltet Migrationen(mit [Umzug](https://github.com/sequelize/umzug) realisiert) und die Datenbank-Modelle samt Beziehungen.

Die Migrationen dienen zum initialen Befüllen von Rollen in die Datenbank, sowie der Vornahme von Änderungen einer schon initialisierten Datenbank. Weiteres zu Migrationen unter [Migrationen](https://en.wikipedia.org/wiki/Schema_migration).

## Models

### Application

```js
module.exports = (sequelize, DataTypes) => {
	const Application = sequelize.define('Application', {
		// Pfad unter dem die App erreichbar sein soll
		mountPath: {
			type: DataTypes.STRING,
			allowNull: false,
			primaryKey: true
		},
		// Name der App
		appName: {
			type: DataTypes.STRING,
			allowNull: false
		},
		// Name des Repositories, aus dem die App gebau wird
		repositoryName: {
			type: DataTypes.STRING,
			allowNull: false
		},
		// ID des Repositories, aus dem die App gebau wird
		repositoryId: {
			type: DataTypes.INTEGER,
			allowNull: false
		},
		// Branch des Repositories, aus dem die App gebau wird
		repositoryBranch: {
			type: DataTypes.STRING,
			allowNull: false
		},
		// Script aus der Package.json, das gestartet werden soll.
		runScript: {
			type: DataTypes.STRING,
			allowNull: false
		},
		// Optionales Script aus der Package.json, das während der Buildzeit ausgeführt wird
		buildScript: {
			type: DataTypes.STRING,
			allowNull: true
		},
		// Indikator, ob die Applikation läuft
		running: {
			type: DataTypes.BOOLEAN,
			defaultValue: true
		}
	});

	// Beziehungen
	Application.associate = (models) => {
		// Eine Applikation gehört zu genau einem Nutzer
		models.Application.belongsTo(models.User, { foreignKey: 'user_id' });
	};

	return Application;
};
```

### Role

```js
module.exports = (sequelize, DataTypes) => {
	const Role = sequelize.define('Role', {
		// Name der Rolle
		name: {
			type: DataTypes.STRING,
			primaryKey: true,
			allowNull: false
		},
		// Beschreibung der Rolle, optional
		description: DataTypes.STRING
	});

	// Beziehungen
	Role.associate = (models) => {
		/* Eine Rolle kann mehreren Nutzern zugehörig sein
		 * Das primaryKey: true Flag sagt aus, dass in der Realationstabelle
		 * der Fremdschlüssel role_id in Kombination mit noch einem Fremdschlüssel
		 * aus der Relationstabelle zusammen einen Primärschlüssel ergeben.
		 * Sprich: Die Schlüssel user_id und role_id in der Relationstabelle
		 * ergeben dern Primärschlüssel der Relationstabelle
		 */
		models.Role.belongsToMany(models.User, {
			through: models.UserRole,
			foreignKey: 'role_id',
			as: 'users',
			primaryKey: true
		});
	};

	return Role;
};
```

### User
```js
module.exports = (sequelize, DataTypes) => {
	const User = sequelize.define('User', {
		// Email-Adresse des Nutzers
		email: {
			type: DataTypes.STRING,
			primaryKey: true,
			allowNull: false
		},
		// Gitlab-ID des Nutzers
		gitlabId: {
			type: DataTypes.INTEGER,
			allowNull: false
		},
		// Gitlab-Access-Token des Nutzers
		gitlabAccessToken: {
			type: DataTypes.STRING,
			allowNull: false
		},
		// Name des Nutzers
		username: {
			type: DataTypes.STRING,
			allowNull: false
		},
		// Indikator, ob der Nutzer aktiv ist
		active: {
			type: DataTypes.BOOLEAN,
			defaultValue: true
		},
		// Letzter Login des Nutzers
		lastLogin: DataTypes.DATE,
		// Indikator, ob der Nutzer eine Mongo-Datenbank hat
		hasMongoDB: {
			type: DataTypes.BOOLEAN,
			defaultValue: false
		},
		// Profilbild des Nutzers
		profilePictureUrl: DataTypes.STRING
	});

	// Beziehungen
	User.associate = (models) => {
		/* Ein Nutzer kann mehreren Rollen zugehörig sein
		 * Das primaryKey: true Flag sagt aus, dass in der Realationstabelle
		 * der Fremdschlüssel user_id in Kombination mit noch einem Fremdschlüssel
		 * aus der Relationstabelle zusammen einen Primärschlüssel ergeben.
		 * Sprich: Die Schlüssel user_id und role_id in der Relationstabelle
		 * ergeben dern Primärschlüssel der Relationstabelle
		 */
		models.User.belongsToMany(models.Role, {
			through: models.UserRole,
			foreignKey: 'user_id',
			as: 'roles',
			primaryKey: true
		});
		// Ein Nutzer kann mehrere Applikationen haben
		models.User.hasMany(models.Application, { foreignKey: 'user_id' });
	};

	return User;
};
```

### UserRole

```js
module.exports = (sequelize, DataTypes) => {
	// ID des Nutzers, der die Rolle zugewiesen hat
	const UserRole = sequelize.define('UserRole', {
		grantedBy_id: {
			type: DataTypes.STRING,
			references: {
				model: 'Users',
				key: 'email'
			}
		}
	});

	return UserRole;
};
```