The service layer is responsible for the data. That includes the database, a thin layer to access and augment the data and some transporter object to make life easier.

## Database
There is nothing complicated going on here. Simple MySQL database stores the data. No SQL Views of trigger are used. Only tables and relations between them.

## Service
On top of the database sits a layer of objects responsible for reading a writing to the database. This layer hides the fact that there is RDBM system that stores the data. Object in this layer are under the `\Althingi\Service` namespace. Here is where all our SQL statement live. 

### Database service classes.
Not all service object use the database for storage. Some service classes accept binary blobs that are images and are stores on the disk. But the service classes that do communicate with the database usually implement the `\Althingi\Lib\DatabaseAwareInterface` interface. That interface is responsible for making sure that service classes have access to a database driver.

```php
namespace Althingi\Lib;

use \PDO;

interface DatabaseAwareInterface
{
    public function setDriver(PDO $pdo);

    public function getDriver();
}
```

When you then register an class to the _ServiceManager_ that implements this interface, the _SM_ will inject a valid, configures PDO driver to the class.


Let's first look at a Service class implementation. This is Assembly service object:
	
```php
namespace Althingi\Service;

use Althingi\Lib\DatabaseAwareInterface;
use PDO;

class Assembly implements DatabaseAwareInterface
{
    use DatabaseService;

    /**
     * @var \PDO
     */
    private $pdo;

    /**
     * Get one Assembly.
     *
     * @param $id
     * @return null|object
     */
    public function get($id)
    {
        $statement = $this->getDriver()->prepare("
            select * from `Assembly` where assembly_id = :id
        ");
        $statement->execute(['id' => $id]);
        return $statement->fetchObject();
    }

    /**
     * @param \PDO $pdo
     */
    public function setDriver(PDO $pdo)
    {
        $this->pdo = $pdo;
    }

    /**
     * @return \PDO
     */
    public function getDriver()
    {
        return $this->pdo;
    }
}
```
And now let's look at how that service is registered in `service.config.php`. It is made invokable by adding it to the `invokables` array. When it is initialized, the _ServiceManager_ will check if it implements the `DatabaseAwareInterface` and if so, inject a Database Driver into it.

```php
[
	'initializers' => [
	        'Althingi\Lib\DatabaseAwareInterface' => function ($instance, $sm) {
	            if ($instance instanceof \Althingi\Lib\DatabaseAwareInterface) {
	                $instance->setDriver($sm->get('PDO'));
	            }
	        },
	    ],

	'invokables' => [
	    'Althingi\Service\Assembly' => 'Althingi\Service\Assembly',
	],
]
```

#### DatabaseService
There is one thing to notice about this Service object. It uses a _trait_ called `DatabaseService`. That trait contains two helpful methods for creating _create_ and _update_ statement and one data-convertion method called `convert`.

**insertString** takes in a table name and a `stdClass` of values that will be converted into a `INSERT INTO [table-name] SET [ob-prop-name1], [ob-prop-name2] VALUES [ob-prop-value1], [ob-prop-value2];`

**updateString** does similar thing. It also requires a `where` condition as a string.

**convert** is the final method in the _trait_. It takes in an `stdClass` and convert it into an `array`. If this `stdClass` contains `DateTime` object, that will be converted into a `string` that the database understands.

###Decorate.
When data is fetched from the database, it will be retuned by the PDO driver in is't simples form. Usually that is OK. RESTfull client is in no mood to accept data that is not telling the truth about what it is. Numeric values retuned from the database are returned as string. This is OK for PHP but you could imagine other clients that written in static typed languages, they will not be so forgiven. To fix this we usually write _decorator_ functions that are run on a database results and return the object in a cleaned up and presentable state.

The Service layer does not enforce this and there are no interfaces to implement. By conversion however there usually a private method in the server class, usually called `decorate` that will do this job. We will date a look at `Assembly` again:

```php
class Assembly implements DatabaseAwareInterface
{
	public function get($id)
    {
        $statement = $this->getDriver()->prepare("
            select * from `Assembly` where assembly_id = :id
        ");
        $statement->execute(['id' => $id]);
        return $this->decorate($statement->fetchObject());
    }

    public function fetchAll($from, $to, $order = 'desc')
    {
        $order = in_array($order, ['asc', 'desc']) ? $order : 'desc';
        $statement = $this->getDriver()->prepare("
            select * from `Assembly` A order by A.`from` {$order}
            limit {$from}, {$to}
        ");
        $statement->execute();
        return array_map([$this, 'decorate'], $statement->fetchAll());
    }

    private function decorate($object)
    {
        if (!$object) {
            return null;
        }

        $object->assembly_id = (int) $object->assembly_id;
        return $object;
    }
}
```

See how `decorate($object)` is called on one object in the `get($id)` method. Then on a collection in `fetchAll($from, $to, $order = 'desc')`. 

##Forms
When we think of Forms in ZF2 we usually thing of direct correlation between them and HTML forms. It is true that ZF2 has some view-helpers to convert an instance of `\Zend\Form\Form` into an HTML form, but Forms are so much more than that.

In a RESTfull API application there are no HTML forms, there is no HTML, but we still need forms. Forms extract, formalise and validate date coming into out application. They are a halfway-house between a client and the service layer.

Fist let's take a look at when we create new resource through the Service Layer using forms. Data comes in via POST request, its gets pushed into the Form and out comes clean and valid data:

![post](https://cloud.githubusercontent.com/assets/386336/8266554/714e4d78-1777-11e5-8b9b-3148b7ecdb37.png)

In traditional HTML application, when we want to update something, we extract the whole resource, put it into a form and when the user clicks the submit button the whole resource is updated since all the data is being returned from the form submission.

In a RESTfull application, often we will have a partial update via PATCH method. This could happen at any time. To make this possible, we have to, on update time, extract the resource from the Service Layer our self, merge it with the incoming data and then update.

![patch](https://cloud.githubusercontent.com/assets/386336/8266573/7bc33d9e-1778-11e5-8e9a-8ff42564c504.png)

Say we want to update the _end-time_ of an assembly. We would be tempted to just inject that into the database. Maybe check that it is a valid date. But we really have to do more than that. We have to check if that date is later the _begin-time_ and for that we need the _begin-time_. That value is not coming in from the client since this is a partial update (PATCH) action. So often, even though we allow only a small part of the data coming in, we need the whole resource to be able to validate it.