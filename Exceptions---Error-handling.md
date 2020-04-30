#### Exceptions


> all errors are exceptions but not all exceptions are errors.
> Error: when you're trying to do something with a programming language it cannot do.
> exceptions are where we can state what it can't do but programmatically can do.
> when an error is thrown it traverses the stack, it will cancel every function on the stack and then throw an error on the screen.

> catching the exception allows the other functions to continue to run. allow's the page to continue to run once the exception has been caught.
>at any point on its way up the stack you can catch the exception and do something else with it.

* Catch - Catches the Exception.
* Try - try this if Catch happens.
* Finally - Finally is optional and can replace try and be after Try and will perform this last.
* Make functions generic so they can be reused.

## Normal Error Handling


```
function storeName($name) {
  if (strlen($name) > 100) {
    throw new Exception('Username is more than 100 characters'); // passed into the getMessege when called.

  } catch (Exception $e) {

    echo $e->getMessege();
}

$name = $_POST['name'];

storeName($name);

/// output 'Username is more than 100 characters'.
``` 
***

## Custom exception

* Custom Exceptions are commonly empty.
> for semantics so you know why the exception(error) is being thrown.

> You can make custom Exceptions with their own functionality(methods).

```
class StringTooLong extends Exception {
  // do stuff
}

function storeName($name) {
  if (strlen($name) > 100) {
    throw new Exception('Username is more than 100 characters'); // passed into the getMessege when called.
  
  } catch (StringTooLong $e) { // calling custom exception
    echo $e->getMessege();
 
 } catch (Exception $e) {

  }

$name = $_POST['name'];

storeName($name);
```