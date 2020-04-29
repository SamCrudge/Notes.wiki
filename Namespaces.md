[Namespace Article](https://daylerees.com/php-namespaces-explained/)

> most useful in big applications but used all the time in applications of all sizes.

* categorizing class's so you can have classes with the same name along as they are a different category.
* two classes in the same application with the same name without conflict.

> Always keep the two namespaces in different files. File architecture will breakdown how you construct these files.

> we can sub-categorise our namespaces as much as we need.  

``` 
namespace Farm;
class Cow{}

function doThing(){

///method here.
}

/////////(newfile)////////

namespace Butcher;
class Cow{}

///////////////Butcher/Freezer/Cow.php
namespace Butcher\Freezer;

class Cow {}

////////(index.php)///////

require('Farm/Cow.php');

$cow = new Farm\Cow(); // creates a new cow from the farm namespace
$cow = new Butcher\Cow(); // creates a new cow from the Butchernamespace
$cow2 = new Butcher\Freezer\Cow(); // creates a sub-namespace of Butcher.

Farm\doThing(); // running function from a name space.

```