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