## Einführung

Die Geräte für ioBroker.jarvis werden im [JSON-Format](https://de.wikipedia.org/wiki/JavaScript_Object_Notation) definiert und sind in den Datenpunkt `jarvis.0.devices` zu schreiben bzw. zu speichern.

Alle Eingaben können mit dem [JSON Formatter & Validator](https://jsonformatter.curiousconcept.com/) hinsichtlich der korrekten Syntax getestet und validiert werden.


## Format

```
{
   "GeräteId":{
      "name":"Name des Geräts",
      "room":"Raum in dem sich das Gerät befindet", // optional
      "function":"Gewerk / Funktion des Geräts, z.B. light, blind, door, heating",
      "states":{
         "power":{
            "state":"hue-extended.0.lights.023-licht_oberschrank.action.on",
            "action":"hue-extended.0.lights.023-licht_oberschrank.action.on"
         },
         "level":{
            "state":"hue-extended.0.lights.023-licht_oberschrank.action.level",
            "action":"hue-extended.0.lights.023-licht_oberschrank.action.level"
         },
         "colorTemperature":{
            "state":"hue-extended.0.lights.023-licht_oberschrank.action.colorTemperature",
            "action":"hue-extended.0.lights.023-licht_oberschrank.action.colorTemperature"
         },
         "rgb":{
            "state":"hue-extended.0.lights.023-licht_oberschrank.action.rgb",
            "action":"hue-extended.0.lights.023-licht_oberschrank.action.rgb"
         }
      },
      "jarvis":{
         "group":"Licht",
         "subgroup":"Küche",
         "sort":22
      }
   }
}
```

## Format (Beispiel)

```
{
   "light_cabinet":{
      "name":"Oberschrank",
      "room":"kitchen",
      "function":"light",
      "states":{
         "power":{
            "state":"hue-extended.0.lights.023-licht_oberschrank.action.on",
            "action":"hue-extended.0.lights.023-licht_oberschrank.action.on"
         },
         "level":{
            "state":"hue-extended.0.lights.023-licht_oberschrank.action.level",
            "action":"hue-extended.0.lights.023-licht_oberschrank.action.level"
         },
         "colorTemperature":{
            "state":"hue-extended.0.lights.023-licht_oberschrank.action.colorTemperature",
            "action":"hue-extended.0.lights.023-licht_oberschrank.action.colorTemperature"
         },
         "rgb":{
            "state":"hue-extended.0.lights.023-licht_oberschrank.action.rgb",
            "action":"hue-extended.0.lights.023-licht_oberschrank.action.rgb"
         }
      },
      "jarvis":{
         "group":"Licht",
         "subgroup":"Küche",
         "sort":22
      }
   },
   
   ... weitere Geräte ...
   
}
```

## Beschreibung
### Übersicht
| Feld | Bedeutung |
| ---- | --------- |
| `name` | Name des Geräts |
| `room` | Raum in dem sich das Gerät befindet |
| `function` | Funktion / Gewerk des Geräts (z. B. `light`, `heating`), [siehe aktuell unterstütze Gewerke](https://github.com/Zefau/ioBroker.jarvis/wiki/Gewerke-(Functions)#liste-der-gewerke) |
| `states` | Die durch das Gerät unterstützten Datenpunkte / Zustände / States |
| `jarvis` | Anzeige-Einstellungen für jarvis |

### Feld `states`
Jeder unterstützter Zustand erhält einen Bezeichner. Dieser Bezeichner kann frei gewählt werden und wird in jarvis entsprechend geladen und anzeigt.

Abhängig des Gewerks gibt es fest definierte Zustände, die entsprechend in den Modulen angezeigt werden. Diese fest definierten Zustände je Gewerk sind in der [Liste unterstützer Gewerke](https://github.com/Zefau/ioBroker.jarvis/wiki/Gewerke-(Functions)#liste-der-gewerke) dokumentiert.

Im obigen Beispiel wird das Gerät `light_cabinet` als Gewerk / Funktion `light` (also Licht) definiert. Dieses Gewerk sieht beispielsweise feste Zustände vor, die das Gerät an- oder ausschalten (`power`), die Helligkeit (`level`) oder die Farbe (Farbtemperatur `colorTemperature` oder Farbe `rgb`, `hsv`, `hex` oder `hue`) verändern lassen.

Der Datenpunkt im Feld `state` wird in jarvis geladen und anzeigt. Aktionen / Veränderungen werden auf den Datenpunkt im Feld `action` angewandt. Beide Datenpunkte können gleich sein, wie im obigen Beispiel. Im Falle von HomeMatic IP kann es sich aber auch um unterschiedliche Datenpunkte handeln, z.B. `state` `hm-rpc.0.00021A498B52F5.3.STATE`, aber `action` `hm-rpc.0.00021A498B52F5.4.STATE`.

### Feld `jarvis`
Die Anzeige-Konfiguration für jarvis sieht die folgenden Felder vor:

| Feld | Bedeutung | Beschreibung | Beispiel |
| ---- | --------- | ------------ | -------- |
| `group` | Gruppierung des Geräts | Mit der Gruppe können mehrere Geräte zusammengefasst angezeigt werden. | [Das Beispiel](https://github.com/Zefau/ioBroker.jarvis/blob/master/jarvis/documentation/Modules/StateList1.png) zeigt eine Liste mit 4 Geräten. |
| `subgroup` | Untergruppierung des Geräts | Untergruppierung von Geräten innerhalb einer Gruppe (Geräte mit derselben `group`). | [Das Beispiel](https://github.com/Zefau/ioBroker.jarvis/blob/master/jarvis/documentation/Modules/StateList4.png) zeigt eine Liste mit vielen Lichtern, die nach den Räumen untergruppiert sind.
| `sort` | Sortierung des Geräts | Sortierung des Geräts bezogen auf die Position innerhalb der Gruppe (`group`). | - |

