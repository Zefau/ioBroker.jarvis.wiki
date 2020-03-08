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
| pageTitle | Titel im Browser | beliebiger Wert | `jarvis - just another remarkable vis` |
| pageFavicon | Favicon im Browser | base64 Wert der Grafik | jarvis Standard Icon |
| tabsHideLabels | Tab Bar Labels nicht anzeigen | `true`/`false` | `false` |
| translations | benutzerspezifische Übersetzungen |  |  |
| layout | Layout von jarvis | [siehe Layout-Einstellungen](https://github.com/Zefau/ioBroker.jarvis/wiki/Einstellungen:-Layout) | n/a |

