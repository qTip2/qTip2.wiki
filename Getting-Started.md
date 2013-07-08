# Getting Started <font>So how do I install this thing!?</font>

## *Optional:* imagesLoaded plugin
If you plan on using qTip<sup>2</sup> with *complex content that contains images*, make sure to grab **and include** the latest [jquery.imagesLoaded][imagesloaded] release!

[imagesloaded]: http://desandro.github.io/imagesloaded/

<a name="manual" data-type="group"></a>
## Manual Installation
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

## [Bower](https://github.com/bower/bower)
To install qTip2 using Twitter's Bower package mananagement, simply type...
```
bower install qtip2
```
...into the terminal, where it will be installed into the `components/` directory.
