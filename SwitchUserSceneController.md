# SwitchUserSceneController
Der `SwitchUserSceneController` dient zu Verarbeitung der ButtonActions der `SwitchUserScene`. <br>
In diesem Fenster kann man den Nutzer wechseln. Momentan noch ohne Passwort, dies kann aber später noch in das Programm implementiert werden

## Attribute 
* `Textfield select` : Hier kann der Nutzer seinen Wunschnutzer hinzufügen 
* `Textfield add` : siehe oben 
* `Label selectedUser` : zeigt den ausgewählten Nutzer an 
## Methoden
* `handleBack()` : Öffnet das `MainWindow`
* `handleSelect()` :  Ändert den Nutzer auf den, der im Feld eingegeben wurde. 
* `handleAdd()` : Fügt einen neuen Nutzer hinzu und setzt diesen gleich als aktuellen Nutzer fest