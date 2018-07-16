# AddAppiontmentSceneController
Der `AddAppionmentSceneController` dient zum verarbeiten der ButtonActions der `AddAppiontmentScene`. <br>
In diesem Fenster kann man einen neuen Termin hinzufügen. 
## Attribute 
* `TextField jahr` : Hier kann das gewünschte Jahr eingetragen werden 
* `TextField tag` : Hier kann der gewünschte Tag eingetragen werden (von 1-31, je nach Monat)
* `Textfield start` : Hier kann die Anfragszeit des Termins eingetragen werden
* `Textfield end` : Hier kann das Ende des Termins eingetragen werden
* `Textfield content` : Hier kann eine Kurzinformationen über den Termininhalt eingetragen werden (z.B. Tennistrainig)
* `MenuButton mb` : Hier kann der gewünschte Monat ausgewählt werden 
* `Logic Logic` : Zum Eintragen der Termine benötigt es die `Logic`-Klasse; Mit dieser wird außerdem überprüft, ob der Termin bereits belegt ist.

## Methoden 
* `add()` : Die Einträge werden überprüft (auf Vollständigkeit und Kompalitibilität) und dann eingetragen 
* `handleJanuar()` - `handleDecember()` : Dienen zum Auswählen des Monats mit Hilfe des `MenuButtons mb`
