# Vue.js

## NGINX

Das Frontend wird in der Staging- und Produktivumgebung über einen NGINX-Server statisch ausgeliefert.
In der Developmentumgebung wird es durch einen Express-Server mit Hot-Module-Replacement, also Live-Reload ausgeliefert.  

`cloudhost-frontend/nginx/staging/nginx.conf`
```
server {
  listen 80;
  location / {
    root /usr/share/nginx/html;
    index index.html index.htm;
    try_files $uri $uri/ /index.html =404;
  }
  location /socket.io/ {
    proxy_pass              http://staging.cloudhost.hsrw.eu/api;
    proxy_redirect off;
    proxy_http_version      1.1;
    proxy_set_header        Upgrade                 $http_upgrade;
    proxy_set_header        Connection              "upgrade";
    proxy_set_header        Host                    $host;
    proxy_set_header        X-Real-IP               $remote_addr;
    proxy_set_header        X-Forwarded-For         $proxy_add_x_forwarded_for;
  }
  # if api server is not available user nginx as proxy to send 404
  location /api {
    default_type application/json;
    return 404 '{"code":"1", "message": "Api Server not available"}';
  }
}
```

In der NGINX Konfiguration sieht man, dass alle Dateien im Ordner /user/share/nginx/html statisch ausgeliefert werden. Diese werden beim Bauen des Dockerimages in diesen Ordner kopiert:

```bash
# ...
FROM nginx:latest as prod
COPY --from=build /usr/app/frontend/dist /usr/share/nginx/html
COPY ./nginx/staging/nginx.conf /etc/nginx/conf.d/default.conf
# ...
```

Desweiteren werden die Requests von Socket.io an das Backend weitergeleitet. (Socket.io kann nur auf eine Domain ohne Pfad verbinden, z.B. cloudhost.hsrw.eu. Der Request soll aber an das Backend unter cloudhost.hsrw.eu/api geleitet werden).  

## Generelles

Für das Frontend wird Vue.js verwendet.  
Vue.js ist ein schlankes Framework für sogenannte SPAs um clientseitige Nutzerinterfaces zu erstellen.  
Es verfügt wie React.js und Angular über Two-Way-Databinding, einen clientseitigen Router und einen Store für das Statemanagement der Anwendung (Vuex), der nach der FLUX-Architektur implementiert ist.  
Zudem besitzt Vue.js über eine hervorragende Dokumentation und eine aktive Community, was für das Weiterführen des Projektes durch andere Entwickler sehr von Vorteil ist.  
Desweiteren ist die Größe von Vue.js um mehr als das zehnfache kleiner als Angular2(+). Dies ist vorallem für die mobile Nutzung der Anwendung von Vorteil. Trotz seiner geringen Größe bietet es alle Funktionen, die für die Entwicklung einer modernen SPA notwendig sind.  

Eine weitere Besonderheit von Vue.js sind die sogenannten Single-FileComponents, von nunan SFCs. Die in Vue.js genutzten Komponenten werden als einzelne Datei geschrieben, die ein `<template>`, `<script>` und `<style>` Tag beinhalten. Dies ermöglicht z.B. scoped CSS um das geschriebene CSS nur für diese Komponente zu verwenden - ein Vorteil, der Klassenkonﬂikte in der Anwendung eliminiert.  
Auch dient es der Übersicht, da sich alle zur Komponente gehörenden Eigenschaften an einem Ort beﬁnden.  

Der Module Bundler Webpack kompiliert diese SFCs mithilfe des `vue-loaders` zu ES5-Javascript Dateien, die an den Client ausgeliefert werden um so auch alte Browser zu unterstützen. Durch Webpack lässt sich auch SCSS in den Vue Komponenten nutzen, da es ebenfalls durch einen Webpack-Loader zu CSS kompiliert wird.  

Das Frontend wird beim Build Prozess mit Webpack minimiert und anschließend über einen NGINX Server an den Client ausgeliefert.


## Views und Components

### Views

Die Dateien im View Ordner der Anwendung beinhalten alle "Seiten", die es im Cloudhost gibt. Sie dienen als Container für Subkomponenten und führen in der Regel die Backend-Requests aus und geben die Antworten an die jeweiligen Komponenten weiter, die diese Informationen weiterverarbeiten.  
Diese Struktur ermöglicht einen einheitlichen Datenfluss, da die dynamischen Daten alle aus ebendiesen Komponenten auf die anderen Subkomponenten verteilt werden. 

![Views](uploads/78aab67d0b7a1090b3343ddd8178f35f/Views.png)


### Components

Die Dateien in Components Order sind die einzelnen UI Elemente, die an jeder Stelle der Applikation wiederverwendet werden können. Diese sind nur für die Darstellung der Daten verantwortlich und verarbeiten keine API Anfragen (bis auf das Modal zum Erstellen einer Anwendung und dem Switch, der die Anwendung starten und stoppen kann, da diese Komponenten sehr spezielle Aufgaben besitzen).

![Components](uploads/fc5f37735097b17827a8d8be71bfa683/Components.png)

## Router

