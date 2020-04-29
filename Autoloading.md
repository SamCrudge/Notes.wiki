# Autoloading

[PSR 4 Article](https://phpenthusiast.com/blog/how-to-autoload-with-composer)

> Autoloading: Rather than having to require in the files ourselves, PHP will just go find it for us.

<em>there are four different ways to autoload but only one should be used!</em>

> Current way of autoloading is in the PSR.

## Composer

[Installing Composer](https://duvien.com/blog/installing-composer-mac-osx)

> Package manager allows us to download other peoples code (Dependencies).
> Composer is PHP's package manager.
> You must match your namespace structure to our file structure and vice-versa.
> This allows PHP to automatically find and load the current properties.

> Everything must have one root(top)-level namespace but you're allowed as many sub-namespaces as you need.
> So that its configured to know that it starts looking at the root-level of the class files.
> Once we've configured autoloader run `$ composer dumpautoload`
> last thing we need to do, when we run the composer: use `require "vendor/autoload.php";` on every page you make. 

```
{
  "autoload": {
    "psr-4": {
      "MeatMe\\":"src/"
    }
  }
}


// src/Farm/Cow.php
namespace MeatMe\Farm;
class Cow {}
/////////
// src/Butcher/Freezer/Cow.php
namespace MeatMe\Butcher\Freezer;
class Cow {}
////// index.php
use MeatMe\Butcher\Freezer\Cow;
$cow = new Cow();

```
