## Getting started

1. **(muss)** Um ioBroker.jarvis nutzen zu können, müssen zunächst gewünschten **Geräte definiert** werden (siehe [Geräte (Devices)](https://github.com/Zefau/ioBroker.jarvis/wiki/Ger%C3%A4te-(Devices))). Die definierten Geräte sind als JSON manuell in den Datenpunkt `jarvis.0.devices` zu schreiben.
2. **(muss)** Nach der Definition der Geräte ist es abschließend notwendig, das **Layout** (und damit die Anzeige) zu definieren (siehe [Einstellungen: Layout](https://github.com/Zefau/ioBroker.jarvis/wiki/Einstellungen:-Layout)). Die definierten Einstellungen sind als JSON manuell in den Datenpunkt `jarvis.0.settings` zu schreiben.
3. *(kann)* Zur Individualisierung der Icons oder States (auch in Abhängigkeit des Wertes eines States) können die Geräte individuell mithilfe der spezifischen Einstellungen konfiguriert werden, siehe [
Felder zur Individualisierung](https://github.com/Zefau/ioBroker.jarvis/wiki/Ger%C3%A4te-(Devices)#felder-zur-individualisierung).


## Schnell-Start
### Beispiel für `jarvis.0.devices`
```
a
```

### Beispiel für `jarvis.0.settings` (4 Tabs)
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
<kbd>![Screenshot des Beispiels konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Screenshots/1582972055743-dashboard.png)</kbd>

#### Tab Map
<kbd>![Screenshot des Beispiels konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Screenshots/1582972057218-map.png)</kbd>

#### Tab Statistik
<kbd>![Screenshot des Beispiels konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Screenshots/1582972058280-statistik.png)</kbd>

#### Tab Status
<kbd>![Screenshot des Beispiels konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Screenshots/1582972058514-status.png)</kbd>

