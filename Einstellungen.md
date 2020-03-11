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
| Parameter | Beschreibung | mögliche Werte | Standard |
| - | - | - | - |
| language | Spracheinstellung von jarvis | `de` oder `en` | *Sprache des Browsers* |
| layout | Layout von jarvis | [siehe Layout-Einstellungen](https://github.com/Zefau/ioBroker.jarvis/wiki/Einstellungen:-Layout) | n/a |
| pageFavicon | Favicon im Browser | base64 Wert der Grafik | jarvis Standard Icon |
| pageTitle | Titel im Browser | beliebiger Wert | `jarvis - just another remarkable vis` |
| tabsHideLabels | Tab Bar Labels nicht anzeigen | `true`/`false` | `false` |
| theme | benutzerspezifische Theme | siehe Abschnitt [Einstellung `theme`](#einstellung-theme) | primary: `blue\|700`, secondary: `pink` |
| translations | benutzerspezifische Übersetzungen | siehe Abschnitt [Einstellung `translations`](#einstellung-translations) | - |

### Einstellung `theme `
#### Format
```
{
   ... weitere Einstellungen ...
   "theme": {
      "primary": ... Farbwert ...
      "secondary": ... Farbwert ...
   }
}
```

Der Farbwert kann ein Wert aus der [Farbpalette](https://material-ui.com/customization/color/#color-palette) in der Form `HUE|SHADE` (z.B. `blue|700`) sein. Alternativ kann ein Hex oder RGB angegeben werden.


#### Beispiel
```
{
   "theme":{
      "primary":"red|500",
      "secondary":"#4a148c"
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