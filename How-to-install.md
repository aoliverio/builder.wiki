# How to install

In this page is described how to install Builder plugin (1.0.4 release and later) in your CakePHP 3.x application. The last released of Builder use CakePHP 3.2 and it's dependency libs.

Creating your CakePHP project with composer:

```
php composer.phar create-project --prefer-dist cakephp/app your-project  
```

Download Builder plugin with composer:
```
composer require aoliverio/builder
```

Load Builder plugin in your application:
```
bin/cake plugin load -r Builder
```

Copy files from Builder layouts, styles and scripts in your CakePHP app:
```
cp -R vendor/aoliverio/builder/src/Template/Layout/builder src/Template/Layout/
cp -R vendor/aoliverio/builder/webroot/css/builder webroot/css/
cp -R vendor/aoliverio/builder/webroot/js/builder webroot/js/
```

Copy files from Builder bower_components in your CakePHP app:
```
cp -R vendor/aoliverio/builder/webroot/bower_components webroot/
```

Edit initialize function in src/Controller/AppController, it requires no change to the standard behavior.
```php
class AppController extends Controller {
    public function initialize() {
        parent::initialize();
 
        // to customize insert your code here
        // see 'how to use' page on Wiki section
    }
}
```

Edit initialize function in src/View/AppView, as follows:
```php
namespace App\View;

use Builder\View\View;

class AppView extends View {
    public function initialize() {

        // to customize insert your code here
        // see 'how to use' page on Wiki section

        parent::initialize();
    }
}
```