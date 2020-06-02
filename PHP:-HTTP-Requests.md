# HTTP Headers
> HTTP is an object that's being sent as an object.
> They come as Key-value pairs and a body with the main content.

[Status Codes](https://github.com/Samuelcrudge/notes/wiki/Status-Codes)

## Output Buffering

> Ability to send small bits of information before the request has finished asynchronously.
> Example of how to do this:
```
echo 'Mike;

ob_start();

echo 'Hello!';

ob_end_flush();

echo 'Goodbye!'; 
````

> Used to send small amounts of data.


***

## Browser Caching

> When a browser takes static objects from a webpage and stores them in a file normally called Temp. so it loads faster on sequential times. 
> Caches have time limits which will delete after X amount of time.
> You can force a cache clear from the server but it's only for when massive changes have been made to an application.