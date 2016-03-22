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

## Sample application
If you want to download an empty CakePHP 3.x application, configured to use the Builder, see the [Builder StarterKit](https://github.com/aoliverio/builder-starterkit) (**This package has not yet been released**).

If you want to download a demo CakePHP 3.x application, configured to use the Builder, with main Builder Extensions see [Builder DemoApp](https://github.com/aoliverio/builder-demoapp) (**This package has not yet been released**).