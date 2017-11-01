a View is function accepting a single(optional) parameter. It performs certain actions like feeding components to dom.
generally it replaces content of `#wrapper`.

Example
```javascript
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