# Include Utility

## background.js
Background.js now has an include utility function.  To include any file in background.js, simply invoke the function as follows:

    include(fileName);

Where filename includes the full path relative to background.html, and includes the file extension

Example:

    include("js/cache.js");

## Other files
If for any reason you would like this functionality in another file, you may copy the function to that file, and it will work.

## Global functions and variables
If you include a file, all top-level functions and objects of that file will be available as-is.

Example in external.js:

    function foo() {
        alert("Hello Foo!");
    }

In background.js:

    include("js/external.js");
    foo(); //Invokes foo() from external

## Naming conflicts
Because of this, you must ensure there are no naming conflicts between included files.  If both background.js and external.js have a top-level function called foo(), this constitutes a conflict, and should be avoided.

## Modular programming
A good way around this is to develop modules for each functional area.  The cache module, for example, contains functions for writing to and reading from the cache.

In cache.js:

    var cache = new Object(); //Declare module object
    cache.write = function(uname, key) //Declare a function in module
    {
        //Some function code
    }

In background.js:

    include("js/cache.js");
    cache.write("someemail@example.com", publicKey);