# Using RequireJS

## HTML
In the HTML file, include the following tag:

    <script data-main="js/include.js" src="js/require.js"></script>

This will load the file "include.js" with the additional functionality provided by require.js.

## Javascript
In include.js, external javascript can be referenced as follows:

    require(['external'], function(obj) {
        obj.foo();
        });

This code creates an object called **obj**, which calls the function **foo**, which is part of "external.js".  (Note that the file extension is implied, and the path is relative to "require.js")