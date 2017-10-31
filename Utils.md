Contains set of useful tools. well actually there is only one available function (for now).
* hashLocation


### hashLocation

`hashLocation()` can be use to access different parts of hash url. And can also be use to change those parts (of hash url).

Example

```
const loc = hashLocation();

conlog.log(loc.path);
```

#### Methods of hashLocation

lets take a url `https://siddacool.github.io/domr/#/tvshows/?search=dexter`

| Method                      | Result                                                        |
| --------------------------- | ------------------------------------------------------------- |
| `.hash`                     | `#/tvshows/?search=dexter`                                    |
| `.path`                     | `/tvshows/`                                                   |
| `.search`                   | `search=dexter`                                               |
| `.query`                    | `{serach: 'dexter'}`                                          |

hashLocation can also be use to manipulate hash url

| Method                      | Effect                                                        |
| --------------------------- | ------------------------------------------------------------- |
| `.set(part, value)`         | sets the part of link  `.set('path', '/path/')`               |