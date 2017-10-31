Star of the show, **Router** provides effortless static routing based on hash change (without actually reloading the page).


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

### Routes

route is an object containing two mandatory params and an optional one.

* path
* view
* isDefault

#### Path

a path value of route contains a links to be added after '#' symbol. Domr **Router** also supports dynamic `:parameters` and `*` wildcard.

#### View

The value of View is executed whenever browser location hash is matched with the route path.

#### isDefault (Optional)

Default route to execute if location is not matched with any of the routes.

### Config 

Router config is an optional `Router()` parameter containing different settings passed in an object to customize the behavior of **Router**. 

| Config                      | Effect                                                        | Defualt |
| --------------------------- | ------------------------------------------------------------- | ------- |
| `redirectDefault`           | Enable isDefault Route                                        | False   |
| `refreshPage`               | Reload page on hash change                                    | False   |
| `clearLog`                  | Clear log on hash change                                      | False   |
