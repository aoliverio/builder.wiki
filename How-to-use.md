# How to use

In this page I discribes how to use Builder plugin to generate a beautiful mask in Bootstrap 3 style, using shell Bake command.

## Bake with Builder theme
Use the BAKE shell commands to generate code with the theme Builder, for example if you need to generate the code for Users tables, launches this shell command:
```
bin/cake bake all users -t Builder
```

View official guide to use the bake shell commands [Code Generation with Bake](http://book.cakephp.org/3.0/en/bake/usage.html).

## DataTables plugin
For all the plugin settings, see the guide on the official website, see the guide on the official website [http://datatables.net/](http://datatables.net/). The following are some major examples:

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