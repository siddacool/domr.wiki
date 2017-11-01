Contains set of useful tools. 
It needs to be imported with ES6 import syntax, like so `import {utils} from 'domr-a';`

well actually there is only one tool available within **utils**(for now).
* hashLocation


### hashLocation

`utils.hashLocation()` can be use to access different parts of hash url. And can also be use to change those parts (of hash url).

Example

```
const loc = utils.hashLocation();

conlog.log(loc.path);
```

#### Methods of hashLocation

lets take a url `https://siddacool.github.io/domr/#/tvshows/?search=dexter`

| Method                      | Result                                                        |
| --------------------------- | ------------------------------------------------------------- |
| `.hash`                     | `#/tvshows/?search=dexter`                                    |
| `.path`                     | `/tvshows/`                                                   |
| `.search`                   | `search=dexter`                                               |
| `.query`                    | `{search: 'dexter'}`                                          |

hashLocation can also be use to manipulate hash url

`.set()` takes two parameters **Part** (part of link you wants to change) and **Value**

example

```javascript
// Original Link
// https://siddacool.github.io/domr/#/tvshows/

const loc = utils.hashLocation();

loc.set('hash', '#/browncow');
// https://siddacool.github.io/domr/#/browncow

loc.set('path', '/brownchicken/');
// https://siddacool.github.io/domr/#/brownchicken/

loc.set('search', 'search=eggs');
// https://siddacool.github.io/domr/#/brownchicken/?search=eggs

loc.set('query', {
           search: 'eggs',
           type: 'organic',
          });
// https://siddacool.github.io/domr/#/brownchicken/?search=eggs&type=organic
```

| Method                      | Effect                                                        |
| --------------------------- | ------------------------------------------------------------- |
| `.set(part, value)`         | sets the part of link  `.set('path', '/path/')`               |