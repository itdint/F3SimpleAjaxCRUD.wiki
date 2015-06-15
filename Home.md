* **app**
 * **controllers**
   * _AjaxFunctions.php_ (child controller class for ajax data / processing methods)
    * _BaseController.php_ (child controller class for generic page view methods)
     * _ContactController.php_ (child controller class for contact page view methods)
      * _Controller.php_ (parent controller class)
 * **models**
   * _contact.php_ (defines the contact data model)
 * **views**
  * **base**
     * _home.htm_ (generic home page view for the / route)
  * **contact**
      * _contactlist.htm_ (primary view for the /contact/contactlist route)
  * _footer.htm_ (global header)
  * _header.htm_ (global footer)
  * _layout.htm_ (global template definition)
  * _nav.htm_ (global site nav include)
* **config**
 * _config.ini_ (containes globals, db config, etc.)
 * _routes.ini_ (all site routes are defined here)
* **lib**
 * _standard F3 library, not modified_
* **tmp**
 * _automatically generated and holds caching data for f3 app_
* **ui**
 * **css**
   * _any css files needed for your project_
 * **images**
   * any image files needed for your project
 * **js**
   * _ajaxContacts.js_