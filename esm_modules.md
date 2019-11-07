# Introduction into modules
A new thing in ES6 is the use of modules. Small pieces of code in separate files are called modules. MDN says this about modules:
> It has therefore made sense in recent years to start thinking about providing mechanisms for splitting JavaScript programs up into separate modules that can be imported when needed. 
> 
> ..
> 
> This can only be a good thing — browsers can optimize loading of modules, making it more efficient than having to use a library and do all of that extra client-side processing and extra round trips. 

[MDN - JavaScript Modules](#sources)


# Using modules in this projects
Modules are in my opinion a great feature in ES6. Mostly because it allows us to separate some code logic that is often reused. This fits great with functional programming (in my opinion). 

For this project I wanted to use modules to create reusable code and only import this code when necessary. 

# Assumptions
Using node.js, I've already used `require` from commonJS and since the goal for ES6 modules was to keep both CommonJS and AMD users happy ([ExploringJS](https://exploringjs.com/es6/ch_modules.html#sec_basics-of-es6-modules)), I assumed most things would work the same: 

1. You export functions you want to use in the module file. 
1. You `require` (= `import`) the module at the top of js file so you can use its exported functions/workings

However there are quite a few differences.

# Differences

## Import/Require
The most obvious difference is the `import` statement instead of the `require`. You import an module in a JS file with: 

```js
import * from '.myModule.js
```

## File extension
While the extension `.js` can be used for modules, it is preferred to use `.mjs`. It provides clarity (as in this file is a ES6 module) but will also avoid strict MIME type checking errors. [MDN - JavaScript Modules](#sources) and [V8 - JavaScript Modules](https://v8.dev/features/modules#mjs)

So if the file i'm referring to in this project has the `.mjs` extension its a module. If it has a `.js` extension its a normal script.


## Taking HTML/browsers into account
The import statement cannot be used in a script thats not a module. So when declaring a module you need to say `type='module'` in the script tag:

```js
<script type='module' src='module.mjs'></script>
```

This is the part of modules I had the issues with, since it had to change my mindset a bit about modules in ES6 as opposed to commonJS. 

In my mind it worked like this: 

1. I'll write a module and use `export` on its functions
2. In my main script (the `.js` file I link in index using `<script src='main.js>`) I will use `import` to get the functions.

And then only if I want to use a module directly in my HTML would I use `type='module'`

This is however not how it works. 

See this snippet from MDN:
> You can only use import and export statements inside modules; not regular scripts.

and this:
> This is very similar to how we apply a regular script to a page, with a few notable differences.

Which means: **The script in which you want to use modules in, has to be a module itself**

This makes sense thinking about it: A module is only loaded when needed. A different page might not require the code written in a module. 

*Example: a login page might need code to handle the login, but this isn't required on the homepage. Which means only the login page requires `login.mjs` module.*

## Strict mode and Global 
Modules operate in `strict mode` and have their own `global`.

## Summary
* Modules use `import/export` instead of `require`
* Scripts should use `.mjs` extension for modules and use `.js` for non-module scripts
* Modules must be loaded into HMTL using `type='module'`
* Only modules (`.mjs` files with `<script type='module'>`) can import other modules. Regular scripts (`.js`) cannot
* Modules operate in their own global space
* Modules are always in strict mode

# To module or not to module
So when should I use modules and when use regular scripts? 

To be honest, I don't know yet and have to figure stuff out first, experiment with it. 

In this project things that are often repeated but not always necessary on each page can be made into modules. Script that has to execute on every page can be regular scripts.

# Sources
- Mozilla Developer Network - JavaScript Modules - 
  - https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules
- ExploringJS
  - https://exploringjs.com/es6/ch_modules.html#sec_basics-of-es6-modules
- V8 - JavaScript Modules
  - https://v8.dev/features/modules#mjs
