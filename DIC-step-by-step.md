step 1 Make DB connection
step 2 register it in the DIC - dependencies with a key
step 3 create models folder
step 4 create Model class
step 5 create Constructor with DB as a parameter in the model and pass it in.
step 6 create factory folder
step 7 create amodelfactory, all factors are callable. __invoke. pass in container to get DB from it and use connection funct, then instantiate new class and pass in DB into it and return it.
step 8 put factory in the DIC with key 
step 9 create controllers folder
step 10 create getXController which extends controller abstract so when we generate Invoke it uses all the right namespaces, Create the house model variable then create the constructor to instantiate the class.
step 11 create new XModelFactory class which has __invoke with uses the container and gets the Model object, then pass it into the Controller as a new GetXController(Model).
step 12 then place the factory in the DIC with the Name of the Factory as its key. now we can use it from the route.
step 13 go-to route and set up a new URL that uses getXController.
step 14 go to the model and create a function that has the Logic/Data in it.
step 15 go to the model's factory and use the new Logic/data  in the Invoke. 