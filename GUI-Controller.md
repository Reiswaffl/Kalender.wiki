# GUIController

Die `GUIController`- Klasse dient zum verarbeiten der Buttonactions des `MainWindows`. <br>
Dieses Fenster ist (wie der Name bereits sagt) das Hauptfenster und dient als Menü, über das man alle Funktionen erreichen kann, sowie als Übersicht. 

## Attribute:
* `Label datetime` : Zeigt das aktuelle Datum an
* `Label currentUser` : Zeigt den aktuellen Nutzer an
* `currentDay` : Zeigt den aktuellen Wochentag an <br>
Zeigt den Wochentag des
* `day1` : nächsten
* `day2` : übernächsten
* `day3` : 3 Tage späteren 
* `day4` : 4 Tage späteren
* `day5` : 5 Tage späteren 
* `day6` : 6 Tage späteren <br> 
Tages an. 
* `currentDayInfo`: Information des aktuellen Tages 
* `day1Info` : siehe oben 
* `day2Info` : siehe oben 
* `day3Info` : siehe oben 
* `day4Info` : siehe oben 
* `day5Info` : siehe oben 
* `day6Info` : siehe oben 

## Methoden 
* `initialie()` : Wird jedes mal beim Öffnen des Fensters aufgerufen; updates alle Labels 
* `AddAppiontmentScene()` : Öffnet das Fenster der `AddAppiontmentScene`
* `AppiontmentRequest()` : Öffnet das Fester der `AppiontmentRequestScene`
* `GetNextFreeDay()` : Öffnet das Fenster der `GetNextFreeDayScene`
* `SwitchUser()` : Öffnet das Fenster der `SwitchUserScene`