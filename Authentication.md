# Why?
Why would we want to authenticate an API
 - we want the right people to have access

By default API's are not public, There are some config options needed to make it public to anyone.

You are most likely going to have some kind of authentication.
This can be route-specific

you can allow public access to certain endpoints, for example, public for Get requests private for post requests

## Authentication options

- Oauth2
standardisation of how to perform authentication
![diagram](https://i.ibb.co/TKwQJzv/image.png)

the access token behaves like a passport
it is not possible to access the resource server without first going through the auth server

# JWT - JSON web tokens
Easy to implement
really good for small applications
much less secure than Oauth2
designed to be used with JS

```
const jwt = require('jsonwebtoken');
npm install jsonwebtoken --save
```

Example of API login with JWT.
```
app.post('/login', (req, res) => {
    if (!req.body.username || !req.body.password) {
        res.send('Yeeet! outta here!')
        return;
    }

    const user = users.find((u) => {
        return u.username === req.body.username && u.password === req.body.password;
    })

    if (!user) {
        res.send("Seriously get lost!");
        return;
    }
    const token = jwt.sign({
        sub: user.id,
        username: user.username
    }, 'mysupersecretkey', {expiresIn: "3 Hours"});

    res.json({access_token: token});
})
```