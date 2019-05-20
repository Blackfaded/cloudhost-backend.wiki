Zur persistenten Speicherung von Daten wurde eine relationale Datenbank ausgewählt.  
In dieser wurde folgendes Schema angelegt:

![db.svg](uploads/571fb8495b2e34eb485e6cdd78049243/db.svg)

Es existieren Nutzer, die beim erstmaligen Login in das System erstellt werden und bei fortlaufenden Logins aktualisiert werden (z.B. der Accesstoken oder der letzte Login).  
Zudem kann jeder Nutzer mehrere Anwendungen besitzen und mehreren Rollen zugewiesen sein.
Eine Anwendung kann nur genau einem Nutzer gehören(1:n), während eine Rolle mehreren Nutzern zugewiesen sein kann(n:m). Diese Rollenbeziehung wird durch den Table UserRoles dargestellt, mit einem weiteren Feld, das beschreibt von welchem Nutzer die jeweilige Rolle zugewiesen wurde.