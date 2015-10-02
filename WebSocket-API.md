# Vehicles

## Read Vehicle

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
```
{
   "update":{
     "model":"Vehicle",
     "value":{
       "latitude":1.2,
       "longitude":66
     }
   }
}
```
## Delete Vehicle
```
{
   "delete":{
     "model":"Vehicle",
     "id":4
   }
}
```
