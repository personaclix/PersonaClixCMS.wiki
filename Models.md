Models allow you to connect your application to the database in a nice easy manageable way.

## Create Your Model

Create a class somewhere in your private folder and give it a singular name (e.g. User). For the Auto Loader to work the file must be the same name as the class or you will need to load it in manually.

Before your class definition, declare a use statement for the base Model class.

	use \PersonaClix\CMS\Model;

Then extend your class to the base Model class. An example of this is below.

	class User extends Model {
		
	}

The model will automatically assume the table you wish to use is a lowercase plural version of your class name. So if you called your class `User` like I demonstrated in the above example, the table name would be `users`.

Should you wish to use a different name, declare a `protected static` variable called `$table` inside your model class.

	class User extends Model {
		
		// Custom database table name.
		protected static $table = "accounts";
		
	}

That's your Model created.

## Database Connection

In order for the Model to connect to the database, you need to set a `static $database` variable to an instance of the Engine's Database class.

	// You should have this line somewhere above in the file.
	// $database = new Database( $host, $user, $pass, $name );
	
	// Pass it to the Modal - Do This For Every Model Class
	User::$database = $database;

## Retrieving All Models from Database

Inside your public `index.php` file, access the Model's static `all()` method to get an array of Models.

	$users = User::all();

You can loop through them as normal and access their properties. Each column from the database gets assigned to a property in your Model class.

	// Loop through all Models.
	foreach( $users as $user ) {
		// Output the name property.
		echo $user->name;
	}

## Retrieving Specific Models from Database

Inside your public `index.php` file, access the Model's static `match()` method, and pass an array of Key => Value pairs to restrict the results to ones that match.

	// Retrieve all Admin users.
	$admin_users = User::match(['type' => 'admin']);

## Updating Models

Set the Model's properties to the values you want for the database, and remember that the property names will match the column names in the database. An example is below.

	// Retrieve user with ID 1
	$user = User::match(['id' => '1']);
	
	// Check at least one record was retrieved and go one level down.
	$user = count($user) > 0 ? $user[0] : [];
	
	// Change a property (e.g. account type to admin)
	$user->type = "Admin";

Each Model instance has a member function called `update()`. It will perform the update operation.

	// Update the database.
	$user->update();

## That's All

I will be doing more to Models over time, so please keep checking back on this page to ensure you are kept up to date with any changes.