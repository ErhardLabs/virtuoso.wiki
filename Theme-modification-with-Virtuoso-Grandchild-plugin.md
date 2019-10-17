If you don't plan on contributing the the core Virtuoso theme you can still make modifications to the core CSS and perform theme modifictaions using the [Virtuoso Grandchild Plugin](https://github.com/ErhardLabs/virtuoso-grandchild)

To be begin using the plugin do the following:

The following is a step-by-step guide for installing and setting up the Virtuoso grandchild plugin.

## Install programs

You'll need a few tools installed on your computer before getting started.  More than likely, you already have one or more of these as a theme developer.

* [Git](https://git-scm.com/) for version control.
* [NPM](https://www.npmjs.com/) for managing JS dependencies.

# Installing the plugin

Open the command line utility on your computer.

Themes belong in your `wp-content/plugins` folder.  You can directly download and install the theme if you wish.  Or, you can use the command line to do so.

First, you must switch to the proper folder:

```bash
cd path/to/wp-content/plugins/virtuoso-grandchild
```

## Installing Node dependencies

Virtuoso has many Node dependencies that it uses for the build process.  To install them, you can either use NPM or Yarn.

```bash
npm install
```

## Compiling assets

Since we have Laravel mix installed into the Virtuoso Grandchild plugin, it is important to note that the styles in the virtuoso grandchild plugin will get complied into the Virtuoso Theme `/dist` folder and **WILL NOT** be compiled into the grandchild plugin. This is so the CSS from the plugin can overwrite the css in the theme and you don't have to enqueue another css file.

However, if you add any javascript to the Virtuoso Grandchild plugin, those scripts will get compiled into the plugins `/dist` folder 

To see how all of the build processes work please see this guide [Build processes](https://github.com/ErhardLabs/virtuoso/wiki/Build-Process)
