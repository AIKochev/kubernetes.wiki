CORS stands for Cross-Origin Resource Sharing.

It's a security concept built into modern browsers.

And it has one simple goal: Resources (e.g. endpoints, data) exposed by a server should not be accessible by some other random server.

However, in many modern web apps it's quite normal to have different servers (= origins) for frontend and backend. So we want to enable cross-origin access.

Here is how: The **backend server (!)** needs to set appropriate headers on the response it sends back to the frontend. It needs to explicitly allow the frontend to use the response.

The browser checks the response headers and blocks the client-app from using the response if such headers are not provided.

The 3 most common headers are:
`
res.setHeader('Access-Control-Allow-Origin', '*')
res.setHeader('Access-Control-Allow-Methods', 'POST, GET')
res.setHeader('Access-Control-Allow-Headers', 'Content-Type')
`

_Access-Control-Allow-Origin_: This header controls which other domains should be allowed to access the resources. This can be a wildcard (*) to allow all other origins to access the resources but you could also lock it down to specific domains.

_Access-Control-Allow-Methods_: This header controls which Http methods are supported - methods not specified here will yield to CORS errors.

_Access-Control-Allow-Headers_: This header controls which extra headers the client (!) may send with its request. If other headers are added, the request will lead to a CORS error response.

In the end, CORS is just a browser concept and not a strong security mechanism.
