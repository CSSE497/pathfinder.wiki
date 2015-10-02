# Vehicles

## Read Vehicle

In order to read a vehicle, you use read, specifying the vehicle model and its id

### Request
```
{
   "read": {
     "model":"Vehicle",
     "id":4
    }
}
```
### Response

The reponse stores the requested vehicle in the value field
```
var vehicle;

socket.onmessage = function(msg){
    var resp = msg.data;
    vehicle = resp.model.value;
}
```


```
{
    "model":{
      "model":"Vehicle",
      "value":{
        "id":4,
        "longitude":2,
        "latitude":7
      }
    }
}
```
## Create Vehicle

### Request
```
{
  "create":{
    "model":"Vehicle",
    "value":{
      "latitude":0.123,
      "longitude":0.456,
      "capacitor":4
    }
  }
}
```
### Response
```
{
   "created":{
     "model":"Vehicle",
     "value":{
        "id":20,
        "latitude":0.123,
        "longitude":0.456,
        "capacitor":4
     }
   }
}
```
## Update Vehicle

### Request
```
{
   "update":{
     "model":"Vehicle",
     "id":6,
     "value":{
       "latitude":1.2,
       "longitude":66
     }
   }
}
```
### Response
```
{
   "updated":{
     "model":"Vehicle",
     "value":{
      "id":6
      "latitude":0.123,
      "longitude":0.456,
      "capacitor":4
     }
  }
}
```
## Delete Vehicle

### Request
```
{
   "delete":{
     "model":"Vehicle",
     "id":4
   }
}
```

### Response
```
{
   "deleted":{
     "model":"Vehicle",
     "value":{
       "id":4,
       "latitude":40,
       "longitude":30,
       "capacity": 10
     }
   }
}
```