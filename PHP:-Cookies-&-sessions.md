# Cookie

> A file that gets stored on the user's device so we can access it later. 
* Temporary user information.
* Common use is 'Remember me' tick box.
* User accessibility - different preferences on different devices.
* Website Preferences.

> All cookies need a name.
> Cookie's time set to 0 won't delete after X amount of times.
> Unix timestamp - the exact amount of time since 1st Jan 1970 and when you want it to expire.
### Creating Cookie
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
***

# Sessions

> Data you can store server-side that will delete its self after X amount of time.
> Allow's us to store information on one page and then on a later page, so we can reaccess it later.
* Shopping cart information.
* User does not know it's there.
* Can store secure information due to user not being able to access it.
### Creating a Session and Accessing it.

> using session_start() on subsequent pages it will reclaim the original session and carry it on.

```
session_start(); // gives us access to the initial session.

$_SESSION['isUserLoggedIn'] = true;

$_SESSION['basket'][] = $products;
```

### Browser side sessions.

> Similar to serverside sessions.
* Not secure and open to abuse.
* Deletes when you leave.