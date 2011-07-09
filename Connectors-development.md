Here are some notes about the scrobbler core, which you will need to know to create a new 'connector' (support for a new music website). You don't need knowledge of how Chrome extensions work, but it could help.

The core is responsible for communicating with Last.fm services and interacting with the browser. Connector's job is only to analyze a webpage that has been loaded (for example a Youtube video) and extract an Artist-Track pair. This information is sent to the core, which does the rest.

In early versions of the scrobbler the connectors had to validate the information, notify about start of the listening, manage the timer (to know when the song could be scrobbled) and finally ask for scrobbling the track. Since v1.0 this doesn't apply anymore.

***

The new communication between the core and connector is like this:

1. Connector analyzes the page that has loaded and extracts the song information (e.g. from title element, API,...).
2. Connector validates the song information via the core request `validate`
3. When the song starts playing, connector sends `nowPlaying` request with the song information to the core. If the validaton failed, don't send `artist` and `track` fields - leave them undefined. If the validation succeeded, you can fill them.
4. That's all :-) Everything else is done in the core. 

To sum it up - connector only notifies about a song which has started playing. **And it has to notify even when the Artist-Track information is obviously wrong!** This enables the core to set up timer to scrobble and to give user possibility to fix the song information by themselves.

Also you must notify the core when the song stops playing unexpectedly - e.g. when the page (tab, window) is closed. This tells the core not to scrobble the song after the timer runs up. You can do this easily by adding a page `unload` handler.

***

**You can always inspire in the Youtube connector**, which is done by me, and if you create something useful, send me a pull request ;-) Also don't be afraid to write me, if you don't understand something!