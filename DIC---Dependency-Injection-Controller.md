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




Make Controllers Folder for controllers

Make Factories Folder for factories

Make Models Folder for factories

Put The Routes for URL's in Routes.php

DB connections & DI factories 

```
    $container['db'] = new \App\DB\DbConnector();

    $container['UserModel'] = DI\factory('\App\Factories\UserModelFactory');
    $container['ExampleController'] = DI\factory('\App\Factories\ExampleControllerFactory');
```



Designing a Factory
```
class ExampleControllerFactory
{
    public function __invoke(ContainerInterface $container)
    {
        $userModel = $container->get('UserModel');
        $controller = new ExampleController($userModel);
        return $controller;
    }
}
```

Desigining a Model
```
class UserModel
{
    private $db;

    /**
     * UserModel constructor.
     * @param $db
     */
    public function __construct($db)
    {
        $this->db = $db;
    }

    /**
     * @return mixed
     */
    public function getData()
    {
        return [1,2,3,4];
    }
}
```

Designing a Controller
```
class ExampleController extends Controller
{
    private $userModel;
    /**
     * ExampleController constructor.
     */
    public function __construct(UserModel $userModel)
    {
        $this->userModel = $userModel;
    }

    public function __invoke(Request $request, Response $response, array $args)
    {
        $data = $this->userModel->getData();
        var_dump($data);
        return $response;
    }

}
```

Putting factories in the DIC by putting it in the Dependencies

Controller becomes procedural 