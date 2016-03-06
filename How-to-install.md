# How to install

In this page is described how to install Builder plugin in your CakePHP 3.x application. The last released of Builder use CakePHP 3.2 and it's dependency libs.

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
cp -R vendor/aoliverio/builder/src/Template/Layout/examples src/Template/Layout/Builder
cp -R vendor/aoliverio/builder/webroot/css/builder webroot/css/builder
cp -R vendor/aoliverio/builder/webroot/js/builder webroot/js/builder
```

Copy files from Builder bower_components dependencies in your CakePHP app:
```
cp -R vendor/aoliverio/builder/webroot/bower_components webroot/bower_components
```

Edit initialize function in src/Controller/AppController:
```php
class AppController extends Controller {
    public function initialize() {
        parent::initialize();
        // Use default Builder layout
        $this->viewBuilder()->layout('Builder/default');
    }
}
```

Edit initialize function in src/View/AppView:
```php
class AppView extends View {
    public function initialize() {
        parent::initialize();
        // Set form templates from \Builder\Lib\Helper
        $this->Form->templates(\Builder\Lib\Helper::getTemplates());
    }
}
```
## Sample application
If you want to download a blank CakePHP 3.x application, configured to use the Builder, see [Builder StarterKit](https://github.com/aoliverio/builder-starterkit)