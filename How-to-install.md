# How to install

In this page is described how to install Builder plugin (1.0.4 release and later) in your CakePHP 3.x application. The last released of Builder use CakePHP 3.2 and it's dependency libs.

Download Builder plugin with composer:
```
composer require aoliverio/builder
```

Load Builder plugin in your application:
```
bin/cake plugin load Builder
```

Copy files from Builder layouts, styles and scripts in your CakePHP app:
```
cp -R vendor/aoliverio/builder/src/Template/Layout/builder src/Template/Layout/builder
cp -R vendor/aoliverio/builder/webroot/css/builder webroot/css/builder
cp -R vendor/aoliverio/builder/webroot/js/builder webroot/js/builder
```

Copy files from Builder bower_components in your CakePHP app:
```
cp -R vendor/aoliverio/builder/webroot/bower_components webroot/bower_components
```

Edit initialize function in src/Controller/AppController, it requires no change to the standard behavior.
```php
class AppController extends Controller {
    public function initialize() {
        parent::initialize();
 
        // to customize insert your code here
        // see how to use page on Wiki section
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
        // see how to use page on Wiki section

        parent::initialize();
    }
}
```

Use the BAKE shell commands to generate code with the theme Builder, for example if you need to generate the code for Users:
```
bin/cake bake all users -t Builder
```

View official guide to use the bake shell commands [Code Generation with Bake](http://book.cakephp.org/3.0/en/bake/usage.html).

## Preconfigured sample application
If you want to download a blank CakePHP 3.x application, configured to use the Builder, see the under construction [Builder StarterKit](https://github.com/aoliverio/builder-starterkit)