The service layer is responsible for the data. That includes the database, a thin layer to access and augment the data and some transporter object to make life easier.

## Database
There is nothing complicated going on here. Simple MySQL database stores the data. No SQL Views of trigger are used. Only tables and relations between them.

## Service
On top of the database sits a layer of objects responsible for reading a writing to the database. This layer hides the fact that there is RDBM system that stores the data. Object in this layer are under the `\Althingi\Service` namespace. Here is where all our SQL statement live. Not all service object use the database for storage. Some service object accept binary blobs that are images and are stores on the disk. But the service object that to communicate with the database usually implement the `\Althingi\Lib\DatabaseAwareInterface` interface. That interface is responsible for making sure that service classes have access to a database driver.

	namespace Althingi\Lib;

	use \PDO;

	interface DatabaseAwareInterface
	{
	    public function setDriver(PDO $pdo);

	    public function getDriver();
	}

When you then register an class to the _ServiceManager_ that implements this interface, the _SM_ will inject a valid, configures PDO driver to the class.


Let's first look at a Service class implementation. This is Assembly service object:
	Assembly.php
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

 And not let's look at how that service is registered in `service.config.php`. It is made invokable by adding it to the `invokables` array. When it is initialized, the _ServiceManager_ will check it i implements the `DatabaseAwareInterface` and if so, inject a Database Driver into it.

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

There is one thing to notice about this Service object. It uses a _trait_ called `DatabaseService`. That trait contains two helpful methods for creating _create_ and _update_ statement.

`insertString` takes in a table name and a `stdClass` of values that will be converted into a `INSERT INTO [table-name] SET [ob-prop-name1], [ob-prop-name2] VALUES [ob-prop-value1], [ob-prop-value2];`

`updateString` does similar thing. It also requires a `where` condition as a string.

`convert` is the final method in the _trait_. It takes in an `stdClass` and convert it into an `array`. If this `stdClass` contains `DateTime` object, that will be converted into a `string` that the database understands.