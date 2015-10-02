# Vehicles

## Read Vehicle

In order to read a vehicle, you use read, specifying the vehicle model and its id. The reponse stores the requested vehicle in the value field, here is how to read the vehicle from a socket

```
var vehicle;

socket.onmessage = function(msg){
    var resp = msg.data;
    vehicle = resp.model.value;
};

var msg = {
  "read":{
    "model":"Vehicle",
    "id":4
  }
};
socket.send(Json.stringify(msg));
```

### Request
For the request, you specify the Vehicle type and provide the id of the desired Vehicle

```
{
   "read": {
     "model":"Vehicle",
     "id":4
    }
}
```
### Response
The response has a model object that contains the vehicle as the value

```
{
    "model":{
      "model":"Vehicle",
      "value":{
        "id":4,
        "longitude":2,
        "latitude":7,
        "capacity":6
      }
    }
}
```
## Create Vehicle

### Request
A new vehicle requires a latitude, longitude, and capacity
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
The response is an object with created which has the vehicle as the value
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

An update is similar to a create except you need so specify the id of the row that you are updating, for an update, no fields are required for a vehicle.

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