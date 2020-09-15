Welcome to the albow-python-3 wiki!

* The online documentation is [here](https://hasii2011.github.io)
* Converting a standard [Pygame App to Albow](https://www.scribd.com/document/415107570/PyGame-to-Albow)
### Version 2.80
* Some small fixes to to newest Pygame
* Fix TextEditor  [63](https://github.com/hasii2011/albow-python-3/issues/63)
* Update to Python 3.8.5 [61](https://github.com/hasii2011/albow-python-3/issues/61)

### Version 2.7.9
Our CI build is here:  [Travis CI](https://travis-ci.org/hasii2011/albow-python-3/)

### Version 2.7.7
* Old demo text fields broken https://github.com/hasii2011/albow-python-3/issues/55
* Update TextBox for text insertion https://github.com/hasii2011/albow-python-3/issues/54

### Version 2.7.2
There were some print statements in various classes that were messing up debug output in StarTrekPy; To make matters worse the print are just blank lines. Patch fix for this

### Version 2.7.1
* Update TextBox with last inserted always visible enhancement
* Fixed TextBox sizing bug 

### Version 2.7

This was a much needed internal stability and refactoring release.  External API users won't see much of a functionality increase.  The issue #s fixed are:

 * [#1](https://github.com/hasii2011/albow-python-3/issues/1)
 * [#8](https://github.com/hasii2011/albow-python-3/issues/8)
 * [#9](https://github.com/hasii2011/albow-python-3/issues/9)
 * [#10](https://github.com/hasii2011/albow-python-3/issues/10)
 * [#11](https://github.com/hasii2011/albow-python-3/issues/11)
 * [#17 ](https://github.com/hasii2011/albow-python-3/issues/17)
 * [#18](https://github.com/hasii2011/albow-python-3/issues/18)
 * [#37](https://github.com/hasii2011/albow-python-3/issues/37)
 * [#38](https://github.com/hasii2011/albow-python-3/issues/38)
 * [#40](https://github.com/hasii2011/albow-python-3/issues/40)
 * [#41](https://github.com/hasii2011/albow-python-3/issues/41)

 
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