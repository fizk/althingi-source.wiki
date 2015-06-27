How to we return something back to the client.

##ZF2 way
ZF2 Controller action always expect you to return something. Usually this is a `ViewModel` object. Under the hood, ZF2 has render strategies that will inspect the result object and based of of that select the best way to format the result.

In the case of `ViewModel`, ZF2 will select the the HTML render strategy. Select a *.phtml file to use as a template and fill in the placeholders with data from the model.

ZF2 has also a `RssModel` and a `JsonModel`.

## My way
Now the `JsonModel` is not clever, it's a pretty thin representation of a JSON string. So I created a new **render strategies**. It is called **MessageStrategy**. You can see that it is registered in `service.config.php`

```php
'factories' => [
        'MessageStrategy' => 'Althingi\View\Strategy\MessageFactory',
] 
```

This calls for new `*Model` objects to be returned from a Controller's action.

### Empty response.
Often we want to return an empty result back. This could be when something is created of updated. I these cases we make good with just the response code. _201_ for create and _200_ for update. Yes I know there is a big debate on id create or update method should return the newly created or updated object, there could well be that the service layer adds data to the object like `time_created`, `time_modified`... values to it. I think that you should not return anything. After all, if the client want these informations, he already has the URI to the resource and could query for it. But let's not get into this...

When you want to return an empty result. Maybe this is a **HEAD** or **OPTIONS** method call. Return a `new EmptyModel();` object. Response codes are important, so this this object has `setStatus(int)` method that you can call. Just pass in the normal HTTP response code as an INT.

If you need to pass in some headers. use the `setOption('header-name', 'header-value')` method. There is also a `setOptions(array)` that accepts a key-value pair array.

```php
public function someAction()
{
    return (new EmptyModel())
        ->setStatus(200)
        ->setOption('Vary', '*');
{
```

This object also accepts the HTTP headers as a key-value array in the constructor. I think however that it's more transparent if you use `setOption() / setOptions()` methods.

### Single object response.
Next in line is the single object response. When ever you are returning just a single object; use `ItemModel`. This object accepts as it]s only constructor argument, a `\stdClass`. Luckily, this is what the Model layer will return, so you can just pass that directly into to the `ItemModel`.

`ItemModel` extends `EmptyModel` but adds no methods to it. It implements a new constructor that only accepts `\stdClass` as it's first argument and optionally a key-value array for HTTP headers as it's second argument. I advice agains using the constructor for setting HTTP headers. Use `setOption() / setOptions()`.

```php
public function someAction($id)
{
    $databaseObject = $sm->getServiceLocator('Althingi\Service\Some')
        ->get($id);

    return (new ItemModel($databaseObject))
        ->setStatus(200)
        ->setOption('Vary', '*');
{
```

### Object collection response.
In the case of a collection of objects or Array of objects, use `CollectionModel`. It extends `ItemModel`. It will only accept an `array` as it's first argument (and a header array as it's second).

Now we need to go into the debate of collection pagination.

Object collection can be quite big. So far there have been more than 600 speeches on the 144th assembly. Clearly we are not going to return all the speeches in one query. We need to split this up and return in chunks. 

HTTP/1.1 has a header called **Content-range**, it can be used to tell the client what part of a bigger range it is returning. Usually a _206 Partial Content_ header is also returned. This can be used when a download manager is resuming download, in that case the range is the binary position of a file. To make it clear to the client that the server will accept a partial download it will also sent a **Range-Unit** header. This will tell the client that the server is returning a binary streaming chunks, but only if the value of **Range-Unit** is **binary**. That's the best part. HTTP/1.1 specification states that there are no constraints of what type of chunks are being send.

Lets say that we have an array of 100 `\stdClass` objects and we are going to return the first 25 of them to the client but we want to tell him that he can do three more request to fetch the rest. No problem. First we say that we are returning **items** not **binary**. We do this with the **Range-Unit** header. Next we tell the client what portion of the full dataset we are returning and how big it is. For this we use the **Content-range** header. The response from a server could look something like this

```
request:
GET /path/to/collection HTTP/1.1

response:
Range-Unit: items
Content-Range: items 0-25/100

[{object},{object}....]
```

Now the client can calculate that (25-0) = 25 object are returned each time. Further more he knows that he does not have the full 100 objects.

Next time the client calls the server, he will pass along the **Range** header, telling the server that he wants another part of the chunk.

```
request:
GET /path/to/collection HTTP/1.1
Range: items=25-50

response:
Range-Unit: items
Content-Range: items 25-50/100

[{object},{object}....]
```
Now the client is responsible for managing how much data and what portion of it he wants. If the client only wants two items, he can just issue a `Range: items=0-2` header.

What this allows is to move the pagination logic from the server and into the client where it belongs.

Now back to our `CollectionModel`. This object has support for this.

```php
return (new CollectionModel($assemblies))
    ->setStatus(206)
    ->setRange(0, 25, 100);
```
This will set **Content-Range** and **Range-Unit** headers for you.

