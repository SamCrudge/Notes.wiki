# Unit testing

> Tests a Unit of code - A function.
> We have to test every eventuality of every function in isolation.
> As long as we can fake the input we can test the function.
> Security vulnerability is found with integration tests.

### Use Open / Close principle
***
## The Three ways we <u>cannot</u> Unit test.

* We can't unit test a function that outputs (functions shouldn't output).
* We can't unit test a function that communicates externally (reading other files, etc) Integration testing.
* We can't unit test a function that runs another function.
***

* We test what inputs are allowed and if it's strict enough to ensure expected outputs.


> We name a **class**  xTest with an extension to _TestCase_.

> Link in PHPUnit with a use tag.
> 
```
// src/Animals/Cow.php // match file structure.
namespace \Farm\Animals;
class Cow 
{
    public function eat()
    {
        return 'mmm grass';
    }
}
// tests/Animals/Cow.php // match file structure. 
use PHPUnit\Framework\TestCase;
class CowTest extends TestCase
{
    public function testEat_success() // _success/ _failior use function names that are symantic.
    {
        $cow = new \Farm\Animals/Cow();
        $result = $cow->eat();
        $this->assertEquals('mmm grass', $result);
    }
}
```
> One to one file structure with tests, with corresponding names.
***


# Mocking

> Allows you to unit test this even though it's not isolated.
> 
```
// src/Grass.php
class Grass 
{
    public function getFoodType()
    {
        return 'Grass';
    }
}
// src/Cow.php
class Cow 
{
    public function eat(Grass $food)
    {
        return 'mmm ' . $food->getFoodType();
    }
}

// $grass = new Grass();
// $cow = new Cow();
// $cow->eat($grass); // mmm Grass


// unit test file

class CowTest extends TestCase
{
  public function testEat_success()
  {
     $grassMock = $this->createMock(Grass::class) // fake version of (class Grass)
     $grassMock->expects($this->once()) //specifies how many times our fake method should run.
        ->method('getFoodType') // name of method we are faking.
        ->willReturn('Grass'); // what the method should return.

    $cow = new Cow();
    $result = $cow->eat($grassMock);
    $this->assertEquals('mmm Grass', $result);
  }
}

```