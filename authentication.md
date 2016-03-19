# Using a JWT

You pass a jwt signed by your pathfinder secret as a query parameter to the websocket request
header:
```
you can open the socket connection
```
wss://api.thepathfinder.xyz?
```
The server then sends a connection id message
```
{ "message":"ConnectionId",
  "id":"this is a unique identifier"}
```
After receiving this message, the connection id should be sent to the auth server in a message along with an openid-connect id token that identifies the user by making a get request to auth-server/auth with connection_id and id_token as arguments.

if you get an ok response then the websocket is ready to use
