a View is function accepting a single(optional) parameter. It performs certain actions like feeding components to dom.
generally it should replace the content of `#wrapper`.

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

### Data Parameter
data is an optional parameter which houses route details (related to the view) sent by **Router**.

| Config                      | Description                                                       |
| --------------------------- | ----------------------------------------------------------------- |
| `data.path`                 | `Path` of active route (defined in **Router**)                    |
| `data.metadata`             | An object containing values of dynamic `:parameters` (if present) |
| `data.query`                | An object containing values of search query (if present)          |                                