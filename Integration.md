# Integration <font>Learn how to use qTip2 with other plugins</font>

<a name="integration.php" data-type="group"></a>
## PHP Frameworks

<a name="integration.wordress" data-type="group"></a>
### Wordpress
If you're using Wordpress, qTip needs some special loving to get it working nicely on your blog.

First off, Wordpress currently includes jQuery 1.3.2, which is no longer supported in qTip 2.x. You'll need to include tell Wordpress to use the latest jQuery script instead (1.4.2 as of this writing). This handy snippet updates Wordpress's jquery script to the newest possible version:

```php
<?php
// Source: http://www.wprecipes.com/how-to-use-jquery-1-4-by-default-on-your-wordpress-blog
if(!is_admin()){
	wp_deregister_script('jquery');
	wp_register_script('jquery', ("http://ajax.googleapis.com/ajax/libs/jquery/1/jquery.min.js"), false, '');
}
?>

Then, you'll need to use Wordpress's wp_enqeueue_script function to load qTip into your blog. Load up your current theme's file and locate your wp_head call. Insert this before it:

```php
<?php
// Source: http://digwp.com/2009/06/including-jquery-in-wordpress-the-right-way/
wp_enqueue_script('qtip', 'path/to/jquery.qtip-2.0.0.pack.js', array('jquery'), false, true);
?>
```

And wall-ah! qTip and jQuery are now included properly on your blog, in the footer on the page template. I also recommend you include another script which contains your qTip call:

```php
<?php wp_enqueue_script('qtipCall', 'path/to/qtipcall.js', array('jquery', 'qtip'), false, true); ?>
```

<a name="integration.drupal" data-type="group"></a>
### Drupal (v6-7)
Drupal has a [dedicated module](http://drupal.org/project/qtip) maintained by [Jacob Neher](http://drupal.org/user/582042) and [Ethan Hann](http://drupal.org/user/990340). Head on over to the official [Drupal Modules](http://drupal.org/project/qtip) page to grab it.


<a name="integration.jsplugins" data-type="group"></a>
## JavaScript plugins

qTip2 uses a method known as "lazy-loading", which basically means that it only creates your tooltips on demand, not on page load (unless [prerender](./core#prerender) is `true`!). This means the tooltip HTML, and therefore the contents of the tooltip, won't be available on `$(document).ready()`, so `.bind()` calls won't work! So...

<a name="integration.within" data-type="group"></a>
### Plugins inside the tooltip

If you're wanting to inject something dynamic into the tooltip content, say for example, add some fancybox links inside it, you'll need to nest your other plugin(s) initialisation within the render event callback:

```js
$('.selector').qtip({
	content: $('.selector') // The content you are putting in your tooltip, with the other plugin needs access to,
	events: {
		render: function() {
			// Grab the content
			var content = api.elements.content;
 
			// Now it's is rendered, we can...
			content.otherPlugin(); // ...Call our other plugins to act on its contents
			$('a', content).otherPlugin(); // ...or a subset of it's contents!
		}
	}
});
```

### Tooltip inside plugins
What about tooltips which use content within another plugin? I can't give exact details, because every plugin provides (or should anyway!) different callbacks, but basically you'll normally need to find an equivalent to qTip2's render callback, and nest your qTip call within it.

<a name="integration.examples" data-type="group"></a>
## jQuery [Validation plugin](http://bassistance.de/jquery-plugins/jquery-plugin-validation/)

```js
$('form').validate({
	errorPlacement: function(error, element) {
		// qTip call
		$(element).not('.valid').qtip();
	},
	success: function(error) {
		// Hide tooltips on valid elements
		setTimeout(function() {
			myForm.find('.valid').qtip('hide');
		}, 1);
	}
});
```

<a name="integration.examples" data-type="group"></a>
## [FullCalendar](http://arshaw.com/fullcalendar/)

```js
$('#calendar').fullCalendar({
	viewDisplay: function() {
		// qTip call
		$('.fc-event', this).qtip();
	}
});
```

<a name="integration.examples" data-type="group"></a>
## [jMonthCalendar](http://www.bytecyclist.com/projects/jmonthcalendar/)

```js
$.jMonthCalendar.Initialize(
{
	onEventBlockClick: function(event)
	{
		// qTip call
		$(this).qtip();
	}
}
, events);
```