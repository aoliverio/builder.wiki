# How to install and configure

In this page I describe how to install Builder plugin for CakePHP 3. The last release of Builder use CakePHP 3.2 and it's dependency libs.

Downoload Builder plugin with composer:
```
composer require aoliverio/builder
```

Load Builder plugin:
```
bin/cake plugin load Builder
```

Copy paste Builder layouts, styles and scripts on your CakePHP app:
```
cp -R vendor/aoliverio/builder/src/Template/Layout/examples src/Template/Layout/Builder
cp -R vendor/aoliverio/builder/webroot/css/builder webroot/css/builder
cp -R vendor/aoliverio/builder/webroot/js/builder webroot/js/builder
```

Edit initialize function in your src/Controller/AppController:
```php
    public function initialize() {
        parent::initialize();

        // Use default Builder layout
        $this->viewBuilder()->layout('Builder/default');
    }
```