# Constructor

### Example of constructor.

```javascript
var SteamStatus = require('steam-status');

var status = new SteamStatus({
	pollInterval: 30000,
});
```
### Available options for the constructor:

* ```SteamStatus([options])```
    * ```pollInterval``` - optional. The time, in milliseconds, between polls.

```pollInterval``` - default and minimum are 32000 because the API used in the plugin updates every 30 seconds and 2 seconds is insurance.

# Methods

### getServerStatuses(callback)
* ```callback(err, servers)``` - required. Error null if success, servers is the response. [Example](https://crowbar.steamdb.info/Barney) of a response.

Returns current steam servers statutes.

### doPoll()

Manually run the poll. It may be helpful if something happened and you need to re-run the polling.

# Events

### statusChanged
* ```callback(server, oldServer)``` - required. Called when some of the servers change it's own status. ```server``` is a new one, ```oldServer``` is an old one.

### statusChanged#newStatus
* ```callback(server, oldServer)``` - required. Called when some of the servers change it's own status to ```newStatus```. ```server``` is a new one, ```oldServer``` is an old one.

### statusChanged#server
* ```callback(server, oldServer)``` - required. Called when ```server``` server change it's own status. ```server``` is a new one, ```oldServer``` is an old one.

### pollFailure
* ```callback(err)``` - required. Called when poll failed for any reasons. 

### pollSuccess
* ```callback()``` - required. Called on every single success polling.

### debug
* ```callback(mes)``` - required. Used for debugging. Not useful right now.