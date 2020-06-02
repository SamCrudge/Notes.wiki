# Application programming interface
- a very broad term that can be applied to almost anything in programming

- just a way of 1 code base talking to another
- just an interface

## RESTful API

- A set of rules/principles for creating API (like PSR).
### RE 
> representational.
### S
> stateless.
### T
>Transfer.

***

> Imagine a world without REST, there would be no standard at all for any API, they would all work differently
> We say RESTful because it's not possible to stick to all REST 'rules'.
- no such thing as perfection.
- RESTful API's make an effort to stick to the rules as much as possible, but there s basically no such thing as a truly REST API.
- Industry best practice to ease development and help increase client adoption.

***
 ## REST rules

> if everyone follows these rules, it becomes really easy to use APIs.
- Usually authenticated (by default private).
- Calls via HTTP verbs (PUT, GET, POST & DELETE).
- Creating/retrieving.updating/deleting or exciting existing functions.
- Consistent structured response in a consistent format - possibly the most important part.

## Stateless  
- Does not hold/store information about the client.
 - One API call does not affect the other.
 - Doesn't store anything about the calls that have been made.
- if you're writing a RESTful API using sessions, it's not stateless! No sessions allowed as we shouldn't be storing data about users.

## Authentication

- Login
 - How do you create a login without sessions?
- Use Cookies sent in every HTTP request.
- send login tokens in each request that allows access to the API.
- Generally, API's have authentication but it's not required, so you can have an open API and it still is RESTful.

## Calls vi HTTP verbs
* PUT 
 - for changing or updating existing data.
* POST
 - used for creating new data.
* Delete
 - used for deleting data.
* GET
 - getting existing data - does not make changes.

* APIs can do anything
 - executing functions
  - Sending emails, sending SMS, Manipulating the DB.

## Consistency.

* Data format is always the same.
 - E.g JSON or XML.
* Always get the same thing back, even if the request failed.
 - Consistent structure.
 - Same keys or properties in the JSON.
* A standard response format keeps the APP consistent and predictable.
```
{
 "success": true,
 "message":"it worked",
 "status":200,
 "data": [{},{}]
}
```
* if it failed
```
{
 "success": false,
 "message":"error messege",
 "status":403,
 "data": []
}
```

## Other

- How URL's should look.
 - Entities should be plural.
 - Should interact with the data you're dealing with and should always accurately represent what it is doing.
  - /people and /people/2

* A truly REST API should handle all the HTTP verbs for each endpoint, even if they just give failure response.
 - GET - /people - should also create endpoints for POST, PUT & DELETE.
> Create an endpoint for each of the verbs.

- Don't do this
/people/add
- it should be
 - A post request for /people
 - the HTTP verb describes what the endpoint is doing.

- Can use GET data to narrow down the result.
 - GET /people?deleted=true (use the GET string to narrow down results)
 - /people?sort=ASC. ( you would use this in the URL request.)

## Downsides of REST

 - Technically, when you create/update a user, you should only get back whether it worked or not. Not the data that you send originally.
  - Might mean you need to create multiple API calls/
    1. Create the data.
    1. Retrieve the newly created DATA.
 - This is because API's should follow the single responsibility principle, separation of concerns.
 - A compromise might be to return IDs of newly created or modified entries.
 
> the positives outweigh the negatives of REST.

## Documenting RESTful API's
 
> Documenting is crucial, API's are built to be used, usability must be key.
> The link in the Curriculum shows how to document an API 
[API documentation](https://gist.github.com/iros/3426278)

> Try to write the Doc's before you actually code if possible.
> Swagger and Open API are tools that can document this for you.
