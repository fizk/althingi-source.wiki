How to we return something back to the client.

##ZF2 Way
ZF2 Controller action always expect you to return something. Usually this is a `ViewModel` object. Under the hood, ZF2 has render strategies that will inspect the result object and based of of that select the best way to format the result.

In the case of `ViewModel`, ZF2 will select the the HTML render strategy. Select a *.phtml file to use as a template and fill in the placeholders with data from the model.

ZF2 has also a `RssModel` and a `JsonModel`.

Now the `JsonModel` is not clever, it's a pretty thin representation of a JSON string. So I created a new **render strategies**. It is called **MessageStrategy**. You can see that it is registered in `service.config.php`

```php
'factories' => [
        'MessageStrategy' => 'Althingi\View\Strategy\MessageFactory',
] 
```

This calls for new `*Model` objects to be returned from a Controller's action.

### Empty result.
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