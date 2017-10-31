Star of the show, **Router** provides effortless static routing based on hash change. with the default settings **Router** executes defined Views based on hash url, without actually reloading the page.


### Starting the Router

first step as always is to import **Router** using ES6 module import syntax.

`import { Router } from './Domr';`

> Location of `'./Domr'` may change

`const router = new Router()`

`Router()` takes two parameters, an array of routes and config object (optional)

Finally **Router** can be activated using `router.start();`

Example
```javascript

const routes = [
  {
    path: '/counter/',
    view: Counter,
  },
  {
    path: '/got/:house/',
    view: DynamicRouteName,
  },
  {
    path: '/tree/',
    view: TreeView,
  },
  {
    path: '/404',
    view: Error404,
    isDefault: true,
  },
];

const router = new Router(routes, {
  redirectDefault: true,
  clearLog: true,
});

router.start();
```

### Route

route is an object containing two mandatory values

* path
* view

#### Path

a path value of route contains a links to be added after '#' symbol. Domr **Router** also supports dynamic `:parameters` and `*` wildcard.

#### View

The value of View is executed whenever browser location hash is matched with the route path.

