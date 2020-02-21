## Einführung

Die Einstellungen für ioBroker.jarvis erfolgen im [JSON-Format](https://de.wikipedia.org/wiki/JavaScript_Object_Notation) und sind in den Datenpunkt `jarvis.0.settings` zu schreiben bzw. zu speichern.


## Layout (Tabs und Grid)

Über das Layout wird das Aussehen von jarvis, also die Tabs (optional) und Grid, festgelegt.
```
{
   "layout":{
      ... Tabs und / oder Grid ...
   }
}
```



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
