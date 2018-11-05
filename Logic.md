# Logic 
In der `Logic`-Klasse befindet sich, wie der Name bereits sagt die Logik. Hier wird zum Beispiel übersprüft, ob ein Termin bereits vorhanden ist und die Informationen so soriert, dass sie zu der gewünschten Ausgabe passen. Diese Klasse ist weder direkt in die GUI noch direkt in die Datenspeicherung eingebunden, bildet aber das Herzstück der Logik des Projekts (Daher der Name:-)). 

## Attribute 
* `Writer writer` : Hierüber werden Informationen in der XML-File übergeben (in Form eines`String`)
* `Reader reader` : Hierüber werden die Informationen beschafft (in Form eines `String`)
* `int[] daysInMonth` : Speicher die Anzahl der Tage pro Monat (sollte später durch ein `enum` ersetzt werden 

## Methoden
* `String getDateTime()` : Gibt das aktuelle Datum zurück 
* `String AddAppiontment(!AppoitnemtInformation)` : Fügt einen neuen Termin hinzu und testet zuerst, ob der Termin möglich ist 
* `String AddPermanentAppointment(!AppointmentInformation)` : Fügt einen neuen permanenten Termin hinzu und teste zuerst, ob der Termin möglich ist
* `String getDayInfo()` : Gibt die Informationen für einen bestimmten Tag zurück, schön sortiert 
* `String getDayTimes()` : Gibt die Zeitenfür einen bestimmten Tag zurück, schön sortiert 
* `String addLearningTime(String dateinput, String subjetct` : Trägt Lernzeigen für einen bestimmten Termin ein
* `void SwitchUser()` : Gibt an den `writer` weiter, dieser solle den Nutzer ändern 
* `String AddUser()` : Gibt an den `writer` weiter, dieser solle einen neuen Nutzer erstellen. checkt aber davor, ob dieser bereits exestiert 
* `String GetCurrentUser()` : Gibt den aktuellen Nutzer zurück 
* `String[] DaysInOrder()` : Gibt die nächsten sieben Wochentage (mit richten Name) angefangen bei den aktuellen zurück
* `String TransformToString` : Wandelt das aktuelle Datum in einen String um 
* `String DayMonth()` : Checkt, ob sich der Tag für `GetDayInfo()` noch im aktuellen Monat befindet und handelt entsprechend
* `String deletePermanentAppointment(!AppointmentInformation)` : Löscht einen bereits eingetragenen Permanenttermin, abhängig von der Eingabe
* `String deleteNode(!AppointmentInformation)` : Löscht einen bereites eingetragenen Termin 
* `String removeAppointment(!AppointmentInformation)` entscheidet, ob ein permanenter Termin gelöscht werden soll, oder ein normaler
* `String handelDate(date)` : filteren die Datumseingabe
* `void setup()` : Ermittel aktuelles Jahr und den letzten Monat, um diese an den Writer zu übergeben