Welcome to the albow-python-3 wiki!

The online documentation is [here](https://hasii2011.github.io)
Converting standard [Initialize the PyGame display surface. Create an instance of the RootWidget Albow provides the Shell widget Provide it the Pygame display surface. Create additional widgets if needed and add them as subwidgets of the root widget. If using Shell, create the screens you will be using and display your main screen. Start the frame timer if you will be using it (see RootWidget.set_timer()). Call the run() method of the root widget.](https://www.scribd.com/document/412664425/PyGame-to-Albow)

### Version 2.7

This was a much needed internal stability and refactoring release.  External API users won't see much of a functionality increase.  The issue #s fixed are:

 * [#11](https://github.com/hasii2011/albow-python-3/issues/11)
 * [#8](https://github.com/hasii2011/albow-python-3/issues/8)
 * [#9](https://github.com/hasii2011/albow-python-3/issues/9)
 * [#18](https://github.com/hasii2011/albow-python-3/issues/18)
 * [#1](https://github.com/hasii2011/albow-python-3/issues/1)
 * [#17 ](https://github.com/hasii2011/albow-python-3/issues/17)
 * [#38](https://github.com/hasii2011/albow-python-3/issues/38)
 * [#37](https://github.com/hasii2011/albow-python-3/issues/37)
 * [#10](https://github.com/hasii2011/albow-python-3/issues/10)

 
### Version 2.6
 * Includes new read-only text box widget
 * Enhanced the Button L & F to give it 3D look
 * Provides mechanism to allow API consumer to receive their own user events
 * time_base was not being properly initialized
 * Pygame events were not being properly augmented
 * Albow is now running on and using 3.7 features

### Version 2.5.6

     Point release to fix packaging bugs and how ThemeLoader retrieves its resources

### Version 2.5
 * Updated documentation release 20 May 2019
 * Introduced a more complete default theme
 * Made themes externally loadable
 * Fixed Label to resize when text changes
 * Fixed ImageButton(now has demo)
 * Demonstrated how to _theme~ ListBox
 * Improves to documentation