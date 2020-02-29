## Einführung

Module dienen der Darstellung von Informationen abhängig des Kontextes.


## Verwendung
tbd


## Globale Einstellungen für Module

Jedes Modul, dass in einem Widget (einer Box) angezeigt wird (und damit nicht fullscreen ist), unterstützt die folgenden Einstellungen:
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| `title` | individueller Titel der Box | beliebiger Wert |  |
| `icon` | individuelles Icon der Box | beliebiges Icon von https://materialdesignicons.com/ | `home` |
| `iconStyle` | individueller Style des Icons der Box | *[CSS-Anweisungen](https://www.w3schools.com/cssref/default.asp) in Javascript Syntax* | `{ backgroundColor: theme.palette.primary.main, color: '#fff', fontSize: '24px' }` |







## Liste der Module
- [AdapterStatus](#modul-adapterstatus)
- [Chart](#modul-chart)
- [DateTime](#modul-datetime)
- [Map](#modul-map)
- [Multimedia](#modul-multimedia)
- [StateList *Standard Modul*](#modul-statelist*standardmodul*)
- [StateListHorizontal](#modul-statelisthorizontal)

### Modul: AdapterStatus
#### Kurzbeschreibung
Zeigt alle installierten Adapter mit ihren Instanzen und dem jeweiligen Status (active & alive, active & not connected, inactive) an.

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls AdapterStatus konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Modules/AdapterStatus1.png)</kbd>

#### Einstellungen (Settings)
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| `updates` | Zeigt aktuelles Updates der Adapter an | `true` oder `false` | `true` |
| `list` | Zeigt nur die in `list` aufgeführten Adapter an | Namen der Adapter mit Komma separiert | *alle Adapter* |
| `blacklist` | Schließt die in `blacklist` aufgeführten Adapter aus der Liste aus | Namen der Adapter mit Komma separiert |  |

***
### Modul: Chart
#### Kurzbeschreibung
Stellt historische Werte (z.B. aus ioBroker.history) grafisch als Chart mittels [Chart.js](https://www.chartjs.org/) dar.

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls Chart konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Modules/Chart1.png)</kbd>

#### Einstellungen (Settings)
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| `chartHeight` | Höhe des Charts | beliebiger Wert | `500px` |
| `chartFilter` | Filter die auf das Chart angewandt werden |  |  |
| `chartFilter.selectedTimeRangeValue` |  |  |  |
| `chartFilter.selectedTimeRangeUnit` |  |  |  |
| `chartFilter.selectedDateTime` |  |  | `new Date()` |
| `chartConfig` |  |  |  |
| `chartConfig.yAxes` |  |  |  |
| `chartConfig.yLeftAxisUnitBefore` |  |  |  |
| `chartConfig.yLeftAxisUnitAfter` |  |  |  |
| `liveUpdates` | Lädt und zeigt Aktualisierungen des Charts direkt an (dynamisches Chart) | `true` oder `false` | `true` |

***
### Modul: DateTime
#### Kurzbeschreibung
Das Modul dient der Anzeige des aktuellen Datums und Zeit.

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls DateTime konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Modules/DateTime1.png)</kbd>

#### Einstellungen (Settings)
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| `style` | Style des Textes | *[CSS-Anweisungen](https://www.w3schools.com/cssref/default.asp) in Javascript Syntax* | `{ fontSize: '1.5rem', textAlign: 'center' }` |
| `format` | Format des Datums bzw. der Uhrzeit | [siehe mögliche Werte](https://date-fns.org/v2.9.0/docs/format) | `dd.MM.yyyy HH:mm:ss` |
| `sun` | Zeigt die Zeiten für Sonnenauf- und -untergang an. | `true` oder `false` | `true` |

***
### Modul: Map
#### Kurzbeschreibung
Zeigt eine Karte von [OpenStreetMap](https://www.openstreetmap.de/).

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls Map konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Modules/Map1.png)</kbd>

#### Einstellungen (Settings)
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| `defaultZoom` | initialer Zoom der Karte | beliebiger numerischer Wert |  |
| `defaultPosition` | initiale Position der Karte | Latitude und Longitude mit Komma separiert (z.B. `53.550383, 9.992376`) |  |
| `tooltipDirection` | Richtung in die der Tooltip öffnet | `auto`, `center`, `top`, `left`, `right` or `bottom` | `bottom` |
| `tooltipPermanent` | Angabe ob der Tooltip permanent ist (`true`) oder nur beim rüberfahren mit der Maus gezeigt wird (`false`) | `true` oder `false` | `true` |

***
### Modul: Multimedia
#### Kurzbeschreibung
Zeigt ein Multimedia-Player an (z.B. Spotify)

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls Multimedia konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Modules/Multimedia1.png)</kbd>

#### Einstellungen (Settings)
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |

***
### Modul: StateList (*Standard Modul*)
#### Kurzbeschreibung
Zeigt eine Liste von States an

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls StateList konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Modules/StateList1.png)</kbd>
##### Screenshot 2
<kbd>![Screenshot des Moduls StateList konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Modules/StateList2.png)</kbd>
##### Screenshot 3
<kbd>![Screenshot des Moduls StateList konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Modules/StateList3.png)</kbd>
##### Screenshot 4
<kbd>![Screenshot des Moduls StateList konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Modules/StateList4.png)</kbd>

#### Einstellungen (Settings)
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| `subgroup` | Untergruppierung von Geräten innerhalb einer Gruppe (Geräte mit derselben `group`). | beliebiger Wert |  |
| `subgroupActions` | Blendet für die Untergruppe die Aktionen bzw. Buttons `an` / `aus` ein. | `true` oder `false` | `true` |

***
### Modul: StateListHorizontal
#### Kurzbeschreibung
Zeigt eine Liste von States horizontal an

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls StateListHorizontal konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/ioBroker.jarvis/master/jarvis/documentation/Modules/StateListHorizontal1.png)</kbd>

#### Einstellungen (Settings)
siehe Modul `StateList`
***

