The following is a step-by-step guide for installing and setting up the Virtuoso theme.

## Install programs

You'll need a few tools installed on your computer before getting started.  More than likely, you already have one or more of these as a theme developer.

* [Git](https://git-scm.com/) for version control.
* [Composer](https://getcomposer.org/) for managing PHP dependencies.
* [NPM](https://www.npmjs.com/) for managing JS dependencies.
* [Genesis Framework](https://my.studiopress.com/themes/genesis/) since Virtuoso is a child theme 

# Installing the theme

Open the command line utility on your computer.

Themes belong in your `wp-content/themes` folder.  You can directly download and install the theme if you wish.  Or, you can use the command line to do so.

First, you must switch to the proper folder:

```bash
cd path/to/wp-content/themes/virtuoso
```

## Installing Node dependencies

Virtuoso has many Node dependencies that it uses for the build process.  To install them, you can either use NPM or Yarn.

```bash
npm install
```

After this process has run, you'll want to install your Composer dependencies files.

```bash
composer install
```

# Install Plugins

Virtuoso has a few plugins it relies on

## Advanced Custom Fields

This project relies on [Advanced Custom Fields Pro](https://www.advancedcustomfields.com/) please install this plugin after you have installed the Virtuoso theme

## Virtuoso Grandchild plugin

If you'd like to make modifications to your website without modifying the theme then please use the [virtuoso grandchild theme modification plugin](https://github.com/ErhardLabs/virtuoso-grandchild)

## Wrapping up

This is how the `wp-content` folder structure should look when everything has been installed

```
/wp-content
        /plugins
          /advanced-custom-fields
          /virtuoso-grandchild
        /themes
	  /genesis
	  /virtuoso
```
