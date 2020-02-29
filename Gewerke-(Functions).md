## Einführung

Grundsätzlich werden alle Geräte unabhängig des Gewerks / der Funktion unterstützt. Für bestimmte Gewerke gibt es zusätzliche Einstellungen für die `states`, die die Standard-Einstellungen überschreiben.


## Beschreibung

Nachfolgend eine Liste der Gewerke, für die jarvis zusätzliche Einstellungen für die `states` bereithält.
Das Gewerk bzw. die Funktion wird je Gerät mittels `function` festgelegt, siehe dazu [die Übersicht der Felder für die Geräte](https://github.com/Zefau/ioBroker.jarvis/wiki/Ger%C3%A4te-(Devices)#%C3%9Cbersicht). Die `function` ist Grundlage für die spezifischen Einstellungen (`value`, `unit`, `icon` oder `state`) der `states`.

Beispielsweise werden für ein Gerät des Gewerks `heating` spezielle Einstellungen für 4 `states` definiert. So wird für den als `setTemperature` definierten Eintrag unter `states` die Einheit (`unit`) sowie ein eigenes Icon (`icon`, vgl. [Material Design Icons](https://materialdesignicons.com/)) festgelegt. 

Insgesamt können die folgenden spezifischen Einstellungen angepasst werden:

| Spezifische Einstellung | Bedeutung |
| ----------------------- | --------- |
| `value` | tbd |
| `unit` | tbd |
| `icon` | tbd |
| `state` | tbd |


## Liste der Gewerke
- [Standard-Einstellungen für alle Gewerke (defaults)](#standard-einstellungen-für-alle-gewerke-defaults)
- [Rollos oder Jalousien (blind)](#gewerk--function-rollos-oder-jalousien-blind)
- [Türen (door)](#gewerk--function-türen-door)
- [Heizung (heating)](#gewerk--function-heizung-heating)
- [Licht (light)](#gewerk--function-licht-light)
- [Orte (location)](#gewerk--function-orte-location)
- [Benutzer (user)](#gewerk--function-benutzer-user)
- [Fenster (window)](#gewerk--function-fenster-window)

### Standard-Einstellungen für alle Gewerke (defaults)
```
_any: {
	value: (val) => val.toString(),
	//unit
	//icon
	//state
},
battery: {
	unit: ' %',
	icon: 'battery-medium'
},
door: {
	icon: {
		'true': 'door-open',
		'false': 'door-closed'
	},
	state: {
		'true': 'open',
		'false': 'closed'
	},
},
humidity: {
	unit: ' %',
	icon: 'water-percent'
},
level: {
	unit: ' %'
},
position: {
	icon: 'map-marker'
},
power: {
	state: {
		'true': 'on',
		'false': 'off'
	},
	icon: 'power'
},
temperature: {
	unit: ' °C',
	icon: 'thermometer'
},
trigger: {
	state: {
		'true': 'on',
		'false': 'off'
	},
	icon: 'power'
},
wind: {
	unit: ' km/h',
	icon: 'weather-windy'
}
```

### Gewerk / Function: Rollos oder Jalousien (blind)
```
level: {
	value: val => Math.round(val),
	icon: {
		'default': 'window-shutter-open',
		'>90': 'window-shutter-open',
		'<=90': 'window-shutter'
	}
},
level2: {
	value: val => Math.round(val),
	unit: ' %',
	icon: {
		'default': 'window-shutter-open',
		'>90': 'window-shutter-open',
		'<=90': 'window-shutter'
	}
}
```

### Gewerk / Function: Türen (door)
```
open: {
	icon: {
		'true': 'door-open',
		'false': 'door-closed'
	},
	state: {
		'true': 'open',
		'false': 'closed'
	},
}
```

### Gewerk / Function: Heizung (heating)
```
temperature: {
	value: (val) => val.toFixed(1),
	unit: ' °C'
},
setTemperature: {
	unit: ' °C',
	icon: 'thermometer-chevron-up'
},
humidity: {
	unit: ' %'
},
boost: {
	icon: 'radiator'
}
```

### Gewerk / Function: Licht (light)
```
power: {
	icon: {
		'true': 'lightbulb-on',
		'false': 'lightbulb-off-outline'
	},
},
level: {
	value: (val) => val > 0 && val <= 1 ? val * 100 : val,
	unit: (value) => value !== 'off' ? ' %' : null,
	icon: {
		'default': 'lightbulb-on',
		'0': 'lightbulb-off-outline'
	},
	state: {
		'0': 'off'
	},
},
colorTemperature: {
	icon: {
		'default': 'thermometer',
	},
	unit: ' °K'
},
hue: {
	icon: {
		'default': 'palette',
	},
	unit: ' °'
},
rgb: {
	icon: {
		'default': 'palette',
	},
	unit: ' °'
},
hsv: {
	icon: {
		'default': 'palette',
	},
	unit: ' °'
},
hex: {
	icon: {
		'default': 'palette',
	},
	unit: ' °'
}
```

### Gewerk / Function: Orte (location)
```
position: {
	icon: 'home'
}
```

### Gewerk / Function: Benutzer (user)
```
position: {
	icon: 'account'
}
```

### Gewerk / Function: Fenster (window)
```
open: {
	icon: {
		'true': 'window-open-variant',
		'false': 'window-closed-variant'
	},
	state: {
		'true': 'open',
		'false': 'closed'
	},
}
```
