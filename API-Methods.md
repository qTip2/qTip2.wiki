# API Methods <font>A full reference of qTip2's API methods</font>

The API features extensive methods for use with non-basic implementations, and relates well with the [Events](#events) documentation.


<a name="api.get" data-type="group"></a>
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

<a name="api.dotnotation" data-type="group"></a>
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

<a name="api.set" data-type="group"></a>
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


<a name="api.toggle" data-type="group"></a>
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

<a name="api.show" data-type="group"></a>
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


<a name="api.hide" data-type="group"></a>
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


<a name="api.disable" data-type="group"></a>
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


<a name="api.enable" data-type="group"></a>
## .enable()

Helper method for calling `.disable(false)`.


<a name="api.reposition" data-type="group"></a>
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


<a name="api.focus" data-type="group"></a>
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


<a name="api.blur" data-type="group"></a>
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


<a name="api.destroy" data-type="group"></a>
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