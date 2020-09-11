## Gewerke

Die Gewerke definierten den Typs eines Geräts, z. B. Licht oder Heizung. 

Grundsätzlich kann durch den Benutzer in Jarvis alles frei definiert und konfiguriert werden. Die Gewerke liefern hierzu bestimmte Voreinstellungen als Grundlage (die jedoch überschrieben werden können).


## Übersicht der Gewerke
- [blind](#modul-blind)
- [door](#modul-door)
- [heating](#modul-heating)
- [light](#modul-light)
- [location](#modul-location)
- [user](#modul-user)
- [window](#modul-window)
- [_defaults](#modul-_defaults)


<h3>Gewerk <code>blind</code></h3>
<table><tr><th>Datenpunkt</th><th>Datenpunkt Stil</th><th>Anzeige</th><th>Einheit</th><th>Icon</th><th>Icon Stil</th></tr>
<tr><td><pre>level</pre></td><td>-</td><td>-</td><td><pre lang="json">%</pre></td><td><pre lang="json">{
   "default": "window-shutter-open",
   ">90": "window-shutter-open",
   "<=90": "window-shutter"
}</pre></td><td>-</td></tr>
<tr><td><pre>level2</pre></td><td>-</td><td>-</td><td><pre lang="json">%</pre></td><td><pre lang="json">{
   "default": "window-shutter-open",
   ">90": "window-shutter-open",
   "<=90": "window-shutter"
}</pre></td><td>-</td></tr>
<tr><td><pre>activity</pre></td><td>-</td><td><pre lang="json">{
   "true": "blind#activity#true",
   "false": "blind#activity#false"
}</pre></td><td>-</td><td><pre lang="json">{
   "true": "pan-vertical",
   "false": "dots-vertical"
}</pre></td><td>-</td></tr>
</table>

<h3>Gewerk <code>door</code></h3>
<table><tr><th>Datenpunkt</th><th>Datenpunkt Stil</th><th>Anzeige</th><th>Einheit</th><th>Icon</th><th>Icon Stil</th></tr>
<tr><td><pre>open</pre></td><td>-</td><td><pre lang="json">{
   "true": "door#open#true",
   "false": "door#open#false"
}</pre></td><td>-</td><td><pre lang="json">{
   "true": "door-open",
   "false": "door-closed"
}</pre></td><td>-</td></tr>
<tr><td><pre>lock</pre></td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>
</table>

<h3>Gewerk <code>heating</code></h3>
<table><tr><th>Datenpunkt</th><th>Datenpunkt Stil</th><th>Anzeige</th><th>Einheit</th><th>Icon</th><th>Icon Stil</th></tr>
<tr><td><pre>temperature</pre></td><td>-</td><td>-</td><td><pre lang="json">°C</pre></td><td><pre lang="json">"radiator"</pre></td><td>-</td></tr>
<tr><td><pre>setTemperature</pre></td><td>-</td><td>-</td><td><pre lang="json">°C</pre></td><td><pre lang="json">"thermometer-chevron-up"</pre></td><td>-</td></tr>
<tr><td><pre>humidity</pre></td><td>-</td><td>-</td><td><pre lang="json">%</pre></td><td>-</td><td>-</td></tr>
<tr><td><pre>boost</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">"radiator"</pre></td><td>-</td></tr>
</table>

<h3>Gewerk <code>light</code></h3>
<table><tr><th>Datenpunkt</th><th>Datenpunkt Stil</th><th>Anzeige</th><th>Einheit</th><th>Icon</th><th>Icon Stil</th></tr>
<tr><td><pre>power</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">{
   "true": "lightbulb-on",
   "false": "lightbulb-off-outline"
}</pre></td><td>-</td></tr>
<tr><td><pre>level</pre></td><td><pre lang="json">{
   "0": {
      "color": "#999"
   }
}</pre></td><td><pre lang="json">{
   "0": "light#level#off"
}</pre></td><td><pre lang="json">val => val > 0 ? \ %\ : null</pre></td><td><pre lang="json">{
   "0": "lightbulb-off-outline",
   "default": "lightbulb-on"
}</pre></td><td>-</td></tr>
<tr><td><pre>ct</pre></td><td>-</td><td>-</td><td><pre lang="json">°K</pre></td><td><pre lang="json">{
   "default": "thermometer"
}</pre></td><td>-</td></tr>
<tr><td><pre>colorTemperature</pre></td><td>-</td><td>-</td><td><pre lang="json">°K</pre></td><td><pre lang="json">{
   "default": "thermometer"
}</pre></td><td>-</td></tr>
<tr><td><pre>hue</pre></td><td>-</td><td>-</td><td><pre lang="json">°</pre></td><td><pre lang="json">{
   "default": "palette"
}</pre></td><td>-</td></tr>
<tr><td><pre>rgb</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">{
   "default": "palette"
}</pre></td><td>-</td></tr>
<tr><td><pre>hsv</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">{
   "default": "palette"
}</pre></td><td>-</td></tr>
<tr><td><pre>hex</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">{
   "default": "palette"
}</pre></td><td>-</td></tr>
</table>

<h3>Gewerk <code>location</code></h3>
<table><tr><th>Datenpunkt</th><th>Datenpunkt Stil</th><th>Anzeige</th><th>Einheit</th><th>Icon</th><th>Icon Stil</th></tr>
<tr><td><pre>position</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">"map-marker"</pre></td><td>-</td></tr>
<tr><td><pre>presence</pre></td><td>-</td><td><pre lang="json">{
   "true": "location#presence#true",
   "false": "location#presence#false"
}</pre></td><td>-</td><td><pre lang="json">{
   "true": "map-marker-radius",
   "false": "map-marker-remove-outline"
}</pre></td><td>-</td></tr>
<tr><td><pre>users</pre></td><td>-</td><td><pre lang="json">{
   "": "location#users#empty"
}</pre></td><td>-</td><td><pre lang="json">{
   "": "account-group-outline",
   "default": "account-group"
}</pre></td><td>-</td></tr>
</table>

<h3>Gewerk <code>user</code></h3>
<table><tr><th>Datenpunkt</th><th>Datenpunkt Stil</th><th>Anzeige</th><th>Einheit</th><th>Icon</th><th>Icon Stil</th></tr>
<tr><td><pre>position</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">"map-marker"</pre></td><td>-</td></tr>
<tr><td><pre>location</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">"account"</pre></td><td>-</td></tr>
<tr><td><pre>battery</pre></td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td></tr>
</table>

<h3>Gewerk <code>window</code></h3>
<table><tr><th>Datenpunkt</th><th>Datenpunkt Stil</th><th>Anzeige</th><th>Einheit</th><th>Icon</th><th>Icon Stil</th></tr>
<tr><td><pre>open</pre></td><td>-</td><td><pre lang="json">{
   "true": "window#open#true",
   "false": "window#open#false"
}</pre></td><td>-</td><td><pre lang="json">{
   "true": "window-open-variant",
   "false": "window-closed-variant"
}</pre></td><td>-</td></tr>
</table>

<h3>Gewerk <code>_defaults</code></h3>
<table><tr><th>Datenpunkt</th><th>Datenpunkt Stil</th><th>Anzeige</th><th>Einheit</th><th>Icon</th><th>Icon Stil</th></tr>
<tr><td><pre>_any</pre></td><td><pre lang="json">{
   "true": {
      "color": "#090",
      "fontWeight": "bold"
   },
   "false": {
      "color": "#999"
   }
}</pre></td><td><pre lang="json">{
   "true": "on",
   "false": "off"
}</pre></td><td>-</td><td>-</td><td>-</td></tr>
<tr><td><pre>battery</pre></td><td>-</td><td>-</td><td><pre lang="json">%</pre></td><td><pre lang="json">{
   ">80": "battery-high",
   "<=80": "battery-medium",
   "<=30": "battery-low",
   "<=10": "battery-outline",
   "<=5": "battery-alert-variant-outline"
}</pre></td><td>-</td></tr>
<tr><td><pre>door</pre></td><td>-</td><td><pre lang="json">{
   "true": "open",
   "false": "closed"
}</pre></td><td>-</td><td><pre lang="json">{
   "true": "door-open",
   "false": "door-closed"
}</pre></td><td>-</td></tr>
<tr><td><pre>humidity</pre></td><td>-</td><td>-</td><td><pre lang="json">%</pre></td><td><pre lang="json">"water-percent"</pre></td><td>-</td></tr>
<tr><td><pre>level</pre></td><td>-</td><td>-</td><td><pre lang="json">%</pre></td><td>-</td><td>-</td></tr>
<tr><td><pre>lowBattery</pre></td><td><pre lang="json">{
   "true": {
      "color": "#900",
      "fontWeight": "bold"
   },
   "false": {
      "color": "#999"
   }
}</pre></td><td><pre lang="json">{
   "true": "low",
   "false": "full"
}</pre></td><td>-</td><td><pre lang="json">{
   "true": "battery-alert-variant-outline",
   "false": "battery-high"
}</pre></td><td>-</td></tr>
<tr><td><pre>position</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">"map-marker"</pre></td><td>-</td></tr>
<tr><td><pre>power</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">"power"</pre></td><td>-</td></tr>
<tr><td><pre>reachable</pre></td><td><pre lang="json">{
   "true": {
      "color": "#090"
   },
   "false": {
      "color": "#900",
      "fontWeight": "bold"
   }
}</pre></td><td><pre lang="json">{
   "true": "reachable",
   "false": "not reachable"
}</pre></td><td>-</td><td><pre lang="json">{
   "true": "lan-connect",
   "false": "lan-disconnect"
}</pre></td><td>-</td></tr>
<tr><td><pre>temperature</pre></td><td>-</td><td>-</td><td><pre lang="json">°C</pre></td><td><pre lang="json">"thermometer"</pre></td><td>-</td></tr>
<tr><td><pre>trigger</pre></td><td>-</td><td>-</td><td>-</td><td><pre lang="json">"power"</pre></td><td>-</td></tr>
<tr><td><pre>unreach</pre></td><td><pre lang="json">{
   "true": {
      "color": "#900",
      "fontWeight": "bold"
   },
   "false": {
      "color": "#090"
   }
}</pre></td><td><pre lang="json">{
   "true": "not reachable",
   "false": "reachable"
}</pre></td><td>-</td><td><pre lang="json">{
   "true": "lan-disconnect",
   "false": "lan-connect"
}</pre></td><td>-</td></tr>
<tr><td><pre>wind</pre></td><td>-</td><td>-</td><td><pre lang="json">km/h</pre></td><td><pre lang="json">"weather-windy"</pre></td><td>-</td></tr>
</table>
