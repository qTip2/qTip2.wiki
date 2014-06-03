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

***
<a name="api.methods" data-type="group"></a>
# API Methods


<a name="get"></a>
## .get()

Gets the current value of the specified option (represented in [dot notation](#dotnotation)).

### Signatures
<div class="signatures">
	<div class="signature">
		<h4>.get(option)</h4>
		<p>
			<b>option</b><br />
			Type: <a href="http://api.jquery.com/Types/#String">String</a><br />
			A string representing the configuration object's key you wish to change, in <a href="#dotnotation">dot notation</a> i.e. the name of the option
		</p>

	</div>
</div>

<a name="dotnotation"></a>
### Dot notation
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

// Example dot notations
api.get('id'); // Returns 'sampletooltip'
api.get('content.text'); // Returns 'My content'
api.get('content.title'); // Returns 'Sample tooltip'
```

<a name="set"></a>
## .set()

Sets the value of the specified option (represented in [dot notation](#dotnotation)) and updates all of the tooltip's relevant properties. An object may also be used to set multiple options at once.

### Signatures
<div class="signatures">
	<div class="signature">
		<h4>.set(option, value)</h4>
		<p>
			<b>option</b><br />
			Type: <a href="http://api.jquery.com/Types/#String">String</a><br />
			A string representing the configuration object's key you wish to change, in <a href="#dotnotation">dot notation</a> i.e. the name of the option
		</p>
		<p>
			<b>value</b><br />
			Type: <i>Various</i><br />
			A value to set the passed option name to, multiple types supported depending upon the option being set
		</p>
	</div>
	<div class="signature">
		<h4>.set(options)</h4>
		<p>
			<b>options</b><br />
			Type: <a href="http://api.jquery.com/Types/#PlainObject">PlainObject</a><br />
			A map of key/value pairs, with the key representing an option in (<a href="#dotnotation">dot notation</a>), and its value being the value to set the option to.
		</p>
	</div>
</div>

### Examples
```js
// Single property
api.set('content.text', 'new content');

// Multiple properties
api.set({
	'content.title': 'New Title',
	'style.widget': true
});
```


<a name="toggle"></a>
## .toggle()

Toggles the current visibility state of the tooltip.

### Signatures
<div class="signatures">
	<div class="signature">
		<h4>.toggle([state, event])</h4>
		<p>
			<b>state</b> (default: undefined)<br />
			Type: <a href="http://api.jquery.com/Types/#Boolean">Boolean</a><br />
			A boolean representing the the visiblility state, hiding if false, showing if true. <i>If not passed, it will invert the current visibility state</i>.
		</p>
		<p>
			<b>event</b> (default: undefined)<br />
			Type: <a href="http://api.jquery.com/Types/#Event">Event</a><br />
			The event object, ideally passed when the method is called <i>within an event handler</i>.
		</p>
	</div>
</div>

### Examples
```js
// Will "toggle" the visiblitiy of the tooltip i.e. hiding it if currenty visible and vise-versa.
api.toggle();

// Show and hide the tooltip using boolean state value
api.toggle(true); // Show
api.toggle(false); // Hide
 
// Hide the tooltip when clicking these matched elements
$('.selector').click(function(event) {
	api.toggle(true, event); // Pass event as second parameter!
})
```

<a name="show"></a>
## .show()

Helper method for calling `.toggle(true)`.

### Signatures
<div class="signatures">
	<div class="signature">
		<h4>.show([event])</h4>
		<p>
			<b>event</b> (default: undefined)<br />
			Type: <a href="http://api.jquery.com/Types/#Event">Event</a><br />
			The event object that caused the method call. Ideally passed when the method is called <i>within an event handler</i>.
		</p>
	</div>
</div>


<a name="hide"></a>
## .hide()

Helper method for calling `.toggle(false)`.

### Signatures
<div class="signatures">
	<div class="signature">
		<h4>.hide([event])</h4>
		<p>
			<b>event</b> (default: undefined)<br />
			Type: <a href="http://api.jquery.com/Types/#Event">Event</a><br />
			The event object that caused the method call. Ideally passed when the method is called <i>within an event handler</i>.
		</p>
	</div>
</div>


<a name="disable"></a>
## .disable()

Toggles the current interactive state of the tooltip i.e. whether it's disabled or not.

### Signatures
<div class="signatures">
	<div class="signature">
		<h4>.disable([state])</h4>
		<p>
			<b>state</b> (default: undefined)<br />
			Type: <a href="http://api.jquery.com/Types/#Boolean">Boolean</a><br />
			A boolean representing the the disabled state i.e. `true` disables it, `false` enables it. <i>If not passed, it will invert the current visibility state</i>
		</p>
	</div>
</div>

### Examples
```js
// Disable the tooltip
api.disable(true);

// Enable it again
api.disable(false);
```
### Notes
* When disabled, the tooltip *will not respond to any DOM events*


<a name="enable"></a>
## .enable()

Helper method for calling `.disable(false)`.


<a name="reposition"></a>
## .reposition()

Updates the tooltip's position relative to the [position.target](./Position#target) element.

### Signatures
<div class="signatures">
	<div class="signature">
		<h4>.reposition([event, effect])</h4>
		<p>
			<b>event</b><br />
			Type: <a href="http://api.jquery.com/Types/#Event">Event</a><br />
			The event object that caused the method call. Ideally passed when the method is called <i>within an event handler</i>.
		</p>
		<p>
			<b>effect</b><br />
			Type: <a href="http://api.jquery.com/Types/#Boolean">Boolean</a><br />
			A boolean representing whether to animate into position using the [position.effect](./Position#effect) (`true`), or reposition immediately (`false`).
		</p>
	</div>
</div>

### Examples
```js
api.reposition(); // Animate into new position
api.reposition(null, false); // Reposition without animation

// Reposition the tooltip when we mouseover specific elements
$('.selector').mouseover(function(event) {
	api.reposition(event); // Pass event object!
});
```


<a name="focus"></a>
## .focus()

Focuses the tooltip by moving it above all others in the z-index stack. This is the functional equivalent of focusing a window on your desktop, raising it above all others whilst *preserving the stacking order*.

### Signatures
<div class="signatures">
	<div class="signature">
		<h4>.focus([event])</h4>
		<p>
			<b>event</b><br />
			Type: <a href="http://api.jquery.com/Types/#Event">Event</a><br />
			The event object that caused the method call. Ideally passed when the method is called <i>within an event handler</i>.
		</p>
	</div>
</div>

### Examples
```js
api.focus(); // Focus the tooltip manually

// Focus the tooltip when we click specific elements
$('.selector').click(function(event) {
	api.focus(event); // Pass event object!
});
```

### Notes
* This function triggers a [tooltipblur](./Events#blur) event on the currently focused tooltip (the one highest in the z-index stack).


<a name="blur"></a>
## .blur()

Blurs the tooltip i.e. removes the focus class and triggers the [tooltipblur](./Events#blur) event on the tooltip.

### Signatures
<div class="signatures">
	<div class="signature">
		<h4>.blur([event])</h4>
		<p>
			<b>event</b><br />
			Type: <a href="http://api.jquery.com/Types/#Event">Event</a><br />
			The event object that caused the method call. Ideally passed when the method is called <i>within an event handler</i>.
		</p>
	</div>
</div>

### Examples
```js
api.blur(); // Blur the tooltip manually

// Blur the tooltip when we click specific elements
$('.selector').click(function(event) {
	api.blur(event); // Pass event object!
});
```


<a name="destroy"></a>
## .destroy()

Completely removes the tooltip from the page, including all related event handlers and rendered DOM elements, freeing up used memory.

### Signatures
<div class="signatures">
	<div class="signature">
		<h4>.destroy([immediate])</h4>
		<p>
			<b>immediate</b> (default: false)<br />
			Type: <a href="http://api.jquery.com/Types/#Boolean">Boolean</a><br />
			A boolean indicating whether or not to call `.hide()` first, allowing hide effect to be shown before destroying it.
		</p>
	</div>
</div>

### Examples
```js
api.destroy(); // Destroy the tooltip, animating out nicely first
api.destroy(true); // Destroy immediately without hide effect
```



<a name="api.properties" data-type="group"></a>
# API Properties

<a name="id"></a>
## id

Stores the value of the passed [id](./Core#id) option. If no `id` was passed, this will be an integer.

<a name="rendered"></a>
## rendered

A **read-only** boolean flag which indicates the current render state of the tooltip i.e. show event has been triggered `at least` once.

<a name="destroyed"></a>
## destroyed

A **read-only** boolean flag which indicates the whether or not the destroy method has been called.

<a name="elements"></a>
## elements

An object containing references to elements relating to the tooltip, including the initial target.

```js
api.elements.target; // Reference to the 'target' element i.e. matched by $('.selector').qtip()
api.elements.tooltip; // Container element for those below
api.elements.titlebar; // Titlebar holds the title (and close button, if enabled) element(s) below
api.elements.title; // Contains the [content.title](./Content#title)
api.elements.button; // Close button defined by [content.button](./Content#button)
api.elements.content; // Contains the [content.text](./Content#text)
```

Plugins also add additional propeties to this object. Please refer to their [individual documentation](./Home) for details.

<a name="timers"></a>
## timers

An object containing all currently running timers related to [show](./Show#delay) and [hide](./Hide#delay) delays.

```js
api.timers = {
	show: timerObject, // Value of the setTimeout call for showing the tooltip (if show.delay is set)
	hide: timerObject // Value of the setTimeout call for hiding the tooltip (if hide.delay is set)
}
```

<a name="options"></a>
## options

Object containing all options passed upon initialisation, sanitized and merged with the $.fn.qtip.defaults object. **Do not use this object to update a qTip's options! Use the [api.set()](#set) method instead!**

<a name="cache"></a>
## cache

Contains several cached properties and flags that qTip uses internally for various purposes. Great place to store custom flags or values
when using the API.
