Each message has a standardized header containing the keys *target_id*, *source_id* and *timestamp*. If the message is a broadcast, the 
*target_id* must be removed.  
*target_id* and *source_id* must be a string and the timestamp must be a long.  
Thus the message header is defined as following:
```json
{
  "target_id": <String>,
  "source_id": <String>,
  "timestamp": <long>
}
```
key | Schemata | Description
----|----------|------------
target_id | SI_[0-9]+, R_[0-9]+, PR_[0-9]+ | Id of the client the message is address to.
source_id | SI_[0-9]+, R_[0-9]+, PR_[0-9]+ | Id of the sending client.
timestamp | - | Time of message generation as Unix time

Example:
```json
{
  "target_id": "R_1",
  "source_id": "SI_1",
  "timestamp": 1552481472
}
```

Each topic has its own page as documentation.
