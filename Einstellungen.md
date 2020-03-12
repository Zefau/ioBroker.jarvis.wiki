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


## Verfügbare Einstellungen
| Parameter | Beschreibung | mögliche Werte | Standard | in jarvis konfigurierbar<sup>1</sup> |
| - | - | - | - |:-:|
| language | Spracheinstellung von jarvis | `de` oder `en` | *Sprache des Browsers* | ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) |
| layout | Layout von jarvis | [siehe Layout-Einstellungen](https://github.com/Zefau/ioBroker.jarvis/wiki/Einstellungen:-Layout) | n/a | ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) |
| pageFavicon | Favicon im Browser | base64 Wert der Grafik | jarvis Standard Icon | ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) |
| pageTitle | Titel im Browser | beliebiger Wert | `jarvis - just another remarkable vis` | ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) |
| tabsHideLabels | Tab Bar Labels nicht anzeigen | `true`/`false` | `false` | ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) |
| theme | benutzerspezifisches theme | siehe Abschnitt [Einstellung `theme`](#einstellung-theme) | - | ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) |
| themeColorPrimary | benutzerspezifische Primärfarbe | Der Farbwert kann ein Wert aus der [Farbpalette](https://material-ui.com/customization/color/#color-palette) in der Form `HUE\|SHADE` (z.B. `blue\|700`) sein. Alternativ kann ein Hex oder RGB angegeben werden. | primary: `blue\|700` | ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) |
| themeColorSecondary | benutzerspezifische Sekundärfarbe | Der Farbwert kann ein Wert aus der [Farbpalette](https://material-ui.com/customization/color/#color-palette) in der Form `HUE\|SHADE` (z.B. `blue\|700`) sein. Alternativ kann ein Hex oder RGB angegeben werden. | secondary: `pink` | ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) |
| translations | benutzerspezifische Übersetzungen | siehe Abschnitt [Einstellung `translations`](#einstellung-translations) | - | ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) |

<sup>1</sup> in jarvis als Option verfügbar und konfigurierbar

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