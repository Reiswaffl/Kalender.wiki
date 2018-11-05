# FreeTimeSceneController
Der `FreeTimeSceneController` dient zum verarbeiten der ButtonActions der `FreeTimeScene`. <br>
In diesem Fenster kann man einen neuen Termin hinzufügen. 
## Attribute 
* `TextField start` : Hier kann der Start des Termins eingetragen werden 
* `TextField end` : Hier kann das Ende des Termins eingetragen werden
* `Textfield input` : Dies dient als Input für die Wiederholung. (e.g. bei wöchentlicher Wiederholung: Montag, oder bei monatlicher Wiederholung: 03 (nur bei permanenten Termin notwendig)
* `Textfield dayinput` :Hier kann das Datum eingetragen werden (nur bei einmaliger Wiederholung)
* `MenuButton repetition` : Hier wird die Wiederholungsperiode angegeben (e.g. monatlich) (nur bei permanenten Terminen notwendig)

## Methoden 
* `confirm()` : Trägt, nach Überprüfung auf Möglichkeit, den  Termin ein
* `week()` : Wandelt die Wochentag-Eingabe in einen für die Computer verarbeitbaren Wert um 
