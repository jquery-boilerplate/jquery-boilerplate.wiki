# How did we get here?

> **Attention:** This is not finished yet, so if you want to help, go ahead and change this.

Have you got in this repo and still not sure about using this boilerplate?

Well, extending jQuery with plugins and methods is very powerful and can save you and your peers a lot of development time by abstracting your most clever functions into plugins.

[This awesome guide](https://github.com/zenorocha/jquery-boilerplate/wiki/How-did-we-get-here%3F/), adapted from [jQuery Plugins/Authoring](http://docs.jquery.com/Plugins/Authoring), will outline the basics, best practices, and common pitfalls to watch out for as you begin writing your plugin.

## Getting Started

To write a jQuery plugin, start by adding a new function property to the `jQuery.fn` object where the name of the property is the name of your plugin:

```javascript
jQuery.fn.myPlugin = function() {
  // Do your awesome plugin stuff here
};
```

But wait! Where's my awesome dollar sign that I know and love? It's still there, however to make sure that your plugin doesn't collide with other libraries that might use the dollar sign, it's a best practice to pass jQuery to an [IIFE (Immediately Invoked Function Expression)](http://benalman.com/news/2010/11/immediately-invoked-function-expression/) that maps it to the dollar sign so it can't be overwritten by another library in the scope of its execution.

```javascript
(function( $ ) {
  $.fn.myPlugin = function() {
    // Do your awesome plugin stuff here
  };
})( jQuery );
```

Ah, that's better. Now within that closure, we can use the dollar sign in place of jQuery as much as we like. But we can improve it even more.

Let's add a semi-colon before function invocation as a safety net against concatenated scripts and/or other plugins which may not be closed properly.

Also, you can see that `undefined` will be used here as the undefined global variable in ECMAScript 3 is mutable (ie. it can be changed by someone else). Undefined isn't really being passed in so we can ensure the value of it is truly undefined. In ES5, undefined can no longer be modified.

And `window` will be passed through as local variables rather than globals as this (slightly) quickens the resolution process and can be more efficiently minified (especially when both are regularly referenced in your plugin).

```javascript
;(function ( $, window, undefined ) {
  $.fn.myPlugin = function() {
    // Do your awesome plugin stuff here
  };
}(jQuery, window));
```

## Context

Now that we have our shell we can start writing our actual plugin code. But before we do that, I'd like to say a word about context. In the immediate scope of the plugin function, the this keyword refers to the jQuery object the plugin was invoked on. This is a common slip up due to the fact that in other instances where jQuery accepts a callback, the this keyword refers to the native DOM element. This often leads to developers unnecessarily wrapping the this keyword (again) in the jQuery function.

```javascript
(function( $ ){

  $.fn.myPlugin = function() {
  
    // there's no need to do $(this) because
    // "this" is already a jquery object

    // $(this) would be the same as $($('#element'));
        
    this.fadeIn('normal', function(){

      // the this keyword is a DOM element

    });

  };
})( jQuery );
```

```
$('#element').myPlugin();
```