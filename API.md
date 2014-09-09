# API <font>A full reference of qTip2's inner workings</font>

The API features extensive methods and attributes for use with non-basic implementations, and relates well with the [Events](#events) documentation.


<a name="api.access" data-type="group"></a>
## Accessing the API
The recommended method for gaining access to the API is via the target element. This can only be done *after* the `.qtip()` method has been previously
called and the tooltip setup. For example:

```js
// Create the tooltip first using regular .qtip() call
var tooltips = $('.selector').qtip({
	/* configuration options here */
});

// Grab the first element in the tooltips array and access its qTip API
var api = tooltips.qtip('api');
```

You can also gain access to the API via the tooltip element itself, *with one important caveat*. Tooltips are lazy-loaded into the DOM, so you must ensure that
the tooltip is rendered before attempting to access the API, otherwise it won't work. You'll also need to [assign an ID](./Core#id) so you can easily identify it.

```js
// Grab the API of a tooltip with an `id` of 'apiTest'
var api = $('#qtip-apiTest').qtip('api');
```

<a name="api.updating" data-type="group"></a>
## Update multiple API's
You can call any API method (detailed [below](#methods)) on multiple tooltip APIs simply by passing the method name as the *first parameter* to the `.qtip()` method:
```js
$('.selector').qtip('reposition'); // Reposition all tooltips belonging to the selected elements
$('.selector').qtip('disable'); // Disable all tooltips belonging to the selected elements
```
Any subsequent arguments passed will be passed directly to the named API method, for example:
```js
$('.selector').qtip('toggle', true); // Show  all tooltips belonging to the selected elements
$('.selector').qtip('destroy', true); // Immediately destroy all tooltips belonging to the selected elements
```
You can also use the jQuery UI-style `option(s)` method, which maps directly to the [set](#set) and [get](#get) methods:
```js
// Get the content.text of the first matched element's tooltip
$('.selector').qtip('option', 'content.text');

// Set the content.text of all matched element's tooltips
$('.selector').qtip('option', 'content.text', 'New content');

// The above is equivilent to this long form
$('.selector').each(function() {
	$(this).qtip('api').set('content.text', 'New content');
});
```

<a name="api.dotnotation" data-type="group"></a>
## Dot notation
Dot notation is a specific format of [String](http://api.jquery.com/Types/#Sting) used to reference nested object attributes.
```js
// Example tooltip configuration object
var config = {
	id: 'sampletooltip',
	content: {
		text: 'Hi. I am a sample tooltip!',
		title: 'Sample tooltip'
	}
};

// Exampe dot notations
api.get('id'); // Returns 'sampletooltip'
api.get('content.text'); // Returns 'My content'
api.get('content.title'); // Returns 'Sample tooltip'
```

You'll need to use this notation when dealing with the [.get()](#get) and [.set()](#set) methods.