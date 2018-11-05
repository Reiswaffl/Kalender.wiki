#AddPermanentAppointmentSceneController
Der `AddAppointmentSceneController` dient zum verarbeiten der ButtonActions der `AddAppointmentScene`. <br>
In diesem Fenster kann ein permanenter Termin hinzugefügt werden
## Attribute 
* `TextField start` : Hier kann der Start des Termins eingetragen werden 
* `Textfield end` : Hier kann das Ende des Termins eingetragen werden
* `Textfield content` :Hier kann der Inhalt des Termins eingetragen werden
* `MenuButton repetition` : Hier wird die Wiederholungsperiode angegeben (e.g. monatlich) (nur bei permanenten Terminen 
notwendig)
* `MenuButton weekday` : Hier kann das Wiederholungsparameter angegeben werden (z.b Montag bei wöchentlicher Wiederholung, oder 03 bei monatlicher Wiederholung

## Methoden 
* `add()` : Fügt den Termin hinzu
* `week()` : Wandelt die Wochentag-Eingabe in einen für die Computer verarbeitbaren Wert um 
