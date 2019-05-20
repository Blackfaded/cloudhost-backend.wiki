Da Webtechnologien ein sich immer weiterentwickelndes Gebiet darstellen, ist es klar, dass Anwendungen mit der Zeit veraltete Technologien nutzen - die sogenannten Legacy Anwendungen.  
Frühere Entwicklungen von Webseiten mit jQuery sind eine dieser Anwendungen. jQuery nutzt Wrapper um native HTML und Javascript Elemente und kann nur auf dem DOM operieren. Es ist daher nicht reaktiv zu Änderungen.

Moderne Frameworks wie Vue, React oder Angular setzen auf Reaktivität in einem virtuellen DOM. Hierbei schauen sogenannte Watcher auf die Daten und triggern bei Änderung ein erneutes Rendern betroffener Komponenten im virtuellen DOM.

Um das Cloudhost zukunftssicher, wartbar und erweiterbar zu halten ist es ratsam das Stack auf moderne Technologien zu refactorn und eine erweiterte Fehlerbehandlung zu implementieren um die Verfügbarkeit des Dienstes zu optimieren.

So können z.B. neue Dienste wie eine MySQL Datenbank, eine Python- oder PHP-Umgebung für die Nutzer implementiert werden und dabei auf bestehende Controller zurückgreifen.

Desweiteren soll anstatt einer NoSQL Datenbank eine relationale Datenbank implementiert werden um Datenredundanz zu vermeiden und die Persistenz der Daten zu verbessern.