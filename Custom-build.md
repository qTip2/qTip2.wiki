# Custom build <font>Adding and removing features using git</font>

<a name="custom-build.prerequisites" data-type="group"></a>
## What you need

In order to build qTip<sup>2</sup>, you need to have [Node.js](http://nodejs.org/) **0.10.0 or later** and [grunt](https://github.com/gruntjs/grunt) / [grunt-cli](https://github.com/gruntjs/grunt-cli)  **0.5 or later**.

### Installing Node.js
Head over to [http://nodejs.org/](http://nodejs.org/) to grab the OS-specific installer for Node.js and the Node Package Manager.

### Installing grunt
1. Test that grunt-cli is installed globally by running `grunt --version` at the command-line.
2. If grunt isn't installed globally, run `npm install -g grunt-cli` to install the latest version. _You may need to run it using `sudo`._
3. From the root directory of this project, run `npm install` to install the needed dependancies.

### Checkout dependencies ([git submodules](http://git-scm.com/book/en/Git-Tools-Submodules))
1. `cd` into the checked-out qTip2 directory
2. Run `git submodule init`
3. Then `git submodule update`
4. Done!

<a name="custom-build.build" data-type="group"></a>
## Building qTip<sup>2</sup>
First, clone a copy of the main qTip2 git repo by running
```bash
git clone git://github.com/Craga89/qTip2.git
```
Then, in the main directory of the distribution (the one that this file is in), type
the following to build qTip<sup>2</sup> and its accompanying CSS:

```bash
grunt
```

You can also create each individually using these commands:

```bash
grunt clean	# Clean up the dist/ directory
grunt basic	# Build qTip2 with no plugins included
grunt css 	# Build CSS files
grunt all	# Build qTip2 twice, with no plugins and all plugins
```

To build and test the source code against JSHint/CSSLint, type this:

```bash
grunt dev
```

Finally, you can remove all the built files using the command:

```bash
grunt clean
```

<a name="custom-build.features" data-type="group"></a>
## Choosing features
By default qTip<sup>2</sup> is built with all plugins enabled. You can see an example of this in the [dist](/Craga89/qTip2/tree/master/dist/jquery.qtip.js) file. If you want more control over what plugins are included, you can do so by adding some extra parameters to your build commands.

For example, if you plan on using only the tips plugin, you'd specify the plugins variable as so:

```bash
grunt --plugins="tips" [command]
```

Notice the only thing that was added was the PLUGINS parameter. This tells the compiler which files to include in the final qTip<sup>2</sup> build. You can specify multiple
plugins by separating them with a space:

```bash
grunt --plugins="tips ajax viewport" [command]
```

By default all plugins are included in the build, so the regular `[grunt all]` command is actually equivilent to:

```bash
grunt --plugins="ajax viewport tips imagemap svg modal bgiframe" [command]
```
