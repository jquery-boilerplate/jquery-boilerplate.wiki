# How did we get here?

A boilerplate for jump-starting jQuery plugins development.
So, you've tried your hand at writing jQuery plugins and you're comfortable putting together something that probably works. Awesome! Thing is, you think there might be better ways you could be writing them - you've seen them done a number of different ways in the wild, but aren't really sure what the differences between these patterns are or how to get started with them.

This project won't seek to provide a perfect solution to every possible pattern, but will attempt to cover a simple template for beginners and above. By using a basic defaults object, simple constructor for assigning the element to work with and extending options with defaults and a lightweight wrapper around the constructor to avoid issues with multiple instantiations.

## Getting Started

To write a jQuery plugin, start by adding a new function property to the jQuery.fn object where the name of the property is the name of your plugin:

```
jQuery.fn.myPlugin = function() {
  
  // Do your awesome plugin stuff here
  	
};
```

But wait! Where's my awesome dollar sign that I know and love? It's still there, however to make sure that your plugin doesn't collide with other libraries that might use the dollar sign, it's a best practice to pass jQuery to an IIFE (Immediately Invoked Function Expression) that maps it to the dollar sign so it can't be overwritten by another library in the scope of its execution.

```
(function( $ ) {
  $.fn.myPlugin = function() {
  
    // Do your awesome plugin stuff here

  };
})( jQuery );
```

Ah, that's better. Now within that closure, we can use the dollar sign in place of jQuery as much as we like. But we can improve it even more.

Let's add a semi-colon before function invocation as a safety net against concatenated scripts and/or other plugins which may not be closed properly.

Undefined is used here as the undefined global variable in ECMAScript 3 is mutable (ie. it can be changed by someone else). undefined isn't really being passed in so we can ensure the value of it is truly undefined. In ES5, undefined can no longer be modified.

Window is passed through as local variables rather than globals as this (slightly) quickens the resolution process and can be more efficiently minified (especially when both are regularly referenced in your plugin).

```
;(function ( $, window, undefined ) {
  $.fn.myPlugin = function() {
  
    // Do your awesome plugin stuff here

  };
}(jQuery, window));
```

*Based on [jQuery Plugins/Authoring](http://docs.jquery.com/Plugins/Authoring).*