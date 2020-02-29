## Format
### Parameter `layout`
Über den Parameter `layout` wird das Layout und damit das Aussehen von jarvis, also die Tabs (optional) und der Grid, festgelegt.
```
{
   ... andere Einstellungen ...

   "layout":{
      ... Tabs und / oder Grid ...
   }
}
```

### Tabs (optional)
Tabs können optional genutzt werden. Ein Tab wird direkt unter `layout` aufgeführt indem eine beliebige Zeichenkette verwendet wird, z. B.
```
{
   ... andere Einstellungen ...

   "layout":{
      "Mein erster Tab":{
         ... Grid für Tab 1 ...
      },
      "Mein zweiter Tab":{
         ... Grid für Tab 2 ...
      }
   }
}
```

Es kann optional ein Icon mit einer Pipe (`|`) vorangestellt werden, z.B.
```
{
   "layout":{
      "heart|Mein erster Tab":{
         ... Grid für Tab 1 ...
      }
   }
}
```
Es werden alle Icons von https://materialdesignicons.com/ unterstützt.


Alternativ können Tabs auch nur aus einem Icon bestehen, z.B.
```
{
   "layout":{
      "heart|":{
         ... Grid für Tab 1 ...
      }
   }
}
```


### Grids (Spalten)
Grids sind Spalten zur Strukturierung und Anzeige der einzelnen Module. Grids können beliebig viele Spalten enthalten und werden entweder in Tabs genutzt (siehe oben) oder - wenn keine Tabs genutzt werden sollen - direkt unter `layout`.

Grid im Tab:
```
{
   "layout":{
      "heart|":{
         "1":{
            ... meine erste Spalte in einem Tab ...
         },
         "2":{
            ... meine zweite Spalte im selben Tab ...
         }
      }
   }
}
```

Grid ohne Tabs:
```
{
   "layout":{
      "1":{
         ... meine erste Spalte in einem Tab ...
      },
      "2":{
         ... meine zweite Spalte im selben Tab ...
      }
   }
}
```


### Anzeige von Geräten (Devices)

Um nun in den Tabs bzw. im Grid die Geräte anzuzeigen, wird die entsprechende Gruppe (`group`) der `jarvis` Konfiguration des Geräts (siehe [Geräte (Devices)](https://github.com/Zefau/ioBroker.jarvis/wiki/Ger%C3%A4te-(Devices))) angegeben, z.B. für die Gruppe `licht`

```
{
   "layout":{
      "monitor-dashboard|Dashboard":{
         "1":{
            "licht":{
               "icon":"lightbulb-group"
            }
         }
      }
   }
}
```

Die weitere Verschachtelung der Gruppe dient der Angabe der [globalen Einstellungen](https://github.com/Zefau/ioBroker.jarvis/wiki/Modules-(Modules)#globale-einstellungen-f%C3%BCr-module) oder [spezifischen Einstellungen für das jeweils genutzte Modul](https://github.com/Zefau/ioBroker.jarvis/wiki/Modules-(Modules)#liste-der-module).

Die Angabe `"component":"DateTime"` lädt das Modul `DateTime`. Wird `component` nicht angegeben, wird standardmäßig das Modul `StateList` geladen (wie im obigen Beispiel).

Die Angabe `"icon":"lightbulb-group"` erzeugt ein individuelles Icon der Box, siehe [Globale Einstellungen für Module](https://github.com/Zefau/ioBroker.jarvis/wiki/Modules-(Modules)#globale-einstellungen-f%C3%BCr-module).



## Beispiel einer Einstellung mit 4 Tabs (Spalten: 3, fullscreen, 2 und 3)
```
{
   "layout":{
      "monitor-dashboard|Dashboard":{
         "1":{
            "datetime":{
               "component":"DateTime",
               "format":"iiii, dd. MMMM yyyy, HH:mm",
               "title":"Uhrzeit"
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
            },
            "plex":{
               "component":"Multimedia",
               "title":null,
               "icon":null
            },
            "music":{
               "component":"Multimedia",
               "title":null,
               "icon":null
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
               "defaultZoom":13,
               "defaultPosition":"61.595961,5.0889158"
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
               "chartConfig":{
                  "yLeftAxisUnitBefore":"",
                  "yLeftAxisUnitAfter":" °C"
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
               "chartConfig":{
                  "yAxes":[
                     {
                        "id":"brightness",
                        "type":"linear",
                        "position":"right"
                     }
                  ]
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

## Beispiel einer Einstellung ohne Tabs (3 Spalten)
```
{
   "layout":{
      "1":{
         "datetime":{
            "component":"DateTime",
            "format":"iiii, dd. MMMM yyyy, HH:mm",
            "title":"Uhrzeit"
         },
         "wetter":{
            "component":"Weather",
            "url":"http://api.daswetter.com/index.php?api_lang=de&localidad=98375&affiliate_id=nsbvdokn8791&v=3.0"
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
         },
         "plex":{
            "component":"Multimedia",
            "title":null,
            "icon":null
         },
         "music":{
            "component":"Multimedia",
            "title":null,
            "icon":null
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
   }
}
```
