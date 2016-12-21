# How to install

In this page is described how to install Builder plugin (1.1.x release "Monument Valley") in your CakePHP 3.x application. The last released of Builder use CakePHP 3.3.x and it's dependency libs.

### Prerequisites

If Composer is installed, run to create your CakePHP project:
```
php composer.phar create-project --prefer-dist cakephp/app [your-project]  
```
Set database connection in /config/app.php, before proceeding with the installation of the Builder.

### Plugin installation

Download Builder plugin with composer:
```
composer require aoliverio/builder
```

Load Builder plugin in your application:
```
bin/cake plugin load -r Builder
```

Complete the installation using the Builder console:
```
bin/cake builder setup
```

### Complete installation

Edit initialize function in src/Controller/AppController, it requires no change to the standard behavior.
```php
namespace App\Controller;

use Builder\Controller\AppController as Controller;

class AppController extends Controller {
    public function initialize() {
        parent::initialize();
        
        // YOUR CODE HERE
    }
}
```

Edit initialize function in src/View/AppView, as follows:
```php
namespace App\View;

use Builder\View\View;

class AppView extends View {
    public function initialize() {
        parent::initialize();
        
        // YOUR CODE HERE
    }
}
```

### Test installation

To check the correct functioning go to the url (for example [http://localhost/your-app/builder](http://localhost/your-app/builder)), and insert default credentials, username: **admin@admin.com** and password: **admin**. The system is ready to be used.  

![builder-form-template](https://raw.githubusercontent.com/aoliverio/builder/master/docs/images/builder-dashboard-screenshot.png)