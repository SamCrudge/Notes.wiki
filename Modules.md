# Modulated files.

In node, each file is treated as a separate module.
In PHP, when we require a file, all the functionality of that files is automatically available
 - however, in node, we must specify the functionality that a given file exports
You can use module.exports = functionName to make the module export a single function.
```
// foo.js
function foo(bar) {
return bar:
}

module.exports = foo;

// bazz.js
const foo = require ('./foo');

foo('cheese'); // returns cheese
```

We can also use exports.functionName = functionName if you need to make a module export multiple functions.

