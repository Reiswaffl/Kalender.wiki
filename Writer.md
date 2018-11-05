# Writer 
Die Klasse dient, wie der Name bereits sagt, zum Beschreiben des `XML-Files`. Hier werden die Daten jedoch nicht direkt geschrieben, sondern nur geprüft, ob ds ganze möglich ist und dann also `Nodes` oder `Attributes` an der `xmlReader` übergeben.

## Attribute 
* `XMLReader xmlReader` : Wird zum eigentlichen Beschreiben des `XMl-Files` benötigt
* `int[12] daysInMonth` : Gibt für jeden Tag die Anzahl der maximalen Tage an

## Methoden 
* `void SwitchUser()`: Zu ändern der Nutzers 
* `String AddUser()` : Erstellt einen neuen Nutzer - `Node` 
* `void Update()` : Bringt den `xmlReader` dazu die das `Document` einzulesen, was zur Folge hat, dass Änderungen während des Laufes der Programms jetzt auch berücksichtigt werden
* `void AddPeriod(!ATTS_period)` : Fügt eine neuen Period - `Node` - hinzu
* `void AddPermAppointment(!ATTS_permAppointment)` : Fügt ein Permanenttermin - `Node` - hinzu
* `void removePermAppointments(String user, String start, String weekday, String repetition)` : Löscht einen Permanenttermin, abhängig von er Eingabe
* `void removeNode(String user, String date, String date)` : Löscht einen normalen Termin, abhängig von der Eingabe
* `void setup(String year, String month)` : Löscht den letzten Monat, um die Dateigeöße möglichst klein zu halten
* `void setUnlocked()` :Setzt das Programm auf unlocked, es hat sich ale der erste Nutzer angemeldet