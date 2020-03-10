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
                        "action":"hue-extended.0.lights.023-licht_oberschrank.action.level",
                        "label": "Mein eigenes Label für Helligkeit"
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

Um einen eigenen Bezeichner bzw. ein eigenes Label für den State anzuzeigen, kann `label` genutzt werden.

#### `primaryStateKey` und `secondaryStateKey`
Der `primaryStateKey` ist der erste Eintrag unter `states`, respektive ist `secondaryStateKey` der zweite Eintrag unter `states`. In den meisten Modulen werden diese States primär genutzt und angezeigt. Alle weiteren Einträge unter `states` werden im Popup-Dialog (also in den Details) angezeigt.

### Feld `jarvis`
Die globalen Anzeige-Konfiguration für jarvis sieht die folgenden Felder vor (alle Felder sind *optional*, außer **`group`**):

| Feld (alphabetisch) | Beschreibung | mögliche Werte / Beispiel |
| ---- | ------------ | -------- |
| *`divider`* | Fügt einen Trennstrich vor (`before`) oder nach (`after`) dem Gerät ein (abhängig des Moduls). | `before` (Standard) oder `after` |
| **`group`** | Mit der Gruppe können mehrere Geräte zusammengefasst / gruppiert angezeigt werden. [Dieses Beispiel](https://github.com/Zefau/ioBroker.jarvis/blob/master/jarvis/documentation/Modules/StateList1.png) zeigt eine Gruppe mit 4 Geräten. | *beliebiger Name / Wert* |
| *`hiddenStates`* | Liste mit States, die von jarvis zwar geladen, aber nicht angezeigt werden. | - |
| *`icon`* | siehe [Abschnitt `Felder zur Individualisierung`](https://github.com/Zefau/ioBroker.jarvis/wiki/Ger%C3%A4te-(Devices)#felder-zur-individualisierung) | - |
| *`ignoredStates`* | Liste mit States, die von jarvis ignoriert (und damit nicht geladen) werden. | - |
| *`label`* | alternativer Bezeichner des Geräts als Anzeige-Name | - |
| *`primaryStateKey`* | Dieses Feld dient dem Überschreiben des primären States mit einem anderen State. | *ein Eintrag aus `states`* |
| *`secondaryStateKey`* | Dieses Feld dient dem Überschreiben des sekundären States mit einem anderen State. | *ein Eintrag aus `states`* |
| *`sort`* | Sortierung des Geräts bezogen auf die Position innerhalb der Gruppe (`group`). | *numerischer Wert* |
| *`state`* | siehe [Abschnitt `Felder zur Individualisierung`](https://github.com/Zefau/ioBroker.jarvis/wiki/Ger%C3%A4te-(Devices)#felder-zur-individualisierung) | - |
| *`style`* | siehe [Abschnitt `Felder zur Individualisierung`](https://github.com/Zefau/ioBroker.jarvis/wiki/Ger%C3%A4te-(Devices)#felder-zur-individualisierung) | - |
| *`unit`* | siehe [Abschnitt `Felder zur Individualisierung`](https://github.com/Zefau/ioBroker.jarvis/wiki/Ger%C3%A4te-(Devices)#felder-zur-individualisierung) | - |
| *`value`* | siehe [Abschnitt `Felder zur Individualisierung`](https://github.com/Zefau/ioBroker.jarvis/wiki/Ger%C3%A4te-(Devices)#felder-zur-individualisierung) | - |


#### Individualisierung der Werte
Für die Felder `value`, `unit`, `icon` oder `state` greifen abhängig der angegebenen `function` des Geräts vordefinierte Werte, siehe [Gewerke (Functions)](https://github.com/Zefau/ioBroker.jarvis/wiki/Gewerke-(Functions)).

Diese Standard-Werte können durch die Felder `value`, `unit`, `icon` oder `state` aber auch sehr individuell (auch in Abhängigkeit des Wertes eines States) überschrieben werden.

##### Struktur
```
"tv_livingroom":{
      ... Koonfigruation des Geräts ...
      "jarvis":{
            ... andere Felder ...
            "icon":{
                  "... Zustand des States ...": "... individuelle Konfigruation ..."
            }
      }
}
```


##### Beispiel `icon`
Nachfolgend ein Beispiel für `icon`, welche in Abhängigkeit des Wertes des States (`true` oder `false`, aber auch alle anderen Werte) ein individuelles Icon lädt:

```
"tv_livingroom":{
      "name":"TV (Wohnzimmer)",
      "room":"living_room",
      "function":"entertainment",
      "states":{
            "power":{
                  "state":"javascript.0.smarthome._status.entertainment.tvOn",
                  "action":"javascript.0.smarthome.actions.entertainment.tvOnOff"
            }
            ... weitere States ...
      },
      "jarvis":{
            "label":"Fernseher",
            "group":"Multimedia",
            "sort":1,
            "icon":{
                  "true":"television",
                  "false":"television-off"
            }
      }
}
```

##### Beispiel `state`
Analog dazu kann auch ein anderer Wert für den Wert des States angezeigt werden.

```
"tv_livingroom":{
      ... Koonfigruation des Geräts ...
      "jarvis":{
            ... andere Felder ...
            "state":{
                  "true":"TV angeschaltet",
                  "false":"TV ausgeschaltet"
            }
      }
}
```

#### Individualisierung der Styles
Die Styles können für Icons (`icon`) oder den State Wert (`state`) angepasst werden.

##### Struktur
```
"tv_livingroom":{
      ... Koonfigruation des Geräts ...
      "jarvis":{
            ... andere Felder ...
            "styles":{
                  "icon": "... Styles für das Icon ...",
                  "state": "... Styles für den State ...",
            }
      }
}
```

##### Beispiel `style` für `state`
```
"tv_livingroom":{
      ... Koonfigruation des Geräts ...
      "jarvis":{
            ... andere Felder ...
            "styles":{
                  "state":{
                        "true":{
                              "color":"#090",
                              "fontWeight":"bold"
                        },
                        "false":{
                              "color":"#999"
                        }
                  }
            }
      }
}
```