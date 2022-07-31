## Introduction

This page is intended to hold examples, tips, and advice for customizing Simplish.

## Child themes

As seen at https://op111.net/2008/08/28/wordpress-child-themes/. ...

## Adding an image header

Version 2.6 added admin panel custom image header controls under **Appearance** -> **Header**. Custom image header support enables uploading and cropping header images, controlling color of header text, or hiding header text entirely.

## Recreating the traditional top gradient

[Revision 28df6738b0](http://code.google.com/p/simplish/source/detail?r=28df6738b0ba6db8d1a3c2f974e3955053b0ae23&path=/style.css) removed the old-school Scribbish top shadow gradient in favor of custom background images and colors. The new custom background support can emulate the traditional gradient:

1. Fetch [background.png](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/simplish/background.png)
2. Upload background.png to your site's wp-admin -> **Appearance** -> **Background** options.
3. Set **Display Options** as follows:

* Position: Left;
* Repeat: Tile Horizontally;
* Attachment: Scroll;
* Color: #

## Additional sidebars

Three-column layouts and the like. Placing widgets.

## See Also
* [CssGuide](Guide-to-Simplish-CSS)
* [Localization](Localization)