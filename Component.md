A Component in Domr is a self contained module with methods for defining Html Structure and putting it in the game (i.e. the actual DOM). And of course an optional method for defining Event Handlers.

### Importing a component

A component can be imported with Es6 method of module imports.
_Here you go._ 

`import { Component } from 'domr-a';`


### Component Types

Domr provides two feature-packed components. _Yes just two._

* Component
* ActiveComponent

#### Component

Not so creatively named, as you can see but it has lot to offer.

after `import { Component } from 'domr-a';` it can be extended(class) to form a usable component.

Example

```javascript
import { Component } from 'domr-a';

export default class extends Component {
  constructor(name = '') {
    super('say-my-name');
    this.name = name;
  }

  dom() {
    return `
      <div class="say-my-name">
        <h2> <em>Your are</em> ${this.name} </h2>
      </div>
    `;
  }
}
```

#### ActiveComponent

Just an upgraded version of **Component** to support Event Handlers.
Each **ActiveComponent** is given a random id (data-domr-id) which can be customized by supplying a parameter in `super()`. Event handlers can be added inside `events()` using a method called `this.target()`, which identifies the current component using data-domr-id.

import it using `import { ActiveComponent } from 'domr-a';`

Example

```javascript
import { ActiveComponent } from 'domr-a';

export default class extends ActiveComponent {
  constructor() {
    super('tree-delete');
  }

  dom() {
    return `
      <a href="#" class="tree-delete">Delete Tree</a>
    `;
  }

  events() {
    const target = this.target();
    target.addEventListener('click', (e) => {
      e.preventDefault();
      let parent = target.parentElement;
      let grandParent = parent.parentElement;

      grandParent.removeChild(parent);
    });
  }
}
```

### Adding Components to DOM

a **Component** is equipped with various methods for rendering-in to the actual DOM.

Lets take an example of **SayMyName** component which extends **Component** class. we are going to replace the contents of a div with id of Wrapper.

```javascript
import SayMyName from './SayMyName'; // a Domr Component

const wrapper = document.getElementById('wrapper');
const sayMyName = new SayMyName('Walter');

sayMyName.replaceContentOf(wrapper);
```

#### List of all Component Add(render) Methods

| Method                      | Effect                                                        |
| --------------------------- | ------------------------------------------------------------- |
| `.render()`                 | returns the content of `.dom()`                               |
| `.addTo(parent)`            | appends to `Parent `                                          |
| `.addFromStartTo(parent)`   | appends from top (prepend) to `Parent `                       |
| `.replaceContentOf(parent)` | Replaces the content of `Parent` with current Component Dom   |
| `.addBefore(sibling)`       | appends before `Sibling`                                      |
| `.addAfter(sibling)`        | appends after `Sibling`                                       |
| `.replaceWith(sibling)`     | replaces( and removes) `Sibling`                              |


