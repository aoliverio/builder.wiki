Insert this code in /Config/bootstrap.php

```php
Configure::write('Builder', [
    'name' => 'Builder Demo',
    'copyright' => '&copy; 2016 Builder Demo',
    'navbar' => [
        [
            'url' => '/builder',
            'label' => 'Builder'
        ],
        [
            'url' => '/link-1',
            'label' => 'Link 1'
        ],
        [
            'url' => '/link-2',
            'label' => 'Link 2'
        ]
    ]
]);
```