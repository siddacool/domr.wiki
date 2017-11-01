I know this part should be on top or at least second in line. but anyways here is the basic structuring Philosophy of **Domr**

### Wrapper
Wrapper is `<div>` defined in your DOM with `id="wrapper"`, this div will hold everything that Domr throws into the HTML DOM.

### View
a View is function accepting a single(optional) parameter. It performs certain actions like feeding components to dom.
generally it replaces content of `#wrapper`.

Example
```
// SayMyNameView
import SayMyName from '../containers/SayMyName';

export default function (data) {
  const house = data.metadata.house;
  const query = data.query;
  const sayMyName = new SayMyName(house, query.name, query.alias);
  const wrapper = document.getElementById('wrapper');

  sayMyName.replaceContentOf(wrapper);
}
```

### Component
A Component is feature-packed Domr class containing HTML structure and Event Handlers.

### Router
Static JavaScript hash router which executes views based on matched url.



 
  