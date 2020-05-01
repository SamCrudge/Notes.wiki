# Cookie

> A file that gets stored on the user's device so we can access it later. 
* Temporary user information.
* Common use is 'Remember me' tick box.
* User accessibility - different preferences on different devices.
* Website Preferences.

> All cookies need a name.
> Cookie's time set to 0 won't delete after X amount of times.
> Unix timestamp - the exact amount of time since 1st Jan 1970 and when you want it to expire.
### creating Cookie
````
setcookie('darkMode', '1', time()+3500); //3rd optional variable; 
// 3500 seconds in hour 
// * 24 = 1 day 
// * 30 days.

````

### Reading Cookies
> Due to being stored on the user's device we have to treat it as malicious. 
> Be very careful with data we get from a cookie, treat as Atomic.

```
setcookie('darkMode', '1', time()+3500);
$_COOKIE['darkMode]; // yes or empty

$darkmode = isset($_COOKIE['darkmode']) ? $_COOKIE['darkMode'] : 'no';

setcookie(darkMode', '', time()-1); // deletes existing cookie by setting time to -1 second ago;
```