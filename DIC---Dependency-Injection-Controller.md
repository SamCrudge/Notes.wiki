How to breakdown your validators and Models with DIC

```
class EmailValidator implements ValidatorIntrerface {}
class PostcodeValidator implements ValidatorIntrerface {}
class UserModel {}	
class Controller { // this is DI
	public function __construct(ValidatorInterface $validator, UserModel $userModel)
	{
		$this->validator = $validator;
	}
	public function __invoke()
	{
		$data = 'some data';
		$this->validator->validate($data);
	}
}
class PostcodeControllerFactory() {
	public function __invoke()
	{
		$validator = $dic['PostcodeValidator'];
		$userModel = $dic['UserModel'];
		$controller = new Controller($validator, $userModel);
		return $controller;
	}
}
class EmailControllerFactory() {
	public function __invoke()
	{
		$validator = $dic['EmailValidator'];
		$userModel = $dic['UserModel'];
		$controller = new Controller($validator, $userModel);
		return $controller;
	}
}
$dic = [];
$dic['UserModel'] = new UserModel();
$dic['PostcodeValidator'] = new PostcodeValidator();
$dic['EmailValidator'] = new EmailValidator();
$dic['EmailController'] = new EmailControllerFactory();
$dic['PostcodeController'] = new PostcodeControllerFactory();
// to instantiate the controller we get it from the DIC
$controller = $dic['EmailController'];
```

![Picture of DIC](https://i.ibb.co/d6GBssB/Screenshot-2020-05-13-at-14-27-12.png)

