# Writer 
Die Klasse dient, wie der Name bereits sagt, zum Beschreiben des `XML-Files`. Hier werden die Daten jedoch nicht direkt geschrieben, sondern nur geprüft, ob ds ganze möglich ist und dann also `Nodes` oder `Attributes` an der `xmlReader` übergeben.

## Attribute 
* `XMLReader xmlReader` : Wird zum eigentlichen Beschreiben des `XMl-Files` benötigt
* `int[12] daysInMonth` : Gibt für jeden Tag die Anzahl der maximalen Tage an

## Methoden 
* `SwitchUser()`: Zu ändern der Nutzers 
* `AddUser()` : Erstellt einen neuen Nutzer - `Node` 
* `Update()` : Bringt den `xmlReader` dazu die das `Document` einzulesen, was zur Folge hat, dass Änderungen während des Laufes der Programms jetzt auch berücksichtigt werden
* `AddPeriod` : Fügt eine neuen Period - `Node` hinzu