I'd like to add that there is a **trait** that helps you with parsing the **Range** header coming from the client. Give it the `Request` object coming in and the complete size of your dataset and it will return values use can use for your SQL's `limit` clause. Well let me just show you:

```php
class SomeController extends AbstractRestfulController
{
    use Range;

    public function getList()
    {
        $someService = $this->getServiceLocator()
            ->get('Althingi\Service\Some');

        $count = $someService->count();
        $range = $this->getRange($this->getRequest(), $count);
        $someCollection = $someService->fetchAll(
            $range['from'],
            ($range['to']-$range['from'])
        );

        return (new CollectionModel($someCollection))
            ->setStatus(206)
            ->setRange($range['from'], $range['to'], $count);
    }
}
```

The `Althingi\Controller\Range` **trait** will give you the `getRange(Request $request, int $size)` function. You are responsible for calling `setStatus(206)` and `setRange(int, int, int)` on the `CollectionModel`.

If you on the other hand is returning the full collection, don[t bother with all this pagination stuff, just pass in the array and set the code to 200

```php
class SomeController extends AbstractRestfulController
{
    public function getList()
    {
        $someService = $this->getServiceLocator()
            ->get('Althingi\Service\Some');

        $someCollection = $someService->fetchAll();

        return (new CollectionModel($someCollection))
            ->setStatus(200);
    }
}
```

###Error response.
As we all know, programmers don't write bugs or error so there isn't really a need for this last model... :) but just in case.

`ErrorModel` extends `ItemModel` and accepts as it constructor argument: a `Althingi\Form\Form`, `\Exception` or a `string`. In the case of an exception being thrown, just pass it into the `ErrorModel` and return it. If form is invalid, just send the form in. If you want to pass a error message string back, just pass it into the `ErrorModel`.

The `ErrorModel` can read messages from `Form` s and `Exception` s. By default `ErrorModel` will set status code to **500** making it a server-side error. An invalid for is a client-side error so you need to set the status-code to **400** your self.

```php
public function put($id, $data)
{
    $sm = $this->getServiceLocator();

    $form = new SomeForm();
    $form->bindValues($data);

    if ($form->isValid()) {
        $sm->get('Althingi\Service\Some')
            ->create($form->getObject());
        return (new EmptyModel())
            ->setStatus(201);
    }
    return (new ErrorModel($form))
        ->setStatus(400);
}
```

**404**: this is a client-side error, so we could return a `return (new ErrorModel('Resource Not Found'))->setStatus(404)`, but since this happens so often there is a shortcut

```php
    public function someAction($id)
    {
        return $this->notFoundAction();
    }
```

but what it actually is:
```php
    public function notFoundAction()
    {
        return (new ErrorModel('Resource Not Found'))
            ->setStatus(404);
    }
```
## Error handling.
Have a look at `Module.php`

```php
class Module
{
    public function onBootstrap(MvcEvent $e)
    {
        register_shutdown_function(new Event\ShutdownErrorHandler());

        $eventManager = $e->getApplication()->getEventManager();
        $eventManager->attach(MvcEvent::EVENT_DISPATCH_ERROR, new Event\ApplicationErrorHandler());
    }
}
```

First of, then a `MvcEvent::EVENT_DISPATCH_ERROR` event is fired, ZF2 will call `Event\ApplicationErrorHandler()`. You can have a look at this class, but basically what is happening here is that errors from the controller are being wrapped in `ErrorModel` before returning to the render layer. This is important as a RESTfull client is expecting a JSON string back and not a HTML page. `Event\ApplicationErrorHandler()` will wrap all **router** related errors into a *404* error message and all general **Exceptions** in a **500** error message.

There is also a "handle-my-syntax-errors" function
```php
        register_shutdown_function(new Event\ShutdownErrorHandler());
```

This is why there are no exception handlers in the Service Layer, the `ApplicationErrorHandler` will handle that for us.

Now there are issues with the `ApplicationErrorHandler`. For example: `\PDOException` with the status code of **23000** will result in a _HTTP 409 Conflict_ since MySQL 23000 error is a integrity constraint error (primary key already exists or foreign key does not exist). This makes `ApplicationErrorHandler` totally dependent on MySQL. That is not good. The service layer should of course throw a `Althingi\Service\Exception\***Exception` error that would hide the underlying storage technology but at the moment it doesn't.

If you were to move to SQLite or MongoDB you would still get `ErrorModel` from the `ApplicationErrorHandler`, they would just all be **500** errors.

### Summary.
Rember to return `EmptyModel`, `ItemModel`, `CollectionModel` or `ErrorModel`. Remember to set correct status codes. Remember that `Althingi\Controller\Range` and `CollectionModel` offer support for pagination.

All these View Model objects and error handlers are pretty generic and should really be in a library of their own as they hve nothing to do with this application and everything to do with RESTfull applications written in ZF2. Come to think of it. `Althingi\Controller\AbstractController` and `Althingi\Controller\Range` should be in this library as well.

This could be a good refactor project