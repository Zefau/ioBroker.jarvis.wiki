## Geräte

Ein Gerät stellt Element dar, welches durch einen Namen, Gewerk und seine Zustände beschrieben ist, z. B. ist das Vitrinenlicht (Name) ein Licht (Gewerk) mit den Zuständen an/aus, dimmer und ggf. einer Farbauswahl (rgb / hue).
Mehr über die Gewerke kann [hier nachgelesen](de-Functions) werden.


## Gerätekonfiguration

Die Gerätekonfiguration kann in den jarvis Einstellungen je Gerät vorgenommen werden.

![Gerätekonfiguration](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/wiki/de-Gerätekonfiguration.png)


### Konfiguration der Datenpunkte / States

| Label | Information | Format |
| ----- | ----------- | ------ |
| Datenpunkt (Anzeige) (`state`) | Datenpunkt dessen State als Wert angezeigt wird | text |
| Datenpunkt Stil (`stateStyle`) | Stil des angezeigten Wertes (im JSON Format) | json |
| Anzeigevariante (`display`) | Texte die den angezeigten Wert ersetzen (im JSON Format) | json |
| Label (`label`) | - | text |
| Einheit (`unit`) | Einheit des Datenpunkts, z. B. % oder ° | text |
| Datenpunkt (Trigger) (`action`) | Datenpunkt der zum Schalten getriggert wird | text |
| Icon (`icon`) | [Material Icon (klick zur Ansicht aller Icons)](https://materialdesignicons.com/) | json |
| Icon Stil (`iconStyle`) | Stil des Icons (im JSON Format) | json |


### Beispielkonfigurationen

### Gewerk `blind`
#### Shelly
- `level`
  - State: `.Shutter.Position`
  - Aaction: `.Shutter.Position`
- `activity`
  - State: `.Shutter.state`
  - Aaction: `.Shutter.Pause`