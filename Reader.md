# Reader 
Mit der Klasse `Reader` wird das lesen etwas weniger elementarere, hier sind die Eingabeparameter teilweise etwas ungenauer.

## Attribute
* `XMLReader xmlReader` : Gibt die Informationen aus dem `XML-File` zurück (sehr elementar)

## Methoden 
* `ReturnValue getDayInformation(String user, int date)` : Gibt alle Termine eines Tages mit deren Zeiten zurück 
* `Periods getPeriodsInformation(String user, int date, String start)` : Gibt die Informationen einer Periode zurück 
* `String, get nextFreeDay()`: Gibt den nächsten freien Tag (Tag ohne Termine, der nicht geblockt ist zurück) 
* `String getCurrentUser()`: Gibt den aktuellen Nutzer zurück 
* `String FormToString()` : `private`, dient um das Datum in einen String umzuwandeln, der für den `xmlReader` nutzbar ist
* `boolean InTime()` : `private`, überprüft, ob ein Termin zeitlich gesehen möglich ist, (von 18:00 - 16:00 gibt nicht) 
 