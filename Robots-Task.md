**Topic name:** /robots/task  
**Usage:**  
This topic is used by the robots to send out task requests.

Message definition:
```json
{
  "target_id": String,
  "source_id": String,
  "timestamp": Long,
  "task_id": String,
  "priority": int,
  "type": String,
  "parameter": {
    <data>
  }
}
``` 
Key | Description
----|------------
task_id | Unique task id, will be used in status messages related to a task.
priority | Task priority, can range from *1* to *5*. *1* is the highest priority.
type | Task type, current valid value is *tts*.
parameter | Parameters needed by the recipient to fulfill the task. The exact parameters needed is described in the following.

## Parameters for Types
Available types:
- [tts](#tts)
- [person_detected](#person_detected)

### tts
The type *tts* issues a speech synthesis task. The parameters contain the text to synthesize and a language tag. 

Needed parameters are:
```json
{
  "text": String,
  "lang" : String
}
```

Key | Description
----|------------
text | Text which should be spoken.
lang | Language identifier based on [RFC 3066 Language Identifiers](http://xml.coverpages.org/TexinUsingLangID.html).

### person_detected
The type *person_detected* is used if a task related to person should be executed by a different agent.

Parameter set:
```json
{
  "id": String,
  "name": String
}
```
Key | Description
id | Id of the person. Useful if two persons have the same name.
name | Name of the detected person.


## Example
Example message of the *tts*. Other task messages look similar, only the type and parameter field are filled accordingly.
```json
{
  "target_id": "SI_1", 
  "source_id": "R_1", 
  "timestamp": 1552481472, 
  "task_id":  "Task1559481472", 
  "priority": 3, 
  "type": "tts", 
  "parameter": {
    "text": "This is a test task of type tts.", 
    "lang": "en_US"
  }
}
```