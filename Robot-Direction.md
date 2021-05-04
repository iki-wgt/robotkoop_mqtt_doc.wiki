**Topic Name:** /robots/direction  
**Usage:**  
Robots publish their current linear and angular speed. This message is a broadcast.

Message definition:
```json
{
  "source_id": String,
  "timestamp": String,
  "linear_speed": Float,
  "angluar_speed": Float
}
```

Key | Description
----|------------
linear_speed | Current linear of the robot in m/s.
angluar_speed | Current angular of the robot in m/s.

### Example
```json
{
  "source_id": "R_1",
  "timestamp": 1552481472,
  "linear_speed": 0.23,
  "angluar_speed": 0.1
}
```