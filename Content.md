# Content <font>what is  going inside your tooltip? And how?</font>

The content object defines what content will be displayed within the tooltip, as well as the the title of the tooltip and various other aspects.

<a name="text"></a>
## content.text

### Values
function(), jQuery([ ]), "String", true *(Default: true)*

### Overview
Text/HTML which will appear inside the tooltip initially. If set to *true* the title attribute of the target will be used, if available. Can also specify
an anonymous function that returns the content, and whose scope is the target element.


### Examples
This will create a default tooltip with the content 'My tooltip content'

```js
$('.selector').qtip({
	content: {
		text: 'My tooltip content'
	}
});
```

We can also use another jQuery element as the tooltip content:

```js
$('.selector').qtip({
	content: {
		text: $('.selector2') // Add .clone() if you don't want the matched elements to be removed, but simply copied
	}
});
```

We can also use a custom function to retrieve special attributes from the target element:

```js
$('.selector').qtip({
	content: {
		text: function(api) {
			// Retrieve content from custom attribute of the $('.selector') elements.
			return $(this).attr('qtip-content');
		}
	}
});
```

### Notes
* If no valid content can be detected in both this and the below [content.attr](#attr) option, no tooltip will be rendered.
* Custom functions that return no valid content **will still cause the tooltip to be created**! Replace these with an [each()](http://api.jquery.com/each/) loop if this is not the desired behaviour.

### See also
* [content.title](#title)


***
<a name="attr"></a>
## content.attr

### Values
"String" *(Default: "title")*

### Overview
Attribute of the target element to use for content if none is provided with the above [content.text](#text) option, or no valid content can be found.


### Examples
Let's create qTip's on all images whose content is provided by the elements ALT attribute

```js
$('img[alt]').qtip({
	content: {
		attr: 'alt'
	}
});
```

This is useful for image galleries and other image-oriented sites that need to provide nice visual cues of their context.

### Notes
* If no valid content is found within the elements attribute, and [content.text](#text) is not defined, no tooltip will be rendered.

### See also
* [content.text](#text)


***
<a name="title"></a>
## content.title

### Values
function(){}, jQuery([ ]), "String", false *(Default: false)*

### Overview
Text/HTML which will appear inside the title element of the content. If set to false, no title will be created. An anonymous function can also be used to return
the title text, whose scope is the target element.

### Examples
Create an "About me" tooltip with a title to indicate what the contents are about:

```js
$('.selector').qtip({
	content: {
		text: 'I really like owls!',
		title: {
			text: 'About me'
		}
	}
});
```

We can also use another jQuery element as the tooltip title:

```js
$('.selector').qtip({
	content: {
		title: {
			text: $('.selector2') // Add .clone() if you don't want the matched elements to be removed, but simply copied
		}
	}
});
```

We can also use a custom function to return the title text:

```js
$('.selector').qtip({
	content: {
		text: 'Custom title text functions... hoorah!',
		title: {
			text: function(api) {
				// Retrieve content from ALT attribute of the $('.selector') element
				return $(this).attr('alt');
			}
		}
	}
});
```

### Notes
* If no valid content is provided, the title will not be created.
* Custom functions that return no valid content **will still cause the tooltip to be created**! Replace these with an [each()](http://api.jquery.com/each/) loop if this is not the desired behaviour.

### See Also
* [content.text](#text)



***
<a name="button"></a>
## content.button

### Values
jQuery([ ]), "String", true, false *(Default: false)*

### Overview
Text/HTML which will appear inside the button element (i.e. close button or link) located by default at the top right of the tooltip or titlebar (if enabled). The button will close the tooltip when clicked.

If it is set to *true* the default styled icon will be used. If a jQuery element is provided it will be used as the button and appended to the tooltip, or titlebar element
(if enabled). Finally, if a string is provided it will be used as the buttons innerText and title/aria-title attributes.

### Examples
Create another "About me" tooltip which opens on click and only hides when the title button is clicked

```js
$('.selector').qtip({
	content: {
		text: 'I really like owls!',
		title: 'About me',
		button: 'Close'
	},
	hide: {
		event: false
	}
});
```
You can also have tooltips with a button but no title:

```js
$('.selector').qtip({
	content: {
		text: 'Quite Fancybox-y if you ask me...',
		button: true
	},
	hide: {
		event: false
	}
});
```

### Notes
* Button will be appended to the titlebar element if [content.title](#title) is set, otherwise to the tooltip element.
* If no valid content is provided, the button will not be created.


***
<a name="ajax"></a>
## content.ajax

### Overview
=======
# qTip<sup>2</sup> - Options - Content

The content object defines what content will be displayed within the tooltip, as well as the the title of the tooltip and various other aspects.

<a name="text"></a>
## content.text

### Values
Deferred, function(){}, jQuery([ ]), "String", true *(Default: true)*

### Overview
Content which will appear inside the tooltip initially. If set to *true* the title attribute of the target will be used, if available.

You can also specify an `function` that returns the content, which will be run on **each consecutive show event**. This function can return
both static textual content (text or HTML), or a Deferred object (see below) The function is executed with it's scope as the target element, 
along with both an `event` and `api` argument(s) respectively.

### Deferred content
A Deferred object may be used as the value, with both `progress()` and `done()` handlers causing the content to be set. *The content will not
be set upon rejection.*

### Examples
This will create a default tooltip with the content 'My tooltip content'

```js
$('.selector').qtip({
	content: {
		text: 'My tooltip content'
	}
});
```

We can also use another jQuery element as the tooltip content:

```js
$('.selector').qtip({
	content: {
		text: $('.selector2') // Add .clone() if you don't want the matched elements to be removed, but simply copied
	}
});
```

We can also use a custom function to retrieve special attributes from the target element _on each show event_:

```js
$('.selector').qtip({
	content: {
		text: function(event, api) {
			// Retrieve content from custom attribute of the $('.selector') elements.
			return $(this).attr('qtip-content');
		}
	}
});
```

Finally, we can utilise the above with jQuery's Deferred objects to grab content via an `.ajax()` call:

```js
$('.selector').qtip({
	content: {
		text: function(event, api) {
			$.ajax({ url: 'custom/content.html' })
				.done(function(html) {
					api.set('content.text', html)
				})
				.fail(function(xhr, status, error) {
					api.set('content.text', status + ': ' + error)
				})

			return 'Loading...';
		}
	}
});
```

### Notes
* If no valid content can be detected in both this and the below [content.attr](#attr) option, no tooltip will be rendered.
* Custom functions that return no valid content **will still cause the tooltip to be created**! Replace these with an [each()](http://api.jquery.com/each/) loop if this is not the desired behaviour.

### See also
* [content.title](#title)


***
<a name="attr"></a>
## content.attr

### Values
"String" *(Default: "title")*

### Overview
Attribute of the target element to use for content if none is provided with the above [content.text](#text) option, or no valid content can be found.


### Examples
Let's create qTip's on all images whose content is provided by the elements ALT attribute

```js
$('img[alt]').qtip({
	content: {
		attr: 'alt'
	}
});
```

This is useful for image galleries and other image-oriented sites that need to provide nice visual cues of their context.

### Notes
* If no valid content is found within the elements attribute, and [content.text](#text) is not defined, no tooltip will be rendered.

### See also
* [content.text](#text)


***
<a name="title"></a>
## content.title

### Values
Deferred, function(){}, jQuery([ ]), "String", true *(Default: true)*

### Overview
Content which will appear inside the tooltip initially. If set to *true* the title attribute of the target will be used, if available.

You can also specify an `function` that returns the content, which will be run on **each consecutive show event**. This function can return
both static textual content (text or HTML), or a Deferred object (see below) The function is executed with it's scope as the target element, 
along with both an `event` and `api` argument(s) respectively.

### Deferred content
A Deferred object may be used as the value, with both `progress()` and `done()` handlers causing the content to be set. *The content will not
be set upon rejection.*

### Examples
Create an "About me" tooltip with a title to indicate what the contents are about:

```js
$('.selector').qtip({
	content: {
		text: 'I really like owls!',
		title: 'About me'
	}
});
```

We can also use another jQuery element as the tooltip title:

```js
$('.selector').qtip({
	content: {
		title: $('.selector2') // Add .clone() if you don't want the matched elements to be removed, but simply copied
	}
});
```

We can also use a custom function to return the title text:

```js
$('.selector').qtip({
	content: {
		text: 'Custom title text functions... hoorah!',
		title: function(event, api) {
			// Retrieve content from ALT attribute of the $('.selector') element
			return $(this).attr('alt');
		}
	}
});
```

Finally, we can utilise the above with jQuery's Deferred objects to grab content via an `.ajax()` call:

```js
$('.selector').qtip({
	content: {
		text: 'AJAX calll... but just for the title content!',
		title: function(event, api) {
			$.ajax({ url: 'custom/content.html' })
				.done(function(html) {
					api.set('content.title', html)
				})
				.fail(function(xhr, status, error) {
					api.set('content.title', status + ': ' + error)
				})

			return 'Loading...';
		}
	}
});
```
### Notes
* Prior to qTip 2.1, this option was known as `content.title.text`, which is still supported but _deprecated_.
* If no valid content is provided, the title will not be created.

### See Also
* [content.text](#text)



***
<a name="tutton"></a>
## content.button

### Values
jQuery([ ]), "String", true, false *(Default: false)*

### Overview
Text/HTML which will appear inside the button element (i.e. close button or link) located by default at the top right of the tooltip or titlebar (if enabled). The button will close the tooltip when clicked.

If it is set to *true* the default styled icon will be used. If a jQuery element is provided it will be used as the button and appended to the tooltip, or titlebar element
(if enabled). Finally, if a string is provided it will be used as the buttons innerText and title/aria-title attributes.

### Examples
Create another "About me" tooltip which opens on click and only hides when the title button is clicked

```js
$('.selector').qtip({
	content: {
		text: 'Quite Fancybox-y if you ask me...',
		button: true
	},
	hide: {
		event: false
	}
});
```

You can also have tooltips with a title, in which case the button will lye within it:

```js
$('.selector').qtip({
	content: {
		text: 'I really like owls!',
		text: 'I have a button to my right!',
		button: 'Close'
	},
	hide: {
		event: false
	}
});
```

### Notes
* Prior to qTip 2.1, this option was known as `content.title.button`, which is still supported but deprecated
* Button will be appended to the titlebar element if [content.title](#title) is set, otherwise to the tooltip element.
* If no valid content is provided, the button will not be created.


***
<a name="ajax"></a>
## content.ajax

### Overview
Deprecated as of qTip 2.1. Please use jQuery Deferred Objects as your [content.text](#text) instead. A full explanation is available
in the [Content Guide](./Content-Guide.md).