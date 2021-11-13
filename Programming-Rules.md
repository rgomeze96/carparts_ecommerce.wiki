### In order to have a team that programs efficiently we will implement the following programming rules.
 
# General
* Only implement use of Setters and getters

# Moleds
* Definition of Setters and getters.
* Always inherit from Model.
* Model name always in singular.
* 
# Controllers

# Views

# Routes

# Migrations


(1)The first being, that all views must extend a layout master from /views/layout/app.blade.php; this avoids repeating the same code for the navbar etc. throughout all files in the application.

(2)The second ruel, will be that all the routes defined in the application will be associated with a controller, meaning in order to render a view, the application must pass through a route that then passes through the controller.
 
(3)It is that all the views being rendered by the application will be of the file type, blade.php and
 
(4) within those files the developers must not open php inside the view in order preserve the security of the application. 

(5) All tables added to the MySQL database must be done through migrations, this allows fellow developers to reproduce the application and the database in the same order and fashion as originally made by the developers. 

(6) The administrator aspects of the application must not be accessible by normal clients; this prevents many issues. 

(7) All of the simple text in the application should be rendered using a lang file, this will allow for the application to be published in multiple languages.
 
(8) When retrieving data, the developer must used get methods that are implemented in the model. 

(9) When saving new data to the database, the developer must use the set methods that are implemented in the model. 