# 2.1 <font>Change log</font>

<a name="requirements"></a>
## jQuery 1.5.1+ requirement
2.1 and above now requires jQuery **1.5.1** or above, and makes extensive use of the [Deferred Objects](http://api.jquery.com/category/deferred-object/) specification, used in various new features discussed  below.

<a name="jquery"></a>
## jQuery 1.9.x and 2.x support
qTip2 now supports both jQuery 1.9.x and 2.x releases natively, with removal of the `$.browser` checks in favour of more standardised checks.

<a name="dependancies"></a>
## [imagesLoaded](https://github.com/desandro/imagesloaded) dependency (integrated)
2.1 has removed the use of the custom image load detection script and replaced it with the standard [imagesLoaded 2.1](https://github.com/desandro/imagesloaded) plugin by [Desandro](https://github.com/desandro), making use of it's [Deferred Object](http://api.jquery.com/category/deferred-object/) implementation to good effect.

If you're using the imagesLoaded plugin on your page already, either within your own code or as a dependency for another plugin, this might cause a conflict if using the older versions of Desandro's plugin. *There is at least one known problem with [jQuery Masonry](https://github.com/desandro/masonry)*.

**Please consult the [Dependencies issues](https://github.com/Craga89/qTip2/issues?labels=Dependancies&page=1&state=closed) for further information on known bugs**

<a name="ajax"></a>
## AJAX plugin removal
The [AJAX plugin](./AJAX) has now been removed and it's functionality deprecated. AJAX requests can (and should) now be made via a regular [$.ajax()](http://api.jquery.com/jQuery.ajax/) call within a function call. 

Please consult the [Content Guide](./Content-Guide#xmlhttprequest-ajax) for further information and demonstrations.

**Please note:** *For now your old `content.ajax` code will automatically be converted to the correct syntax, but the `content.ajax` option is now deprecated and will likely be _removed_ in a future release. Please convert your code to the new syntax to avoid breakages!*

<a name="contenttitle"></a>
## `content.title` Object deprecated
`content.title.text` and `content.title.button` have been deprecated and expanded out into `content.title` and `content.button` respectively. Supplying `content.title` as an object containing `text` and `button` keys will be *automatically converted* to the new syntax.

**Please note:** *For now your old `content.title` object will automatically be expanded to the correct syntax, but is now deprecated and will likely be _removed_ in a future release. Please convert your code to the new syntax to avoid breakages!*

<a name="titleajax"></a>
## `content.title` AJAX support
Thanks to the deprecation of the AJAX plugin (discussed above), you can now use the same `.ajax()` syntax used for grabbing content for the title too! Consult the [Content Guide](./Content-Guide#xmlhttprequest-ajax) for further information and demonstrations.

<a name="svg"></a>
## SVG complex shape support
qTip 2.1 now supports proper boundary detection on all standard [SVG 1.1 shapes](http://www.w3.org/TR/SVG/shapes.html), matching previous support for similar shapes in the [Imagemap plugin](./Imagemap).

<a name="grunt"></a>
## Grunt 0.4
2.1 now uses the latest [Grunt](http://gruntjs.com/) version and associated modules. If you're creating [custom builds](./Custom-build) you'll need to read the [Getting Started](http://gruntjs.com/getting-started) guide for information on changes, as well as the [custom builds](./Custom-build) guide.