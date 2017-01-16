# How to use

All reusable components built for Builder to provide datatables, datapicker, navbar, tabs, and much more. Builder used third-parts packages HTML, CSS, JavaScript, fonts, from internal repository in webroot/bower_components.

In this page I discribes how to use Builder plugin to generate a beautiful mask in Bootstrap 3 style, using shell Bake command.

## Builder Auth

Modify your AppController, as follow:
```php
class AppController extends Controller {

    public function initialize() {
        parent::initialize();

        // YOUR CODE HERE

        // Use cake Auth component
        $this->loadComponent('Auth', \Builder\Lib\Auth::getDefaultSettings());

        // Allow only display action without sign in.
        $this->Auth->allow(['display']);
    }

    /**
     * Implement authorized function using Builder Auth::isAuthorized
     */
    public function isAuthorized($user) {
        // Using Builder Auth to verify if user is authorized to access
        return \Builder\Lib\Auth::isAuthorized($user['id'], $this->request);
    }
}
```

To force the user authorization:
```
if(intval($this->Auth->user('id') == 0))
    return $this->redirect('/builder/users/login');
```


## Bake with Builder theme
Use the BAKE shell commands to generate code with the theme Builder, for example if you need to generate the code for Users table, launches this shell command:
```
bin/cake bake all users -t Builder
```

View official guide to use the bake shell commands [Code Generation with Bake](http://book.cakephp.org/3.0/en/bake/usage.html).

## DataTables plugin
For all the plugin settings, see the guide on the official website [DataTables](http://datatables.net/). The following are some major examples:

### Internationalisation 
To set globally i18n datatables objects, open the file webroot/js/builder/base.js open edit `datatables` selector as follows:
```javascript
$(document).ready(function () {
    $('.dataTable').dataTable({
        "language": {
            "url": "//cdn.datatables.net/plug-ins/1.10.11/i18n/Italian.json"
        }

        // Enter other global settings
    });
});
```

## Layout

### Change default navbar

If you want to change default navbar defined in Builder layout, you can change a 'nav' block, as follow:

```php
<?php 
// Assign custom navbar in view template
$this->assign('nav', $this->element('navbar-fixed-top'));

// Other view directive...
?>
```

### Change default title

If you want to change `<h1>Title from Controller</h1>` defined in using Builder layout, you can assign the value `<h1>Custom Title</h1>` leading the view template directly, as follow:

```php
<?php 
// Assign custom title in view template
$this->assign('title', __('Custom Title'));

// Other view directive...
?>
```
### Flash message

By default the Flash->render using the template defined in the Builder/Template/Element/Flash for the key 'flash ' which is set by default by the Flash component, unless specifically stated.

```php
// In your Controller
$this->Flash->set('The user has been saved.', ['element' => 'info']);
$this->Flash->set('The user has been saved.', ['element' => 'error']);
$this->Flash->set('The user has been saved.', ['element' => 'warning']);
$this->Flash->set('The user has been saved.', ['element' => 'success']);

```

Or short form, as follows:

```php
// In your Controller
$this->Flash->info('The user has been saved.');
$this->Flash->error('The user has been saved.');
$this->Flash->warning('The user has been saved.');
$this->Flash->success('The user has been saved.');
```


For a custom behavior compared to the standard you need to define a key, as shown below:

```php
// In your Controller
$this->Flash->success('The user has been saved', [
    'key' => 'positive',
    'params' => [
        'name' => $user->name,
        'email' => $user->email
    ]
]);

// In your View
<?= $this->Flash->render('positive') ?>

<!-- In src/Template/Element/Flash/success.ctp -->
<div id="flash-<?= h($key) ?>" class="message-info success">
    <?= h($message) ?>: <?= h($params['name']) ?>, <?= h($params['email']) ?>.
</div>
```

See CakePHP 3.x guide section /Controllers/Components/FlashComponent for further details.



