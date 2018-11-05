# Reader 
Mit der Klasse `Reader` wird das lesen etwas weniger elementarere, hier sind die Eingabeparameter teilweise etwas ungenauer. Die Aufgabe dieser Klasse besteht darin die `Node`-Rückgabe des `xmlReader` in Einen `String`-Wert umzuwandeln, der dann in `ArrayList` zurückgegeben werden kann.

## Attribute
* `XMLReader xmlReader` : Gibt die Informationen aus dem `XML-File` zurück (sehr elementar)

## Methoden 
* `ReturnValue getDayInformation(String user, int date)` : Gibt alle Termine eines Tages mit deren Zeiten zurück 
* `Periods getPeriodsInformation(String user, int date, String start)` : Gibt die Informationen einer Periode zurück 
* `PermAppointments getPermAppointments(String user)` : Gibt alle Permanenttermininformationen abhängig vom Nutzer zurück in Form von mehreren ArrayLists zurück, die in einen PermAppointments-Objekt gespeichert werden.
* `ArrayList<String> getUserList()` : Gibt eine ArrayList mit allen Nutzernamen zurück
* `boolean isRegistered(String id)` : Überprüft, ob ein Nutzer bereits eingetragen ist. 
* `String, get nextFreeDay()`: Gibt den nächsten freien Tag (Tag ohne Termine, der nicht geblockt ist zurück) 
* `String getCurrentUser()`: Gibt den aktuellen Nutzer zurück 
* `String FormToString()` : `private`, dient um das Datum in einen String umzuwandeln, der für den `xmlReader` nutzbar ist
* `boolean getUnlocked()` : Wandelt die `getUnlocked()`- Methode von einen `String` in ein `boolean` um 