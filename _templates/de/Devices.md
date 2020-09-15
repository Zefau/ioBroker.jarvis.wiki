## Geräte

Ein Gerät stellt Element dar, welches durch einen Namen, Gewerk und seine Zustände beschrieben ist, z. B. ist das Vitrinenlicht (Name) ein Licht (Gewerk) mit den Zuständen an/aus, dimmer und ggf. einer Farbauswahl (rgb / hue).
Mehr über die Gewerke kann [hier nachgelesen](de-Functions) werden.


## Gerätekonfiguration

Die Gerätekonfiguration kann in den jarvis Einstellungen je Gerät vorgenommen werden.

![Gerätekonfiguration](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/wiki/de-Gerätekonfiguration.png)


### Konfiguration der Datenpunkte / States

{DEVICE_STATES_CONFIG}


### Beispielkonfigurationen

### Gewerk `blind`
#### Shelly
- `level`
  - State: `.Shutter.Position`
  - Aaction: `.Shutter.Position`
- `activity`
  - State: `.Shutter.state`
  - Aaction: `.Shutter.Pause`