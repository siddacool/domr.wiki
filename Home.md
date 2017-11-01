## What is Domr ?

Jumping the component based JS framework train...

We are presenting Domr, a Component Based JavaScript Micro-Framework equipped with a static Router. Made for modern web, it is powered by ES6 iteration of JavaScript and has a very little footprint.

Currently in a development phase, Domr works properly with Babel and Webpack combo.

It is formed mainly with three JS Class modules being a **Component**, an **ActiveComponent** and a **Router**. 
Along with a set of useful tools called **utils**. _Yes that's it (for now)_ .


### Getting Started

Domr (currently in alpha stage) can be installed from npm using `npm i domr-a` or `yarn add domr-a`


### An important Webpack config

If you are using **babel env** preset then it is necessary to exclude **transform-es2015-classes**

so 
```
`presets: ['env']` 
```

will become 
```
presets: [
   ['env', { exclude: ['transform-es2015-classes'] }],
 ]
```

---

## Philosophy 

Let's talk about basic structuring Philosophy of **Domr**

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



 
  