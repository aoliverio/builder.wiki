# Home
Use Builder to create beautiful and functional masks Bootstrap like.
Consult the following pages to learn the basic principles of the plugin Builder:
* [How to install](https://github.com/aoliverio/builder/wiki/How-to-install).
* [How to use](https://github.com/aoliverio/builder/wiki/How-to-use) (under construction).
* [Tutorial to define user authentication in Builder](https://github.com/aoliverio/builder/wiki/Tutorial:-user-authentication).

## Generated GUI in Bootstrap 3 style
Builder uses Bake shell command to generate the crud GUI in Bootstrap 3 style. The add, edit, delete and added 'filter' action, are opened in a modal view. For the index template is uses the DataTables jquery plugin, with main integrated components to search, number items per page and paginate data.

![base-gui-example](https://raw.githubusercontent.com/aoliverio/builder/master/Docs/images/base-gui-example.png)

## GUI design pattern
The following picture show the design pattern for each object generated using the Bake shell command with Builder theme. In blue they are represented the templates generated, orange items that you can easily build using the Builder libraries. GRID and DETAIL are an extension respectively of the INDEX and VIEW actions.

![gui-design-pattern](https://raw.githubusercontent.com/aoliverio/builder/master/Docs/images/object-design-pattern.png)

## Sample applications
If you want to download an empty CakePHP 3.x application, configured to use the Builder, see the [Builder StarterKit](https://github.com/aoliverio/builder-starterkit) (**This package has not yet been released**).

If you want to download a demo CakePHP 3.x application, configured to use the Builder, with main Builder Extensions see [Builder DemoApp](https://github.com/aoliverio/builder-demoapp) (**This package has not yet been released**).