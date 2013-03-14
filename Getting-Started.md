# Getting Started

<a name="gettingstarted.installation" data-type="group"></a>
## Installation
Now you have the jQuery library and qTip<sup>2</sup> files, it's time to include them within your HTML. I **highly recommend** that all non-essential (i.e. non-library) JavaScript includes be placed just before the end *&lt;/body&gt;* tag as this ensures the DOM is loaded before manipulation of it occurs, and the scripts don't block other resources. This isn't a requirement, simply an insiders tip!

```html
<html>
<head>
<title>My site</title>
<!-- jQuery in the head (ideally) -->
<script type="text/javascript" src="/path/to/jquery.min.js"></script>

<!-- CSS file -->
<link type="text/css" rel="stylesheet" href="/path/to/jquery.qtip.css" />
</head>
<body>

<!-- Include either the minifed or production version, not both -->
<script type="text/javascript" src="/path/to/jquery.qtip.min.js"></script>
</body>
</html>
```

**Note:** Make sure to include either the minified *or* the un-minified script, **not both!** <br/>
**Note:** Notice *the jQuery library is included <b>before</b> qTip<sup>2</sup>*. This is absolutely essential for correct functioning of the plugin!