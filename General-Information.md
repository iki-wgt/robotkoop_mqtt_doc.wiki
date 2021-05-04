# General Information

Each message has a standardized header containing the keys *target_id*, *source_id* and *timestamp*. If the message is a broadcast, the 
*target_id* must be removed.  
*target_id* and *source_id* must be a string and the timestamp must be a long.  
The values for those keys need to obey the following schemata:
- target_id: (SI_[0-9]+, R_[0-9]+, PR_[0-9]+)
- source_id: (SI_[0-9]+, R_[0-9]+, PR_[0-9]+)
- timestamp: Unix time

Thus the message header is defined as following:
```json
{
  "target_id": <String>,
  "source_id": <String>,
  "timestamp": <long>
}
```

Example:
```json
{
  "target_id": "R_1",
  "source_id": "SI_1",
  "timestamp": 1552481472
}
```

Each topic has its own page as documentation.
