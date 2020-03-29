## Einführung

Die Einstellungen für ioBroker.jarvis erfolgen im [JSON-Format](https://de.wikipedia.org/wiki/JavaScript_Object_Notation) und sind in den Datenpunkt `jarvis.0.settings` zu schreiben bzw. zu speichern.

Alle Eingaben können mit dem [JSON Formatter & Validator](https://jsonformatter.curiousconcept.com/) hinsichtlich der korrekten Syntax getestet und validiert werden.


## Format (Beispiel)

```
{
   "language":"en",
   "pageTitle":"Smart Home",
   "layout":"... siehe Layout-Einstellungen ..."
}
```

## komplettes Beispiel für `jarvis.0.settings`

<details>
  <summary>öffne komplettes Beispiel</summary>

### Beispiel für 4 Tabs
```
{
   "layout":{
      "monitor-dashboard|Dashboard":{
         "1":{
            "datetime":{
               "component":"DateTime",
			   "format":"iiii, dd. MMMM yyyy, HH:mm",
			   "title": "Uhrzeit",
			   "sun": true
            },
            "wetter-station":{
               "component":"StateListHorizontal",
               "icon":"weather-partly-cloudy"
            },
            "licht":{
               "icon":"lightbulb-group"
            }
         },
         "2":{
            "haushalt":null,
            "multimedia":{
               "icon":"television-play"
            }
         },
         "3":{
            "familie":{
               "icon":"account-group"
            },
            "türen&fenster":null,
            "jalousien":null,
            "heizung":null
         }
      },
      "map|Map":{
         "map":{
            "component":{
               "module":"Map",
               "defaultZoom":14
            }
         }
      },
      "chart-line|Statistik":{
         "1":{
            "heizung-verlauf":{
               "component":"Chart",
               "chartType":"line",
			   "chartFilter":{
				"selectedTimeRangeValue":2,
				"selectedTimeRangeUnit":"months",
				"selectedDateTime":"2020,1,1"
			   },
			   "chartConfig": {
				"yLeftAxisUnitBefore": "",
				"yLeftAxisUnitAfter": " °C"
			   }
            },
            "verbrauchsverlauf":{
               "component":"Chart",
               "chartType":"line"
            }
         },
         "2":{
            "wetter-verlauf":{
               "component":"Chart",
               "chartType":"line",
			   "chartConfig": {
				"yAxes": [{
						"id": "brightness",
						"type": "linear",
						"position": "right"
				}]
			   }
            }
         }
      },
      "settings|Status":{
         "1":{

         },
         "2":{
            "adapter-status":{
               "component":"AdapterStatus"
            }
         },
         "3":{

         }
      }
   }
}
```

### Ergebnis
#### Tab Dashboard
<kbd>![Screenshot des Beispiels konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Screenshots/1582972055743-dashboard.png)</kbd>

#### Tab Map
<kbd>![Screenshot des Beispiels konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Screenshots/1582972057218-map.png)</kbd>

#### Tab Statistik
<kbd>![Screenshot des Beispiels konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Screenshots/1582972058280-statistik.png)</kbd>

#### Tab Status
<kbd>![Screenshot des Beispiels konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Screenshots/1582972058514-status.png)</kbd>

</details>

## in jarvis konfigurierbare Einstellungen
### Page Settings
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| language | Spracheinstellung von jarvis | `{"de":"Deutsch","en":"English"}` |  |
| pageFavicon | Favicon im Browser | base64 Wert der Grafik |  |
| pageTitle | Titel im Browser | beliebiger text | `jarvis - just another remarkable vis` |
### Theme Settings
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| themeColorPrimary | Primäre Farbe des Themes | [Der Farbwert kann ein Wert aus der Farbpalette in der Form `HUE\|SHADE` (z. B. `blue\|700`) sein. Alternativ kann ein Hex oder RGB angegeben werden.](https://material-ui.com/customization/color/#color-palette) | `blue\|700` |
| themeColorSecondary | Sekundäre Farbe des Themes | [Der Farbwert kann ein Wert aus der Farbpalette in der Form `HUE\|SHADE` (z. B. `pink`) sein. Alternativ kann ein Hex oder RGB angegeben werden.](https://material-ui.com/customization/color/#color-palette) | `pink` |
| defaultBoxIcon | Standard Widget-Box Icon | beliebiger text | `home` |


## Experten-Einstellungen
### Einstellung `theme `
Alle Einstellungen des Themes können mit der Einstellung `theme` überschrieben werden.

#### Format
```
{
   ... weitere Einstellungen ...
   "theme": {
      ... Theme Einstellungen ...
   }
}
```

Alle Theme Einstellungen sind unter [Theme-Konfigurationsvariablen](https://material-ui.com/de/customization/theming/#theme-konfigurationsvariablen) dokumentiert.


#### Beispiel
```
{
   "theme":{
      "typography":{
         "subtitle1":{
            "fontSize":12
         },
         "body1":{
            "fontWeight":500
         },
         "button":{
            "fontStyle":"italic"
         }
      }
   }
}
```

### Einstellung `translations`
#### Format
```
{
   ... weitere Einstellungen ...
   "translations": {
      "Sprache": {
         "Wort 1": "Übersetzung 1",
         "Wort 2": "Übersetzung 2",
         ... weitere Übersetzungen ...
      }
   }
}
```

#### Beispiel
```
{
   "translations": {
      "de": {
         "user#location": "Ort des Benutzers"
      }
   }
}
```