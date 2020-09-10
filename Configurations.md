The config files are found under the config folder of both the client, and server code.

Lets talk about the server config.js file.

```js
/**
* @file client/data/pokemon-showdown/config/config.js
*/
// Line 6
exports.port = 8000; // This is the default port that you wish the server to be run on.
exports.bindaddress = "0.0.0.0"; // This is url address that you wish the server to be using.
// Note that the bindaddress is the ip, not the actually url.
...
// Line 147
exports.loginserver = "https://play.pokemonshowdown.com/"; // this is where the login server is. If you don't have your own login server, then don't change this.
...
// Line 170
// These handle the routes for the server.
exports.routes = {
	root: "pokemonshowdown.com", // This is where the Server side is located.
	client: "play.pokemonshowdown.com", // This is where the client side is located.
    dex: "dex.pokemonshowdown.com", // This is where the dex website is. You don't need to worry about this.
    replays: "replay.pokemonshowdown.com", // This is where the replays are going to go to. You don't need to worry about this.
};

// Line 395
// This handles the custom avatars. Read the comment above it to understand it.
exports.customavatars = {
    
};
```
Now lets look at the Client config.js
```js
/**
* @file client/config/config.js
*/

// Line 335
// This is the connection for the client to connect to the server side.
Config.defaultserver = {
  id: 'showdown', // The id of the server.
    host: 'sim3.psim.us', // the server's url
    port: 443, // The port which needs to be one to make a connect. This should stay as 443. The client and the server communicates on port 443.
    httpport: 80, // The http port, which is what port the server is on through http.
    altport: 8000, // Alternative port
    registered: true
};
```

Thats all you need to worry about in the config files.