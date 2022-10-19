Which brings up the question of why not use TiddlyWiki's node.js server?

> I assume a major design goal of the tiddlywiki node.js server was to be a 'sync' server. Is important to distinguish between a TiddlyWiki 'sync' server and a general purpose server. TiddlyWiki sync servers save and deliver tiddlers, keeping the server files and TiddlyWiki tiddlers in 'sync'. Client makes a change to a tiddler and it is sent to the server for storage. In a multi-user environment this could become a dangerous animal. Evil doers could do damage. And yes, there are ways around it but have had bad experiences in the past with servers that write to disk. Out of psychotherapy and the nightmares are becoming less frequent.

This web server is to be just an everyday server. It does not save tiddlers. Does not save **anything** from a user as there will be no code in the server that writes to disk. So should be reasonably safe for public use (other than the normal attacks all public servers battle with every day). Not saying have that warm and fuzzy feeling - but best that can be done for a public facing system.

Built into the express server is the normal HTTP request -> response protocol. Since the tiddlywiki framework is designed around tiddlers; code will be added to the server  (with help from the framework) to parse requests that contain tiddlers. Thus the client can send a request (that is an array of tiddlers), the server processes it, and sends back an array of tiddlers as the response.

> As a side note for those in the know - what is most commonly received and sent between the server and browser is a `$tw.Wiki` object containing the tiddlers. More on that at a later...
