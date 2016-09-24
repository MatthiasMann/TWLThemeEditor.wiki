# TWL themes
TWL stands for Themeable Widget Toolkit. TWL comes with many useful widgets and new widgets are easily created. It has a powerful framework for applying customizable themes to widgets. A theme customizes everything that is drawn for a widget. Creating themes is fundamental to making use of TWL in an application.

Contrary to most GUI toolkits, with TWL it is easiest to start by create a new theme from scratch. As each new widget is used in the GUI that is being built, that widget's theme will be created. While TWL has premade themes, making use of them requires thorough knowledge of how themes work. Also, premade themes typically contain many widgets that an application does not make use of. Beginning TWL by attempting to edit a large, complex theme is quite daunting.

The tutorial covers how to create themes for all basic TWL widgets. A good portion of TWL feature's are explored in the process. The end result isn't a terribly pretty theme, but it should be clear how to use your own graphics for your own themes.

# Theme Editor setup
TWL comes with a powerful tool for customizing themes. The tool itself is built with TWL and serves as a great example of the complex user interfaces that are possible. The Theme Editor can be run by clicking the following link:

http://twl.l33tlabs.org/themer/themer.jnlp

To get started in a new theme, run the Theme Editor and create a new project by clicking File -> New Project. This creates three files:

* font_00.png and font.fnt: This is a default font. It can be replaced later using Tools -> Create Font. A font is made up of an image containing all the glyphs and an XML file describing the glyph information (advance, kerning, etc).
* An XML theme file that contains your theme's information.

# Theme defaults
The XML theme file is loaded in the XML viewer, which is the upper left pane of the Theme Editor:

![](https://github.com/MatthiasMann/TWLThemeEditor/blob/master/wiki/defaults.gif)

The first node is named "normal" and is of type "fontDef", which is a font definition. When selected, its parameters are shown in the parameters pane, which is below the XML viewer:

![](https://github.com/MatthiasMann/TWLThemeEditor/blob/master/wiki/defaults-font.gif)

The name is an identifier that can be used to reference the font definition in other parts of the theme. It is named "normal" because this font definition is for regular text on a widget. The font file name is that of the file automatically created with the new project. The font color is self explanatory.

Under the "normal" font definition is a number of "fontParam" nodes. These specify a condition and a font color:

![](https://github.com/MatthiasMann/TWLThemeEditor/blob/master/wiki/defaults-fontparam.png)