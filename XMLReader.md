# XMLReader 
Diese Klasse bildet die elementarste Stufe der Datenverarbeiten. Sie arbeitet dirket mit dem `XML-File`. Ihre einzige Aufgabe besteht darin, Nodes einzufügen und Auszugeben. 

## Attribute
* `Document doc` : Das `XML-File`
* `NodeList users` : Hier werden alle Nutzer gespeichert, dass macht das Auslesen der Informationen später einfacher

## Methoden 
* `void Update()` : Läd das `XML-File` neu ein; Das ist wichtig, da sonst Änderungen, die während dem Lauf der Programms gemacht werden nicht beachtet werden 
* `void SwitchUser()` : Ändert die `id` des `currentUser`
* `String getCurrentUser()` : Gibt den aktuellen Nutzer als String zurück 
* `NodeList getUsers()` : Gibt alle Nutzer in Form einer NodeList zurück. Die Nodes der NodeList haben aber keine ChildNode; sie dienen also nur zum Überpfrüfen, ob ein Nutzer bereits eingetragen ist 
* `NodeList getUsers(int i)` : Gibt eine Nutzer in From einer NodeList zurück. Die Nodes hier haben ChildNodes, sie können also Termine beinhalten.
* `Node getUser(String id)` : Gibt den entsprechenden Node zu den gewünschten Nutzer zurück 
* `Node getPermUser(String user)` : Gibt den entsprechenden Node zu den gewünschten Nutzer zurück. Damit ist das auslesen der Permanenttermine möglich
* `NodeList getPermAppointments(String user)` : Gibt eine NodeList mit allen Permanenttermininen abhängig vom Nutzer zurück
* `Node getYearById(String id, NodeList years)` : Gibt den entsprechenden Node zu dem gewünschten Jahr zurück 
* `Node getMonthById(String id, NodeList months` : Gibt den entsprechenden Node zu dem gewünschten Month zurück 
* `Node getDayById(String id, NodeList days`: Gibt den entsprechenden Node zu dem gewünschten Month zurück 
* `Periods getPeriodById(String start, NodeList periods` : Gibt die gewünschte Periode zurück 
* `Element CreateUser(Node parent, String id)` : Erstellt einen neuen Nutzer und gibt das entsprechende Element zurück 
* `Element CreateYear(Node parent, !Atts_year!` : Erstellt ein neues Jahr und gibt das entsprechende Element zurück 
* `Element CreateMonth(Node parent, !Atts_month!)` : Erstellt einen neuen Monat und gibt das entsprechende Element zurück 
* `Element CreateDay(Node parent, !Atts_day!` : Erstellt einen neuen Tag und gibt das entsprechende Element zurück 
* `Element CreatePeriod(Node parent, !Atts_period!` : Erstellt eine neue Periode und gibt die entsprechenden Elemente zurück 
* `void setAttribute(Element node, String att, String value)` : Ändert ein Attribute eines gewünschten `Nodes`
* `void remove(Node parent, Node child)` : Entfernt einen Node aus dem Programm
* ´void getUnlocked()` : Gibt zurück, ob das Programm geunlockt ist (sich also schon ein Nutzer angemeldet hat)