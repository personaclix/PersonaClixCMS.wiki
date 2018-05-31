## Downloading and Installing PersonaClixCMS

An important note is that the PersonaClixCMS has a **dependancy** of `PersonaClixEngine`. Please download both lots of files by clicking Download as ZIP on each repository.

I have included a `private` folder to make things a little easier. Place the private folder from both lots of files **outside** of your public web root folder (e.g. public_html, httpdocs, htdocs, public).

## Setting Up

Inside your public web root folder, create a file called `index.php`, and open it in your favourite editor.

The PersonaClixEngine comes with an AutoLoader. This loads in files and classes on an as-needed basis. Require the file at the top of your `index.php` file.

	require_once "../private/autoload.php";

Next, we need to tell the Auto Loader that we want to use the PersonaClixCMS. Add the following line to the file.

	use \PersonaClix\CMS\PersonaClixCMS;

We also need a few more use statements, so add the following to the file.

	use \PersonaClix\Engine\Router;
	use \PersonaClix\Engine\Database;
	use \PersonaClix\Engine\Helpers\Request;

Now create an instance of the database class and pass in the connection details as mentioned in the PersonaClixEngine Wiki Database page. An example is below.

	$database = new Database( $host, $user, $pass, $name );

If you are using a version control system to keep track of your source code, or if you just prefer it this way, you may want to use the PersonaClixEngine's Configruation class to store the database credentials in a separate file. Information about this can be found in the PersonaClixEngine Wiki Configuration page.

Most importantly, you now need to create an instance of the PersonaClixCMS class and pass in the database class instance.

	$cms = new PersonaClixCMS( $database );

Routes are registered by replacing any slashes found in the current URI with dashes. So to retrieve information about a route that has been auto registered, we need to ensure the right information is being requested.

The Router's static getRouteInfo() method takes one parameter, a string for the name of the route. We can also make use of the Request Helper to get the current URI.

	$route_info = Router::getRouteInfo(str_replace('/', '-', Request::uri()));

Add the above line to your file to get information on the current route, which includes a `Content Not Found` route when needed to save you having to build your own. Now that's efficiant development right there.

Now you can be as creative as you wish with your site's design, or just leave it boring and plain. Once you have your design sorted, you need to display the page's content.

	// Double Check the returned action is callable.
	if( is_callable( $route_info['action'] ) ) {
		// Call the action.
		call_user_func( $route_info['action'] );
	} else {
		// As backup, state the route cannot be found.
		echo "Route not found!";
	}

## Rewriting Routes to the PersonaClixCMS

You've worked hard on that index.php file, but currently only the home route `/` will work. To ensure all other routes are also forwarded to the file to make them work, we need a `.htaccess` file. Create one beside the `index.php` file inside your public web root folder.

Copy and paste this code exactly into that file and save it.

	<IfModule mod_rewrite.c>
		
		RewriteEngine on
		
		RewriteCond %{REQUEST_FILENAME} !-l
		RewriteCond %{REQUEST_FILENAME} !-d
		RewriteCond %{REQUEST_FILENAME} !-f
		RewriteRule ^(.*)$ index.php [QSA,L]
		
	</IfModule>

## Setting Up The Database

Create a table called `pages` with at least these fields: `int() id` (auto increment), `varchar() title`, `text content`, and `varchar() URI`.

## All Done

And that is about all you need to get started. Please keep checking back to this page whenever you download the files to ensure you are up to speed with the latest.