# Middleware

something that can be performed on everything request to your application
kind of like a middle man

Examples of Middleware
* bodyParser
* app.use(callback)
* 2nd param on a route is middleware
 - jwt auth
Defining new middleware

```
app.use((req, res, next) => {
// authenticate middleware stuff
next(); // this is a callback // bouncer 
})
```
next is the third param when creating middleware
 - it is a callback that runs once the middleware has finished it job, and it moves the application onto the next middleware or your actual code.

![middleware art](https://i.ibb.co/ZGNcysm/image-1.png)



