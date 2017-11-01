## What is Domr ?

Jumping the component based JS framework train...

We are presenting Domr, a Component Based JavaScript Micro-Framework equipped with a static Router. Made for modern web, it is powered by ES6 iteration of JavaScript and has a very little footprint.

Currently in a development phase, Domr works properly with Babel and Webpack combo.

It is formed mainly with three JS Class modules being a **Component**, an **ActiveComponent** and a **Router**. 
Along with a set of useful tools called **utils**. _Yes that's it (for now)_ .


### Getting Started

Domr (currently in alpha stage) can be installed from npm using `npm i domr-a` or `yarn add domr-a`


#### An important Webpack config

If you are using **babel env** preset then it is necessary to exclude **transform-es2015-classes**

so `presets: ['env']` will become `presets: [
              ['env', { exclude: ['transform-es2015-classes'] }],
            ]`