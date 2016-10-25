# inheritance vs composition

## This package choice
The variable scope changed from "private" to "protected" inside classes.

### Why (by me)
1. classes are more easy to extend
1. allows quite efficient package extension implementation

e.g. in class CrudControllerProvider declare
```
    protected $type;
    protected $service;
```
instead of 
```
    private $type;
    private $service;
```

Now to extend your package to something like CRUDL specs e.g.

```
class CrudlControllerProvider extends CrudControllerProvider 
{
    public function connect(Application $app)
    {
       $resource = parent::connect($app);
       $resource->get("/", new ListResourceController($this->service));
       return $resource
    } 
}
```


## The original package choice
The original implementation follows the Composition over inheritance

### Why (answer by by jdesrosiers)
1. It makes evolving the library easier. If I make these protected, it becomes part of the public API that I can't change without breaking backwards compatibility. I prefer to leave things inaccessible until there is a compelling reason to do otherwise. Usually it turns out that there is a better way to handle the problem than exposing inner variables. If there are issues, it's usually an indication that something needs to be refactored rather than something needs to be exposed.

1. Composition over inheritance. I tend to design my code around this decades old adage. I use inheritance only when I have a compelling reason to do so. Everything else, I lock down because they are not intended to be extended. In a way, I'm also encouraging users of the system to also follow the "composition over inheritance" approach. The goal is to write classes as small, decoupled, and cohesive as possible so they are like building blocks and there is no need for inheritance.

To use composition over inheritance it's simpler than you might think. Just create an instance of the parent and use it the same as you would have used parent.

```
class CrudlControllerProvider
{
    private $type;
    private $service;

    public function __construct($type, Cache $service)
    {
        $this->type = $type;
        $this->service = $service;
    }

    public function connect(Application $app)
    {
        $crudContoller = new CrudControllerProvider($this->type, $this->service);
        $resource = $crudController->connect($app);
        $resource->get("/", new ListResourceController($this->service));

        return $resource;
    } 
}
```

