# Design Patterns - The best way to solve a particular problem.

### A good solution to a Common Problem

> All good ways of solving common problems are documented.
> Always learn what the problem is and then look at how they solve the problem.


# Anti-patterns

> A bad way of solving the problem, we try to avoid these.
* A lot of anti-patterns used to be design patterns that issues caused the to become anti-patterns.
* Some anti-patterns are contextually dependant and up for negotiation.


***

# Value object Design pattern 

> A class that solves the problem with the value inside it.
> Not a solid way of achieving the task.
> Implementing an interface that handles the getEmail() and then type-hinting to the interface would be better.

```

function storeEmail(string $email) {
  validateEmail($email);
  // code to store $email in DB
}

function sendEmail(string $email) {
  validateEmail($email);
  // code to send email
}

function validateEmail($email) {
  //code to validate email
}

$email = 'Samcrudge@gmail.com';

storeEmail($email);

sendEmail($email);

```

### Solution

```
class Email {
	private $email;
	public function __construct($email) {
		// code to validate an email
		$this->email = $email;
	}
        public function getEmail()
	{
		return $this->email;
	}
}
function storeEmail(Validate $email) {
	$email->getEmail()
	// code to store $email in db
}
function sendEmail(Validate $email) {
	// code to send email
}

$email = new Email = 'Samcrudge@gmail.com';;

storeEmail($email);
sendEmail($email);
```


***

# Adaptor pattern

> Trying to use a library but it's not polymorphic with our code (compatible). 

### Problem

```
class User {	// library class, cannot edit
	public function login()
	{
		// code to log user in
	}
}
class AdminUser {
	public function signIn()
	{
		// code to log admin user in
	}	
}
function signIn($user) {
	$user->signIn();
}
$user = new User();
$adminUser = new AdminUser();
signIn($user);
signIn($adminUser);
```

### Solution

```
class User {	// library class, cannot edit
	public function login()
	{
		// code to log user in
	}
}
class UserAdaptor extends User {
	public function signIn()
	{
		$this->login();
	}	
}
class AdminUser {
	public function signIn()
	{
		// code to log admin user in
	}	
}
function signIn($user) {
	$user->signIn();
}
$user = new UserAdaptor();
$adminUser = new AdminUser();
signIn($user);
signIn($adminUser);
```

***

# Singleton

> The singleton pattern is either a Design pattern or an Anti-pattern, situation dependant & opinion.
> Can only be instantiated once. only one instance of the class is a Singleton.
> Not easy to achieve in some languages.
> They solve if you want an object you only want one version of.
<u>E.G:</u>
* Application settings where one use of that data is required. 
* Its the only version of that data - Environment variables. One source of truth. 

[Code reference ](https://sourcemaking.com/design_patterns/singleton)

***

# God Class

> Anti-pattern
> Opposite of Singleton, everything goes in one class.
> A Single class with everything in it.

* Ridiculously common.
* Happens when unknowing dev's need to add class's without realising the issue.
* Due to the sheer amount of code you can get "Code blindness" where there's too much code to try to understand it.

***

# Golden Hammer

> Anti-pattern 
> Using an X for what it wasn't designed for.
* Common with Ignorance, Pride, Narrow-Mindedness.
> Common with a lot of success with a tool/framework/solution so it's implemented to any task without looking for the best-suited tool/framework.
* Common with tech-stacks.

***

Research your problems! don't settle for a hack!