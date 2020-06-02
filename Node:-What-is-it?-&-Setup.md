# Node

- Node.js is a Javascript runtime, created in 2009.
> an event-driven non-blocking I/O model that makes it lightweight and efficient.
> Powered with V9, Chromes JS runtime. - Super Quick. They took V8 out of chrome, wrapped it in an HTTP request/response handler and they made it run on Linux. Node.js is the equivalent to Apache and PHP in LAMP.
> Node is very fast due to being able to do lots of things concurrently.
> It tried to fix common issues other languages have had. One of these is dependencies. NPM creates the package.json file which is like a shopping list for our app's dependencies. 
 - This means that you don't distribute the actual packages with the app.
> node files are just normal JS files.
> In node, the console is now the terminal - Conole.log() now only shows in the terminal.
> No access to browser API's by default.
> There is no front-end access - Front end JS != backend JS.

* Reason for node explosion.
> One language across the stack.
> Chromes V8 engine is Rapid - so is Node.
> Community-driven - 3x more contributors.
Don't discount PHP
 - Still powers the vast majority of the web.
 - easy to deploy and get working.

## What you need to make a basic node.JS project work.
Create new Dir for project
1. NPM init a new directory
2. create an app.js file and run it using node.


## what you need to make a basic node.JS web app work.
1. npm init in a new dir
2. create an app.JS file
3. we also need a node server that handles request and responses using the built-in HTTP module.


# Setting up node Server
```
const http = require('http');

const hostname = '127.0.0.1';
const port = 3002;

const server = http.createServer((req, res) => {
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/plain');
    res.end('Hello World!');
});

server.listen(port, hostname, () => {
    console.log(`Server running at http://${hostname}:${port}/`);
});
```

# NPM
> Node package manager.

> used to manage project dependencies.
> over 600,000 publicly available packages.

# NVM
> Node version manager.
> Used for switching code versions.


# To set up a package and publish

1. npm init.
2. add our code.
3. add a readme.md to describe how our package works.
4. npm publish.

MEAN Stack
- MongoDb
- Express
- Angular(although it can be any frontend framework)
- Node

## Nodemon

> Automatically restarts node server when we make chances.
```
npm install -g nodemon

nodemon filename.ext
```


