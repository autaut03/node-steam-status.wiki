# Constructor

### Example of constructor.

```javascript
var SteamStatus = require('steam-status');

var status = new SteamStatus({
	pollInterval: 30000,
	timeToUpdate: 120000,
	replaceNames: true,
});
```

### Available options for the constructor:

* ```SteamStatus([options])```
  * ```pollInterval``` - optional. The time in milliseconds between polls. Default and minimum are 30000 because the API used in the plugin updates every 30 seconds. 0 to disable polling.
  * ```timeToUpdate``` - optional. The time in milliseconds needed to update server status. Default is 0. For example:
 timeToUpdate is set to 300000 (5 minutes). If 'community' server changes it status from good to minor and after 2 minutes back to good then no events will be called. But if it changes the status for longer than 5 minutes - event will be fired.
  * ```replaceNames``` - optional. If true status names will be replaced. 'good' => 'good', 'minor' => 'slow', 'major' => 'offline'

# Methods

### getServerStatuses(callback)
* ```callback(err, servers)``` - required. Error null if success, servers is the response. [Example](https://crowbar.steamstat.us/Barney) of a response.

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