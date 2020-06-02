### Easier to Maintain Code, Easier to understand & Clean Code!
 
***

### S - <u>Single Responsibility </u>


A class that should only be responsible for one thing.


Definitive properties & methods for the class's responsibility/job.

> Whose responsibility is it to do X? think about the object's responsibility and if its to do X


Try to boil down what the job of the class you've made is trying to do.




***


#### O - <u>Open/Closed</u>

Classes should be open for extension & closed for modification.

If you need to make a change to a class you should extend the class rather than change the original class.

> Extend the original class if you have a modification to make rather than change the original as you don't know what you will break.


***


### L - <u>Liskov's Substitution</u>


all child classes should be substitutable for their parent's classes.


> the child can override the method so it has to have the same or more functionality but not less


* the child and the parent will be polymorphic.

* adding new functionality to the parent instead of the child breaks substitution.

* if you're not consistent with the way you're using a function you're breaking Liskov's Substitution i.e: changing the expected input to int from a string on the child


```
class Cow {
	public function eat(string $food)
	{
		return 'mmm ' . $food;
	}
}
class FluffyCow extends Cow {
	public function eat(string $food, $drink = 'water')
	{
		return 'mmm ' . $food . ' and ' . $drink;
	}
}
$fluffycow = new FluffyCow();
echo $fluffycow->eat('grass', 'water');
$cow = new Cow();
$cow->eat('grass');
``` 

***

### I - <u>Interface Segregation</u>

> a class should not implement an interface where it does not need all the methods in that interface.

* if a class implements an interface, the interface that you implement must have only one method in them.

* an interface must only have one method so that you can cherry-pick the method you require.

* 'Pure interfaces' - simple and reusable.

> if you put two methods in an interface if you only need you must use both methods where if you break them down into single methods you can pick and choose what you need.

>Don't implement things you don't need!


```
interface beACow {
	public function eat($food);
	public function sleep();
}
class Cow implements beACow {
	public function eat(string $food)
	{
		return 'mmm ' . $food;
	}
	public function sleep()	{} // why!?
}
class FluffyCow extends Cow implements beACow {
	public function eat(string $food, $drink = 'water')
	{
		return 'mmm ' . $food . ' and ' . $drink;
	}
	public function sleep() {
		// code in here
	}
}
```

***

### D - <u>Dependency Inversion</u>

> Parameter should be dependant on an abstract or interfaces, not a classname name. 

>If the existing code is too broad for what you want it to accept, create a new interface and type-hint to that, its okay to have empty interfaces.

* All class's, trait's and interfaces start with a capital letter.

> in your parameters uses an abstract or an interface don't use a class name.

```
interface CanFlyInDark {}
class Bat extends Animal extends CanFlyInDark {
     public function flyInDark() {}
}

function MakeAnimalsFlyInDark(CanFlyInDark $animals) {
    $animals->flyInDark() {}
}

class Midge extends Animal implements CanFlyInDark {
   public Function flyInDark() {}
}
```