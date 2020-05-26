# Express.js
>express is a lightweight backend Javascript framework. its a bit like SLIM but for JS
 - it makes using node a lot easier, it provides routing

Install 
1. npm init in a new folder
2. npm install express —save
3. And then require express in your application



```
const express = require('express');

const app = express();
const port = 3002;

app.get('/', ( req, res) => {
    res.send('Hello World!')
});

app.listen(port, () => {
    console.log('yeet');
});
```

# Methods for getting data from a request.

> For getting query data (get data) - /users?name=bob 
 - req.query - returns an object containing the GET data.
## Placeholders - /users/:id
 - req.params - returns an object containing any placeholders provided.

## Post data/ request body

we need a package called body-parser, use it as middleware, you can then access the body object normally

### Install.

1. npm install body-parser --save
2. require and set up in the JS file where it is needed.

# Response Types

* res.send()
- Sends simple text back to the browser
- great for development and testing but not really for live API or site.
* res.json()
- Works in the same way as res.send(), but it is specifically for sending JSON data.
- Really easy to use, you just need to put a JSON object into the response.
- What gets used in real life APIs.

