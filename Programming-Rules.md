### In order to have a team that programs efficiently we will implement the following programming rules.
 
# General
* Use Setters and getters
* The administrator aspects of the application must not be accessible by normal clients; this prevents many issues.
* All tables added to the MySQL database must be done through migrations, this allows fellow developers to reproduce the application and the database in the same order and fashion as originally made by the developers. 

# Models
* Always inherit from Model.
* Definition of Setters and getters.
* Always write method to validate data.
* Validations in the model.
* Model name always in singular.

# Controllers
* Never echo in a controller.
* Don't leave dd() in controllers or views for page production.

# Views
* It is that all the views being rendered by the application will be of the file type, blade.php.
* Never mix PHP with HTML.
*  All views must extend a layout master from /views/layout/app.blade.php; this avoids repeating the same code for the navbar etc. throughout all files in the application.
* Use all methods available in the view.
* All of the simple text in the application should be rendered using a lang file, this will allow for the application to be published in multiple languages.
* Within those files the developers must not open php inside the view in order preserve the security of the application. 

# Routes
* Will be that all the routes defined in the application will be associated with a controller, meaning in order to render a view, the application must 
  pass through a route that then passes through the controller.
* If the route is admin: admin/{controller name}/{function name}.
* Always follow the same format as the first routes. Maintain uniformity.

# Migrations
* Create migrations files with current date.
* Use snake case for database related attributes.
* Names of tables in databases always in plural and models always in singular.
