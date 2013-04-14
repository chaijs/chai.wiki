These "style guidelines" are used to keep the Chai codebase clean and consistent. 

## Basics

- Spaces as Tabs using width of 2 spaces
- Use semicolons
- Max line-length of 80 characters.
- Functions that are constructors are capitalized. Private functions or prototype methods are camel-case.

## Variable Declarations

Variable should be declared when needed. Each group of variables has one `var` with each declaration receiving its own line, commas starting each line.

```js
var hello = require('hello')
  , universe = require('universe');
```

Furthermore, declarations should be declared in alphabetical order whenever possible. The exception is if a declaration requires a previous declaration. For example...

```js
var hello = require('hello')
  , path = require('path')
  , join = path.join // helper
  , universe = require('universe');
```

Finally, file wide declarations should be grouped by the context of their origin. For example, first are external dependancies, following by inter-module dependancies, and lastly file constants. Comment blocks should accompany each group when doing file wide declarations. Constants should be all upper case.

```js
/*!
 * External Dependancies
 */

var hello = require('hello')
  , universe = require('universe');

/*!
 * Local Dependancies
 */

var ping = require('../helpers/ping')
  , pong = require('../helpers/pong');

/*!
 * Module Constants
 */

var GENRES = [
        'rock'
      , 'classical'
      , 'jazz'
    ]
  , VOLUME = 'loud';
```

## Objects and Arrays

Objects and Arrays will follow the comma first declaration style.

```js
var obj = {
    hello: 'universe'
  , ping: 'pong'
  , genres: [
        'rock'
      , 'classical'
      , 'jazz'
    ]
  , volume: {
        loud: 10
      , medium: 5
      , soft: 2
    }
};
```

If you are using objects or arrays inline, you may list them on one line provided the line length doesn't violate standards. If you do, use spaces after and before each bracket. 

```js
cb(null, { hello: 'universe', ping: 'pong' });
cb(null, [ 'rock', 'classical', 'jazz' ]);
```

## Function Declarations

### Spacing

Function declarations always have spaces before and after the param declarations.

```js
function doSomething (err, cb) {
  // ...
}
```

### Naming

Inline async callback function do not require names, but `return`ed functions do.

```js
ee.on('event', function (args) {
  // ...
});

function middleware (spec) {
  return function handleMiddleware (req, res) {
    // ...
  };
}
```


## Documentation

Inline documentation blocks are required for all top level function or property definitions. They closely resemble jsdocs format. As these are parsed as markdown there should be a header, a description, and optional code samples and bulleted list of options. Constructor headers are an H2 whereas prototype methods and property headers are an H3. Furthermore, there should be an empty line before and after each comment block.

The following `@` declarations are required.

- `@param` for each parameters a function uses in the format of `@param {Type|Type2} short description`
- `@name` is used to name the method for documentation lists in the format of `@name doSomething`.
- `@api` can be either public or private.

Optionally, the following should be included if conditions apply.

- `@returns` if the function is synchronous. Use format `@returns {String} short description`
- `@ctx` if function needs to be called with the context of a specific constructor. Use format `@ctx Constructor`
- `@cb` if the function is asynchronous. One line for each parameter in a callback, listed in order using the format `@cb {Error|null} if error` or `@cb {String} result of said action`.

##### Public Example (visible in docs)

```js

/**
 * ### .doSomething (param, callback)
 *
 * This is will do something cool. Check out code sample 
 * of this doing something cool async.
 *
 *     something.doSomething('universe', function (err, result) {
 *       // ...
 *     });
 * 
 * @param {String} parameter we are doing something with
 * @cb {Error|null} if error
 * @cb {String} result of coolness
 * @name doSomething
 * @api public
 */

SomethingCool.prototype.doSomething = function (param, cb) {
  // ..
  cb(null, 'cool!');
};

```

##### Private Example (not visible in docs)

```js

/*!
 * ### doSomething (opts)
 *
 * This is will do something cool.
 *
 * Options
 * 
 * - `one` {String} first option
 * - `two` {String} second option
 * 
 * @param {Object} parameter we are doing something with
 * @ctx SomethingCool
 * @returns {String} result of coolness
 * @name doSomething
 * @api private
 */

function doSomething (opts} {
  var self = this; // which is a constructed SomethingCool
  return 'cool!';
}

```

