# XMLReader 
Diese Klasse bildet die elementarste Stufe der Datenverarbeiten. Sie arbeitet dirket mit dem `XML-File`. Ihre einzige Aufgabe besteht darin, Nodes einzufügen und Auszugeben. 

## Attribute
* `Document doc` : Das `XML-File`
* `NodeList users` : Hier werden alle Nutzer gespeichert, dass macht das Auslesen der Informationen später einfacher

## Methoden 
* `void Update()` : Läd das `XML-File` neu ein; Das ist wichtig, da sonst Änderungen, die während dem Lauf der Programms gemacht werden nicht beachtet werden 
* `void SwitchUser()` : Ändert die `id` des `currentUser`
* `String GetCurrentUser()` : Gibt den aktuellen Nutzer als String zurück 
* `Node GetUser(String id)` : Gibt den entsprechenen Node zu den gewünschten Nutzer zurück 
* `Node GetYearById(String id, NodeList years)` : Gibt den entsprechenden Node zu dem gewünschten Jahr zurück 
* `Node GetMonthById(String id, NodeList months` : Gibt den entsprechenden Node zu dem gewünschten Month zurück 
* `Node GetDayById(String id, NodeList days`: Gibt den entsprechenden Node zu dem gewünschten Month zurück 
* `Periods GetPeriodByTime(String start, NodeList periods` : Gibt die gewünschte Periode zurück 
* `Element CreateUser(Node parent, String id)` : Erstellt einen neuen Nutzer und gibt das entsprechende Element zurück 
* `Element CreateYear(Node parent, !Atts_year!` : Erstellt ein neues Jahr und gibt das entsprechende Element zurück 
* `Element CreateMonth(Node parent, !Atts_month!)` : Erstellt einen neuen Monat und gibt das entsprechende Element zurück 
* `Element CreateDay(Node parent, !Atts_day!` : Erstellt einen neuen Tag und gibt das entsprechende Element zurück 
* `Element CreatePeriod(Node parent, !Atts_period!` : Erstellt eine neue Periode und gibt die entsprechenden Elemente zurück 
* `void setAttribute(Element node, String att, String value)` : Ändert ein Attribute eines gewünschten `Nodes`