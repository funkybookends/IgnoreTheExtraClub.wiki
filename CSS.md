# CSS

Styling on this site is compiled from [Sass](http://sass-lang.com/) using
[GulpJS](http://gulpjs.com/).

## CSS Structure

The structure for the CSS is as follows...

- Third Party Code
	- Framework
		- Includes reset
- Config
	- Variables
	- Mixins
	- Functions (not currently in use)
- Global Styles
	- Common styles

...

## Framework

The site uses [PureCSS](https://purecss.io/) as it's CSS framework, whereby the
CSS is imported simply as CSS files into the Sass as if it were partials. The
parts of the framework currently in use are:

- Base (includes normalize.css base reset)
- Grid

## Responsive Design

The idea behind the naming and inclusion of files that are compiled is to not
assume in any way any details of the devices utilising the styles, for example
there is a fine line between mobile and tablet especially when it comes to
changing the orientation of a device, and larger tablets like the iPad Pro.
Instead there are two key divisions which are a generalisations;

- Small Screens
	- Mobiles
	- Some tablets
- Large Screens
	- Some Tablets
	- Desktop

Small Screens includes all required code such as the reset, the fonts, base font
sizes and colours, background colours, accessibility styling etc. Everything
that is required for the site.

Large Screens CSS is conditionally included via a link tag with a media
attribute in the HTML which will not load for smaller screen sizes. This
consists of overrides to adjust the mobile styles for larger screens with more
real-estate.

This ensures that smaller devices do not fetch unnecessary resources.