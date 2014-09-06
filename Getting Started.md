# Getting Started <font>So how do I install this thing!?</font>

<a name="gettingstarted.jquery" data-type="group"></a>
## jQuery version support
qTip2 requires jQuery `1.6` and up, and is also compatible with the new jQuery `2.x` releases

**Note: ** Prior to the qTip `2.1` release, jQuery `1.9.x` support was broken due to `$.browser` removal. Ensure you're using the latest release to fix these issues.

<a name="gettingstarted.imagesloaded" data-type="group"></a>
## Image support
### *Optional*:  imagesLoaded plugin
If you plan on using qTip2 with *complex content that contains images*, make sure to grab **and include** the latest [jquery.imagesLoaded](http://desandro.github.io/imagesloaded/) release for *buttery smooth positioning*!

**v2.1.x Note**: *the imagesLoaded plugin is included in the `jquery.qtip.js` in these releases, so you do not need to add it manually. However, this was moved into a separate plug in `v2.2` and requires you include it manually, for dependency management purposes.*


<a name="gettingstarted.static" data-type="group"></a>
## Static HTML page
I **highly recommend** that all non-essential (i.e. non-library) JavaScript includes be placed just before the end *&lt;/body&gt;* tag, as this ensures the DOM is loaded before manipulation of it occurs, and the scripts don't block other resources. This isn't a requirement, simply an insiders tip!

```html
<html>
<head>
<title>My site</title>

<!-- CSS file -->
<link type="text/css" rel="stylesheet" href="/path/to/jquery.qtip.css" />
</head>
<body>

<!-- jQuery FIRST i.e. before qTip (and all other scripts too usually) -->
<script type="text/javascript" src="/path/to/jquery.min.js"></script>

<!-- Include either the minifed or production version, NOT both!! -->
<script type="text/javascript" src="/path/to/jquery.qtip.js"></script>

<!-- Optional: imagesLoaded script to better support images inside your tooltips -->
<script type="text/javascript" src="/path/to/jquery.imagesloaded.pkg.min.js"></script>
</body>
</html>
```

**Note:** Make sure to include either the minified *or* the un-minified script, **not both!** <br/>
**Note:** Notice *the jQuery library is included <b>before</b> qTip<sup>2</sup>*. This is absolutely essential for correct functioning of the plugin!

<a name="gettingstarted.wordpress" data-type="group"></a>
## Wordpress
You'll need to use Wordpress's wp_enqeueue_script function to load qTip2 into your blog. Load up your current theme's file and locate your wp_head call. Insert this before it:

```php
<?php
// Add the styles first, in the <head> (last parameter false, true = bottom of page!)
wp_enqueue_style('qtip', '/path/to/jquery.qtip.min.css', null, false, false);

// Using imagesLoaded? Do this.
wp_enqueue_script('imagesloaded', '/path/to/imagesloaded.min.js', null, false, true);
wp_enqueue_script('qtip', '/path/to/jquery.qtip.min.js', array('jquery', 'imagesloaded'), false, true);

// Not using imagesLoaded? :( Okay... then this.
wp_enqueue_script('qtip', '/path/to/jquery.qtip.min.js', array('jquery'), false, true);
?>
```

And walah! qTip2 and jQuery are now included properly on your blog, in the footer on the page template. I also recommend you include another script which contains your `qtip()` call:

```php
<?php wp_enqueue_script('qtipCall', '/path/to/qtipcall.js', array('jquery', 'qtip'), false, true); ?>
```

Find *more information* [here](http://digwp.com/2009/06/including-jquery-in-wordpress-the-right-way/), [here](http://codex.wordpress.org/Function_Reference/wp_enqueue_script) and [here](http://codex.wordpress.org/Function_Reference/wp_enqueue_style)

<a name="gettingstarted.drupal" data-type="group"></a>
## Drupal (v6-7)
You can add the JavaScript and CSS files in a similar manor to the Wordpress isntructions above, via:

```php
<?php
// JavaScript
drupal_add_js(drupal_get_path('theme', 'mytheme') . '/path/to/jquery.qtip.min.js'); // Within a theme
drupal_add_js(drupal_get_path('module', 'mymodule') . '/path/to/jquery.qtip.min.js'); // Within a module

// CSS Styles
drupal_add_css(drupal_get_path('theme', 'mytheme') . '/path/to/jquery.qtip.min.css'); // Within a theme
drupal_add_css(drupal_get_path('module', 'mymodule') . '/path/to/jquery.qtip.min.css'); // Within a module
?>
```

For more information and a lengthy guide see [this Drupal Wiki article](https://drupal.org/node/304255)

<a name="gettingstarted.joomla" data-type="group"></a>
## Joomla
Again, in a similar manor to the other frameworks, using Joomla's builtin API calls we can do:

```php
<?php
$document = JFactory::getDocument();
$document->addScript('/path/to/jquery.qtip.min.js'); // Change the path
$document->addStyleSheet('/path/to/jquery.qtip.min.css'); // Change the path
?>
```

For more information see [this Joomla Wiki article](http://docs.joomla.org/Adding_JavaScript_and_CSS_to_the_page)

<a name="gettingstarted.bower" data-type="group"></a>
## [Bower](https://github.com/bower/bower)
To install qTip2 using Twitter's Bower package mananagement, simply type...
```
bower install qtip2 // lowercase!
```
...into the terminal, where it will be installed into the `bower_components/` directory.

<a name="gettingstarted.nuget" data-type="group"></a>
## [Nuget](https://www.nuget.org/packages/qTip2/)
To install qTip2 using Nuget, the package manager for the Microsoft development platform, simply type...
```
Install-Package qTip2
```
...into the terminal, when residing within your project directory.

<a name="gettingstarted.amd" data-type="group"></a>
## AMD / RequireJS
qTip2 is also a valid AMD module that works with [RequireJS](http://requirejs.org/):

1. Install qTip2 using [Bower](https://github.com/bower/bower) or download directly from [cnjs](http://cdnjs.com)
2. Update your RequireJS paths config so it can find those modules
```js
requirejs.config({
	paths: {
		"imagesLoaded": "/path/to/imagesLoaded.pkg.min", // Optional "dependancy"
		"qtip2": "/path/to/jquery.qtip.min"
	}
});
```