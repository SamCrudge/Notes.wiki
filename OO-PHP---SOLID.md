### S - Single Responsibility 


A class that should only be responsible for one thing.


Definitive properties & methods for the class's responsibility/job.

> Whose responsibility is it to do X? think about the object's responsibility and if its to do X


Try to boil down what the job of the class you've made is trying to do.




***


#### O - Open/Closed

Classes should be open for extension & closed for modification.

If you need to make a change to a class you should extend the class rather than change the original class.

> Extend the original class if you have a modification to make rather than change the original as you don't know what you will break.

***


### L - Liskov's Substitution

all child classes should be substitutable for their parent's classes.

> the child can override the method so it has to have the same or more functionality but not less

* the child and the parent will be polymorphic.
* adding new functionality to the parent instead of the child breaks substitution.
* if you're not consistent with the way you're using a function you're breaking Liskov's Substitution i.e: changing the expected input to int from a string on the child


`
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
` 

***

### I - 




`

`

***

### D - 