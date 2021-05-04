Welcome to the robotkoop_mqtt_doc wiki!


# Definition des MQTT-Protokolls für RobotKoop

## Der Header jeder Nachricht muss enthalten:
- TargetID: [SI_*Nummer*, R_*Nummer*, PR_*Nummer*]
- SourceID: [SI_*Nummer*, R_*Nummer*, PR_*Nummer*]
- TimeStamp: [Unix Zeit]


## Die Kanäle werden festgelegt auf:
- /dialogue/task
- /dialogue/display
- _/dialogue/status (not implemented)_
- /robots/task
- /robots/capabilities
- /robots/direction
- /robots/status
- /robots/occupancy

## Aufbau der Nachrichten:

### Im Kanal /dialogue/task
  - Pro Task eine Nachricht
Schema
```
{
“target_id“:<String>,
“source_id“:<String>,
“timestamp“:<long>,
“task_id”:<String>,
“priority”:<int>,
“type”:<String>(move_to, bring, take, clean, tidy, memorize, stop, learning, wait),
“parameter”: {<data>}
}
```

Beispielnachricht
```
{
“target_id”:”R_1”,
“source_id”:”SI_1”,
“timestamp”:1552481472,
“task_id”:”Task1234”,
“priority”:5,
“type”:”bring”,
“parameter”: {
“object”:”apple”,
“from”:”table”,
“to”:Null
}
}
```


### Im Kanal /robots/task
  - Pro Task eine Nachricht
Schema
```
{
“target_id“:<String>,
“source_id“:<String>,
“timestamp“:<long>,
“task_id”:<String>,
“priority”:<int>,
“type”:<String>(tts),
“parameter”: {<data>}
}
```

Beispielnachricht
```
{
  "target_id": "dm", 
  "source_id": "kurt", 
  "timestamp": 1552481472, 
  "task_id":  "task1552481472", 
  "priority": 3, 
  "type": "tts", 
  "parameter": {
    "text": "Das ist eine Test-Nachricht.", 
    "lang": "de_DE"
  }
}
```

### Im Kanal /dialogue/display
Schema
```
{
“target_id“:<String>,
“source_id“:<String>,
“timestamp“:<long>,
“priority”:<int>,
“type”:<String>(icon_id, text),
“parameter”: {<data>}
}
```

### Im Kanal /robots/capabilities
Schema
```
{
“source_id“:<String>,
“timestamp“:<long>,
“capabilities”:[<Capability>](type, parameter, description)
}
```
Beispielnachricht

```
{
“source_id”: ”R_1”,
“timestamp”: 1552481473,
“capabilities”: [{
“type”: “bring”,
“parameter”: {“object”: “String”, “from”: “String”, “to”: “String”},
“description”: “Here is the description.”},
…
]
}
```

### Im Kanal /robots/direction
Schema
```
{
“source_id“:<String>,
“timestamp“:<long>,
“linear_speed”:<float>
“angular_speed”:<float>
}
```

## Im Kanal /robots/status
Nachrichtentypen
1. Bestätigung, wenn Task erhalten
2. Bei fehlenden Informationen/Parameterwerten
3. Falls unbekannter Task angefragt
4. Fortschrittsmeldung bei Taskausführung
5. Bei Erfolg/Misserfolg
6. Hilfeanfrage

Schema
```
{
“source_id“:<String>,
“timestamp“:<long>,
“task_id”:<String>,
“type”:<String>(confirm, missing_info, unknown, progress, success, assistance),
“parameter”: {
<data>
}

}
```

Parameter für Nachrichtentypen
```
confirm: null
missing_info: fehlende Parameter spezifizieren KEY:”missing_parameters“: [<String>]
unknown: null
progress: ausgeführte Aktionen auflisten KEY:”performed_actions“: [<String>]
success: boolean
assistance: Zielort eines Objekts nennen KEY:”object”: <String>, ”to”: <String>
```

### Im Kanal /robots/occupancy
Schema
```
{
“source_id“:<String>,
“timestamp“:<long>,
“x_dimension”:<int>,
“x_scale”: >float>
“x_offset”: <float>,
“y_dimension”: <int>,
“y_scale”: <float>,
“y_offset”:<float>,
“grid”:[[<bool>]]
}
```