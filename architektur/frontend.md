# Vue.js

## Generelles

Vue ist wie Angular und React ein Frontend-Framework(SPA), das zum Erstellen von Nutzer-Interfaces verwendet werden kann.  
Es bietet die nötigen Tools um ein Projekt strukturiert und wartbar zu halten.


## Views und Components

### Views

Die Dateien im View Ordner der Anwendung beinhalten alle "Seiten", die es im Cloudhost gibt. Sie dienen als Container für Subkomponenten und führen in der Regel die Backend-Requests aus und geben die Antworten an die jeweiligen Komponenten weiter, die diese Informationen weiterverarbeiten.  
Diese Struktur ermöglicht einen einheitlichen Datenfluss, da die dynamischen Daten alle aus ebendiesen Komponenten auf die anderen Subkomponenten verteilt werden. 

![Views](uploads/78aab67d0b7a1090b3343ddd8178f35f/Views.png)


### Components

Die Dateien in Components Order sind die einzelnen UI Elemente, die an jeder Stelle der Applikation wiederverwendet werden können. Diese sind nur für die Darstellung der Daten verantwortlich und verarbeiten keine API Anfragen (Bis auf das Modal zum Erstellen einer Anwendung und dem Switch, der die Anwendung starten und stoppen kann, da diese Komponenten sehr spezielle Aufgaben besitzen)

![Components](uploads/fc5f37735097b17827a8d8be71bfa683/Components.png)

## Router


## Mixins

## Directives

## Vuex(Store)



# Axios

## Config

## Interceptor