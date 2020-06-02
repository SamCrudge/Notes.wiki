[Namespace Article](https://daylerees.com/php-namespaces-explained/)

> Most useful in big applications but used all the time in applications of all sizes.
> Always keep the two namespaces in different files. File architecture will breakdown how you construct these files.
> We can sub-categorise our namespaces as much as we need.  
> If you are parameter type-hinting in a method you need to use the fully-qualified namespace.

* Categorizing class's so you can have classes with the same name along as they are a different category.
* Two classes in the same application with the same name without conflict.

``` 
namespace Farm;
class Cow{}

function doThing(){

///method here.
}

echo __NAMESPACE__; // Farm
/////////(newfile)////////

namespace Butcher;
class Cow{}

////////(Butcher/Freezer/Cow.php)////
namespace Butcher\Freezer;

class Cow {}

////////(index.php)///////

require('Farm/Cow.php');
require(Butcer/Cow.php');

use Butcher\Freezer\Cow as ButcherCow; // specifies what namespace you are using and assigning an alias of 'ButcherCow' so you don't get cause a class collision.
use Farm\Cow

$cow = new Farm\Cow(); // creates a new cow from the farm namespace
$cow = new Butcher\Cow(); // creates a new cow from the Butchernamespace
$cow2 = new Butcher\Freezer\Cow(); // creates a sub-namespace of Butcher. Also known as fully-qualified namespace
$cow3 = new ButcherCow(); // using the alias to instantiate the cow. 

$pig = new Butcher\Freezer\Pig

Farm\doThing(); // running function from a name space.

echo __NAMESPACE__; // \(root namespace)

```

'**When importing library's to your application it comes with a Namespace, this is why it's so important to Namespace so you don't get collisions**'