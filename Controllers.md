Since we are writing a JSON RESTfull application, we want to have your framework support it as best as it can. ZF2 has support for REST but that support is poor.

ZF2 provides a `Zend\Mvc\Controller\AbstractRestfulController`. A controller that supports all the different HTTP verbs (GET, POST, PUT, DELETE) but that support is bad so I had to extend it... and here is why:

##1. Naming inconsistency.
First we define a route:
```php
'loggjafarthing' => [
    'type' => 'Zend\Mvc\Router\Http\Segment',
    'options' => [
        'route'    => '/loggjafarthing[/:id]',
        'defaults' => [
            'controller' => 'Althingi\Controller\Assembly',
        ],
    ],
```
Now `Althingi\Controller\Assembly` has two methods `get($id)` and `getList()`. Since we didn't define any actions to go along with this route, the `AbstractRestfulController` will map a **GET** request on the URI `/loggjafarthing` to `getList()` and **GET** request to URI `/loggjafarthing/144` to `get($id)` where the `$id` will have the value of **144**, pretty clever.

Same thing for other verbs. **DELETE** request to `/loggjafarthing` maps to `deleteList()` and **DELETE** request to `/loggjafarthing/144` maps to `delete($id)`.

Now here is where this get weird. **POST** request to `/loggjafarthing` will map to `create($data)` and PUT request to `/loggjafarthing/144` will map to `update($id, $data)`. Now like I explained in the talk on RESTfull services; PUT isn't always _update_ it too can be _create_. It is therefor better to have the name of the method called just reflect the verb. It's not a good idea to have method names `update` actually create something. I think it's better to just call it `put`.

##2. Item vs. collection
Lets look again at the defined route:
```php
'loggjafarthing' => [
    'type' => 'Zend\Mvc\Router\Http\Segment',
    'options' => [
        'route'    => '/loggjafarthing[/:id]',
        'defaults' => [
            'controller' => 'Althingi\Controller\Assembly',
        ],
    ],
```
The controller can find out if you want an item or a collection by checking if the URI has a value for the `:id` key. And btw it has to be called `:id`.

What happens if we create a child route?
```php
'loggjafarthing' => [
    'type' => 'Zend\Mvc\Router\Http\Segment',
    'options' => [
        'route'    => '/loggjafarthing[/:id]',
        'defaults' => [
            'controller' => 'Althingi\Controller\Assembly',
        ],
    ],
    'may_terminate' => true,
    'child_routes' => [
        'thingfundir' => [
            'type' => 'Zend\Mvc\Router\Http\Segment',
            'options' => [
                'route'    => '/thingfundir[/:plenary_id]',
                'defaults' => [
                    'controller' => 'Althingi\Controller\Plenary',
                ],
            ],
        ],
    ],
],
```
...and lets call the URI `/loggjafarthing/144/thingfundir`. What you would like to happen here is that the `getList()` method of the `Althingi\Controller\Plenary` class would be called to get a list of all plenaries. After all, that is what you want. This is not however what happens. `get($id)` is called 'cause you have defined `:id` in the parent route. To fix this, you could just not use child routes. But that would mean that all routes will be on the same level. ZF2 router uses B-tree algorithm to search the route. That requires a tree to traverse but if you define your routes in a sequence you are just doing linear search. This is how it will look like:
```php
'loggjafarthing' => [
    'type' => 'Zend\Mvc\Router\Http\Segment',
    'options' => [
        'route'    => '/loggjafarthing[/:id]',
        'defaults' => [
            'controller' => 'Althingi\Controller\Assembly',
        ],
    ],
],
'thingfundir' => [
    'type' => 'Zend\Mvc\Router\Http\Segment',
    'options' => [
        'route'    => '/loggjafarthing/:assembly_id/thingfundir[/:id]',
        'defaults' => [
            'controller' => 'Althingi\Controller\Plenary',
        ],
    ],
],
```