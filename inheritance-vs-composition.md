This package can be extended both using inheritance and composition. The original package was oriented to "composition over inheritance" design pattern. e.g

```
class CRUDLControllerProvider extends CRUDControllerProvider 
{
    ...
    public function connect(Application $app)
    {
       ...
       $controllers= parent::connect($app);
       $controllers->get("/", "crudl.controller:list");
       return $controllers
    } 
}
```
vs.
```
class CrudlControllerProvider
{
    private $type;
    private $service;
    ...
    public function connect(Application $app)
    {
        ...
        $crudContoller = new CrudControllerProvider($this->type, $this->service);
        $controllers= $crudController->connect($app);
        $controllers->get("/", new ListResourceController($this->service, $schema));

        return $controllers;
    } 
}
```

Reason to prefer composition according jdesrosiers:

1. It makes evolving the library easier. If I make [class variables] protected, it becomes part of the public API that I can't change without breaking backwards compatibility. I prefer to leave things inaccessible until there is a compelling reason to do otherwise. Usually it turns out that there is a better way to handle the problem than exposing inner variables. If there are issues, it's usually an indication that something needs to be refactored rather than something needs to be exposed.

1. Composition over inheritance. I tend to design my code around this decades old adage. I use inheritance only when I have a compelling reason to do so. Everything else, I lock down because they are not intended to be extended. In a way, I'm also encouraging users of the system to also follow the "composition over inheritance" approach. The goal is to write classes as small, decoupled, and cohesive as possible so they are like building blocks and there is no need for inheritance.

