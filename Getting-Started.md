# Getting Started <font>So how do I install this thing!?</font>

<a name="gettingstarted.jquery" data-type="group"></a>
## jQuery version support
qTip2 requires jQuery 1.6 and up, and is also compatible with the new jQuery 2.x releases

**Note: ** Prior to the qTip 2.1 release, jQuery 1.9.x support was broken due to `$.browser` removal. Ensure you're using the latest release to fix these issues.

<a name="gettingstarted.imagesloaded" data-type="group"></a>
## Image support
### *Optional*:  imagesLoaded plugin
If you plan on using qTip<sup>2</sup> with *complex content that contains images*, make sure to grab **and include** the latest [jquery.imagesLoaded][imagesloaded] release for *buttery smooth positioning*!

<a name="gettingstarted.wordpress" data-type="group"></a>
## Wordpress
You'll need to use Wordpress's wp_enqeueue_script function to load qTip2 into your blog. Load up your current theme's file and locate your wp_head call. Insert this before it:

```php
<?php
wp_enqueue_style('qtip', 'path/to/jquery.qtip.min.css', null, false, true);

// Using imagesLoaded? Do this.
wp_enqueue_script('imagesloaded', 'path/to/imagesloaded.min.js', null, false, true);
wp_enqueue_script('qtip', 'path/to/jquery.qtip.min.js', array('jquery', 'imagesloaded'), false, true);

// Not using imagesLoaded? :( Okay... then this.
wp_enqueue_script('qtip', 'path/to/jquery.qtip.min.js', array('jquery'), false, true);
?>
```

And wall-ah! qTip2 and jQuery are now included properly on your blog, in the footer on the page template. I also recommend you include another script which contains your `qtip()` call:

```php
<?php wp_enqueue_script('qtipCall', 'path/to/qtipcall.js', array('jquery', 'qtip'), false, true); ?>
```

Find *more information* [here][wordpress], [here][wordpress_script] and [here][wordpress_style]

<a name="gettingstarted.drupal" data-type="group"></a>
## Drupal (v6-7)
You can add the JavaScript and CSS files in a similar manor to the Wordpress isntructions above, via:

```php
<?php
// JavaScript
drupal_add_js(drupal_get_path('theme', 'mytheme') .'/jquery.qtip.min.js'); // Within a theme
drupal_add_js(drupal_get_path('module', 'mymodule') .'/jquery.qtip.min.js'); // Within a module

// CSS Styles
drupal_add_css(drupal_get_path('theme', 'mytheme') .'/jquery.qtip.min.css'); // Within a theme
drupal_add_css(drupal_get_path('module', 'mymodule') .'/jquery.qtip.min.css'); // Within a module
?>
```

For more information and a lengthy guide see [this Drupal Wiki article][drupal]

<a name="gettingstarted.joomla" data-type="group"></a>
## Joomla
Again, in a similar manor to the other frameworks, using Joomla's builtin API calls we can do:

```php
<?php
$document = JFactory::getDocument();
$document->addScript('/media/system/js/jquery.qtip.min.js'); // Change the path
$document->addStyleSheet('/media/system/js/jquery.qtip.min.css'); // Change the path
?>
```

For more information see [this Joomla Wiki article][joomla]

<a name="gettingstarted.static" data-type="group"></a>
## Static HTML page
Now you have the jQuery library and qTip<sup>2</sup> files, it's time to include them within your HTML. I **highly recommend** that all non-essential (i.e. non-library) JavaScript includes be placed just before the end *&lt;/body&gt;* tag as this ensures the DOM is loaded before manipulation of it occurs, and the scripts don't block other resources. This isn't a requirement, simply an insiders tip!

```html
<html>
<head>
<title>My site</title>
<!-- jQuery in the head (ideally) -->
<script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>

<!-- CSS file -->
<link type="text/css" rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/qtip2/2.1.0/jquery.qtip.min.css" />
</head>
<body>

<!-- Include either the minifed or production version, not both -->
<script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/qtip2/2.1.0/jquery.qtip.min.js"></script>

<!-- Optional: imagesLoaded dependancy to better support images inside your tooltips -->
<script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/jquery.imagesloaded/3.0.1/jquery.imagesloaded.min.js"></script>
</body>
</html>
```

**Note:** Make sure to include either the minified *or* the un-minified script, **not both!** <br/>
**Note:** Notice *the jQuery library is included <b>before</b> qTip<sup>2</sup>*. This is absolutely essential for correct functioning of the plugin!

<a name="gettingstarted.bower" data-type="group"></a>
## [Bower][bower]
To install qTip2 using Twitter's Bower package mananagement, simply type...
```
bower install qtip2
```
...into the terminal, where it will be installed into the `components/` directory.

<a name="gettingstarted.nuget" data-type="group"></a>
## [Nuget][nuget]
To install qTip2 using Nuget, the package manager for the Microsoft development platform, simply type...
```
Install-Package qTip2
```
...into the terminal, when residing within your project directory.

<a name="gettingstarted.amd" data-type="group"></a>
## AMD / RequireJS
qTip2 is also a valid AMD module that works with [RequireJS][requirejs]:

1. Install qTip2 using [Bower][bower] or download directly from [cnjs][cdnjs]
2. Update your RequireJS paths config so it can find those modules
```js
requirejs.config({
	paths: {
		"imagesLoaded": "/path/to/imagesLoaded.min", // Required by qTip2 whilst using AMD
		"qtip2": "/path/to/jquery.qtip.min"
	}
});
```
[cdnjs]: http://cdnjs.com
[imagesloaded]: http://desandro.github.io/imagesloaded/
[bower]: https://github.com/bower/bower
[nuget]: https://www.nuget.org/packages/qTip2/
[drupal]: https://drupal.org/node/304255
[wordpress]: http://digwp.com/2009/06/including-jquery-in-wordpress-the-right-way/
[wordpress_style]: http://codex.wordpress.org/Function_Reference/wp_enqueue_style
[wordpress_script]: http://codex.wordpress.org/Function_Reference/wp_enqueue_script
[joomla]: http://docs.joomla.org/Adding_JavaScript_and_CSS_to_the_page
[requirejs]: http://requirejs.org/