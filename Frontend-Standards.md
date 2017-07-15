##   Define 1 component per file, recommended to be less than 400 lines of code.

_Why?_: One component per file promotes easier unit testing and mocking.

_Why?_: One component per file makes it far easier to read, maintain, and avoid collisions with teams in source control.

_Why?_: One component per file avoids hidden bugs that often arise when combining components in a file where they may share variables, create unwanted closures, or unwanted coupling with dependencies.

The following example defines the `app` module and its dependencies, defines a controller, and defines a factory all in the same file.

```source-js
/* avoid */
angular
    .module('app', ['ngRoute'])
    .controller('SomeController', SomeController)
    .factory('someFactory', someFactory);

function SomeController() { }

function someFactory() { }
```

The same components are now separated into their own files.

```source-js
/* recommended */

// app.module.js
angular
    .module('app', ['ngRoute']);
```

```source-js
/* recommended */

// some.controller.js
angular
    .module('app')
    .controller('SomeController', SomeController);

function SomeController() { }
```

```source-js
/* recommended */

// some.factory.js
angular
    .module('app')
    .factory('someFactory', someFactory);

function someFactory() { }
```
[AngularJS Style Guide by John Papa [Y001](https://github.com/johnpapa/angular-styleguide/blob/master/a1/README.md#style-y001)]