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