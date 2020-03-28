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
- [StateList](#modul-statelist)
- [StateListHorizontal](#modul-statelisthorizontal)
- [Weather](#modul-weather)

### Modul: AdapterStatus
#### Kurzbeschreibung
Zeigt alle installierten Adapter mit ihren Instanzen und dem jeweiligen Status (active & alive, active & not connected, inactive) an.

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls AdapterStatus konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Modules/AdapterStatus1.png)</kbd>

#### Einstellungen (Settings)
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| `updates` | Aktivieren, um Adapter Updates anzuzeigen | `true` / `false` | `true` |
| `list` | Liste angezeigter Adapter. Liste der Adapter, die angezeigt werden (leere Liste zeigt alle Adapter) | Namen der Adapter mit Komma separiert |  |
| `blacklist` | Liste nicht angezeigter Adapter. Zeigt alle Adapter, außer die hier angegebenen | Namen der Adapter mit Komma separiert |  |

***
### Modul: Chart
#### Kurzbeschreibung
Stellt historische Werte (z.B. aus ioBroker.history) grafisch als Chart mittels Chart.js dar.

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls Chart konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Modules/Chart1.png)</kbd>

#### Einstellungen (Settings)
keine Einstellungen
***
### Modul: DateTime
#### Kurzbeschreibung
Das Modul dient der Anzeige des aktuellen Datums und Zeit.

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls DateTime konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Modules/DateTime1.png)</kbd>

#### Einstellungen (Settings)
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| `style` | Style des Textes. CSS-Anweisungen in Javascript Syntax | beliebiger text | `{ fontSize: "1.5rem", textAlign: "center" }` |
| `format` | Format des Datums / Uhrzeit. Für mögliche Werte, siehe date-fns Dokumentation | [beliebiger text](https://date-fns.org/v2.9.0/docs/format) | `dd.MM.yyyy HH:mm:ss` |
| `sun` | Zeigt Zeiten für Sonnenauf- und -untergang.  | `true` / `false` | `true` |

***
### Modul: Map
#### Kurzbeschreibung
Zeigt eine Karte von OpenStreetMap.

#### Einstellungen (Settings)
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| `defaultZoom` | initialer Zoom der Karte.  | beliebiger text | `10` |
| `defaultPosition` | initiale Position auf der Karte. Latitude und Longitude mit Komma separiert (z. B. 53.550383, 9.992376) | beliebiger text |  |
| `tooltipDirection` | Richtung in die der Tooltip öffnet. mögliche Werte: auto, center, top, left, right or bottom | beliebiger text |  |
| `tooltipPermanent` | Permanenter Tooltip. Angabe ob der Tooltip permanent ist (true) oder nur beim rüberfahren mit der Maus gezeigt wird (false) | `true` / `false` | `true` |

***
### Modul: Multimedia
#### Kurzbeschreibung
Zeigt ein Multimedia-Player an (z. B. Spotify)

#### Einstellungen (Settings)
keine Einstellungen
***
### Modul: StateList
#### Kurzbeschreibung
Zeigt eine Liste von States an.

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls StateList konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Modules/StateList1.png)</kbd>
##### Screenshot 2
<kbd>![Screenshot des Moduls StateList konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Modules/StateList2.png)</kbd>
##### Screenshot 3
<kbd>![Screenshot des Moduls StateList konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Modules/StateList3.png)</kbd>
##### Screenshot 4
<kbd>![Screenshot des Moduls StateList konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Modules/StateList4.png)</kbd>

#### Einstellungen (Settings)
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| `subgroupActions` | Buttons an/aus für Untergruppen einblenden.  | `true` / `false` | `true` |

***
### Modul: StateListHorizontal
#### Kurzbeschreibung
Zeigt eine Liste von States horizontal an

#### Beispiel Screenshots
##### Screenshot 1
<kbd>![Screenshot des Moduls StateListHorizontal konnte nicht geladen werden!](https://raw.githubusercontent.com/Zefau/jarvis/master/documentation/Modules/StateListHorizontal1.png)</kbd>

#### Einstellungen (Settings)
`StateListConfig`
***
### Modul: Weather
#### Kurzbeschreibung
Zeigt die Wetter-Vorschau an.

#### Einstellungen (Settings)
keine Einstellungen
***