Der Vue-Router übernimmt die Aufgabe des lokalen Routings der Anwendung. Da es sich bei der Anwendung um eine Single-Page-Application handelt gibt es diese Routen nur virtuell auf dem Client.  
In der Router-Konfiguration werden die jeweiligen Routen festgelegt und die jeweilige `view`-Komponente dieser Route zugewiesen. Diese `view`-Komponenten können ebenfalls beliebig viele Subkomponenten enthalten.

```js
const router = new Router({
  mode: 'history',
  routes: [
    {
      path: '/',
      redirect: '/auth'
    },
    {
      path: '/auth',
      name: 'auth',
      component: Auth
    },
    {
      path: '/dashboard',
      name: 'dashboard',
      component: Dashboard,
      meta: {
        layout: 'default',
        requiresAuth: true
      }
    },
    {
      path: '/help',
      name: 'help',
      component: Help,
      meta: {
        layout: 'default',
        requiresAuth: true
      }
    },
    {
      path: '/mongo',
      name: 'mongo',
      component: Mongo,
      meta: {
        layout: 'default',
        requiresAuth: true
      }
    },
    {
      path: '/node',
      name: 'node',
      component: Nodejs,
      meta: {
        layout: 'default',
        requiresAuth: true
      }
    },
    {
      path: '/node/:id',
      name: 'node-application',
      component: NodejsApplication,
      meta: {
        layout: 'default',
        requiresAuth: true
      }
    },
    {
      path: '/admin',
      name: 'admin',
      component: Admin,
      meta: {
        layout: 'default',
        requiresAuth: true,
        requiresRole: ['admin']
      },
      children: [
        {
          path: 'users',
          name: 'admin-users',
          component: AdminUsers,
          meta: {
            layout: 'default'
          }
        },
        {
          path: 'users/:id',
          name: 'admin-user-edit',
          component: AdminUserEdit,
          meta: {
            layout: 'default'
          }
        }
      ]
    },
    {
      path: '*',
      name: 'fourofour',
      component: FourOFour
    }
  ]
});
```

Eine Router-Hook überprüft clientseitig, ob dem Nutzer eine Komponente zugänglich ist. **Dies bezieht sich nur auf den Client(UI), das Backend ist ebenfalls noch abgesichert** um Unbefugten keine Informationen zu geben.

```js
// gets executed before each route change
router.beforeEach((to, from, next) => {
  if (to.matched.some(record => record.meta.requiresAuth)) {
    // this route requires auth, check if logged in
    // if not, redirect to login page.
    if (!isLoggedIn()) {
      // redirect to /auth when not logged in
      next({
        path: '/auth'
      });
    } else {
      next();
    }
  } else {
    next(); // make sure to always call next()
  }
});
```


## Mixins

Mixins sind Funktionen, die im Frontend in mehreren Komponenten verwendet werden können. Diese werden in sogenannten Mixins geschrieben und bei Bedarf einer Vue-Komponente eingespeist um redundanten Code zu vermeiden.  
Ein Beispiel dafür ist der Check, ob ein Nutzer eine bestimmte Rolle besitzt:

```js
export default {
  methods: {
    // check if user has a given role by string
    checkRole(role) {
      return this.$store.state.user.roles.find(roleName => role === roleName);
    }
  }
};

```


## Vuex(Store)

Im Mittelpunkt einer Vue-Anwendung steht der Store. Der Store ist ein globaler Container, der den `state` der Applikation verwaltet. Der Store unterscheidet sich in zwei Punkten von einem normalen Javascript-Objekt:

* Die Daten im Store sind `reactive`, das heißt, wenn sich der `state` des Stores ändert werden alle Vue-Komponenten neu gerendert, die Daten aus dieser Änderung beziehen.

* Desweiteren implementiert ein Store nach der Flux-Archirektur `Actions` und `Mutations`. Actions können von der Anwendung ausgelöst werden und asynchrone Aufgaben erledigen, wie z.B. das holen von allen Nutzerprojekten vom Backend. Nachdem in diesem Beispiel alle Projekte geholt wurden kann der State des Stores über eine Mutation in den State geschrieben werden. Mutations dürfen keine asynchronen Aufgaben erledigen und sollen idealerweise sogar nur die von der Action erhaltenen Daten in den State schreiben. Dies stellt sicher, dass jede Änderung erfasst wird und die Komponenten neu gerendert werden können.

![vuex](uploads/daced20622a6ff298c06dab907c62bfe/vuex.png)


# Axios

Für HTTP Requests wird Axios verwendet. Dieser stellt einen Wrapper um die Browserinterne fetch-API dar und bietet zusätzliche Features. Das Cloudhost-System verwendet z.B. die Interceptors von Axios, um dem Request den Cookie hinzuzufügen, sofern er vorhanden ist. Dadurch muss dieser nicht bei jedem Request manuell hinzugefügt werden.  

Desweiten kann eine `baseUrl` festgelegt werden um nicht immer die volle URL bei jedem Request angeben zu müssen.

```js
import axios from 'axios';
import * as Cookies from 'js-cookie';

// set axios base url
const instance = axios.create({
  baseURL: `${process.env.VUE_APP_BACKEND_URL}`
});

// send cookie with request if available
instance.interceptors.request.use(
  config => {
    const jwt = Cookies.get('jwt');
    if (jwt) {
      config.withCredentials = true;
    }

    return config;
  },
  error => Promise.reject(error)
);

export default instance;

```