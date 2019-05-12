---
description: |
    API documentation for modules: albow, albow.ItemRefInsertionException, albow.References, albow.choices, albow.choices.ImageMultiChoice, albow.choices.MultiChoice, albow.choices.TextMultiChoice, albow.containers, albow.containers.GridView, albow.containers.ImageArray, albow.containers.PaletteView, albow.containers.TabPanel, albow.core, albow.core.ApplicationException, albow.core.CancelException, albow.core.CoreUtilities, albow.core.DummySound, albow.core.ResourceUtility, albow.core.RootWidget, albow.core.ScheduledCall, albow.core.Scheduler, albow.core.Screen, albow.core.Shell, albow.core.Widget, albow.demo, albow.demo.DemoShell, albow.demo.Resources, albow.demo.Resources.fonts, albow.demo.Resources.images, albow.demo.Resources.music, albow.demo.Resources.text, albow.demo.demo, albow.demo.openGL, albow.demo.openGL.DemoButton, albow.demo.openGL.OrthoDemo, albow.demo.openGL.PerspectiveDemo, albow.demo.openGL.demo3d, albow.demo.screens, albow.demo.screens.BaseDemoScreen, albow.demo.screens.DemoAnimationScreen, albow.demo.screens.DemoControlsScreen, albow.demo.screens.DemoDialogScreen, albow.demo.screens.DemoGridViewScreen, albow.demo.screens.DemoImageArrayScreen, albow.demo.screens.DemoListBoxScreen, albow.demo.screens.DemoMenuBarScreen, albow.demo.screens.DemoMultiChoiceScreen, albow.demo.screens.DemoMusicScreen, albow.demo.screens.DemoPaletteViewScreen, albow.demo.screens.DemoTabPanelScreen, albow.demo.screens.DemoTableScreen, albow.demo.screens.DemoTextFieldsScreen, albow.demo.screens.LaunchDemosScreen, albow.demo.views, albow.demo.views.DemoGridView, albow.demo.views.DemoPaletteView, albow.demo.views.DemoTableView, albow.dialog, albow.dialog.Dialog, albow.dialog.DialogUtilities, albow.dialog.DirectoryPathView, albow.dialog.FileDialog, albow.dialog.FileDialogUtilities, albow.dialog.FileListView, albow.dialog.FileOpenDialog, albow.dialog.FileSaveDialog, albow.dialog.LookForFileDialog, albow.dialog.Modal, albow.input, albow.input.Field, albow.input.FloatField, albow.input.IntField, albow.input.TextEditor, albow.input.TextField, albow.layout, albow.layout.Column, albow.layout.Frame, albow.layout.Grid, albow.layout.Row, albow.layout.RowOrColumn, albow.legacyReferences, albow.media, albow.media.EnableMusicControl, albow.media.MusicOptionsDialog, albow.media.MusicUtilities, albow.media.MusicVolumeControl, albow.media.PlayList, albow.media.Sound, albow.menu, albow.menu.Menu, albow.menu.MenuBar, albow.menu.MenuItem, albow.openGL, albow.openGL.GLOrtho, albow.openGL.GLPerspective, albow.openGL.GLSurface, albow.openGL.GLViewport, albow.profiling, albow.table, albow.table.TableColumn, albow.table.TableHeaderView, albow.table.TableRowBase, albow.table.TableRowView, albow.table.TableView, albow.text, albow.text.Page, albow.text.TextScreen, albow.themes, albow.themes.FontProperty, albow.themes.Theme, albow.themes.ThemeError, albow.themes.ThemeProperty, albow.utils, albow.vectors, albow.version, albow.widgets, albow.widgets.Button, albow.widgets.ButtonBase, albow.widgets.CheckBox, albow.widgets.CheckControl, albow.widgets.CheckWidget, albow.widgets.Control, albow.widgets.Image, albow.widgets.ImageButton, albow.widgets.Label, albow.widgets.ListBox, albow.widgets.RadioButton, albow.widgets.RadioControl, albow.widgets.ValueDisplay.

lang: en

classoption: oneside
geometry: margin=1in
papersize: a4

linkcolor: blue
links-as-notes: true
...


    
# Module `albow` {#albow}

ALBOW - A Little Bit of Widgetry for PyGame
by Gregory Ewing
greg.ewing@canterbury.ac.nz

Ported to Python 3 and extended by [Humberto A. Sanchez II](<https://www.linkedin.com/in/hasii/>)


## Usage


Typical usage of the widget system is as follows:

1. Initialize the PyGame display surface.
2. Create an instance of RootWidget or subclass thereof (such as Shell), passing it the display surface.
3. Create additional widgets if needed and add them as subwidgets of the root widget. If using Shell, create
the screens you will be using and display your main screen.
4. Start the frame timer if you will be using it (see RootWidget.set_timer()).
5. Call the run() method of the root widget.


## Constructors


There is a convention used by the constructors of Widget and its subclasses. As well as the arguments
listed in the documentation for the class's constructor, you can also pass initial values for any
other attributes of the class as keyword arguments.

You can do this for attributes of your own Widget subclasses as well, if you pass on any extra
keyword arguments to the base class __init__ method. The only requirement is that the attribute
already exist as an instance or class attribute, or as a property. This ensures that mistaken
keyword arguments are diagnosed rather than silently creating a new attribute.

## Events


In addition to the usual PyGame event attributes, some events have extra attributes: :smile:

| Attribute  | Event type          | Description                                                                                              |
|------------|---------------------|----------------------------------------------------------------------------------------------------------|
| time       | All events          | Time of occurrence of the event, in milliseconds since pygame.init() was called.                         |
| POS        | Mouse events        | TBD                                                                                                      |
| local      | Mouse events        | Position of the mouse in the local coordinate system of the widget to which it is delivered.             |
| ray        | OpenGL mouse events | A pair of points representing the projection of the mouse position onto the near and far clipping planes |


Mouse events are classified into mouse_down, mouse_drag, mouse_up and mouse_move, and are delivered by
calling the corresponding method of the relevant widget. Mouse-down events are delivered to the widget in
which the event occurs. Mouse-drag and mouse-up events are delivered to the widget that received the last
mouse-down event. Mouse-move events (with no mouse button pressed) are delivered to the widget in which
they occur.

Keyboard events are delivered by calling the key_down or key_up methods of the widget having the current
keyboard focus. A widget is given the keyboard focus by calling its focus() method. If the focus widget
does not handle a key event, it is passed up the widget hierarchy until a handler is found.

Both mouse and keyboard events have a set of boolean attributes indicating the state of the modifier keys
at the time of the event.

| Attribute| State                                                     |
| -------- | ------------------------------------------------------------ |
| shift | True if one of the Shift keys is down.                       |
| ctrl  | True if the Control key is down.                             |
| alt   | True if the Alt key (Option key on Macintosh) is down.       |
| meta  | True if the Meta key (Command key on Macintosh, Windows key on PC keyboards) is down. |
| cmd   | True if either the Control or Meta key is down. This can be used to implement command keys that work according to either Macintosh or Linux/Windows conventions. |


Albow also provides timer events that are delivered to the root widget by calling its timer_event() method.
If you use the Shell and Screen classes, timer events are dispatched to the currently active Screen. The
timer_event() method returns a boolean indicating whether to update the display.


    
## Sub-modules

* [albow.ItemRefInsertionException](#albow.ItemRefInsertionException)
* [albow.References](#albow.References)
* [albow.choices](#albow.choices)
* [albow.containers](#albow.containers)
* [albow.core](#albow.core)
* [albow.demo](#albow.demo)
* [albow.dialog](#albow.dialog)
* [albow.input](#albow.input)
* [albow.layout](#albow.layout)
* [albow.legacyReferences](#albow.legacyReferences)
* [albow.media](#albow.media)
* [albow.menu](#albow.menu)
* [albow.openGL](#albow.openGL)
* [albow.profiling](#albow.profiling)
* [albow.table](#albow.table)
* [albow.text](#albow.text)
* [albow.themes](#albow.themes)
* [albow.utils](#albow.utils)
* [albow.vectors](#albow.vectors)
* [albow.version](#albow.version)
* [albow.widgets](#albow.widgets)






    
# Module `albow.ItemRefInsertionException` {#albow.ItemRefInsertionException}







    
## Classes


    
### Class `ItemRefInsertionException` {#albow.ItemRefInsertionException.ItemRefInsertionException}



> `class ItemRefInsertionException(theIndex, theMessage=None)`


This exception is thrown if there is a problem when updating an ItemRef
object


#### Args

**`theIndex`**
:    The index where the insertion error occurred



**`theMessage`**
:   A custom message




    
#### Ancestors (in MRO)

* [builtins.Exception](#builtins.Exception)
* [builtins.BaseException](#builtins.BaseException)








    
# Module `albow.References` {#albow.References}

Class [`Ref`](#albow.References.Ref) is the basis of a system for dynamically linking [`albow.widgets.Control`](#albow.widgets.Control) classes with values to be
displayed and
edited. An instance of Ref is used as a starting point for constructing reference objects. There are a number of
different kinds of reference objects, depending on whether the underlying value is accessed through an

- attribute,
- item index or
- method call

All of these reference objects present a common interface, consisting of `get()` and
`set()` methods, that the [`albow.widgets.Control`](#albow.widgets.Control) uses to access the value whenever it needs to display or update it.

The simplest way of using Ref is illustrated by the following example.

**Example 1**

------

```python
testVehicle = TestVehicle()

velocityRef = AttrRef(base=testVehicle, name="velocity")
self.logger.info("Created a velocity reference: %s", velocityRef)

velocityControl = DummyControl(ref=velocityRef)
self.logger.info("Created velocity control %s", velocityControl)
#
# Change the data model
#
testVehicle.velocity = 100

self.assertTrue(velocityControl.get_value() == testVehicle.velocity, "Reference did not update control")
#
# Change the control
#
velocityControl.set_value(500)
self.assertTrue(velocityControl.get_value() == testVehicle.velocity, "Control did not update reference")

```


Here, the expression _AttrRef(base=testVehicle, _name="velocity")_ creates a reference source object from which
reference objects can be derived.

Accessing the velocity attribute of this object creates an attribute reference object that refers to
the velocity attribute of the vehicle. This attribute reference object is then attached to a
`DummyControl`. The result is that the `DummyControl` will always display the current value of the
vehicle's velocity attribute.

Additionally, if the user enters a new value into the field, the vehicle's velocity attribute is updated.

As well as attribute access, indexing and calling can also be performed on a reference source:

**Example 2**

------


_itemRef[TEST_ITEM_INDEX]_ produces an item reference object that accesses an item of a sequence or mapping.

```python
    vehicleList = self.getVehicleList()

    itemRef = ItemRef(base=vehicleList, index=TEST_ITEM_INDEX)
    self.logger.info("Created: %s", itemRef)

    testItem = itemRef[TEST_ITEM_INDEX]
    self.logger.info("Retrieved: %s", testItem)
    self.assertEqual(first=vehicleList[TEST_ITEM_INDEX],
                     second=testItem,
                     msg="Did not retrieve the correct item.")

```

**Example 3**

------

_ref_source(args)_ produces a call reference object that performs a call when its get() method is called. This kind
of reference object is read-only.  However, it can be used as a source of further reference objects that are
_read-write_.


```python
    # More code to follow
```





    
## Classes


    
### Class `AttrRef` {#albow.References.AttrRef}



> `class AttrRef(base, name)`


Creates a reference source object based on the given object. Reference objects can be derived from
 this reference source using the operations listed below.


#### Args

**`base`**
:    Derive from?




    
#### Ancestors (in MRO)

* [albow.References.Ref](#albow.References.Ref)






    
#### Methods


    
##### Method `get` {#albow.References.AttrRef.get}



    
> `def get(self)`




    
##### Method `set` {#albow.References.AttrRef.set}



    
> `def set(self, value)`




    
### Class `CallRef` {#albow.References.CallRef}



> `class CallRef(base, args, kwds)`


**`TODO`** :&ensp; `This` `is` `broken` `figure` `out` `how` `to` `fix` `it`
:   &nbsp;


 Creates a reference source object based on the given object. Reference objects can be derived from
 this reference source using the operations listed below.


#### Args

**`base`**
:    Derive from?




    
#### Ancestors (in MRO)

* [albow.References.Ref](#albow.References.Ref)






    
#### Methods


    
##### Method `get` {#albow.References.CallRef.get}



    
> `def get(self)`




    
### Class `ItemRef` {#albow.References.ItemRef}



> `class ItemRef(base, index)`


Creates a reference source object based on the given object. Reference objects can be derived from
 this reference source using the operations listed below.


#### Args

**`base`**
:    Derive from?




    
#### Ancestors (in MRO)

* [albow.References.Ref](#albow.References.Ref)






    
#### Methods


    
##### Method `get` {#albow.References.ItemRef.get}



    
> `def get(self)`




    
##### Method `set` {#albow.References.ItemRef.set}



    
> `def set(self, value)`




    
### Class `Ref` {#albow.References.Ref}



> `class Ref(base)`


Creates a reference source object based on the given object. Reference objects can be derived from
 this reference source using the operations listed below.


#### Args

**`base`**
:    Derive from?





    
#### Descendants

* [albow.References.AttrRef](#albow.References.AttrRef)
* [albow.References.ItemRef](#albow.References.ItemRef)
* [albow.References.CallRef](#albow.References.CallRef)





    
#### Methods


    
##### Method `get` {#albow.References.Ref.get}



    
> `def get(self)`




    
### Class `RefCaller` {#albow.References.RefCaller}



> `class RefCaller(base)`












    
# Module `albow.choices` {#albow.choices}

this package contains the 'choice" widgets


    
## Sub-modules

* [albow.choices.ImageMultiChoice](#albow.choices.ImageMultiChoice)
* [albow.choices.MultiChoice](#albow.choices.MultiChoice)
* [albow.choices.TextMultiChoice](#albow.choices.TextMultiChoice)






    
# Module `albow.choices.ImageMultiChoice` {#albow.choices.ImageMultiChoice}







    
## Classes


    
### Class `ImageMultiChoice` {#albow.choices.ImageMultiChoice.ImageMultiChoice}



> `class ImageMultiChoice(images, values, **kwds)`


ImageMultichoice is a Multichoice control that displays its values in the form of images.

Initialises the control with the given images and corresponding values.


#### Args

**`images`**
:     The images we want displayed



**`values`**
:   The values to return when the image is selected



**kwds:


    
#### Ancestors (in MRO)

* [albow.choices.MultiChoice.MultiChoice](#albow.choices.MultiChoice.MultiChoice)
* [albow.containers.PaletteView.PaletteView](#albow.containers.PaletteView.PaletteView)
* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)






    
#### Methods


    
##### Method `draw_item` {#albow.choices.ImageMultiChoice.ImageMultiChoice.draw_item}



    
> `def draw_item(self, surface, imageIndex, rect)`






    
# Module `albow.choices.MultiChoice` {#albow.choices.MultiChoice}







    
## Classes


    
### Class `MultiChoice` {#albow.choices.MultiChoice.MultiChoice}



> `class MultiChoice(cell_size, values, **kwds)`


The PaletteView class is an abstract base class for implementing tool palettes and similar things. A PaletteView
displays an array of items which can be selected by clicking, with the selected item being highlighted. There
is provision for scrolling, so that the palette can contain more items than are displayed at one time.

The PaletteView does not maintain the items themselves or keep track of which one is selected; these things
are responsibilities of the subclass.

Initializes the palette view with the specified cell_size, and a rect sized for displaying
nrows rows and ncols columns of items. If scrolling is true, controls will be
displayed for scrolling the view.


#### Args

**`cell_size`**
:    A tuple that specifies the cell size (width, height)


**`nrows`**
:        The # of rows


**`ncols`**
:        The # of columns


**`scrolling`**
:    True to display scroll bars, else false


**kwds:


    
#### Ancestors (in MRO)

* [albow.containers.PaletteView.PaletteView](#albow.containers.PaletteView.PaletteView)
* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)


    
#### Descendants

* [albow.choices.TextMultiChoice.TextMultiChoice](#albow.choices.TextMultiChoice.TextMultiChoice)
* [albow.choices.ImageMultiChoice.ImageMultiChoice](#albow.choices.ImageMultiChoice.ImageMultiChoice)


    
#### Class variables


    
##### Variable `align` {#albow.choices.MultiChoice.MultiChoice.align}




    
#### Instance variables


    
##### Variable `cell_margin` {#albow.choices.MultiChoice.MultiChoice.cell_margin}

The ThemeProperty class is a property descriptor used for defining theme properties.

###### Example

```python

    class Battlefield(Widget):

    phaser_color = ThemeProperty('phaser_color')

```

    
##### Variable `highlight_color` {#albow.choices.MultiChoice.MultiChoice.highlight_color}

The ThemeProperty class is a property descriptor used for defining theme properties.

###### Example

```python

    class Battlefield(Widget):

    phaser_color = ThemeProperty('phaser_color')

```



    
#### Methods


    
##### Method `change_value` {#albow.choices.MultiChoice.MultiChoice.change_value}



    
> `def change_value(self, d)`




    
##### Method `num_items` {#albow.choices.MultiChoice.MultiChoice.num_items}



    
> `def num_items(self)`






    
# Module `albow.choices.TextMultiChoice` {#albow.choices.TextMultiChoice}







    
## Classes


    
### Class `TextMultiChoice` {#albow.choices.TextMultiChoice.TextMultiChoice}



> `class TextMultiChoice(values, labels=None, **kwds)`


TextMultichoice is a Multichoice control that displays its values in the form of text.

**Note:** 
In addition to the highlight styles defined by PaletteView,
TextMultichoice also provides 'arrows', which highlights the selected value with a pair of
arrowheads above and below.

Initializes the control with the given values and corresponding labels. If no labels are specified,
they are derived by applying str() to the values


#### Args

**`values`**
:   The values



**`labels`**
:   The displayed associated labels



**kwds:


    
#### Ancestors (in MRO)

* [albow.choices.MultiChoice.MultiChoice](#albow.choices.MultiChoice.MultiChoice)
* [albow.containers.PaletteView.PaletteView](#albow.containers.PaletteView.PaletteView)
* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)






    
#### Methods


    
##### Method `draw_arrows` {#albow.choices.TextMultiChoice.TextMultiChoice.draw_arrows}



    
> `def draw_arrows(self, surf, i, rect)`


:param surf:
:param i:       TODO remove unused input parameter
:param rect:
:return:

    
##### Method `draw_item` {#albow.choices.TextMultiChoice.TextMultiChoice.draw_item}



    
> `def draw_item(self, surf, n, rect)`






    
# Module `albow.containers` {#albow.containers}

"
This package contains the Albow containers


    
## Sub-modules

* [albow.containers.GridView](#albow.containers.GridView)
* [albow.containers.ImageArray](#albow.containers.ImageArray)
* [albow.containers.PaletteView](#albow.containers.PaletteView)
* [albow.containers.TabPanel](#albow.containers.TabPanel)






    
# Module `albow.containers.GridView` {#albow.containers.GridView}







    
## Classes


    
### Class `GridView` {#albow.containers.GridView.GridView}



> `class GridView(cell_size, nrows, ncols, **kwds)`


The GridView class is an abstract base class for widgets that display information in a regular grid of
rows and columns. Subclasses implement methods that define the size of the grid, for drawing a cell of
the grid and for responding to mouse clicks in a cell.

Initializes the grid view with the specified cell_size, and a rect sized to show nrows rows and ncols
columns of cells.

Note that nrows and ncols are used only for calculating the initial size of the widget, and are not stored.


#### Args

**`cell_size`**
:    The cell_size as a tuple (width, height)



**`nrows`**
:    The # of rows



**`ncols`**
:    The number of columns



**`**kwds`**
:   Additional property values in keyword:value format




    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.containers.PaletteView.PaletteView](#albow.containers.PaletteView.PaletteView)
* [albow.demo.views.DemoGridView.DemoGridView](#albow.demo.views.DemoGridView.DemoGridView)





    
#### Methods


    
##### Method `cell_rect` {#albow.containers.GridView.GridView.cell_rect}



    
> `def cell_rect(self, theRow, theColumn)`


Returns a rectangle covering the cell for row 'theRow' and column 'theColumn'.


###### Args

**`theRow`**
:   The Row



**`theColumn`**
:   The column


**`Returns`** :&ensp;   `A` `pygame` `rectangle`
:   &nbsp;



    
##### Method `click_cell` {#albow.containers.GridView.GridView.click_cell}



    
> `def click_cell(self, theRow, theColumn, theEvent)`




    
##### Method `draw_cell` {#albow.containers.GridView.GridView.draw_cell}



    
> `def draw_cell(self, theSurface, theRow, theColumn, rect)`




    
##### Method `mouse_down` {#albow.containers.GridView.GridView.mouse_down}



    
> `def mouse_down(self, event)`




    
##### Method `num_cols` {#albow.containers.GridView.GridView.num_cols}



    
> `def num_cols(self)`


**`Returns`** :&ensp;`The` # of `columns`
:   &nbsp;



    
##### Method `num_rows` {#albow.containers.GridView.GridView.num_rows}



    
> `def num_rows(self)`


**`Returns`** :&ensp; `The` # of `rows`
:   &nbsp;





    
# Module `albow.containers.ImageArray` {#albow.containers.ImageArray}






    
## Functions


    
### Function `get_image_array` {#albow.containers.ImageArray.get_image_array}



    
> `def get_image_array(name, shape, **kwds)`


Creates and returns an ImageArray from an image resource with the given name. The ImageArray is cached, and
subsequent calls with the same name will return the cached object. Additional keyword arguments are
passed on to `[`albow.core.ResourceUtility`](#albow.core.ResourceUtility)`.get_image().


###### Args

**`name`**
:     The image name



**`shape`**
:    The shape



**kwds:
Returns:


    
## Classes


    
### Class `ImageArray` {#albow.containers.ImageArray.ImageArray}



> `class ImageArray(image, shape)`


An ImageArray is an indexed collection of images created by dividing up a master image into equal-sized subimages.

Image arrays can be one-dimensional or two-dimensional. A one-dimensional image array has its
subimages arranged horizontally in the master image and is indexed by an integer. A two-dimensional image array is
indexed by a ``tuple (row, col)``.

Constructs an image array from the given image, which should be a Surface.


#### Args

**`image`**
:    The surface that is the image



**`shape`**
:    The shape is either an  integer for a one-dimensional image array,


or a tuple (num_rows, num_cols) for a two-dimensional image array.




    
#### Class variables


    
##### Variable `ncols` {#albow.containers.ImageArray.ImageArray.ncols}



    
##### Variable `nrows` {#albow.containers.ImageArray.ImageArray.nrows}



    
##### Variable `size` {#albow.containers.ImageArray.ImageArray.size}






    
#### Methods


    
##### Method `get_rect` {#albow.containers.ImageArray.ImageArray.get_rect}



    
> `def get_rect(self)`


Creates and returns a bounding rectangle for one of the subimages, with top left corner (0, 0).

**`Returns`** :&ensp;   `The` `bounding` `rectangle`
:   &nbsp;





    
# Module `albow.containers.PaletteView` {#albow.containers.PaletteView}







    
## Classes


    
### Class `PaletteView` {#albow.containers.PaletteView.PaletteView}



> `class PaletteView(cell_size, nrows, ncols, scrolling=False, **kwds)`


The PaletteView class is an abstract base class for implementing tool palettes and similar things. A PaletteView
displays an array of items which can be selected by clicking, with the selected item being highlighted. There
is provision for scrolling, so that the palette can contain more items than are displayed at one time.

The PaletteView does not maintain the items themselves or keep track of which one is selected; these things
are responsibilities of the subclass.

Initializes the palette view with the specified cell_size, and a rect sized for displaying
nrows rows and ncols columns of items. If scrolling is true, controls will be
displayed for scrolling the view.


#### Args

**`cell_size`**
:    A tuple that specifies the cell size (width, height)


**`nrows`**
:        The # of rows


**`ncols`**
:        The # of columns


**`scrolling`**
:    True to display scroll bars, else false


**kwds:


    
#### Ancestors (in MRO)

* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.demo.views.DemoPaletteView.DemoPaletteView](#albow.demo.views.DemoPaletteView.DemoPaletteView)
* [albow.table.TableRowBase.TableRowBase](#albow.table.TableRowBase.TableRowBase)
* [albow.dialog.FileListView.FileListView](#albow.dialog.FileListView.FileListView)
* [albow.widgets.ListBox.ListBox](#albow.widgets.ListBox.ListBox)
* [albow.choices.MultiChoice.MultiChoice](#albow.choices.MultiChoice.MultiChoice)


    
#### Class variables


    
##### Variable `highlight_style` {#albow.containers.PaletteView.PaletteView.highlight_style}

Determines the way in which a selected cell is highlighted. Values are 'frame' to draw a frame around 
the cell, 'fill' to fill its background with the sel_color, and 'reverse' to swap the 
foreground and background colours.

    
##### Variable `scroll_button_color` {#albow.containers.PaletteView.PaletteView.scroll_button_color}

Color in which to draw the scrolling buttons.

    
##### Variable `scroll_button_size` {#albow.containers.PaletteView.PaletteView.scroll_button_size}

Size of the scrolling buttons. (This is a number, not a tuple -- the scroll buttons are square.)

    
##### Variable `sel_width` {#albow.containers.PaletteView.PaletteView.sel_width}

Width of the border drawn around the selected item when the highlight_style is 'frame'.




    
#### Methods


    
##### Method `can_scroll_down` {#albow.containers.PaletteView.PaletteView.can_scroll_down}



    
> `def can_scroll_down(self)`




    
##### Method `can_scroll_up` {#albow.containers.PaletteView.PaletteView.can_scroll_up}



    
> `def can_scroll_up(self)`




    
##### Method `cell_to_item_no` {#albow.containers.PaletteView.PaletteView.cell_to_item_no}



    
> `def cell_to_item_no(self, row, col)`




    
##### Method `click_cell` {#albow.containers.PaletteView.PaletteView.click_cell}



    
> `def click_cell(self, row, col, event)`




    
##### Method `click_item` {#albow.containers.PaletteView.PaletteView.click_item}



    
> `def click_item(self, theItemNumber, theEvent)`


Called when a mouse-down event occurs in item theItemNumber. Typically the subclass will record the fact that
the item is selected so that this can be reported later via item_is_selected().


###### Args

theItemNumber:
theEvent:
Returns:

    
##### Method `draw_cell` {#albow.containers.PaletteView.PaletteView.draw_cell}



    
> `def draw_cell(self, surface, row, col, rect)`




    
##### Method `draw_item_and_highlight` {#albow.containers.PaletteView.PaletteView.draw_item_and_highlight}



    
> `def draw_item_and_highlight(self, theSurface, theItemNumber, theRect, highlight)`


Draws the cell for item theItemNumber, together with highlighting if highlight is true. The default
implementation calls draw_prehighlight, draw_item and draw_posthighlight.


###### Args

**`theSurface`**
:       The surface to drawn on


**`theItemNumber`**
:    The item # of highlight


**`theRect`**
:          The pygame rect to use


**`highlight`**
:        If True highlight


Returns:

    
##### Method `draw_item_with` {#albow.containers.PaletteView.PaletteView.draw_item_with}



    
> `def draw_item_with(self, surface, i, rect, fg)`




    
##### Method `draw_posthighlight` {#albow.containers.PaletteView.PaletteView.draw_posthighlight}



    
> `def draw_posthighlight(self, theSurface, theItemNumber, theRect)`


Called for highlighted cells after draw_item, to draw highlighting that is to appear
on top of the cell's contents.


###### Args

theSurface:
theItemNumber:
theRect:

    
##### Method `draw_prehighlight` {#albow.containers.PaletteView.PaletteView.draw_prehighlight}



    
> `def draw_prehighlight(self, theSurface, theItemNumber, theRect)`


Called for highlighted cells before draw_item, to draw highlighting that is to appear
underneath the cell's contents.


###### Args

theSurface:
theItemNumber:
theRect:

    
##### Method `draw_prehighlight_with` {#albow.containers.PaletteView.PaletteView.draw_prehighlight_with}



    
> `def draw_prehighlight_with(self, theSurface, theItemNumber, theRect, color)`




    
##### Method `draw_scroll_down_button` {#albow.containers.PaletteView.PaletteView.draw_scroll_down_button}



    
> `def draw_scroll_down_button(self, surface)`




    
##### Method `draw_scroll_up_button` {#albow.containers.PaletteView.PaletteView.draw_scroll_up_button}



    
> `def draw_scroll_up_button(self, surface)`




    
##### Method `item_is_selected` {#albow.containers.PaletteView.PaletteView.item_is_selected}



    
> `def item_is_selected(self, theItemNumber)`


Should return a boolean indicating whether item number item_no is currently to be considered selected.


###### Args

theItemNumber:
Returns True if it is, False

    
##### Method `items_per_page` {#albow.containers.PaletteView.PaletteView.items_per_page}



    
> `def items_per_page(self)`




    
##### Method `mouse_down` {#albow.containers.PaletteView.PaletteView.mouse_down}



    
> `def mouse_down(self, event)`




    
##### Method `scroll_down` {#albow.containers.PaletteView.PaletteView.scroll_down}



    
> `def scroll_down(self)`




    
##### Method `scroll_down_rect` {#albow.containers.PaletteView.PaletteView.scroll_down_rect}



    
> `def scroll_down_rect(self)`




    
##### Method `scroll_to_item` {#albow.containers.PaletteView.PaletteView.scroll_to_item}



    
> `def scroll_to_item(self, n)`




    
##### Method `scroll_up` {#albow.containers.PaletteView.PaletteView.scroll_up}



    
> `def scroll_up(self)`




    
##### Method `scroll_up_rect` {#albow.containers.PaletteView.PaletteView.scroll_up_rect}



    
> `def scroll_up_rect(self)`






    
# Module `albow.containers.TabPanel` {#albow.containers.TabPanel}







    
## Classes


    
### Class `TabPanel` {#albow.containers.TabPanel.TabPanel}



> `class TabPanel(pages=None, **kwds)`


A [`TabPanel`](#albow.containers.TabPanel.TabPanel) is a widget that manages a collection of pages and displays one of them at a time. Switching
between pages is accomplished by means of a row of 'tabs' at the top of the TabPanel, one for each page.
Clicking on a tab brings its corresponding page to the front.


#### Args

**`pages`**
:    The pages, if provided should be a sequence of (title, widget) pairs, which will
        be added by the add_page() method.



**kwds:


    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `default_tab_bg_color` {#albow.containers.TabPanel.TabPanel.default_tab_bg_color}

Color with which to fill the background of any tab whose page does not specify a tab color.

    
##### Variable `tab_area_bg_color` {#albow.containers.TabPanel.TabPanel.tab_area_bg_color}

Color with which to fill any background areas of the tab region not covered by a tab.

    
##### Variable `tab_border_width` {#albow.containers.TabPanel.TabPanel.tab_border_width}

Width of the border, if any, to draw around each tab.

    
##### Variable `tab_dimming` {#albow.containers.TabPanel.TabPanel.tab_dimming}

Factor by which to dim the background colour of tabs other than the currently selected tab. The range is 
0.0 to 1.0.

    
##### Variable `tab_fg_color` {#albow.containers.TabPanel.TabPanel.tab_fg_color}

Color in which to display the page titles.

    
##### Variable `tab_font` {#albow.containers.TabPanel.TabPanel.tab_font}

Font in which to display the page titles in the tabs.

    
##### Variable `tab_height` {#albow.containers.TabPanel.TabPanel.tab_height}

Height of the tabs.

    
##### Variable `tab_margin` {#albow.containers.TabPanel.TabPanel.tab_margin}

Width of space to leave before the first tab and after the last tab.

    
##### Variable `tab_spacing` {#albow.containers.TabPanel.TabPanel.tab_spacing}

Width of space to leave between adjacent tabs.




    
#### Methods


    
##### Method `add_page` {#albow.containers.TabPanel.TabPanel.add_page}



    
> `def add_page(self, theTitle, thePage)`


Adds the given widget as a new page, with the specified title to be displayed in its tab.

**Note:** 
The widget should **NOT** also be added using add(); the TabPanel will do that itself when appropriate.


###### Args

**`theTitle`**
:     The page title



**`thePage`**
:      The widget that is the page



    
##### Method `content_rect` {#albow.containers.TabPanel.TabPanel.content_rect}



    
> `def content_rect(self)`


Returns:  A `Rect` representing the content area in the local coordinate system of the [`TabPanel`](#albow.containers.TabPanel.TabPanel).

    
##### Method `content_size` {#albow.containers.TabPanel.TabPanel.content_size}



    
> `def content_size(self)`


The area that a page will take up when it is displayed.

**`Returns`** :&ensp; `A` `tuple` `(`width`, `height`)` of `the` `size` of `the` `content` `area`
:   &nbsp;



    
##### Method `draw_tab_area_bg` {#albow.containers.TabPanel.TabPanel.draw_tab_area_bg}



    
> `def draw_tab_area_bg(self, surf)`




    
##### Method `draw_tab_bg` {#albow.containers.TabPanel.TabPanel.draw_tab_bg}



    
> `def draw_tab_bg(self, surf, page, selected, rect)`




    
##### Method `draw_tabs` {#albow.containers.TabPanel.TabPanel.draw_tabs}



    
> `def draw_tabs(self, surf)`




    
##### Method `iter_tabs` {#albow.containers.TabPanel.TabPanel.iter_tabs}



    
> `def iter_tabs(self)`




    
##### Method `mouse_down` {#albow.containers.TabPanel.TabPanel.mouse_down}



    
> `def mouse_down(self, e)`




    
##### Method `page_height` {#albow.containers.TabPanel.TabPanel.page_height}



    
> `def page_height(self)`


Returns:  The height of a page (equal to the height of the content_rect()).

    
##### Method `remove_page` {#albow.containers.TabPanel.TabPanel.remove_page}



    
> `def remove_page(self, thePage)`


Removes the specified page, if present.


###### Args

**`thePage`**
:    The page to remove



    
##### Method `show_page` {#albow.containers.TabPanel.TabPanel.show_page}



    
> `def show_page(self, page)`




    
##### Method `tab_bg_color_for_page` {#albow.containers.TabPanel.TabPanel.tab_bg_color_for_page}



    
> `def tab_bg_color_for_page(self, page)`




    
##### Method `tab_number_containing_x` {#albow.containers.TabPanel.TabPanel.tab_number_containing_x}



    
> `def tab_number_containing_x(self, x)`






    
# Module `albow.core` {#albow.core}

This package contains the core Albow classes


    
## Sub-modules

* [albow.core.ApplicationException](#albow.core.ApplicationException)
* [albow.core.CancelException](#albow.core.CancelException)
* [albow.core.CoreUtilities](#albow.core.CoreUtilities)
* [albow.core.DummySound](#albow.core.DummySound)
* [albow.core.ResourceUtility](#albow.core.ResourceUtility)
* [albow.core.RootWidget](#albow.core.RootWidget)
* [albow.core.ScheduledCall](#albow.core.ScheduledCall)
* [albow.core.Scheduler](#albow.core.Scheduler)
* [albow.core.Screen](#albow.core.Screen)
* [albow.core.Shell](#albow.core.Shell)
* [albow.core.Widget](#albow.core.Widget)






    
# Module `albow.core.ApplicationException` {#albow.core.ApplicationException}







    
## Classes


    
### Class `ApplicationException` {#albow.core.ApplicationException.ApplicationException}



> `class ApplicationException(*args, **kwargs)`


Common base class for all non-exit exceptions.


    
#### Ancestors (in MRO)

* [builtins.Exception](#builtins.Exception)
* [builtins.BaseException](#builtins.BaseException)


    
#### Descendants

* [albow.core.CancelException.CancelException](#albow.core.CancelException.CancelException)







    
# Module `albow.core.CancelException` {#albow.core.CancelException}







    
## Classes


    
### Class `CancelException` {#albow.core.CancelException.CancelException}



> `class CancelException(*args, **kwargs)`


Raising CancelException causes control to be returned silently to the event loop. It can be used to cancel
an operation, for example in response to cancelling a modal dialog.


    
#### Ancestors (in MRO)

* [albow.core.ApplicationException.ApplicationException](#albow.core.ApplicationException.ApplicationException)
* [builtins.Exception](#builtins.Exception)
* [builtins.BaseException](#builtins.BaseException)








    
# Module `albow.core.CoreUtilities` {#albow.core.CoreUtilities}

**Warning:** 
This is warning text

**Attention:** 
This is attention text

**Caution:** 
This is caution text

**Danger:** 
This is danger text

**Error:** 
This is error text

**Hint:** 
This is hint text

**Important:** 
This is important text

**Note:** 
This is note text

**Tip:** 
This is tip text






    
## Classes


    
### Class `CoreUtilities` {#albow.core.CoreUtilities.CoreUtilities}



> `class CoreUtilities(*args, **kwargs)`


A static class for some leftover module functions






    
#### Static methods


    
##### `Method add_modifiers` {#albow.core.CoreUtilities.CoreUtilities.add_modifiers}



    
> `def add_modifiers(event)`




    
##### `Method init_timebase` {#albow.core.CoreUtilities.CoreUtilities.init_timebase}



    
> `def init_timebase()`




    
##### `Method set_modifier` {#albow.core.CoreUtilities.CoreUtilities.set_modifier}



    
> `def set_modifier(key, value)`







    
# Module `albow.core.DummySound` {#albow.core.DummySound}







    
## Classes


    
### Class `DummySound` {#albow.core.DummySound.DummySound}



> `class DummySound(*args, **kwargs)`


A dummy sound class for what?







    
#### Methods


    
##### Method `fadeout` {#albow.core.DummySound.DummySound.fadeout}



    
> `def fadeout(self, x)`




    
##### Method `get_length` {#albow.core.DummySound.DummySound.get_length}



    
> `def get_length(self)`




    
##### Method `get_num_channels` {#albow.core.DummySound.DummySound.get_num_channels}



    
> `def get_num_channels(self)`




    
##### Method `get_volume` {#albow.core.DummySound.DummySound.get_volume}



    
> `def get_volume(self)`




    
##### Method `play` {#albow.core.DummySound.DummySound.play}



    
> `def play(self, *args)`




    
##### Method `set_volume` {#albow.core.DummySound.DummySound.set_volume}



    
> `def set_volume(self, x)`




    
##### Method `stop` {#albow.core.DummySound.DummySound.stop}



    
> `def stop(self)`






    
# Module `albow.core.ResourceUtility` {#albow.core.ResourceUtility}

The resource module exports some utility functions for finding, loading and caching various types of
resources.  By default, resource files are looked for in a directory named _Resources_ alongside the
.py file of the program's main module.

**TODO:** 
But that can be changed by assigning to the `resource_dir` module variable.

Resource names are specified in a platform-independent manner using a series of pathname components. Specific
resource types are looked for by default in subdirectories of the resources directory as follows:


| Types   |      |            Location |
| ------- | ---- | ------------------: |
| Fonts   |      |   *resources*/fonts |
| Sounds  |      |  *resources*/sounds |
| Text    |      |    *resources*/text |
| Cursors |      | *resources*/cursors |
| Music   |      |   *resources*/music |


The subdirectory can in some cases be overridden using the `prefix` parameter to the relevant resource-loading
function.  Each type of resource has a cache. The first time a resource with a given name is requested, it is
loaded and placed in the cache.  Subsequent requests for the same name will return the cached object.



    
## Variables


    
### Variable `optimize_images` {#albow.core.ResourceUtility.optimize_images}

If `True`, images loaded with `get_image()` will have `convert_alpha()` called on them by default. Defaults to `True`.



    
## Classes


    
### Class `ResourceUtility` {#albow.core.ResourceUtility.ResourceUtility}



> `class ResourceUtility(*args, **kwargs)`


Static class housing shortcut methods to quickly access system resources like

- sounds
- cursors
- fonts
- images
- resource directories

**Note:** 
Make unit tests for sound and cursor APIs since they are not currently demo'ed







    
#### Static methods


    
##### `Method find_resource_dir` {#albow.core.ResourceUtility.ResourceUtility.find_resource_dir}



    
> `def find_resource_dir()`




    
##### `Method get_cursor` {#albow.core.ResourceUtility.ResourceUtility.get_cursor}



    
> `def get_cursor(*names, **kwds)`


Get a cursor out of the cache,  Else load it and cache it

:param names:
:param kwds:
:return:

    
##### `Method get_font` {#albow.core.ResourceUtility.ResourceUtility.get_font}



    
> `def get_font(size, *names, **kwds)`


Loads the specified font or returns it from the cache.


###### Args

**`size`**
:     This size font to load



*names:

**kwds:
**`Returns`** :&ensp;   `A` `pygame` `font`
:   &nbsp;



    
##### `Method get_image` {#albow.core.ResourceUtility.ResourceUtility.get_image}



    
> `def get_image(*names, **kwds)`


Loads the specified image from the images directory or returns it from the cache.

**Warning:** 
For some of the options to work correctly, you must have initialized the PyGame screen before calling get_image().


###### Args

*names:

**kwds:
Returns:

    
##### `Method get_sound` {#albow.core.ResourceUtility.ResourceUtility.get_sound}



    
> `def get_sound(*names, **kwds)`


Loads the specified sound or returns it from the cache.

If the sound is unable to be loaded for any reason, a warning message is printed and a dummy sound object
with no-op methods is returned. This allows an application to continue without sound in an environment
where sound support is not available.


###### Args

**`*names`**
:    Sound file name



**kwds:
Returns:

    
##### `Method get_text` {#albow.core.ResourceUtility.ResourceUtility.get_text}



    
> `def get_text(*names, **kwds)`


Loads the contents of a text file as a string or returns it from the cache. The file is opened in
universal newlines mode.


###### Args

*names:
**kwds:
Returns:

    
##### `Method load_cursor` {#albow.core.ResourceUtility.ResourceUtility.load_cursor}



    
> `def load_cursor(path)`


Loads a cursor from an image file or returns it from the cache. The cursor is returned as a tuple of
arguments suitable for passing to the PyGame function `set_cursor()`.

**Important:** 
The image must be no larger than 16x16 pixels and should consist only of the colours black (0, 0, 0),
white (255, 255, 255), blue (0, 0, 255) and cyan (0, 255, 255).  Blue and cyan are used to indicate the
position of the hotspot, with blue if the hotspot is over a black or transparent pixel, and cyan if it is
over a white pixel.  The hotspot defaults to the top left corner.  If the image has an alpha channel, it
should consist of fully opaque or fully transparent pixels.


###### Args

**`path`**
:    A fully qualified path the the image file


Returns:

    
##### `Method load_sound` {#albow.core.ResourceUtility.ResourceUtility.load_sound}



    
> `def load_sound(path)`


Loads a sound from the file specified by path, or returns it from the cache. Like `get_sound()`,
returns a dummy sound object if the sound cannot be loaded.


###### Args

**`path`**
:    Fully qualified path


**`Returns`** :&ensp;`A` `pygame` `sound` `object`
:   &nbsp;



    
##### `Method missing_sound` {#albow.core.ResourceUtility.ResourceUtility.missing_sound}



    
> `def missing_sound(e, name)`


Log an error message on a missing sound

:param e: The exception
:param name: This name of the missing sound
:return:

    
##### `Method no_sound` {#albow.core.ResourceUtility.ResourceUtility.no_sound}



    
> `def no_sound(e)`


Clear the sound cache as a side-effect

:param e: Exception to log
:return:

    
##### `Method resource_exists` {#albow.core.ResourceUtility.ResourceUtility.resource_exists}



    
> `def resource_exists(*names, **kwds)`


Returns true if a resource exists with the given pathname components.


###### Args

*names:

**kwds:
**`Returns`** :&ensp; ``True`` `if` `it` `does`, `else` ``False``
:   &nbsp;



    
##### `Method resource_path` {#albow.core.ResourceUtility.ResourceUtility.resource_path}



    
> `def resource_path(*names, **kwds)`


Constructs a resource pathname from the given pathname components.


###### Args

*names:

**kwds:
**`Returns`** :&ensp;   `The` `resource` `path`
:   &nbsp;






    
# Module `albow.core.RootWidget` {#albow.core.RootWidget}






    
## Functions


    
### Function `get_focus` {#albow.core.RootWidget.get_focus}



    
> `def get_focus()`




    
### Function `get_root` {#albow.core.RootWidget.get_root}



    
> `def get_root()`


Returns:  The root widget.

    
### Function `get_top_widget` {#albow.core.RootWidget.get_top_widget}



    
> `def get_top_widget()`





    
## Classes


    
### Class `RootWidget` {#albow.core.RootWidget.RootWidget}



> `class RootWidget(surface, **kwds)`


For the GUI to function, there must be exactly one instance of RootWidget. It implements the main event loop
and serves as the ultimate container for all other visible widgets.

The root widget can be found using the get_root() function of the RootWidget module.

Initializes the root widget with the given surface, which will normally be the PyGame screen,
but could be a subsurface of it.


#### Args

**`surface`**
:    A pygame surface



**kwds:


    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.core.Shell.Shell](#albow.core.Shell.Shell)


    
#### Class variables


    
##### Variable `do_draw` {#albow.core.RootWidget.RootWidget.do_draw}



    
##### Variable `frame_time` {#albow.core.RootWidget.RootWidget.frame_time}



    
##### Variable `redraw_every_frame` {#albow.core.RootWidget.RootWidget.redraw_every_frame}

If true, all widgets will be redrawn on every animation frame (i.e. after every call to begin_frame()). If false, 
redrawing only occurs after user input events, such as mouse clicks and keystrokes, or if a widget calls 
its invalidate() method. The default is false.




    
#### Methods


    
##### Method `begin_frame` {#albow.core.RootWidget.RootWidget.begin_frame}



    
> `def begin_frame(self)`


Deprecated, use timer_event() instead.

    
##### Method `confirm_quit` {#albow.core.RootWidget.RootWidget.confirm_quit}



    
> `def confirm_quit(self)`


Called to give an opportunity to ask the user to confirm quitting the main event loop. If it returns
true, sys.exit(0) is performed, otherwise nothing is done. The default implementation unconditionally
returns true.

**`Returns`** :&ensp;`True` `to` `confirm` `else` `False`
:   &nbsp;



    
##### Method `defer_drawing` {#albow.core.RootWidget.RootWidget.defer_drawing}



    
> `def defer_drawing(self)`


f this method returns true, pending display updates are only performed when a timer event occurs and the
timer_event() method of the root widget returns true. Otherwise, the display is updated after every input
event except for mouse-move events. The default implementation returns True.

**`Returns`** :&ensp;`True` `to` `defer` `else` `False`
:   &nbsp;



    
##### Method `get_mouse_for` {#albow.core.RootWidget.RootWidget.get_mouse_for}



    
> `def get_mouse_for(self, widget)`




    
##### Method `music_end` {#albow.core.RootWidget.RootWidget.music_end}



    
> `def music_end(self)`




    
##### Method `quit` {#albow.core.RootWidget.RootWidget.quit}



    
> `def quit(self)`


This method is called when a QUIT event is received. The default implementation first calls
confirm_quit(), and if it returns true, calls sys.exit(0).

    
##### Method `report_error` {#albow.core.RootWidget.RootWidget.report_error}



    
> `def report_error(self, e)`




    
##### Method `run` {#albow.core.RootWidget.RootWidget.run}



    
> `def run(self)`


Runs the main event loop. Control is retained until a QUIT event is received, whereupon the quit() method i
s called.

    
##### Method `run_modal` {#albow.core.RootWidget.RootWidget.run_modal}



    
> `def run_modal(self, modal_widget)`


Runs a modal event loop. The widget is run as a modal dialog until its dismiss() method is called.

###### Args

**`modal_widget`**
:    The modal widget



    
##### Method `send_key` {#albow.core.RootWidget.RootWidget.send_key}



    
> `def send_key(self, widget, name, event)`




    
##### Method `set_timer` {#albow.core.RootWidget.RootWidget.set_timer}



    
> `def set_timer(self, ms)`


Arranges for timer events to be generated every interval milliseconds. See timer_event().


###### Args

**`ms`**
:    The timer interval in milli-seconds



    
##### Method `timer_event` {#albow.core.RootWidget.RootWidget.timer_event}



    
> `def timer_event(self, event)`


Called when a timer event occurs. See set_timer(). If it returns true, a display update is performed. T
he default implementation returns true.


###### Note

If multiple timer events occur during a single pass through the event loop, only the most recent
one is passed to timer_event() and the others are discarded. Also, if other types of event occur during
the same pass through the event loop, all the other events are processed before calling timer_event(), even
if the timer event was not the last to occur chronologically.

###### Args

event:
**`Returns`** :&ensp; `True`
:   &nbsp;





    
# Module `albow.core.ScheduledCall` {#albow.core.ScheduledCall}







    
## Classes


    
### Class `ScheduledCall` {#albow.core.ScheduledCall.ScheduledCall}



> `class ScheduledCall(timeToExecute, func, interval)`


Fixed the

> TypeError: '<' not supported between instances of 'ScheduledCall' and 'ScheduledCall'

in `Scheduler.schedule_call`,  by implementing the method '\_\_lt\_\_()'

Use [`Scheduler.timestamp()`](#albow.core.Scheduler.Scheduler.timestamp) as the `timeToExecute` value


#### Args

**`timeToExecute`**
:    When we want this function executed



**`func`**
:   The function to execute



**`interval`**
:    How long to delay after -timeToExecute_ has elapsed











    
# Module `albow.core.Scheduler` {#albow.core.Scheduler}







    
## Classes


    
### Class `Scheduler` {#albow.core.Scheduler.Scheduler}



> `class Scheduler(*args, **kwargs)`







    
#### Class variables


    
##### Variable `ourLogger` {#albow.core.Scheduler.Scheduler.ourLogger}



    
##### Variable `ourScheduledCalls` {#albow.core.Scheduler.Scheduler.ourScheduledCalls}

A static class to avoid using module functions



    
#### Static methods


    
##### `Method cancel_call` {#albow.core.Scheduler.Scheduler.cancel_call}



    
> `def cancel_call(token)`


Cancel a previously scheduled call, given a token returned by
[`Scheduler.schedule_call()`](#albow.core.Scheduler.Scheduler.schedule_call) or [`Scheduler.schedule_event()`](#albow.core.Scheduler.Scheduler.schedule_event).


###### Args

**`token`**
:    The token that represents the call to cancel



    
##### `Method make_due_calls` {#albow.core.Scheduler.Scheduler.make_due_calls}



    
> `def make_due_calls(time_now, until_time)`


Call all functions scheduled at or before time_now.


###### Args

**`time_now`**
:    When to make the call



**`until_time`**
:    Until time ?


Returns:    The time remaining until the next scheduled call or `until_time`, whichever is sooner.

    
##### `Method make_scheduled_calls` {#albow.core.Scheduler.Scheduler.make_scheduled_calls}



    
> `def make_scheduled_calls()`


Legacy - Still used by `RootWidget.run_mode`;  A simpler way to call what is due

    
##### `Method schedule` {#albow.core.Scheduler.Scheduler.schedule}



    
> `def schedule(delay, func)`


**Warning:** 
Deprecated, use `schedule_call` or `schedule_event` instead.


    
##### `Method schedule_call` {#albow.core.Scheduler.Scheduler.schedule_call}



    
> `def schedule_call(delay, func, repeat=False)`


Arrange for the given function to be called after the specified
delay in milliseconds. Scheduled functions are called synchronously from
the event loop, and only when the frame timer is running. If repeat is
true, call will be made repeatedly at the specified interval, otherwise
it will only be made once.


###### Args

**`delay`**
:    The scheduled delay in milliseconds



**`func`**
:    The function to call



**`repeat`**
:   Set to _True_ to repeat, else _False_


Returns:   Returns a token that can be passed to [`Scheduler.cancel_call()`](#albow.core.Scheduler.Scheduler.cancel_call).

    
##### `Method schedule_event` {#albow.core.Scheduler.Scheduler.schedule_event}



    
> `def schedule_event(delay, func, repeat=False)`


Like [`Scheduler.schedule_call()`](#albow.core.Scheduler.Scheduler.schedule_call) except that the function is passed an event containing the current timestamp and
the state of the modifier keys.


###### Args

**`delay`**
:    The scheduled delay in milliseconds



**`func`**
:    The function to call



**`repeat`**
:   Set to _True_ to repeat, else _False_



    
##### `Method timestamp` {#albow.core.Scheduler.Scheduler.timestamp}



    
> `def timestamp()`







    
# Module `albow.core.Screen` {#albow.core.Screen}







    
## Classes


    
### Class `Screen` {#albow.core.Screen.Screen}



> `class Screen(shell, **kwds)`


Screen is an abstract base class for widgets to be uses as screens by a Shell.

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.demo.screens.LaunchDemosScreen.LaunchDemosScreen](#albow.demo.screens.LaunchDemosScreen.LaunchDemosScreen)
* [albow.text.TextScreen.TextScreen](#albow.text.TextScreen.TextScreen)





    
#### Methods


    
##### Method `begin_frame` {#albow.core.Screen.Screen.begin_frame}



    
> `def begin_frame(self)`


Deprecated, use timer_event() instead.

    
##### Method `enter_screen` {#albow.core.Screen.Screen.enter_screen}



    
> `def enter_screen(self)`


Called from the Shell after switching to this screen from another screen.

    
##### Method `leave_screen` {#albow.core.Screen.Screen.leave_screen}



    
> `def leave_screen(self)`


Called from the Shell before switching away from this screen to another screen.

    
##### Method `timer_event` {#albow.core.Screen.Screen.timer_event}



    
> `def timer_event(self, event)`


Called from the timer_event() method of the Shell when this screen is the current screen. The default
implementation returns true so that a display update is performed.


###### Args

event:



    
# Module `albow.core.Shell` {#albow.core.Shell}







    
## Classes


    
### Class `Shell` {#albow.core.Shell.Shell}



> `class Shell(surface, **kwds)`


The Shell class is an abstract class to use as a base for the outer shell of a game. It provides facilities
for switching between a number of screens, such as menus, pages of instructions or the game itself. Screens
are normally subclasses of the Screen widget.

Initializes the Shell with the given surface as its root surface (normally this will be the PyGame
screen surface).


#### Args

**`surface`**
:    A pygame surface


**kwds:


    
#### Ancestors (in MRO)

* [albow.core.RootWidget.RootWidget](#albow.core.RootWidget.RootWidget)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.demo.DemoShell.DemoShell](#albow.demo.DemoShell.DemoShell)





    
#### Methods


    
##### Method `relative_mode` {#albow.core.Shell.Shell.relative_mode}



    
> `def relative_mode(self)`


A Shell runs in relative input mode if the current screen does.

    
##### Method `show_screen` {#albow.core.Shell.Shell.show_screen}



    
> `def show_screen(self, new_screen)`


Hides the previous screen, if any, and shows the given widget as the new screen. The widget is displayed
centered within the shell.

The leave_screen() method of the previous screen is called before hiding it, and the enter_screen() method
of the new screen is called after showing it.

TODO fix screen imports shell & shell imports screen


###### Args

**`new_screen`**
:    The new screen to display


Returns:

    
##### Method `timer_event` {#albow.core.Shell.Shell.timer_event}



    
> `def timer_event(self, event)`


Calls the timer_event() method of the current screen, if any, and returns its result.

###### Args

**`event`**
:   An event


**`Returns`** :&ensp; `The` `result`
:   &nbsp;





    
# Module `albow.core.Widget` {#albow.core.Widget}






    
## Functions


    
### Function `rect_property` {#albow.core.Widget.rect_property}



    
> `def rect_property(name)`





    
## Classes


    
### Class `Widget` {#albow.core.Widget.Widget}



> `class Widget(rect=None, **kwds)`


The Widget class is the base class for all widgets. A widget occupies a rectangular area of the PyGame screen
to which all drawing in it is clipped, and it may receive mouse and keyboard events. A widget may also
contain subwidgets.

**Note:** 
Due to a limitation of PyGame subsurfaces, a widget's rectangle must be entirely contained within that of
its parent widget. An exception will occur if this is violated.

- Reading the following attributes retrieves the corresponding values from the widget's rect.
- Assigning to them changes the size and position of the widget.
- Additionally, if the size of the widget is changed via these
  attributes, the size and position of its subwidgets is updated according to each subwidget's anchor attribute.

    <pre>
    left, right, top, bottom, width, height, size,
    topleft, topright, bottomleft, bottomright,
    midleft, midright, midtop, midbottom,
    center, centerx, centery
    </pre>

This does not happen if the rect is modified directly.

Creates a new widget, initially without any parent. If a rect is given, it specifies the new widget's initial s
ize and position relative to its parent.


#### Args

**`rect`**
:     A PyGame rectangle defining the portion of the parent widget's coordinate system occupied by the             widget. Modifying this rectangle changes the widget's size and position.



**`**kwds`**
:   Additional attributes specified as key-value pairs





    
#### Descendants

* [albow.core.RootWidget.RootWidget](#albow.core.RootWidget.RootWidget)
* [albow.layout.RowOrColumn.RowOrColumn](#albow.layout.RowOrColumn.RowOrColumn)
* [albow.widgets.Label.Label](#albow.widgets.Label.Label)
* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.input.TextEditor.TextEditor](#albow.input.TextEditor.TextEditor)
* [albow.layout.Grid.Grid](#albow.layout.Grid.Grid)
* [albow.widgets.Image.Image](#albow.widgets.Image.Image)
* [albow.containers.TabPanel.TabPanel](#albow.containers.TabPanel.TabPanel)
* [albow.dialog.Dialog.Dialog](#albow.dialog.Dialog.Dialog)
* [albow.dialog.DirectoryPathView.DirectoryPathView](#albow.dialog.DirectoryPathView.DirectoryPathView)
* [albow.widgets.CheckWidget.CheckWidget](#albow.widgets.CheckWidget.CheckWidget)
* [albow.media.MusicVolumeControl.MusicVolumeControl](#albow.media.MusicVolumeControl.MusicVolumeControl)
* [albow.layout.Frame.Frame](#albow.layout.Frame.Frame)
* [albow.menu.MenuBar.MenuBar](#albow.menu.MenuBar.MenuBar)
* [albow.widgets.ValueDisplay.ValueDisplay](#albow.widgets.ValueDisplay.ValueDisplay)
* [albow.openGL.GLViewport.GLViewport](#albow.openGL.GLViewport.GLViewport)


    
#### Class variables


    
##### Variable `anchor` {#albow.core.Widget.Widget.anchor}

A string specifying how this widget is to change in size and position when its parent widget changes size. The 
letters 'l', 'r', 't' and 'b' are used to anchor the widget to the left, right, top or bottom sides of its 
parent. Anchoring it to both left and right, or both top and bottom, causes the widget to stretch or shrink when 
its parent changes in width or height.

    
##### Variable `bg_color` {#albow.core.Widget.Widget.bg_color}

Background colour of the widget. If specified, the widget's rect is filled with this colour before drawing its 
contents. If no background colour is specified or it is set to None, the widget has no background and is drawn 
transparently over its parent. For most widgets, it defaults to None.

    
##### Variable `bg_image` {#albow.core.Widget.Widget.bg_image}

An image to be displayed in the background. If specified, this overrides any bg_color.

    
##### Variable `border_color` {#albow.core.Widget.Widget.border_color}

Color in which to draw the border specified by border_width.

    
##### Variable `border_width` {#albow.core.Widget.Widget.border_width}

Width of a border to be drawn inside the outer edge of the widget. If this is unspecified or set to zero, 
no border is drawn.

    
##### Variable `cancel_response` {#albow.core.Widget.Widget.cancel_response}



    
##### Variable `debug_resize` {#albow.core.Widget.Widget.debug_resize}



    
##### Variable `enter_response` {#albow.core.Widget.Widget.enter_response}



    
##### Variable `fg_color` {#albow.core.Widget.Widget.fg_color}

Foreground colour for the contents of the widget. How this property is used depends on the widget. Some widgets 
have additional colour properties for specific parts of the widget.

    
##### Variable `focus_switch` {#albow.core.Widget.Widget.focus_switch}

subwidget to receive key events

    
##### Variable `font` {#albow.core.Widget.Widget.font}

Font to use for drawing text in the widget. How this property is used depends on the widget. Some widgets have 
additional font properties for specific parts of the widget.

    
##### Variable `is_gl_container` {#albow.core.Widget.Widget.is_gl_container}

Controls the drawing behaviour of the widget when used in an OpenGL window. When true, 

- no 2D drawing is performed for the widget itself
- its background colour and border properties are ignored 
- its draw() and draw_over() methods are never called. 
    
If it has 3D subwidgets, 3D drawing is performed for them.

When false, the widget and its subwidgets are rendered to a temporary surface which is then drawn to the window 
using glDrawPixels() with blending. No 3D drawing is performed for any of its subwidgets.

In either case, input events are handled in the usual way.

This property has no effect on widgets in a non-OpenGL window.

    
##### Variable `margin` {#albow.core.Widget.Widget.margin}

The amount of space to leave between the edge of the widget and its contents. Note that this distance includes the 
border_width, e.g. if border_width == 1 and margin == 3, then there is 2 pixels of space between the inside of 
the border and the contents.

Most of the predefined Albow widgets honour the margin property, but this is not automatic for your own widget 
subclasses. You may find the get_margin_rect() method helpful in implementing support for the margin property 
in your widget classes.

    
##### Variable `menu_bar` {#albow.core.Widget.Widget.menu_bar}

A MenuBar to be attached to and managed by this widget. Assigning to the menu_bar property automatically adds the 
menu bar as a child widget. Also, if the width of the menu bar has not already been set, it is set to be the same 
width as this widget and to stretch horizontally with it.

When a key down event with the platform's standard menu command modifier (Command on Mac, Control on other 
platforms) is dispatched through this widget, the menu bar is first given a chance to handle the event. If the 
menu bar does not handle it, dispatching continues as normal.

    
##### Variable `parent` {#albow.core.Widget.Widget.parent}

Read-only. The widget having this widget as a subwidget, or None if the widget is not contained in another 
widget. A widget must ultimately be contained in the root widget in order to be drawn and to receive events.

    
##### Variable `rect` {#albow.core.Widget.Widget.rect}

bounds in parent's coordinates

    
##### Variable `redraw_every_event` {#albow.core.Widget.Widget.redraw_every_event}



    
##### Variable `resizing_axes` {#albow.core.Widget.Widget.resizing_axes}



    
##### Variable `resizing_values` {#albow.core.Widget.Widget.resizing_values}



    
##### Variable `scale_bg` {#albow.core.Widget.Widget.scale_bg}

If true, and the background image is smaller than the widget in either direction, the background image is scaled 
to fill the widget, otherwise it is centered. Note: Due to a limitation of the pygame rotozoom function, scaling 
is currently uniform in both directions, with the scale factor being that required to ensure that the whole 
widget is covered.

    
##### Variable `subwidgets` {#albow.core.Widget.Widget.subwidgets}



    
##### Variable `tab_stop` {#albow.core.Widget.Widget.tab_stop}

True if this widget should receive the keyboard focus when the user presses the Tab key. Defaults to false.

    
##### Variable `visible` {#albow.core.Widget.Widget.visible}

When true, the widget is visible and active. When false, the widget is invisible and will not receive events. 
Defaults to true. The behaviour of this property can be customized by overriding the get_visible method.


    
#### Instance variables


    
##### Variable `bottom` {#albow.core.Widget.Widget.bottom}



    
##### Variable `bottomleft` {#albow.core.Widget.Widget.bottomleft}



    
##### Variable `bottomright` {#albow.core.Widget.Widget.bottomright}



    
##### Variable `center` {#albow.core.Widget.Widget.center}



    
##### Variable `centerx` {#albow.core.Widget.Widget.centerx}



    
##### Variable `centery` {#albow.core.Widget.Widget.centery}



    
##### Variable `height` {#albow.core.Widget.Widget.height}



    
##### Variable `left` {#albow.core.Widget.Widget.left}



    
##### Variable `midbottom` {#albow.core.Widget.Widget.midbottom}



    
##### Variable `midleft` {#albow.core.Widget.Widget.midleft}



    
##### Variable `midright` {#albow.core.Widget.Widget.midright}



    
##### Variable `midtop` {#albow.core.Widget.Widget.midtop}



    
##### Variable `right` {#albow.core.Widget.Widget.right}



    
##### Variable `sel_color` {#albow.core.Widget.Widget.sel_color}

The ThemeProperty class is a property descriptor used for defining theme properties.

###### Example

```python

    class Battlefield(Widget):

    phaser_color = ThemeProperty('phaser_color')

```

    
##### Variable `size` {#albow.core.Widget.Widget.size}



    
##### Variable `top` {#albow.core.Widget.Widget.top}



    
##### Variable `topleft` {#albow.core.Widget.Widget.topleft}



    
##### Variable `topright` {#albow.core.Widget.Widget.topright}



    
##### Variable `width` {#albow.core.Widget.Widget.width}





    
#### Methods


    
##### Method `add` {#albow.core.Widget.Widget.add}



    
> `def add(self, arg)`


Adds the given widget or sequence of widgets as a subwidget of this widget.


###### Args

**`arg`**
:    May be a single widget or multiple



    
##### Method `add_anchor` {#albow.core.Widget.Widget.add_anchor}



    
> `def add_anchor(self, mode)`


Adds the options specified by mode to the anchor property.


###### Args

**`mode`**
:    The new anchor mode to add


Returns:

    
##### Method `add_centered` {#albow.core.Widget.Widget.add_centered}



    
> `def add_centered(self, widget)`


Adds the given widget and positions it in the center of this widget.


###### Args

**`widget`**
:   The widget to center



    
##### Method `attention_lost` {#albow.core.Widget.Widget.attention_lost}



    
> `def attention_lost(self)`


Called when the widget is on the focus path, and a mouse-down event occurs in any widget which is not on
the focus path. The focus path is defined as the widget having the keyboard focus, plus any widgets on the
path from there up the parent hierarchy to the root widget. This method can be useful to ensure that changes
to a data structure being edited are committed before performing some other action.

    
##### Method `augment_mouse_event` {#albow.core.Widget.Widget.augment_mouse_event}



    
> `def augment_mouse_event(self, event)`


Python 3 update.  local really needs to be a list


###### Args

**`event`**
:     The event to augment



    
##### Method `call_handler` {#albow.core.Widget.Widget.call_handler}



    
> `def call_handler(self, name, *args)`


If the widget has a method with the given name, it is called with the given arguments, and its return value is
is returned. Otherwise, nothing is done and 'pass' is returned.


###### Args

**`name`**
:    The method name


**`*args`**
:   The arguments to use


**`Returns`** :&ensp; `The` `value` of `the` `'called'` `method`
:   &nbsp;



    
##### Method `call_parent_handler` {#albow.core.Widget.Widget.call_parent_handler}



    
> `def call_parent_handler(self, name, *args)`


Invokes call_handler on the parent of this widget, if any. This can be used to pass an event on to a
parent widget if you don't want to handle it.


###### Args

**`name`**
:     The method name


**`*args`**
:    Its arguments


**`Returns`** :&ensp; `The` `value` of `the` `'called'` `methood`
:   &nbsp;



    
##### Method `collect_tab_order` {#albow.core.Widget.Widget.collect_tab_order}



    
> `def collect_tab_order(self, result)`




    
##### Method `defer_drawing` {#albow.core.Widget.Widget.defer_drawing}



    
> `def defer_drawing(self)`


Called every time around the event loop on the root widget or a
widget that is modal. If it returns true, the frame timer runs,
scheduled calls are made, and screen updates are performed once per
frame. Otherwise the screen is updated after each mouse down, mouser
up or keyboard event and scheduled calls are not made.

    
##### Method `diagnose_subsurface_problem` {#albow.core.Widget.Widget.diagnose_subsurface_problem}



    
> `def diagnose_subsurface_problem(self, surface, widget)`




    
##### Method `dismiss` {#albow.core.Widget.Widget.dismiss}



    
> `def dismiss(self, value=True)`


When the presented widget presented is modal using present() causes the modal event loop to exit and
the present() call to return with the given result.


###### Args

**`value`**
:    The value to set in modal_result


Returns:

    
##### Method `dispatch_attention_loss` {#albow.core.Widget.Widget.dispatch_attention_loss}



    
> `def dispatch_attention_loss(self)`




    
##### Method `dispatch_key` {#albow.core.Widget.Widget.dispatch_key}



    
> `def dispatch_key(self, name, event)`




    
##### Method `draw` {#albow.core.Widget.Widget.draw}



    
> `def draw(self, surface)`


Called whenever the widget's contents need to be drawn. The surface is a subsurface the same size as the
widget's rect with the drawing origin at its top left corner.

The widget is filled with its background colour, if any, before this method is called. The border and
subwidgets, if any, are drawn after this method returns.


###### Args

**`surface`**
:    The pygame surface to draw on



    
##### Method `draw_all` {#albow.core.Widget.Widget.draw_all}



    
> `def draw_all(self, surface)`




    
##### Method `draw_over` {#albow.core.Widget.Widget.draw_over}



    
> `def draw_over(self, surface)`


Called after drawing all the subwidgets of this widget. This method can be used to draw content that is
to appear on top of any subwidgets.


###### Args

**`surface`**
:    The pygame surface to draw on



    
##### Method `find_widget` {#albow.core.Widget.Widget.find_widget}



    
> `def find_widget(self, pos)`




    
##### Method `focus` {#albow.core.Widget.Widget.focus}



    
> `def focus(self)`


Gives this widget the keyboard focus. The widget must be visible (i.e. contained within the root
widget) for this to have any affect.

    
##### Method `focus_chain` {#albow.core.Widget.Widget.focus_chain}



    
> `def focus_chain(self)`




    
##### Method `focus_on` {#albow.core.Widget.Widget.focus_on}



    
> `def focus_on(self, subwidget)`




    
##### Method `focused_on` {#albow.core.Widget.Widget.focused_on}



    
> `def focused_on(self, widget)`




    
##### Method `get_cursor` {#albow.core.Widget.Widget.get_cursor}



    
> `def get_cursor(self, event)`


Called to determine the appropriate cursor to display over the widget.
The ResourceUtility.get_cursor() function returns a suitable tuple.


###### Args

**`event`**
:    An event object containing the mouse coordinates to be used in determining the cursor.


**`Returns`** :&ensp;`A` `cursor` `in` `the` `form` of `a` `tuple` of `arguments` `to` `the` `PyGame` `set_cursor`() `function`
:   &nbsp;



    
##### Method `get_focus` {#albow.core.Widget.Widget.get_focus}



    
> `def get_focus(self)`


If this widget or one of its subwidgets has the keyboard focus, returns that widget. Otherwise it returns
the widget that would have the keyboard focus if this widget were on the focus path.

**`Returns`** :&ensp; `A` `widget` `with` `the` `focus`
:   &nbsp;



    
##### Method `get_global_rect` {#albow.core.Widget.Widget.get_global_rect}



    
> `def get_global_rect(self)`




    
##### Method `get_is_gl_container` {#albow.core.Widget.Widget.get_is_gl_container}



    
> `def get_is_gl_container(self)`




    
##### Method `get_margin_rect` {#albow.core.Widget.Widget.get_margin_rect}



    
> `def get_margin_rect(self)`


Returns a Rect in local coordinates representing the content area of the widget, as determined
by its margin property.

**`Returns`** :&ensp;`The` `rect` of `the` `content` `area`
:   &nbsp;



    
##### Method `get_menu_bar` {#albow.core.Widget.Widget.get_menu_bar}



    
> `def get_menu_bar(self)`




    
##### Method `get_mouse` {#albow.core.Widget.Widget.get_mouse}



    
> `def get_mouse(self)`




    
##### Method `get_rect` {#albow.core.Widget.Widget.get_rect}



    
> `def get_rect(self)`




    
##### Method `get_root` {#albow.core.Widget.Widget.get_root}



    
> `def get_root(self)`


Returns the root widget (whether this widget is contained within it or not).

    Deprecated, use root.get_root()

**`Returns`** :&ensp; `The` `root` `widget`
:   &nbsp;



    
##### Method `get_tab_order` {#albow.core.Widget.Widget.get_tab_order}



    
> `def get_tab_order(self)`




    
##### Method `get_top_widget` {#albow.core.Widget.Widget.get_top_widget}



    
> `def get_top_widget(self)`


Returns the highest widget in the containment hierarchy currently receiving input events. If a modal
dialog is in progress, the modal dialog widget is the top widget, otherwise it is the root widget.

**`Returns`** :&ensp; `The` `top` `level` `widget` `in` `a` `containment` `hierarchy`
:   &nbsp;



    
##### Method `get_visible` {#albow.core.Widget.Widget.get_visible}



    
> `def get_visible(self)`


Called to determine the value of the visible property. By overriding this, you can make the visibility of the
widget dependent on some external condition.

**`Returns`** :&ensp;`The` `widget` `visibility` `state`
:   &nbsp;



    
##### Method `gl_draw_all` {#albow.core.Widget.Widget.gl_draw_all}



    
> `def gl_draw_all(self, gl_surface)`




    
##### Method `gl_draw_self` {#albow.core.Widget.Widget.gl_draw_self}



    
> `def gl_draw_self(self, gl_surface)`




    
##### Method `global_to_local` {#albow.core.Widget.Widget.global_to_local}



    
> `def global_to_local(self, p)`


Converts the given coordinate pair from PyGame screen coordinates to the widget's local coordinate system.


###### Args

**`p`**
:    The global coordinates


**`Returns`** :&ensp; `The` `widget's` `local` `coordinates`
:   &nbsp;



    
##### Method `handle_command` {#albow.core.Widget.Widget.handle_command}



    
> `def handle_command(self, name, *args)`




    
##### Method `handle_event` {#albow.core.Widget.Widget.handle_event}



    
> `def handle_event(self, name, event)`




    
##### Method `handle_mouse` {#albow.core.Widget.Widget.handle_mouse}



    
> `def handle_mouse(self, name, event)`




    
##### Method `has_focus` {#albow.core.Widget.Widget.has_focus}



    
> `def has_focus(self)`


Returns:    True if the widget is on the focus path, i.e. this widget or one of its subwidgets currently        has the keyboard focus.

    
##### Method `inherited` {#albow.core.Widget.Widget.inherited}



    
> `def inherited(self, attributeName)`


Looks up the parent hierarchy to find the first widget that has an attribute with the given name, and
returns its value. If not found, returns None.


###### Args

**`attributeName`**
:    The name of the attribute


**`Returns`** :&ensp;`The` `attribute's` `value` or `None` `if` `not` `found`
:   &nbsp;



    
##### Method `init_attr` {#albow.core.Widget.Widget.init_attr}



    
> `def init_attr(self, kwds, name)`




    
##### Method `invalidate` {#albow.core.Widget.Widget.invalidate}



    
> `def invalidate(self)`


Marks the widget as needing to be redrawn. You will need to call this from the begin_frame() method of your
Shell or Screen if you have the redraw_every_frame attribute of the root widget set to False.

NOTE: Currently, calling this method on any widget will cause all widgets to be redrawn on the next return        to the event loop. Future versions may be more selective.

    
##### Method `is_inside` {#albow.core.Widget.Widget.is_inside}



    
> `def is_inside(self, container)`




    
##### Method `key_down` {#albow.core.Widget.Widget.key_down}



    
> `def key_down(self, theKeyEvent)`


Called when a key press event occurs and this widget has the keyboard focus, or a subwidget has the
focus but did not handle the event.

NOTE: If you override this method and don't want to handle a key_down event, be sure to call the inherited        key_down() method to pass the event to the parent widget.


###### Args

**`theKeyEvent`**
:   The key event



    
##### Method `key_up` {#albow.core.Widget.Widget.key_up}



    
> `def key_up(self, theKeyEvent)`


Called when a key release event occurs and this widget has the keyboard focus.


###### NOTE

- If you override this method and don't want to handle a key_up event
- be sure to call the inherited key_up() method to pass the event to the parent widget.

###### Args

**`theKeyEvent`**
:    The key event



    
##### Method `local_to_global` {#albow.core.Widget.Widget.local_to_global}



    
> `def local_to_global(self, p)`


Converts the given coordinate pair from the widget's local coordinate system to PyGame screen coordinates.


###### Args

**`p`**
:   Widget local coordinates


Returns:

    
##### Method `local_to_global_offset` {#albow.core.Widget.Widget.local_to_global_offset}



    
> `def local_to_global_offset(self)`




    
##### Method `next_handler` {#albow.core.Widget.Widget.next_handler}



    
> `def next_handler(self)`




    
##### Method `notify_attention_loss` {#albow.core.Widget.Widget.notify_attention_loss}



    
> `def notify_attention_loss(self)`




    
##### Method `parent_resized` {#albow.core.Widget.Widget.parent_resized}



    
> `def parent_resized(self, dw, dh)`


Called when the widget's parent changes size as a result of assigning to its width, height or size
attributes, with (dw, dh) being the amount of the change. The default is to resize and/or reposition
the widget according to its anchor attribute.


###### Args

**`dw`**
:    Width


**`dh`**
:    Height



    
##### Method `predict` {#albow.core.Widget.Widget.predict}



    
> `def predict(self, kwds, name)`




    
##### Method `predict_attr` {#albow.core.Widget.Widget.predict_attr}



    
> `def predict_attr(self, kwds, name)`




    
##### Method `predict_font` {#albow.core.Widget.Widget.predict_font}



    
> `def predict_font(self, kwds, name='font')`




    
##### Method `present` {#albow.core.Widget.Widget.present}



    
> `def present(self, centered=True)`


Presents the widget as a modal dialog. The widget is added as a subwidget of the root widget, centered
within it if centered is true. A nested event loop is entered in which any events for widgets other
than this widget and its subwidgets are ignored. Control is retained until this widget's dismiss
method is called. The argument to dismiss is returned from the present call.


###### Args

**`centered`**
:    Indicates whether or not to center;  default is True


**`Returns`** :&ensp; `The` `value` `returned` `from` `the` `modal` `widget`
:   &nbsp;



    
##### Method `relative_mode` {#albow.core.Widget.Widget.relative_mode}



    
> `def relative_mode(self)`


Return true if relative input mode should be used. Called each
time around the event loop on the root widget or a widget that is
modal.

In relative input mode, the mouse cursor is hidden and mouse
movements are not constrained to the edges of the window. In this
mode, mouse movement events are delivered to the widget having the
keyboard focus by calling the 'mouse_delta' method. The 'rel'
attribute of the event should be used to obtain the movement since
the last mouse event. Mouse down and mouse up events are also
delivered to the focus widget, using the usual methods.

The user can always escape from relative mode temporarily by
pressing Ctrl-Shift-Escape. Normal mouse functionality is restored
and further input events are ignored until a mouse click or key
press occurs.

    
##### Method `remove` {#albow.core.Widget.Widget.remove}



    
> `def remove(self, widget)`


If the given widget is a subwidget of this widget, it is removed and its parent attribute is set to None.


###### Args

**`widget`**
:    The widget to act on



    
##### Method `remove_anchor` {#albow.core.Widget.Widget.remove_anchor}



    
> `def remove_anchor(self, mode)`


Remove the options specified by mode from anchor property.


###### Args

**`mode`**
:   The anchor mode to remove


Returns:

    
##### Method `resized` {#albow.core.Widget.Widget.resized}



    
> `def resized(self, dw, dh)`


Called when the widget changes size as a result of assigning to its width, height or size attributes,
with (dw, dh) being the amount of the change. The default is to call parent_resized on each of its subwidgets.


###### Args

**`dw`**
:    width


**`dh`**
:    height


Returns:

    
##### Method `set` {#albow.core.Widget.Widget.set}



    
> `def set(self, **kwds)`




    
##### Method `set_is_gl_container` {#albow.core.Widget.Widget.set_is_gl_container}



    
> `def set_is_gl_container(self, x)`




    
##### Method `set_menu_bar` {#albow.core.Widget.Widget.set_menu_bar}



    
> `def set_menu_bar(self, menubar)`




    
##### Method `set_parent` {#albow.core.Widget.Widget.set_parent}



    
> `def set_parent(self, parent)`


Changes the parent of this widget to the given widget. This is an alternative to using the add and remove
methods of the parent widget. Setting the parent to None removes the widget from any parent.


###### Args

parent:

    
##### Method `set_rect` {#albow.core.Widget.Widget.set_rect}



    
> `def set_rect(self, x)`




    
##### Method `set_resizing` {#albow.core.Widget.Widget.set_resizing}



    
> `def set_resizing(self, axis, value)`




    
##### Method `set_size_for_text` {#albow.core.Widget.Widget.set_size_for_text}



    
> `def set_size_for_text(self, width, nLines=1)`


Sets the widget's Rect to a suitable size for displaying text of the specified width and number of lines in
its current font, as determined by the font property. The width can be either a number of pixels or a
piece of sample text.


###### Args

**`width`**
:    The number of pixes or some sample text



**`nLines`**
:   The number of lines in the text;  Defaults to 1



    
##### Method `set_visible` {#albow.core.Widget.Widget.set_visible}



    
> `def set_visible(self, x)`




    
##### Method `setup_cursor` {#albow.core.Widget.Widget.setup_cursor}



    
> `def setup_cursor(self, event)`




    
##### Method `shrink_wrap` {#albow.core.Widget.Widget.shrink_wrap}



    
> `def shrink_wrap(self)`




    
##### Method `tab_to_first` {#albow.core.Widget.Widget.tab_to_first}



    
> `def tab_to_first(self)`




    
##### Method `tab_to_next` {#albow.core.Widget.Widget.tab_to_next}



    
> `def tab_to_next(self)`






    
# Module `albow.demo` {#albow.demo}

"
This package contains the demonstration programs and the supporting classes


    
## Sub-modules

* [albow.demo.DemoShell](#albow.demo.DemoShell)
* [albow.demo.Resources](#albow.demo.Resources)
* [albow.demo.demo](#albow.demo.demo)
* [albow.demo.openGL](#albow.demo.openGL)
* [albow.demo.screens](#albow.demo.screens)
* [albow.demo.views](#albow.demo.views)






    
# Module `albow.demo.DemoShell` {#albow.demo.DemoShell}







    
## Classes


    
### Class `DemoShell` {#albow.demo.DemoShell.DemoShell}



> `class DemoShell(display)`


Shell

:param display:


    
#### Ancestors (in MRO)

* [albow.core.Shell.Shell](#albow.core.Shell.Shell)
* [albow.core.RootWidget.RootWidget](#albow.core.RootWidget.RootWidget)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `show_menu` {#albow.demo.DemoShell.DemoShell.show_menu}



    
> `def show_menu(self)`






    
# Namespace `albow.demo.Resources` {#albow.demo.Resources}




    
## Sub-modules

* [albow.demo.Resources.fonts](#albow.demo.Resources.fonts)
* [albow.demo.Resources.images](#albow.demo.Resources.images)
* [albow.demo.Resources.music](#albow.demo.Resources.music)
* [albow.demo.Resources.text](#albow.demo.Resources.text)






    
# Namespace `albow.demo.Resources.fonts` {#albow.demo.Resources.fonts}









    
# Namespace `albow.demo.Resources.images` {#albow.demo.Resources.images}









    
# Namespace `albow.demo.Resources.music` {#albow.demo.Resources.music}









    
# Namespace `albow.demo.Resources.text` {#albow.demo.Resources.text}









    
# Module `albow.demo.demo` {#albow.demo.demo}

The Albow Demonstration Program




    
## Functions


    
### Function `main` {#albow.demo.demo.main}



    
> `def main()`







    
# Module `albow.demo.openGL` {#albow.demo.openGL}

"
This package contains the OpenGL demonstration classes


    
## Sub-modules

* [albow.demo.openGL.DemoButton](#albow.demo.openGL.DemoButton)
* [albow.demo.openGL.OrthoDemo](#albow.demo.openGL.OrthoDemo)
* [albow.demo.openGL.PerspectiveDemo](#albow.demo.openGL.PerspectiveDemo)
* [albow.demo.openGL.demo3d](#albow.demo.openGL.demo3d)






    
# Module `albow.demo.openGL.DemoButton` {#albow.demo.openGL.DemoButton}







    
## Classes


    
### Class `DemoButton` {#albow.demo.openGL.DemoButton.DemoButton}



> `class DemoButton(text, action=None, enable=None, **kwds)`


A Button is a widget with a textual label which can be clicked with the mouse to trigger an action.


#### Args

**`text`**
:     Initializes the button with the given text.



**`action`**
:   The action should be a function with no arguments; it is called
        when the mouse is clicked and released again inside the button.



**`enable`**
:   If supplied, enable should be a function
        that returns a boolean; it will be used to determine whether the button is enabled.


**kwds:


    
#### Ancestors (in MRO)

* [albow.widgets.Button.Button](#albow.widgets.Button.Button)
* [albow.widgets.ButtonBase.ButtonBase](#albow.widgets.ButtonBase.ButtonBase)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.widgets.Label.Label](#albow.widgets.Label.Label)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.demo.openGL.OrthoDemo` {#albow.demo.openGL.OrthoDemo}







    
## Classes


    
### Class `OrthoDemo` {#albow.demo.openGL.OrthoDemo.OrthoDemo}



> `class OrthoDemo()`


GLOrtho provides an OpenGL drawing area with an orthographic projection.

Using a GLOrtho widget is the same as using a GLViewport, except that you do not need to
provide a `setup_projection()` method.

------

------

Creates a GLOrtho instance with the given initial values for its projection parameters.


#### Args

**`rect`**
:     A pygame Rect



**`xmin`**
:     Specify the coordinates for the left vertical clipping planes.



**`xmax`**
:     Specify the coordinates for the right vertical clipping planes.



**`ymin`**
:     Specify the coordinates for the bottom horizontal clipping planes.



**`ymax`**
:     Specify the coordinates for the top horizontal clipping planes.



**`near`**
:     Specify the distances to the nearer clipping planes.
    These distances are negative if the plane is to be behind the viewer.



**`far`**
:      Specify the distances to the depth clipping planes.
    These distances are negative if the plane is to be behind the viewer.



**kwds:


    
#### Ancestors (in MRO)

* [albow.openGL.GLOrtho.GLOrtho](#albow.openGL.GLOrtho.GLOrtho)
* [albow.openGL.GLViewport.GLViewport](#albow.openGL.GLViewport.GLViewport)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `sat` {#albow.demo.openGL.OrthoDemo.OrthoDemo.sat}






    
#### Methods


    
##### Method `darker` {#albow.demo.openGL.OrthoDemo.OrthoDemo.darker}



    
> `def darker(self)`




    
##### Method `lighter` {#albow.demo.openGL.OrthoDemo.OrthoDemo.lighter}



    
> `def lighter(self)`






    
# Module `albow.demo.openGL.PerspectiveDemo` {#albow.demo.openGL.PerspectiveDemo}







    
## Classes


    
### Class `PerspectiveDemo` {#albow.demo.openGL.PerspectiveDemo.PerspectiveDemo}



> `class PerspectiveDemo()`


`GLPerspective` provides an OpenGL drawing area with a perspective projection.

Using a GLPerspective widget is the same as using a `GLViewport`, except that you do not need to provide
a `setup_projection()` method.

Creates a GLPerspective instance with the given initial values for its projection parameters.

The projection parameters, as used by `gluPerspective()`. You can change these to dynamically modify
the projection. The aspect ratio is calculated automatically from the widget dimensions.


#### Args

rect:

fovy:

near:

far:

**kwds:


    
#### Ancestors (in MRO)

* [albow.openGL.GLPerspective.GLPerspective](#albow.openGL.GLPerspective.GLPerspective)
* [albow.openGL.GLViewport.GLViewport](#albow.openGL.GLViewport.GLViewport)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `arot` {#albow.demo.openGL.PerspectiveDemo.PerspectiveDemo.arot}





    
#### Static methods


    
##### `Method mouse_down` {#albow.demo.openGL.PerspectiveDemo.PerspectiveDemo.mouse_down}



    
> `def mouse_down(e)`





    
#### Methods


    
##### Method `rotate` {#albow.demo.openGL.PerspectiveDemo.PerspectiveDemo.rotate}



    
> `def rotate(self, i)`






    
# Module `albow.demo.openGL.demo3d` {#albow.demo.openGL.demo3d}

The Albow OpenGL Demonstration program




    
## Functions


    
### Function `add_demo_widgets` {#albow.demo.openGL.demo3d.add_demo_widgets}



    
> `def add_demo_widgets(root)`




    
### Function `main` {#albow.demo.openGL.demo3d.main}



    
> `def main()`




    
### Function `ortho_controls` {#albow.demo.openGL.demo3d.ortho_controls}



    
> `def ortho_controls(ortho)`




    
### Function `perspective_controls` {#albow.demo.openGL.demo3d.perspective_controls}



    
> `def perspective_controls(perspectiveDemo)`







    
# Module `albow.demo.screens` {#albow.demo.screens}

This package contains the demonstration screen classes


    
## Sub-modules

* [albow.demo.screens.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen)
* [albow.demo.screens.DemoAnimationScreen](#albow.demo.screens.DemoAnimationScreen)
* [albow.demo.screens.DemoControlsScreen](#albow.demo.screens.DemoControlsScreen)
* [albow.demo.screens.DemoDialogScreen](#albow.demo.screens.DemoDialogScreen)
* [albow.demo.screens.DemoGridViewScreen](#albow.demo.screens.DemoGridViewScreen)
* [albow.demo.screens.DemoImageArrayScreen](#albow.demo.screens.DemoImageArrayScreen)
* [albow.demo.screens.DemoListBoxScreen](#albow.demo.screens.DemoListBoxScreen)
* [albow.demo.screens.DemoMenuBarScreen](#albow.demo.screens.DemoMenuBarScreen)
* [albow.demo.screens.DemoMultiChoiceScreen](#albow.demo.screens.DemoMultiChoiceScreen)
* [albow.demo.screens.DemoMusicScreen](#albow.demo.screens.DemoMusicScreen)
* [albow.demo.screens.DemoPaletteViewScreen](#albow.demo.screens.DemoPaletteViewScreen)
* [albow.demo.screens.DemoTabPanelScreen](#albow.demo.screens.DemoTabPanelScreen)
* [albow.demo.screens.DemoTableScreen](#albow.demo.screens.DemoTableScreen)
* [albow.demo.screens.DemoTextFieldsScreen](#albow.demo.screens.DemoTextFieldsScreen)
* [albow.demo.screens.LaunchDemosScreen](#albow.demo.screens.LaunchDemosScreen)






    
# Module `albow.demo.screens.BaseDemoScreen` {#albow.demo.screens.BaseDemoScreen}







    
## Classes


    
### Class `BaseDemoScreen` {#albow.demo.screens.BaseDemoScreen.BaseDemoScreen}



> `class BaseDemoScreen(shell)`


Screen is an abstract base class for widgets to be uses as screens by a Shell.

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.demo.screens.DemoPaletteViewScreen.DemoPaletteViewScreen](#albow.demo.screens.DemoPaletteViewScreen.DemoPaletteViewScreen)
* [albow.demo.screens.DemoGridViewScreen.DemoGridViewScreen](#albow.demo.screens.DemoGridViewScreen.DemoGridViewScreen)
* [albow.demo.screens.DemoTextFieldsScreen.DemoTextFieldsScreen](#albow.demo.screens.DemoTextFieldsScreen.DemoTextFieldsScreen)
* [albow.demo.screens.DemoImageArrayScreen.DemoImageArrayScreen](#albow.demo.screens.DemoImageArrayScreen.DemoImageArrayScreen)
* [albow.demo.screens.DemoTabPanelScreen.DemoTabPanelScreen](#albow.demo.screens.DemoTabPanelScreen.DemoTabPanelScreen)
* [albow.demo.screens.DemoTableScreen.DemoTableScreen](#albow.demo.screens.DemoTableScreen.DemoTableScreen)
* [albow.demo.screens.DemoDialogScreen.DemoDialogScreen](#albow.demo.screens.DemoDialogScreen.DemoDialogScreen)
* [albow.demo.screens.DemoMusicScreen.DemoMusicScreen](#albow.demo.screens.DemoMusicScreen.DemoMusicScreen)
* [albow.demo.screens.DemoMenuBarScreen.DemoMenuBarScreen](#albow.demo.screens.DemoMenuBarScreen.DemoMenuBarScreen)
* [albow.demo.screens.DemoAnimationScreen.DemoAnimationScreen](#albow.demo.screens.DemoAnimationScreen.DemoAnimationScreen)
* [albow.demo.screens.DemoListBoxScreen.DemoListBoxScreen](#albow.demo.screens.DemoListBoxScreen.DemoListBoxScreen)
* [albow.demo.screens.DemoMultiChoiceScreen.DemoMultiChoiceScreen](#albow.demo.screens.DemoMultiChoiceScreen.DemoMultiChoiceScreen)
* [albow.demo.screens.DemoControlsScreen.DemoControlsScreen](#albow.demo.screens.DemoControlsScreen.DemoControlsScreen)


    
#### Class variables


    
##### Variable `DEFAULT_CONTENT_SPACING` {#albow.demo.screens.BaseDemoScreen.BaseDemoScreen.DEFAULT_CONTENT_SPACING}



    
##### Variable `SMALL_BUTTON_TEXT_SIZE` {#albow.demo.screens.BaseDemoScreen.BaseDemoScreen.SMALL_BUTTON_TEXT_SIZE}



    
##### Variable `SMALL_LABEL_TEXT_SIZE` {#albow.demo.screens.BaseDemoScreen.BaseDemoScreen.SMALL_LABEL_TEXT_SIZE}








    
# Module `albow.demo.screens.DemoAnimationScreen` {#albow.demo.screens.DemoAnimationScreen}







    
## Classes


    
### Class `DemoAnimationScreen` {#albow.demo.screens.DemoAnimationScreen.DemoAnimationScreen}



> `class DemoAnimationScreen(shell)`


Animation

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.demo.screens.DemoControlsScreen` {#albow.demo.screens.DemoControlsScreen}







    
## Classes


    
### Class `DemoControlsModel` {#albow.demo.screens.DemoControlsScreen.DemoControlsModel}



> `class DemoControlsModel(*args, **kwargs)`







    
#### Class variables


    
##### Variable `height` {#albow.demo.screens.DemoControlsScreen.DemoControlsModel.height}



    
##### Variable `shape` {#albow.demo.screens.DemoControlsScreen.DemoControlsModel.shape}



    
##### Variable `width` {#albow.demo.screens.DemoControlsScreen.DemoControlsModel.width}




    
#### Instance variables


    
##### Variable `area` {#albow.demo.screens.DemoControlsScreen.DemoControlsModel.area}





    
#### Methods


    
##### Method `get_area` {#albow.demo.screens.DemoControlsScreen.DemoControlsModel.get_area}



    
> `def get_area(self)`




    
### Class `DemoControlsScreen` {#albow.demo.screens.DemoControlsScreen.DemoControlsScreen}



> `class DemoControlsScreen(shell)`


Controls

:param shell:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.demo.screens.DemoDialogScreen` {#albow.demo.screens.DemoDialogScreen}







    
## Classes


    
### Class `DemoDialogScreen` {#albow.demo.screens.DemoDialogScreen.DemoDialogScreen}



> `class DemoDialogScreen(shell)`


Dialogs

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)





    
#### Static methods


    
##### `Method test_ask` {#albow.demo.screens.DemoDialogScreen.DemoDialogScreen.test_ask}



    
> `def test_ask()`




    
##### `Method test_lookfor` {#albow.demo.screens.DemoDialogScreen.DemoDialogScreen.test_lookfor}



    
> `def test_lookfor()`




    
##### `Method test_new` {#albow.demo.screens.DemoDialogScreen.DemoDialogScreen.test_new}



    
> `def test_new()`




    
##### `Method test_old` {#albow.demo.screens.DemoDialogScreen.DemoDialogScreen.test_old}



    
> `def test_old()`







    
# Module `albow.demo.screens.DemoGridViewScreen` {#albow.demo.screens.DemoGridViewScreen}







    
## Classes


    
### Class `DemoGridViewScreen` {#albow.demo.screens.DemoGridViewScreen.DemoGridViewScreen}



> `class DemoGridViewScreen(shell)`


Screen is an abstract base class for widgets to be uses as screens by a Shell.

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.demo.screens.DemoImageArrayScreen` {#albow.demo.screens.DemoImageArrayScreen}







    
## Classes


    
### Class `DemoImageArrayScreen` {#albow.demo.screens.DemoImageArrayScreen.DemoImageArrayScreen}



> `class DemoImageArrayScreen(shell)`


Image Array

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `next_image` {#albow.demo.screens.DemoImageArrayScreen.DemoImageArrayScreen.next_image}



    
> `def next_image(self)`






    
# Module `albow.demo.screens.DemoListBoxScreen` {#albow.demo.screens.DemoListBoxScreen}







    
## Classes


    
### Class `DemoListBoxScreen` {#albow.demo.screens.DemoListBoxScreen.DemoListBoxScreen}



> `class DemoListBoxScreen(shell)`


Screen is an abstract base class for widgets to be uses as screens by a Shell.

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `selectedLabel` {#albow.demo.screens.DemoListBoxScreen.DemoListBoxScreen.selectedLabel}






    
#### Methods


    
##### Method `selectAction` {#albow.demo.screens.DemoListBoxScreen.DemoListBoxScreen.selectAction}



    
> `def selectAction(self, theSelectedItem)`






    
# Module `albow.demo.screens.DemoMenuBarScreen` {#albow.demo.screens.DemoMenuBarScreen}







    
## Classes


    
### Class `DemoMenuBarScreen` {#albow.demo.screens.DemoMenuBarScreen.DemoMenuBarScreen}



> `class DemoMenuBarScreen(shell)`


Screen is an abstract base class for widgets to be uses as screens by a Shell.

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `menuItem1_cmd` {#albow.demo.screens.DemoMenuBarScreen.DemoMenuBarScreen.menuItem1_cmd}



    
> `def menuItem1_cmd(self)`




    
##### Method `menuItem2_cmd` {#albow.demo.screens.DemoMenuBarScreen.DemoMenuBarScreen.menuItem2_cmd}



    
> `def menuItem2_cmd(self)`




    
##### Method `menuItem3_cmd` {#albow.demo.screens.DemoMenuBarScreen.DemoMenuBarScreen.menuItem3_cmd}



    
> `def menuItem3_cmd(self)`




    
##### Method `menuItem4_cmd` {#albow.demo.screens.DemoMenuBarScreen.DemoMenuBarScreen.menuItem4_cmd}



    
> `def menuItem4_cmd(self)`






    
# Module `albow.demo.screens.DemoMultiChoiceScreen` {#albow.demo.screens.DemoMultiChoiceScreen}







    
## Classes


    
### Class `DemoMultiChoiceScreen` {#albow.demo.screens.DemoMultiChoiceScreen.DemoMultiChoiceScreen}



> `class DemoMultiChoiceScreen(shell)`


Screen is an abstract base class for widgets to be uses as screens by a Shell.

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `makeImageMultiChoice` {#albow.demo.screens.DemoMultiChoiceScreen.DemoMultiChoiceScreen.makeImageMultiChoice}



    
> `def makeImageMultiChoice(self)`




    
##### Method `makeTextMultiChoice` {#albow.demo.screens.DemoMultiChoiceScreen.DemoMultiChoiceScreen.makeTextMultiChoice}



    
> `def makeTextMultiChoice(self)`






    
# Module `albow.demo.screens.DemoMusicScreen` {#albow.demo.screens.DemoMusicScreen}







    
## Classes


    
### Class `DemoMusicScreen` {#albow.demo.screens.DemoMusicScreen.DemoMusicScreen}



> `class DemoMusicScreen(shell)`


Screen is an abstract base class for widgets to be uses as screens by a Shell.

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)





    
#### Static methods


    
##### `Method playMusic` {#albow.demo.screens.DemoMusicScreen.DemoMusicScreen.playMusic}



    
> `def playMusic()`




    
##### `Method stopMusic` {#albow.demo.screens.DemoMusicScreen.DemoMusicScreen.stopMusic}



    
> `def stopMusic()`




    
##### `Method testLoadMusic` {#albow.demo.screens.DemoMusicScreen.DemoMusicScreen.testLoadMusic}



    
> `def testLoadMusic()`




    
##### `Method testOptionsDialog` {#albow.demo.screens.DemoMusicScreen.DemoMusicScreen.testOptionsDialog}



    
> `def testOptionsDialog()`







    
# Module `albow.demo.screens.DemoPaletteViewScreen` {#albow.demo.screens.DemoPaletteViewScreen}







    
## Classes


    
### Class `DemoPaletteViewScreen` {#albow.demo.screens.DemoPaletteViewScreen.DemoPaletteViewScreen}



> `class DemoPaletteViewScreen(shell)`


Screen is an abstract base class for widgets to be uses as screens by a Shell.

Constructs a Screen associated with the given shell.

#### Args

**`shell`**
:   The shell to associate with



**kwds:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `go_back` {#albow.demo.screens.DemoPaletteViewScreen.DemoPaletteViewScreen.go_back}



    
> `def go_back(self)`






    
# Module `albow.demo.screens.DemoTabPanelScreen` {#albow.demo.screens.DemoTabPanelScreen}







    
## Classes


    
### Class `DemoTabPanelScreen` {#albow.demo.screens.DemoTabPanelScreen.DemoTabPanelScreen}



> `class DemoTabPanelScreen(shell)`


:param shell:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `make_test_page` {#albow.demo.screens.DemoTabPanelScreen.DemoTabPanelScreen.make_test_page}



    
> `def make_test_page(self, pageNumber)`


:param pageNumber: Guess :-)
:return:



    
# Module `albow.demo.screens.DemoTableScreen` {#albow.demo.screens.DemoTableScreen}







    
## Classes


    
### Class `DemoTableScreen` {#albow.demo.screens.DemoTableScreen.DemoTableScreen}



> `class DemoTableScreen(shell)`


Table View

:param shell:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.demo.screens.DemoTextFieldsScreen` {#albow.demo.screens.DemoTextFieldsScreen}







    
## Classes


    
### Class `DemoTextFieldsScreen` {#albow.demo.screens.DemoTextFieldsScreen.DemoTextFieldsScreen}



> `class DemoTextFieldsScreen(shell)`


Text Field

:param shell:


    
#### Ancestors (in MRO)

* [albow.demo.screens.BaseDemoScreen.BaseDemoScreen](#albow.demo.screens.BaseDemoScreen.BaseDemoScreen)
* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `ok` {#albow.demo.screens.DemoTextFieldsScreen.DemoTextFieldsScreen.ok}



    
> `def ok(self)`






    
# Module `albow.demo.screens.LaunchDemosScreen` {#albow.demo.screens.LaunchDemosScreen}







    
## Classes


    
### Class `LaunchDemosScreen` {#albow.demo.screens.LaunchDemosScreen.LaunchDemosScreen}



> `class LaunchDemosScreen(shell)`


Buttons

:param shell:


    
#### Ancestors (in MRO)

* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `equallySizeButtons` {#albow.demo.screens.LaunchDemosScreen.LaunchDemosScreen.equallySizeButtons}



    
> `def equallySizeButtons(self, menuArray)`




    
##### Method `quit` {#albow.demo.screens.LaunchDemosScreen.LaunchDemosScreen.quit}



    
> `def quit(self)`




    
##### Method `screen_button` {#albow.demo.screens.LaunchDemosScreen.LaunchDemosScreen.screen_button}



    
> `def screen_button(self, text, screen)`






    
# Module `albow.demo.views` {#albow.demo.views}

"
This package contains 'View' base widgets


    
## Sub-modules

* [albow.demo.views.DemoGridView](#albow.demo.views.DemoGridView)
* [albow.demo.views.DemoPaletteView](#albow.demo.views.DemoPaletteView)
* [albow.demo.views.DemoTableView](#albow.demo.views.DemoTableView)






    
# Module `albow.demo.views.DemoGridView` {#albow.demo.views.DemoGridView}







    
## Classes


    
### Class `DemoGridView` {#albow.demo.views.DemoGridView.DemoGridView}



> `class DemoGridView()`


Grid View


    
#### Ancestors (in MRO)

* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `info` {#albow.demo.views.DemoGridView.DemoGridView.info}






    
#### Methods


    
##### Method `click_cell` {#albow.demo.views.DemoGridView.DemoGridView.click_cell}



    
> `def click_cell(self, row, col, event)`




    
##### Method `draw_cell` {#albow.demo.views.DemoGridView.DemoGridView.draw_cell}



    
> `def draw_cell(self, surface, row, col, rect)`






    
# Module `albow.demo.views.DemoPaletteView` {#albow.demo.views.DemoPaletteView}







    
## Classes


    
### Class `DemoPaletteView` {#albow.demo.views.DemoPaletteView.DemoPaletteView}



> `class DemoPaletteView()`


Palette View

Initializes the palette view with the specified cell_size, and a rect sized for displaying
nrows rows and ncols columns of items. If scrolling is true, controls will be
displayed for scrolling the view.


#### Args

**`cell_size`**
:    A tuple that specifies the cell size (width, height)


**`nrows`**
:        The # of rows


**`ncols`**
:        The # of columns


**`scrolling`**
:    True to display scroll bars, else false


**kwds:


    
#### Ancestors (in MRO)

* [albow.containers.PaletteView.PaletteView](#albow.containers.PaletteView.PaletteView)
* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `info` {#albow.demo.views.DemoPaletteView.DemoPaletteView.info}






    
#### Methods


    
##### Method `draw_item` {#albow.demo.views.DemoPaletteView.DemoPaletteView.draw_item}



    
> `def draw_item(self, surface, item_no, rect)`




    
##### Method `num_items` {#albow.demo.views.DemoPaletteView.DemoPaletteView.num_items}



    
> `def num_items(self)`






    
# Module `albow.demo.views.DemoTableView` {#albow.demo.views.DemoTableView}







    
## Classes


    
### Class `DemoTableView` {#albow.demo.views.DemoTableView.DemoTableView}



> `class DemoTableView(nrows=None, theHeight=None, header_height=None, row_height=None, scrolling=True, **kwds)`


A TableView provides a tabular view of data having a fixed number of columns and a variable number of rows. There
may be a header providing titles for the columns. There is provision for scrolling and for allowing the user
to select rows.

An auxiliary class TableColumn is used to configure the formatting of the headers and data.

By default, all headers and data are displayed textually, but this can be changed by overriding methods
of the TableView.

The TableView is initialized with a width and height determined as follows:

- The initial width is calculated from the information in the *columns* attribute.
- The initial height, excluding the header, is determined either directly by the height parameter or by the
  row height and number of rows *nrows*. If no *row_height* is specified, it is calculated from the size of
  the font.
- The height of the header is determined by ''header_height'', or the size of the header font.



#### Args

**`nrows`**
:    The # of rows



theHeight:

**`header_height`**
:   If None use the size of the header font



row_height:

**`scrolling`**
:     If scrolling is true, the table will display scrolling arrows.



**kwds:


    
#### Ancestors (in MRO)

* [albow.table.TableView.TableView](#albow.table.TableView.TableView)
* [albow.layout.Column.Column](#albow.layout.Column.Column)
* [albow.layout.RowOrColumn.RowOrColumn](#albow.layout.RowOrColumn.RowOrColumn)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `demo_table_data` {#albow.demo.views.DemoTableView.DemoTableView.demo_table_data}



    
##### Variable `selected_table_row` {#albow.demo.views.DemoTableView.DemoTableView.selected_table_row}








    
# Module `albow.dialog` {#albow.dialog}

This package contains the base dialog classes as well as the 'File' dialogs


    
## Sub-modules

* [albow.dialog.Dialog](#albow.dialog.Dialog)
* [albow.dialog.DialogUtilities](#albow.dialog.DialogUtilities)
* [albow.dialog.DirectoryPathView](#albow.dialog.DirectoryPathView)
* [albow.dialog.FileDialog](#albow.dialog.FileDialog)
* [albow.dialog.FileDialogUtilities](#albow.dialog.FileDialogUtilities)
* [albow.dialog.FileListView](#albow.dialog.FileListView)
* [albow.dialog.FileOpenDialog](#albow.dialog.FileOpenDialog)
* [albow.dialog.FileSaveDialog](#albow.dialog.FileSaveDialog)
* [albow.dialog.LookForFileDialog](#albow.dialog.LookForFileDialog)
* [albow.dialog.Modal](#albow.dialog.Modal)






    
# Module `albow.dialog.Dialog` {#albow.dialog.Dialog}







    
## Classes


    
### Class `Dialog` {#albow.dialog.Dialog.Dialog}



> `class Dialog(client=None, responses=None, default=0, cancel=-1, **kwds)`


The Dialog class provides a convenient container for implementing modal dialogs. Pressing Return or
Enter dismisses the dialog with the value True, and pressing Escape dismisses it with the value False.

See the [`albow.core.Widget`](#albow.core.Widget) ``dismiss()`` and ``present()`` methods


#### Args

**`client`**
:      The widget the dialog is on top of



**`responses`**
:   A list of responses



**`default`**
:     The index to the default response; Default is the first



**`cancel`**
:      The index to the cancel response; Default is None



**kwds:


    
#### Ancestors (in MRO)

* [albow.dialog.Modal.Modal](#albow.dialog.Modal.Modal)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.dialog.FileDialog.FileDialog](#albow.dialog.FileDialog.FileDialog)
* [albow.media.MusicOptionsDialog.MusicOptionsDialog](#albow.media.MusicOptionsDialog.MusicOptionsDialog)
* [albow.menu.Menu.Menu](#albow.menu.Menu.Menu)


    
#### Class variables


    
##### Variable `click_outside_response` {#albow.dialog.Dialog.Dialog.click_outside_response}

If this attribute is given a non-None value, then a mouse-down event outside the bounds of the dialog will 
cause it to be dismissed with the given value.




    
#### Methods


    
##### Method `mouse_down` {#albow.dialog.Dialog.Dialog.mouse_down}



    
> `def mouse_down(self, e)`






    
# Module `albow.dialog.DialogUtilities` {#albow.dialog.DialogUtilities}






    
## Functions


    
### Function `alert` {#albow.dialog.DialogUtilities.alert}



    
> `def alert(theMessage, theWrapWidth=60, **kwds)`


Displays a message in a modal dialog, wrapped to the specified width in characters. The dialog can be dismissed by
pressing Return, Enter or Escape.


###### Args

**`theMessage`**
:    The alert message to display



**`theWrapWidth`**
:    The wrap width in characters



**`**kwds`**
:   Additional keyword parameters passed to the [`albow.dialog.Dialog`](#albow.dialog.Dialog) constructor.



    
### Function `ask` {#albow.dialog.DialogUtilities.ask}



    
> `def ask(theMessage, theResponses=None, default=0, cancel=-1, wrap_width=60, **kwds)`


Displays a message in a modal dialog with a set of buttons labelled with the specified responses. Clicking a
button causes the ask function to return the corresponding response string as its value. The default and
cancel parameters are indexes into the response list specifying the values to be returned by Return/Enter
and Escape, respectively.


###### Args

**`theMessage`**
:   The message to display



**`theResponses`**
:    Possible responses



**`default`**
:    The index to the default message



**`cancel`**
:   The index to the cancel message



**`wrap_width`**
:    The wrap width in characters



**`**kwds`**
:   Additional keyword parameters passed to the Dialog constructor.


**`Returns`** :&ensp;   `The` `dialog` `modal` `result`
:   &nbsp;



    
### Function `input_text` {#albow.dialog.DialogUtilities.input_text}



    
> `def input_text(thePrompt, theInputWidth, theDefaultInput=None, **kwds)`


Presents a modal dialog containing the given prompt and a text field. The theInputWidth is the width of
the text field, and the theDefaultInput, if any, is its initial contents. If the dialog is dismissed by pressing
Return or Enter, the contents of the text field is returned. If it is dismissed by pressing Escape, None
is returned.


###### Args

**`thePrompt`**
:        The message to prompt with



**`theInputWidth`**
:    The width of the input text widget



**`theDefaultInput`**
:   A possible default input



**`**kwds`**
:    Additional keyword parameters passed to the Dialog constructor.


**`Returns`** :&ensp; `The` `value` `that` `the` `user` `input`
:   &nbsp;



    
### Function `wrapped_label` {#albow.dialog.DialogUtilities.wrapped_label}



    
> `def wrapped_label(text, wrap_width, **kwds)`


Constructs a [`albow.widgets.Label`](#albow.widgets.Label) widget from the given text after using the ``textwrap`` module to wrap it to
the specified width in
characters.
Additional keyword parameters are passed to the Label constructor.


###### Args

**`text`**
:         The text to wrap in a label



**`wrap_width`**
:   The wrap width



**`**kwds`**
:       Pass these to the Label constructor


**`Returns`** :&ensp;   `A` `Label` `widget`
:   &nbsp;






    
# Module `albow.dialog.DirectoryPathView` {#albow.dialog.DirectoryPathView}







    
## Classes


    
### Class `DirectoryPathView` {#albow.dialog.DirectoryPathView.DirectoryPathView}



> `class DirectoryPathView(width, client, **kwds)`


The Widget class is the base class for all widgets. A widget occupies a rectangular area of the PyGame screen
to which all drawing in it is clipped, and it may receive mouse and keyboard events. A widget may also
contain subwidgets.

**Note:** 
Due to a limitation of PyGame subsurfaces, a widget's rectangle must be entirely contained within that of
its parent widget. An exception will occur if this is violated.

- Reading the following attributes retrieves the corresponding values from the widget's rect.
- Assigning to them changes the size and position of the widget.
- Additionally, if the size of the widget is changed via these
  attributes, the size and position of its subwidgets is updated according to each subwidget's anchor attribute.

    <pre>
    left, right, top, bottom, width, height, size,
    topleft, topright, bottomleft, bottomright,
    midleft, midright, midtop, midbottom,
    center, centerx, centery
    </pre>

This does not happen if the rect is modified directly.

Creates a new widget, initially without any parent. If a rect is given, it specifies the new widget's initial s
ize and position relative to its parent.


#### Args

**`rect`**
:     A PyGame rectangle defining the portion of the parent widget's coordinate system occupied by the             widget. Modifying this rectangle changes the widget's size and position.



**`**kwds`**
:   Additional attributes specified as key-value pairs




    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.dialog.FileDialog` {#albow.dialog.FileDialog}







    
## Classes


    
### Class `FileDialog` {#albow.dialog.FileDialog.FileDialog}



> `class FileDialog(prompt=None, suffixes=None, **kwds)`


The Dialog class provides a convenient container for implementing modal dialogs. Pressing Return or
Enter dismisses the dialog with the value True, and pressing Escape dismisses it with the value False.

See the [`albow.core.Widget`](#albow.core.Widget) ``dismiss()`` and ``present()`` methods


#### Args

**`client`**
:      The widget the dialog is on top of



**`responses`**
:   A list of responses



**`default`**
:     The index to the default response; Default is the first



**`cancel`**
:      The index to the cancel response; Default is None



**kwds:


    
#### Ancestors (in MRO)

* [albow.dialog.Dialog.Dialog](#albow.dialog.Dialog.Dialog)
* [albow.dialog.Modal.Modal](#albow.dialog.Modal.Modal)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.dialog.FileOpenDialog.FileOpenDialog](#albow.dialog.FileOpenDialog.FileOpenDialog)
* [albow.dialog.FileSaveDialog.FileSaveDialog](#albow.dialog.FileSaveDialog.FileSaveDialog)


    
#### Class variables


    
##### Variable `box_width` {#albow.dialog.FileDialog.FileDialog.box_width}



    
##### Variable `default_prompt` {#albow.dialog.FileDialog.FileDialog.default_prompt}




    
#### Instance variables


    
##### Variable `directory` {#albow.dialog.FileDialog.FileDialog.directory}



    
##### Variable `up_button_text` {#albow.dialog.FileDialog.FileDialog.up_button_text}

The ThemeProperty class is a property descriptor used for defining theme properties.

###### Example

```python

    class Battlefield(Widget):

    phaser_color = ThemeProperty('phaser_color')

```



    
#### Methods


    
##### Method `cancel` {#albow.dialog.FileDialog.FileDialog.cancel}



    
> `def cancel(self)`




    
##### Method `dir_box_click` {#albow.dialog.FileDialog.FileDialog.dir_box_click}



    
> `def dir_box_click(self, double)`




    
##### Method `filter` {#albow.dialog.FileDialog.FileDialog.filter}



    
> `def filter(self, path)`




    
##### Method `get_directory` {#albow.dialog.FileDialog.FileDialog.get_directory}



    
> `def get_directory(self)`




    
##### Method `go_up` {#albow.dialog.FileDialog.FileDialog.go_up}



    
> `def go_up(self)`




    
##### Method `ok` {#albow.dialog.FileDialog.FileDialog.ok}



    
> `def ok(self)`




    
##### Method `set_directory` {#albow.dialog.FileDialog.FileDialog.set_directory}



    
> `def set_directory(self, x)`




    
##### Method `update` {#albow.dialog.FileDialog.FileDialog.update}



    
> `def update(self)`






    
# Module `albow.dialog.FileDialogUtilities` {#albow.dialog.FileDialogUtilities}






    
## Functions


    
### Function `look_for_file_or_directory` {#albow.dialog.FileDialogUtilities.look_for_file_or_directory}



    
> `def look_for_file_or_directory(target, prompt=None, directory=None)`


This function is used to ask the user to locate a file or directory with a specific name
Any directory can be visited, but only files whose last pathname component matches the target are visible
and choosable.


###### Args

**`target`**
:   The file/directory to look for



**`prompt`**
:   The prompt to display



**`directory`**
:    Specifies the directory in which to start browsing.


Returns:        Returns the full pathname of the file or directory chosen, or None if the dialog is cancelled.

    
### Function `request_new_filename` {#albow.dialog.FileDialogUtilities.request_new_filename}



    
> `def request_new_filename(prompt=None, suffix=None, extra_suffixes=None, directory=None, filename=None, pathname=None)`


Presents a dialog for specifying a new file.


###### Args

**`prompt`**
:   The prompt is displayed as a prompt to the user.



**`suffix`**
:   The suffix, if any, will be appended to the filename returned if necessary, and also
        specifies which files can be chosen.



**`extra_suffixes`**
:   The extra_suffixes can be a list of additional suffixes of choosable files.



**`directory`**
:    Specifies the starting directory



**`filename`**
:     The initial contents of the filename box



**`pathname`**
:     Alternatively the pathname can be used to specify both of these together


Returns:    The full pathname of the file chosen, or None if the dialog is cancelled.

    
### Function `request_old_filename` {#albow.dialog.FileDialogUtilities.request_old_filename}



    
> `def request_old_filename(suffixes=None, directory=None)`


Presents a dialog for choosing an existing file.


###### Args

**`suffixes`**
:   The suffixes is a list of filename extensions defining
          the files that can be chosen; if not specified, any file can be chosen.



**`directory`**
:   The directory specifies the directory
           in which to start browsing; if unspecified, the current working directory is used.


Returns:    Returns the full pathname of the file chosen, or None if the dialog is cancelled.




    
# Module `albow.dialog.FileListView` {#albow.dialog.FileListView}







    
## Classes


    
### Class `FileListView` {#albow.dialog.FileListView.FileListView}



> `class FileListView(width, client, **kwds)`


The PaletteView class is an abstract base class for implementing tool palettes and similar things. A PaletteView
displays an array of items which can be selected by clicking, with the selected item being highlighted. There
is provision for scrolling, so that the palette can contain more items than are displayed at one time.

The PaletteView does not maintain the items themselves or keep track of which one is selected; these things
are responsibilities of the subclass.

:param width:
:param client:
:param kwds:


    
#### Ancestors (in MRO)

* [albow.containers.PaletteView.PaletteView](#albow.containers.PaletteView.PaletteView)
* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `draw_item` {#albow.dialog.FileListView.FileListView.draw_item}



    
> `def draw_item(self, surface, item_no, rect)`




    
##### Method `get_selected_name` {#albow.dialog.FileListView.FileListView.get_selected_name}



    
> `def get_selected_name(self)`




    
##### Method `num_items` {#albow.dialog.FileListView.FileListView.num_items}



    
> `def num_items(self)`




    
##### Method `update` {#albow.dialog.FileListView.FileListView.update}



    
> `def update(self)`






    
# Module `albow.dialog.FileOpenDialog` {#albow.dialog.FileOpenDialog}







    
## Classes


    
### Class `FileOpenDialog` {#albow.dialog.FileOpenDialog.FileOpenDialog}



> `class FileOpenDialog(prompt=None, suffixes=None, **kwds)`


The Dialog class provides a convenient container for implementing modal dialogs. Pressing Return or
Enter dismisses the dialog with the value True, and pressing Escape dismisses it with the value False.

See the [`albow.core.Widget`](#albow.core.Widget) ``dismiss()`` and ``present()`` methods


#### Args

**`client`**
:      The widget the dialog is on top of



**`responses`**
:   A list of responses



**`default`**
:     The index to the default response; Default is the first



**`cancel`**
:      The index to the cancel response; Default is None



**kwds:


    
#### Ancestors (in MRO)

* [albow.dialog.FileDialog.FileDialog](#albow.dialog.FileDialog.FileDialog)
* [albow.dialog.Dialog.Dialog](#albow.dialog.Dialog.Dialog)
* [albow.dialog.Modal.Modal](#albow.dialog.Modal.Modal)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.dialog.LookForFileDialog.LookForFileDialog](#albow.dialog.LookForFileDialog.LookForFileDialog)


    
#### Class variables


    
##### Variable `ok_label` {#albow.dialog.FileOpenDialog.FileOpenDialog.ok_label}



    
##### Variable `saving` {#albow.dialog.FileOpenDialog.FileOpenDialog.saving}




    
#### Instance variables


    
##### Variable `pathname` {#albow.dialog.FileOpenDialog.FileOpenDialog.pathname}





    
#### Methods


    
##### Method `double_click_file` {#albow.dialog.FileOpenDialog.FileOpenDialog.double_click_file}



    
> `def double_click_file(self, name)`




    
##### Method `get_pathname` {#albow.dialog.FileOpenDialog.FileOpenDialog.get_pathname}



    
> `def get_pathname(self)`




    
##### Method `item_is_choosable` {#albow.dialog.FileOpenDialog.FileOpenDialog.item_is_choosable}



    
> `def item_is_choosable(self, path)`




    
##### Method `ok_enable` {#albow.dialog.FileOpenDialog.FileOpenDialog.ok_enable}



    
> `def ok_enable(self)`






    
# Module `albow.dialog.FileSaveDialog` {#albow.dialog.FileSaveDialog}







    
## Classes


    
### Class `FileSaveDialog` {#albow.dialog.FileSaveDialog.FileSaveDialog}



> `class FileSaveDialog(prompt=None, suffixes=None, **kwds)`


The Dialog class provides a convenient container for implementing modal dialogs. Pressing Return or
Enter dismisses the dialog with the value True, and pressing Escape dismisses it with the value False.

See the [`albow.core.Widget`](#albow.core.Widget) ``dismiss()`` and ``present()`` methods


#### Args

**`client`**
:      The widget the dialog is on top of



**`responses`**
:   A list of responses



**`default`**
:     The index to the default response; Default is the first



**`cancel`**
:      The index to the cancel response; Default is None



**kwds:


    
#### Ancestors (in MRO)

* [albow.dialog.FileDialog.FileDialog](#albow.dialog.FileDialog.FileDialog)
* [albow.dialog.Dialog.Dialog](#albow.dialog.Dialog.Dialog)
* [albow.dialog.Modal.Modal](#albow.dialog.Modal.Modal)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `default_prompt` {#albow.dialog.FileSaveDialog.FileSaveDialog.default_prompt}



    
##### Variable `ok_label` {#albow.dialog.FileSaveDialog.FileSaveDialog.ok_label}



    
##### Variable `saving` {#albow.dialog.FileSaveDialog.FileSaveDialog.saving}




    
#### Instance variables


    
##### Variable `filename` {#albow.dialog.FileSaveDialog.FileSaveDialog.filename}



    
##### Variable `pathname` {#albow.dialog.FileSaveDialog.FileSaveDialog.pathname}





    
#### Methods


    
##### Method `double_click_file` {#albow.dialog.FileSaveDialog.FileSaveDialog.double_click_file}



    
> `def double_click_file(self, name)`




    
##### Method `get_filename` {#albow.dialog.FileSaveDialog.FileSaveDialog.get_filename}



    
> `def get_filename(self)`




    
##### Method `get_pathname` {#albow.dialog.FileSaveDialog.FileSaveDialog.get_pathname}



    
> `def get_pathname(self)`




    
##### Method `ok` {#albow.dialog.FileSaveDialog.FileSaveDialog.ok}



    
> `def ok(self)`




    
##### Method `ok_enable` {#albow.dialog.FileSaveDialog.FileSaveDialog.ok_enable}



    
> `def ok_enable(self)`




    
##### Method `set_filename` {#albow.dialog.FileSaveDialog.FileSaveDialog.set_filename}



    
> `def set_filename(self, x)`




    
##### Method `update` {#albow.dialog.FileSaveDialog.FileSaveDialog.update}



    
> `def update(self)`






    
# Module `albow.dialog.LookForFileDialog` {#albow.dialog.LookForFileDialog}







    
## Classes


    
### Class `LookForFileDialog` {#albow.dialog.LookForFileDialog.LookForFileDialog}



> `class LookForFileDialog(target, **kwds)`


The Dialog class provides a convenient container for implementing modal dialogs. Pressing Return or
Enter dismisses the dialog with the value True, and pressing Escape dismisses it with the value False.

See the [`albow.core.Widget`](#albow.core.Widget) ``dismiss()`` and ``present()`` methods


#### Args

**`client`**
:      The widget the dialog is on top of



**`responses`**
:   A list of responses



**`default`**
:     The index to the default response; Default is the first



**`cancel`**
:      The index to the cancel response; Default is None



**kwds:


    
#### Ancestors (in MRO)

* [albow.dialog.FileOpenDialog.FileOpenDialog](#albow.dialog.FileOpenDialog.FileOpenDialog)
* [albow.dialog.FileDialog.FileDialog](#albow.dialog.FileDialog.FileDialog)
* [albow.dialog.Dialog.Dialog](#albow.dialog.Dialog.Dialog)
* [albow.dialog.Modal.Modal](#albow.dialog.Modal.Modal)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `target` {#albow.dialog.LookForFileDialog.LookForFileDialog.target}






    
#### Methods


    
##### Method `filter` {#albow.dialog.LookForFileDialog.LookForFileDialog.filter}



    
> `def filter(self, name)`




    
##### Method `item_is_choosable` {#albow.dialog.LookForFileDialog.LookForFileDialog.item_is_choosable}



    
> `def item_is_choosable(self, path)`






    
# Module `albow.dialog.Modal` {#albow.dialog.Modal}







    
## Classes


    
### Class `Modal` {#albow.dialog.Modal.Modal}



> `class Modal(*args, **kwargs)`


Modal is a mixin class for use by widgets that define modal states. It provides default responses for the Enter
and Escape keys and methods that can be used as actions for OK and Cancel buttons.



    
#### Descendants

* [albow.dialog.Dialog.Dialog](#albow.dialog.Dialog.Dialog)


    
#### Class variables


    
##### Variable `cancel_response` {#albow.dialog.Modal.Modal.cancel_response}

Value with which to dismiss a modal dialog when the Escape key is pressed.

    
##### Variable `enter_response` {#albow.dialog.Modal.Modal.enter_response}

Value with which to dismiss a modal dialog when the Return or Enter key is pressed.






    
# Module `albow.input` {#albow.input}

"
This package contains the basic text input widgets.  It supports integer and float input


    
## Sub-modules

* [albow.input.Field](#albow.input.Field)
* [albow.input.FloatField](#albow.input.FloatField)
* [albow.input.IntField](#albow.input.IntField)
* [albow.input.TextEditor](#albow.input.TextEditor)
* [albow.input.TextField](#albow.input.TextField)






    
# Module `albow.input.Field` {#albow.input.Field}







    
## Classes


    
### Class `Field` {#albow.input.Field.Field}



> `class Field(width=None, **kwds)`


Field is an abstract base class for controls that edit a value with a textual representation. It provides
facilities for

- Converting between the text and internal representations of the value,
- For specifying minimum and maximum allowed values, and
- Controlling whether the value is allowed to be empty and what representation to use for an empty value.

A Field can be in two states, _editing_ and _non-editing_. In the non-editing state, the control displays
the value to which it is linked via its `ref` attribute. When the user focuses the control and begins typing,
it switches to the editing state. In this state, the text may be edited but the associated value is not yet
updated. When the `Return`, `Enter` or `Tab key` is pressed, or a mouse click occurs anywhere outside the field,
the value is updated and the control returns to the non-editing state. Updating of the value can also be
forced by calling the `commit()` method.


#### Args

**`width`**
:    The width may be an integer or a string, as for TextEditor. If no width is specified, but a
        value for min and/or max is specified at construction time, the width will be determined from
        the min or max value. If no other way of determining the width is available, it defaults to 100.



**kwds:


    
#### Ancestors (in MRO)

* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.input.TextEditor.TextEditor](#albow.input.TextEditor.TextEditor)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.input.TextField.TextField](#albow.input.TextField.TextField)
* [albow.input.FloatField.FloatField](#albow.input.FloatField.FloatField)
* [albow.input.IntField.IntField](#albow.input.IntField.IntField)


    
#### Class variables


    
##### Variable `editing` {#albow.input.Field.Field.editing}

_Read only_. A boolean which is true when the control is in the editing state.

    
##### Variable `empty` {#albow.input.Field.Field.empty}

Internal value to use when the field is empty.  If set to NotImplemented, the user is not allowed to enter 
an empty value.

    
##### Variable `format` {#albow.input.Field.Field.format}

Format string to use when converting the internal representation to text. See also format_value() below.

    
##### Variable `insertion_point` {#albow.input.Field.Field.insertion_point}



    
##### Variable `max` {#albow.input.Field.Field.max}

Maximum allowable value.  If `None`, no maximum value will be enforced.

    
##### Variable `min` {#albow.input.Field.Field.min}

Minimum allowable value.  If `None`, no minimum value will be enforced.

    
##### Variable `type` {#albow.input.Field.Field.type}

A function for converting from text to the internal representation.  Typically a type object, but 
can be any callable object.




    
#### Methods


    
##### Method `commit` {#albow.input.Field.Field.commit}



    
> `def commit(self)`


When in the editing state, causes the control's value to be updated and places the control
in the non-editing state.

    
##### Method `enter_action` {#albow.input.Field.Field.enter_action}



    
> `def enter_action(self)`




    
##### Method `escape_action` {#albow.input.Field.Field.escape_action}



    
> `def escape_action(self)`




    
##### Method `format_value` {#albow.input.Field.Field.format_value}



    
> `def format_value(self, theValueToFormat)`


This method is called to format the value for display. By default it uses the format string specified by
the format attribute. You can override this method to format the value in a different way.


###### Args

**`theValueToFormat`**
:    The value


**`Returns`** :&ensp; `The` `formatted` `value`
:   &nbsp;



    
##### Method `get_text` {#albow.input.Field.Field.get_text}



    
> `def get_text(self)`






    
# Module `albow.input.FloatField` {#albow.input.FloatField}







    
## Classes


    
### Class `FloatField` {#albow.input.FloatField.FloatField}



> `class FloatField(width=None, **kwds)`


A control for editing values of type float.


#### Args

**`width`**
:    The width may be an integer or a string, as for TextEditor. If no width is specified, but a
        value for min and/or max is specified at construction time, the width will be determined from
        the min or max value. If no other way of determining the width is available, it defaults to 100.



**kwds:


    
#### Ancestors (in MRO)

* [albow.input.Field.Field](#albow.input.Field.Field)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.input.TextEditor.TextEditor](#albow.input.TextEditor.TextEditor)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.input.IntField` {#albow.input.IntField}







    
## Classes


    
### Class `IntField` {#albow.input.IntField.IntField}



> `class IntField(width=None, **kwds)`


A control for editing values of type int.


#### Args

**`width`**
:    The width may be an integer or a string, as for TextEditor. If no width is specified, but a
        value for min and/or max is specified at construction time, the width will be determined from
        the min or max value. If no other way of determining the width is available, it defaults to 100.



**kwds:


    
#### Ancestors (in MRO)

* [albow.input.Field.Field](#albow.input.Field.Field)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.input.TextEditor.TextEditor](#albow.input.TextEditor.TextEditor)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.input.TextEditor` {#albow.input.TextEditor}







    
## Classes


    
### Class `TextEditor` {#albow.input.TextEditor.TextEditor}



> `class TextEditor(width, upper=None, **kwds)`


A TextEditor provides simple single-line text editing.  Typed characters are inserted into the text, and
characters are deleted using `Delete` or `Backspace`.  Clicking on the text field gives it the keyboard focus
and sets the insertion point.  Pressing the Tab key moves to the next widget that has a tab stop.

**Note:** 
There is currently no support for selecting or copying and pasting text.

The height is determined by the height of a line of text in the font in effect at construction time.


#### Args

**`width`**
:    The width can be either an integer or a string.  If an integer, it specifies the width in
        pixels; if a string, the widget is made just wide enough to contain the given text.



**`upper`**
:    If `True` then upper-case the next; If `False` or `None` then we keep out mitts of the text ;-)



**kwds:


    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.input.Field.Field](#albow.input.Field.Field)


    
#### Class variables


    
##### Variable `enterAction` {#albow.input.TextEditor.TextEditor.enterAction}

**TODO:** 
A function of no arguments to be called when Return or Enter is pressed. If not specified, `Return` and `Enter` 
key events are passed to the parent widget.


    
##### Variable `escapeAction` {#albow.input.TextEditor.TextEditor.escapeAction}

**TODO:** 
A function of no arguments to be called when `Escape` is pressed. If not specified, Escape key events are 
passed to the parent widget.


    
##### Variable `insertionPoint` {#albow.input.TextEditor.TextEditor.insertionPoint}

The current position of the insertion point. May be set to None to position it at the end of the text.

    
##### Variable `text` {#albow.input.TextEditor.TextEditor.text}

The current text, provided the get_text and set_text methods have not been overridden.

    
##### Variable `upper` {#albow.input.TextEditor.TextEditor.upper}

If true, text typed into the field is forced to upper case.




    
#### Methods


    
##### Method `allow_char` {#albow.input.TextEditor.TextEditor.allow_char}



    
> `def allow_char(self, c)`


This method meant to be overriden

Called to determine whether typing the character c into the text editor should be allowed. The default
implementation returns true for all characters.


###### Args

**`c`**
:   The character to determine if allowed


**`Returns`** :&ensp;`If` `allowed` `True`, `else` `false`
:   &nbsp;



    
##### Method `change_text` {#albow.input.TextEditor.TextEditor.change_text}



    
> `def change_text(self, text)`




    
##### Method `get_text` {#albow.input.TextEditor.TextEditor.get_text}



    
> `def get_text(self)`




    
##### Method `get_text_and_insertion_point` {#albow.input.TextEditor.TextEditor.get_text_and_insertion_point}



    
> `def get_text_and_insertion_point(self)`




    
##### Method `insert_char` {#albow.input.TextEditor.TextEditor.insert_char}



    
> `def insert_char(self, c)`




    
##### Method `mouse_down` {#albow.input.TextEditor.TextEditor.mouse_down}



    
> `def mouse_down(self, e)`




    
##### Method `move_insertion_point` {#albow.input.TextEditor.TextEditor.move_insertion_point}



    
> `def move_insertion_point(self, d)`




    
##### Method `set_text` {#albow.input.TextEditor.TextEditor.set_text}



    
> `def set_text(self, theNewText)`


Internally, the widget uses these methods to access the text being edited. By default they access text held 
in a private attribute. By overriding them, you can arrange for the widget to edit text being held 
somewhere else.


###### Args

theNewText:



    
# Module `albow.input.TextField` {#albow.input.TextField}







    
## Classes


    
### Class `TextField` {#albow.input.TextField.TextField}



> `class TextField(width=None, **kwds)`


A control for editing values of type str.


#### Args

**`width`**
:    The width may be an integer or a string, as for TextEditor. If no width is specified, but a
        value for min and/or max is specified at construction time, the width will be determined from
        the min or max value. If no other way of determining the width is available, it defaults to 100.



**kwds:


    
#### Ancestors (in MRO)

* [albow.input.Field.Field](#albow.input.Field.Field)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.input.TextEditor.TextEditor](#albow.input.TextEditor.TextEditor)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.layout` {#albow.layout}

"
this package contains the main and support classes for the layout widgets


    
## Sub-modules

* [albow.layout.Column](#albow.layout.Column)
* [albow.layout.Frame](#albow.layout.Frame)
* [albow.layout.Grid](#albow.layout.Grid)
* [albow.layout.Row](#albow.layout.Row)
* [albow.layout.RowOrColumn](#albow.layout.RowOrColumn)






    
# Module `albow.layout.Column` {#albow.layout.Column}







    
## Classes


    
### Class `Column` {#albow.layout.Column.Column}



> `class Column(items, height=None, **kwds)`


A Column is a container widget that arranges its contents in a vertical column. In an
OpenGL window, it may contain 3D subwidgets.

**Note:** 
The layout is only performed when the widget is initially created; it is not updated if you add or remove
widgets later or change their sizes.

Specify the following as keyword: value pairs in kwds

- align:
    The widgets in items are added as subwidgets and arranged vertically with spacing pixels between.
    Horizontal alignment is controlled by align, which is one of 'l', 'c' or 'r' for left, centre or right.

- spacing:  The spacing between the widgets in pixels

- equalize:
    If equalize contains 'w', the widths of all the items are made equal to the widest one, and 'lr' is
    added to their anchor properties. If equalize contains 'h', the heights of all the items are
    made equal to the tallest one.

- expand:  The index of the widget in the items list



#### Args

**`items`**
:    The widgets to add as items



**`height`**
:   If a height is specified, then expand may be a widget or an index into the items, and the specified
        widget has its height adjusted to fill the remaining space. Otherwise, the initial size of the
        Column is calculated from its contents.



**kwds:


    
#### Ancestors (in MRO)

* [albow.layout.RowOrColumn.RowOrColumn](#albow.layout.RowOrColumn.RowOrColumn)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.table.TableView.TableView](#albow.table.TableView.TableView)







    
# Module `albow.layout.Frame` {#albow.layout.Frame}







    
## Classes


    
### Class `Frame` {#albow.layout.Frame.Frame}



> `class Frame(client, border_spacing=None, **kwds)`


A Frame is a container widget that adds a border around a client widget at a specified distance.


#### Args

**`client`**
:    The widget to wrap



**`border_spacing`**
:    Distance between the edges of the client and the border line.



**kwds:


    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.layout.Grid` {#albow.layout.Grid}







    
## Classes


    
### Class `Grid` {#albow.layout.Grid.Grid}



> `class Grid(rows, row_spacing=10, column_spacing=10, **kwds)`


The Widget class is the base class for all widgets. A widget occupies a rectangular area of the PyGame screen
to which all drawing in it is clipped, and it may receive mouse and keyboard events. A widget may also
contain subwidgets.

**Note:** 
Due to a limitation of PyGame subsurfaces, a widget's rectangle must be entirely contained within that of
its parent widget. An exception will occur if this is violated.

- Reading the following attributes retrieves the corresponding values from the widget's rect.
- Assigning to them changes the size and position of the widget.
- Additionally, if the size of the widget is changed via these
  attributes, the size and position of its subwidgets is updated according to each subwidget's anchor attribute.

    <pre>
    left, right, top, bottom, width, height, size,
    topleft, topright, bottomleft, bottomright,
    midleft, midright, midtop, midbottom,
    center, centerx, centery
    </pre>

This does not happen if the rect is modified directly.

Creates a new widget, initially without any parent. If a rect is given, it specifies the new widget's initial s
ize and position relative to its parent.


#### Args

**`rect`**
:     A PyGame rectangle defining the portion of the parent widget's coordinate system occupied by the             widget. Modifying this rectangle changes the widget's size and position.



**`**kwds`**
:   Additional attributes specified as key-value pairs




    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.layout.Row` {#albow.layout.Row}







    
## Classes


    
### Class `Row` {#albow.layout.Row.Row}



> `class Row(items, width=None, **kwds)`


A Row is a container widget that arranges its contents in a horizontal row. In an OpenGL window,
it may contain 3D subwidgets.

**Note:** 
The layout is only performed when the widget is initially created; it is not updated if you add or remove
widgets later or change their sizes.


#### Args

**`items`**
:    The widgets to add as items



**`width`**
:    If a width is specified, then expand may be a widget or an index into the items, and the


specified widget has its width adjusted to fill the remaining space. Otherwise, the initial size
of the Row is calculated from its contents.

**kwds:


    
#### Ancestors (in MRO)

* [albow.layout.RowOrColumn.RowOrColumn](#albow.layout.RowOrColumn.RowOrColumn)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.layout.RowOrColumn` {#albow.layout.RowOrColumn}







    
## Classes


    
### Class `RowOrColumn` {#albow.layout.RowOrColumn.RowOrColumn}



> `class RowOrColumn(size, items, kwds)`



#### Args

size:
items:
kwds:


    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.layout.Column.Column](#albow.layout.Column.Column)
* [albow.layout.Row.Row](#albow.layout.Row.Row)


    
#### Class variables


    
##### Variable `align_map` {#albow.layout.RowOrColumn.RowOrColumn.align_map}



    
##### Variable `axis` {#albow.layout.RowOrColumn.RowOrColumn.axis}



    
##### Variable `axis_anchors` {#albow.layout.RowOrColumn.RowOrColumn.axis_anchors}



    
##### Variable `crossways` {#albow.layout.RowOrColumn.RowOrColumn.crossways}



    
##### Variable `d` {#albow.layout.RowOrColumn.RowOrColumn.d}



    
##### Variable `longways` {#albow.layout.RowOrColumn.RowOrColumn.longways}



    
##### Variable `minor_axis` {#albow.layout.RowOrColumn.RowOrColumn.minor_axis}






    
#### Methods


    
##### Method `equalize_widgets` {#albow.layout.RowOrColumn.RowOrColumn.equalize_widgets}



    
> `def equalize_widgets(self, items, mode)`






    
# Module `albow.legacyReferences` {#albow.legacyReferences}







    
## Classes


    
### Class `AttrRef` {#albow.legacyReferences.AttrRef}



> `class AttrRef(obj, attr)`


AttrRef is here for backwards compatibility.
New code should use references.Ref instead.







    
#### Methods


    
##### Method `get` {#albow.legacyReferences.AttrRef.get}



    
> `def get(self)`




    
##### Method `set` {#albow.legacyReferences.AttrRef.set}



    
> `def set(self, x)`




    
### Class `ItemRef` {#albow.legacyReferences.ItemRef}



> `class ItemRef(obj, item)`


ItemRef is here for backwards compatibility.
New code should use references.Ref instead.







    
#### Methods


    
##### Method `get` {#albow.legacyReferences.ItemRef.get}



    
> `def get(self)`




    
##### Method `set` {#albow.legacyReferences.ItemRef.set}



    
> `def set(self, x)`






    
# Module `albow.media` {#albow.media}

The media module provides some facilities for handling music. Individual pieces of music can be

- started
- stopped

`PlayLists` can be

- constructed
- played sequentially
- played randomly.

There are also some control and dialog classes available for setting music-related options.


    
## Sub-modules

* [albow.media.EnableMusicControl](#albow.media.EnableMusicControl)
* [albow.media.MusicOptionsDialog](#albow.media.MusicOptionsDialog)
* [albow.media.MusicUtilities](#albow.media.MusicUtilities)
* [albow.media.MusicVolumeControl](#albow.media.MusicVolumeControl)
* [albow.media.PlayList](#albow.media.PlayList)
* [albow.media.Sound](#albow.media.Sound)






    
# Module `albow.media.EnableMusicControl` {#albow.media.EnableMusicControl}







    
## Classes


    
### Class `EnableMusicControl` {#albow.media.EnableMusicControl.EnableMusicControl}



> `class EnableMusicControl(**kwds)`


A control for enabling and disabling the playing of music by the [`albow.media.MusicUtilities`](#albow.media.MusicUtilities) module.

Creates a new widget, initially without any parent. If a rect is given, it specifies the new widget's initial s
ize and position relative to its parent.


#### Args

**`rect`**
:     A PyGame rectangle defining the portion of the parent widget's coordinate system occupied by the             widget. Modifying this rectangle changes the widget's size and position.



**`**kwds`**
:   Additional attributes specified as key-value pairs




    
#### Ancestors (in MRO)

* [albow.widgets.CheckBox.CheckBox](#albow.widgets.CheckBox.CheckBox)
* [albow.widgets.CheckControl.CheckControl](#albow.widgets.CheckControl.CheckControl)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.widgets.CheckWidget.CheckWidget](#albow.widgets.CheckWidget.CheckWidget)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `get_value` {#albow.media.EnableMusicControl.EnableMusicControl.get_value}



    
> `def get_value(self)`




    
##### Method `set_value` {#albow.media.EnableMusicControl.EnableMusicControl.set_value}



    
> `def set_value(self, newState)`






    
# Module `albow.media.MusicOptionsDialog` {#albow.media.MusicOptionsDialog}







    
## Classes


    
### Class `MusicOptionsDialog` {#albow.media.MusicOptionsDialog.MusicOptionsDialog}



> `class MusicOptionsDialog()`


A simple dialog for controlling music-playing options. Incorporates an
[`albow.media.EnableMusicControl`](#albow.media.EnableMusicControl) and an [`albow.media.MusicVolumeControl`](#albow.media.MusicVolumeControl).


#### Args

**`client`**
:      The widget the dialog is on top of



**`responses`**
:   A list of responses



**`default`**
:     The index to the default response; Default is the first



**`cancel`**
:      The index to the cancel response; Default is None



**kwds:


    
#### Ancestors (in MRO)

* [albow.dialog.Dialog.Dialog](#albow.dialog.Dialog.Dialog)
* [albow.dialog.Modal.Modal](#albow.dialog.Modal.Modal)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `ok` {#albow.media.MusicOptionsDialog.MusicOptionsDialog.ok}



    
> `def ok(self)`






    
# Module `albow.media.MusicUtilities` {#albow.media.MusicUtilities}





    
## Variables


    
### Variable `change_delay` {#albow.media.MusicUtilities.change_delay}

Time in seconds between stopping the previously playing music and starting the next piece of music.

    
### Variable `fadeout_time` {#albow.media.MusicUtilities.fadeout_time}

Time in seconds over which the currently playing music is faded out when stopping or changing to a different
piece of music.



    
## Classes


    
### Class `MusicUtilities` {#albow.media.MusicUtilities.MusicUtilities}



> `class MusicUtilities(*args, **kwargs)`









    
#### Static methods


    
##### `Method change_music` {#albow.media.MusicUtilities.MusicUtilities.change_music}



    
> `def change_music(new_music, repeat=False)`


Fade out any currently playing music and start playing the given
music file

    
##### `Method change_playlist` {#albow.media.MusicUtilities.MusicUtilities.change_playlist}



    
> `def change_playlist(new_playlist)`


Fade out any currently playing music and start playing from the given
playlist.

    
##### `Method get_current_playlist` {#albow.media.MusicUtilities.MusicUtilities.get_current_playlist}



    
> `def get_current_playlist()`




    
##### `Method get_music` {#albow.media.MusicUtilities.MusicUtilities.get_music}



    
> `def get_music(*names, **kwds)`



###### Args

*names:

**`**kwds`**
:   Keyword/Value pairs passed along


Returns:  The full pathname of a music file from the `music` resource subdirectory.

    
##### `Method get_music_enabled` {#albow.media.MusicUtilities.MusicUtilities.get_music_enabled}



    
> `def get_music_enabled()`


**`Returns`** :&ensp; `Returns` ``True`` `if` `music` `is` `currently` `enabled`, `else` ``False``
:   &nbsp;



    
##### `Method get_playlist` {#albow.media.MusicUtilities.MusicUtilities.get_playlist}



    
> `def get_playlist(*names, **kwds)`



###### Args

*names:

**`**kwds`**
:   The _random_ and _repeat_ keyword/value pairs are passed on to the `PlayList` constructor.


Returns: Returns a `PlayList` constructed from a resource consisting of a directory of music files.

    
##### `Method jog_music` {#albow.media.MusicUtilities.MusicUtilities.jog_music}



    
> `def jog_music()`


If no music is currently playing, start playing the next item
from the current playlist.

    
##### `Method music_end` {#albow.media.MusicUtilities.MusicUtilities.music_end}



    
> `def music_end()`




    
##### `Method set_music_enabled` {#albow.media.MusicUtilities.MusicUtilities.set_music_enabled}



    
> `def set_music_enabled(state)`


Enables or disables music.

**Note:** 
To work around a bug in the pygame music system, disabling music will cause the currently playing
music to be started again from the beginning when music is re-enabled.


###### Args

**`state`**
:     The new state



    
##### `Method start_next_music` {#albow.media.MusicUtilities.MusicUtilities.start_next_music}



    
> `def start_next_music()`


Start playing the next item from the current playlist immediately.




    
# Module `albow.media.MusicVolumeControl` {#albow.media.MusicVolumeControl}







    
## Classes


    
### Class `MusicVolumeControl` {#albow.media.MusicVolumeControl.MusicVolumeControl}



> `class MusicVolumeControl(**kwds)`


A control for adjusting the volume of music played by the music module.

Creates a new widget, initially without any parent. If a rect is given, it specifies the new widget's initial s
ize and position relative to its parent.


#### Args

**`rect`**
:     A PyGame rectangle defining the portion of the parent widget's coordinate system occupied by the             widget. Modifying this rectangle changes the widget's size and position.



**`**kwds`**
:   Additional attributes specified as key-value pairs




    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `mouse_down` {#albow.media.MusicVolumeControl.MusicVolumeControl.mouse_down}



    
> `def mouse_down(self, e)`




    
##### Method `mouse_drag` {#albow.media.MusicVolumeControl.MusicVolumeControl.mouse_drag}



    
> `def mouse_drag(self, e)`






    
# Module `albow.media.PlayList` {#albow.media.PlayList}







    
## Classes


    
### Class `PlayList` {#albow.media.PlayList.PlayList}



> `class PlayList(items, random=False, repeat=False)`


A collection of music filenames to be played sequentially or
randomly. If random is true, items will be played in a random order.
If repeat is true, the list will be repeated indefinitely, otherwise
each item will only be played once.

Constructs a PlayList from a list of music file pathnames.


#### Args

**`items`**
:    Music file pathnames



**`random`**
:   The new random state



**`repeat`**
:   The new repeat state






    
#### Class variables


    
##### Variable `random` {#albow.media.PlayList.PlayList.random}

If true, items will be played in a random order. Otherwise, they will be played in the order they were supplied 
to the constructor.

    
##### Variable `repeat` {#albow.media.PlayList.PlayList.repeat}

If true, the list will be repeated indefinitely. Otherwise, each item will only be played once.




    
#### Methods


    
##### Method `next` {#albow.media.PlayList.PlayList.next}



    
> `def next(self)`


Returns the next item to be played.



    
# Module `albow.media.Sound` {#albow.media.Sound}

The sound module exports  utility functions related to sound. These functions have the property that
if sound support is not available, they do nothing, allowing an application to continue without sound.




    
## Functions


    
### Function `pause_sound` {#albow.media.Sound.pause_sound}



    
> `def pause_sound()`


Pauses all sound channels. Equivalent to `pygame.mixer.pause()`.

    
### Function `resume_sound` {#albow.media.Sound.resume_sound}



    
> `def resume_sound()`


Resumes channels previously paused by [`pause_sound()`](#albow.media.Sound.pause_sound). Equivalent to `pygame.mixer.unpause().`

    
### Function `stop_sound` {#albow.media.Sound.stop_sound}



    
> `def stop_sound()`


Stops all sound channels. Equivalent to `pygame.mixer.stop()`.




    
# Module `albow.menu` {#albow.menu}

This package contains the main and support classes for the Menu widgets


    
## Sub-modules

* [albow.menu.Menu](#albow.menu.Menu)
* [albow.menu.MenuBar](#albow.menu.MenuBar)
* [albow.menu.MenuItem](#albow.menu.MenuItem)






    
# Module `albow.menu.Menu` {#albow.menu.Menu}







    
## Classes


    
### Class `Menu` {#albow.menu.Menu.Menu}



> `class Menu(title, items, **kwds)`


The Menu class provides a drop-down command menu for use with a MenuBar. It can also be used on its
own as a pop-up menu of selectable items.

#### Using Menus


There are two ways that a Menu can be used: as a drop-down menu in a menu bar, or as a stand-alone pop-up menu.

- To use it as a drop-down menu, simply add it to the menus list of a MenuBar. The menu bar takes care of showing
and interacting with the menu automatically.

- To use it as a pop-up menu, you will need to call the present() method, and possibly the find_item_for_key()
and/or invoke_command() methods yourself

#### Menu item specifications


When creating the menu, items are specified as a list of tuples:

``(text, command_name)``

where ``text`` is the title to be displayed for the item, optionally followed by a slash and a key
combination specifier.

A key combination specifier consists of a single printable ASCII character, optionally preceded by one or more of
the following modifiers:

    Character   Key
    ^           Shift
    @           Alt or Option

The command_name is an internal name used to associate the item with handling methods. Two method names are
derived from the command name: a handler method (suffixed with ``_cmd``) and an enabling method
(suffixed with ``_enabled``).
See `albow.menu.MenuBar` for details of how these methods are used.

An empty tuple may be used to create a separator between groups of menu items.

#### Example

```python

file_menu = Menu('File', [
    ('Open/O', 'open'),
    (),
    ('Save/S', 'save'),
    (Save As/^S', 'save_as')
])

```

Creates a Menu with the specified title and item list. The title is not displayed in the menu itself,
but is used when the menu is attached to a MenuBar.


#### Args

**`title`**
:    The menu title



**`items`**
:    The menu items


**kwds:


    
#### Ancestors (in MRO)

* [albow.dialog.Dialog.Dialog](#albow.dialog.Dialog.Dialog)
* [albow.dialog.Modal.Modal](#albow.dialog.Modal.Modal)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `disabled_color` {#albow.menu.Menu.Menu.disabled_color}

The color with which disabled menu items are displayed




    
#### Methods


    
##### Method `command_is_enabled` {#albow.menu.Menu.Menu.command_is_enabled}



    
> `def command_is_enabled(self, item, focus)`




    
##### Method `find_enabled_item` {#albow.menu.Menu.Menu.find_enabled_item}



    
> `def find_enabled_item(self, e)`




    
##### Method `find_item_for_key` {#albow.menu.Menu.Menu.find_item_for_key}



    
> `def find_item_for_key(self, theEvent)`


Given a key event, finds a matching enabled item and returns its index (0-based).


###### Args

**`theEvent`**
:   The key event to match up against


Returns:  Returns -1 if no matching item is found or the matching item is not enabled.

    
##### Method `get_command` {#albow.menu.Menu.Menu.get_command}



    
> `def get_command(self, i)`




    
##### Method `invoke_item` {#albow.menu.Menu.Menu.invoke_item}



    
> `def invoke_item(self, theCommandIndex)`


Locates and calls a command handler for the item with the given index (0-based). Does nothing if
the index is -1.

**Note:** 
Does not check whether the item is enabled.


###### Args

**`theCommandIndex`**
:   The command handler index



    
##### Method `mouse_drag` {#albow.menu.Menu.Menu.mouse_drag}



    
> `def mouse_drag(self, e)`




    
##### Method `mouse_move` {#albow.menu.Menu.Menu.mouse_move}



    
> `def mouse_move(self, e)`




    
##### Method `mouse_up` {#albow.menu.Menu.Menu.mouse_up}



    
> `def mouse_up(self, e)`




    
##### Method `show` {#albow.menu.Menu.Menu.show}



    
> `def show(self, client, pos)`


:param client:
:param pos:
:return:



    
# Module `albow.menu.MenuBar` {#albow.menu.MenuBar}







    
## Classes


    
### Class `MenuBar` {#albow.menu.MenuBar.MenuBar}



> `class MenuBar(menus=None, width=0, **kwds)`


The MenuBar class works in conjunction with the Menu class to provide a set of drop-down menus.

A menu bar displays the titles of its attached menus in a horizontal row. Clicking on a menu title causes
the associated menu to be displayed, allowing an item to be selected from it.

Menu items are linked to handler methods via command names. When a menu item is invoked, a search is made
for a method whose name is the item's command name with ``_cmd`` appended. The search starts at the widget
having the keyboard focus and proceeds up towards to the root widget.

Menu items can be enabled or disabled. Whether an item is enabled is determined by searching for an enabling
method whose name is the command name with ``_enabled`` appended. The search is made along the same path as
the search for a handler method. If an enabling method is found, it is called and its boolean result
determines whether the item is enabled. If no enabling method is found, the item defaults to being enabled.

A menu item can also be associated with a key combination that includes the platform's standard menu
command modifier key (Command on Mac, Control on other platforms). For this to work, the MenuBar must be
attached to the menu_bar property of another widget and that widget must be somewhere on the path from
the root widget to the widget having the keyboard focus.

**Note:** 
Menu command key events are intercepted while being dispatched from the root down to the
focus widget.  Thus, menu commands will take precedence over any handling of the same events in key_down
methods.

**Tip:&ensp;See Also:** 
- Menu for details of creating menu items and associating them with command names and key combinations.
- `albow.core.Widget.menu_bar` for attaching the menu bar to a widget.

Creates a menu bar. The height defaults to the font height.


#### Args

**`menus`**
:    The list of menus to include in the menubar



**`width`**
:    If you don't specify a width, it will be set automatically when the menu bar is assigned to


the menu_bar property of a widget.

**kwds:


    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `menus` {#albow.menu.MenuBar.MenuBar.menus}

A list of [`albow.menu.Menu`](#albow.menu.Menu) instances




    
#### Methods


    
##### Method `get_menus` {#albow.menu.MenuBar.MenuBar.get_menus}



    
> `def get_menus(self)`




    
##### Method `handle_command_key` {#albow.menu.MenuBar.MenuBar.handle_command_key}



    
> `def handle_command_key(self, e)`




    
##### Method `mouse_down` {#albow.menu.MenuBar.MenuBar.mouse_down}



    
> `def mouse_down(self, e)`




    
##### Method `set_menus` {#albow.menu.MenuBar.MenuBar.set_menus}



    
> `def set_menus(self, x)`




    
##### Method `show_menu` {#albow.menu.MenuBar.MenuBar.show_menu}



    
> `def show_menu(self, menu, x)`






    
# Module `albow.menu.MenuItem` {#albow.menu.MenuItem}







    
## Classes


    
### Class `MenuItem` {#albow.menu.MenuItem.MenuItem}



> `class MenuItem(text='', command=None)`







    
#### Class variables


    
##### Variable `alt` {#albow.menu.MenuItem.MenuItem.alt}



    
##### Variable `cmd_name` {#albow.menu.MenuItem.MenuItem.cmd_name}



    
##### Variable `enabled` {#albow.menu.MenuItem.MenuItem.enabled}



    
##### Variable `keycode` {#albow.menu.MenuItem.MenuItem.keycode}



    
##### Variable `keyname` {#albow.menu.MenuItem.MenuItem.keyname}



    
##### Variable `option_name` {#albow.menu.MenuItem.MenuItem.option_name}



    
##### Variable `shift` {#albow.menu.MenuItem.MenuItem.shift}








    
# Module `albow.openGL` {#albow.openGL}

Albow can be used in an OpenGL environment. To do this, create an OpenGL display surface
(using pygame.display.set_mode() with OPENGL in the flags) and pass it to the constructor of your root
widget. You can then add widgets derived from GLViewport to provide 3D drawing areas, as well as ordinary
2D widgets.

There are a few things to be aware of when mixing 2D and 3D widgets. When using OpenGL, Albow distinguishes three kinds
of widgets:

1. 3D widgets
    - [GLViewport](GLViewport)
    - [GLOrtho](albow.openGL.GLOrtho)
    - [GLPerspective](albow.openGL.GLPerspective)
    - Classes derived from them.

2. 2D widgets -- most other Albow widgets. These are rendered to a temporary surface which is then transferred
    to the screen using `glDrawPixels`.

3. Container widgets -- used for laying out other widgets. By default these are Row, Column, Grid and classes
    derived from them. The root widget is also considered a container widget.
    Container widgets and 3D widgets can have any kind of widget as a subwidget, but 2D widgets can only
    contain other 2D widgets.

You can turn any 2D widget into a container widget by setting its is_gl_container property to true. However,
when you do this, no drawing is performed for the widget itself -- its `bg_color` and `border` properties are
ignored, and its `draw()` method is never called.

You can also turn a container widget back into an ordinary 2D widget by setting its `is_gl_container` property
to `False`. You might want to do this, for example, to give a Row of buttons a background or border.

Something to keep in mind is that drawing on 2D surfaces and transferring them to an OpenGL window is usually
much slower than drawing directly with OpenGL. So if you want high performance, try to keep the window area
covered by 2D widgets to a minimum.


    
## Sub-modules

* [albow.openGL.GLOrtho](#albow.openGL.GLOrtho)
* [albow.openGL.GLPerspective](#albow.openGL.GLPerspective)
* [albow.openGL.GLSurface](#albow.openGL.GLSurface)
* [albow.openGL.GLViewport](#albow.openGL.GLViewport)






    
# Module `albow.openGL.GLOrtho` {#albow.openGL.GLOrtho}







    
## Classes


    
### Class `GLOrtho` {#albow.openGL.GLOrtho.GLOrtho}



> `class GLOrtho(rect=None, xmin=-1, xmax=1, ymin=-1, ymax=1, near=-1, far=1, **kwds)`


GLOrtho provides an OpenGL drawing area with an orthographic projection.

Using a GLOrtho widget is the same as using a GLViewport, except that you do not need to
provide a `setup_projection()` method.

------

------

Creates a GLOrtho instance with the given initial values for its projection parameters.


#### Args

**`rect`**
:     A pygame Rect



**`xmin`**
:     Specify the coordinates for the left vertical clipping planes.



**`xmax`**
:     Specify the coordinates for the right vertical clipping planes.



**`ymin`**
:     Specify the coordinates for the bottom horizontal clipping planes.



**`ymax`**
:     Specify the coordinates for the top horizontal clipping planes.



**`near`**
:     Specify the distances to the nearer clipping planes.
    These distances are negative if the plane is to be behind the viewer.



**`far`**
:      Specify the distances to the depth clipping planes.
    These distances are negative if the plane is to be behind the viewer.



**kwds:


    
#### Ancestors (in MRO)

* [albow.openGL.GLViewport.GLViewport](#albow.openGL.GLViewport.GLViewport)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.demo.openGL.OrthoDemo.OrthoDemo](#albow.demo.openGL.OrthoDemo.OrthoDemo)







    
# Module `albow.openGL.GLPerspective` {#albow.openGL.GLPerspective}







    
## Classes


    
### Class `GLPerspective` {#albow.openGL.GLPerspective.GLPerspective}



> `class GLPerspective(rect=None, fovy=20, near=0.1, far=1000, **kwds)`


[`GLPerspective`](#albow.openGL.GLPerspective.GLPerspective) provides an OpenGL drawing area with a perspective projection.

Using a GLPerspective widget is the same as using a `GLViewport`, except that you do not need to provide
a `setup_projection()` method.

Creates a GLPerspective instance with the given initial values for its projection parameters.

The projection parameters, as used by `gluPerspective()`. You can change these to dynamically modify
the projection. The aspect ratio is calculated automatically from the widget dimensions.


#### Args

rect:

fovy:

near:

far:

**kwds:


    
#### Ancestors (in MRO)

* [albow.openGL.GLViewport.GLViewport](#albow.openGL.GLViewport.GLViewport)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.demo.openGL.PerspectiveDemo.PerspectiveDemo](#albow.demo.openGL.PerspectiveDemo.PerspectiveDemo)







    
# Module `albow.openGL.GLSurface` {#albow.openGL.GLSurface}







    
## Classes


    
### Class `GLSurface` {#albow.openGL.GLSurface.GLSurface}



> `class GLSurface(display, rect)`










    
#### Methods


    
##### Method `blit` {#albow.openGL.GLSurface.GLSurface.blit}



    
> `def blit(self, src, dst=(0, 0), area=None, flags=0)`




    
##### Method `fill` {#albow.openGL.GLSurface.GLSurface.fill}



    
> `def fill(self, color, rect=None, flags=0)`




    
##### Method `get_height` {#albow.openGL.GLSurface.GLSurface.get_height}



    
> `def get_height(self)`




    
##### Method `get_rect` {#albow.openGL.GLSurface.GLSurface.get_rect}



    
> `def get_rect(self)`




    
##### Method `get_size` {#albow.openGL.GLSurface.GLSurface.get_size}



    
> `def get_size(self)`




    
##### Method `get_width` {#albow.openGL.GLSurface.GLSurface.get_width}



    
> `def get_width(self)`




    
##### Method `gl_clear` {#albow.openGL.GLSurface.GLSurface.gl_clear}



    
> `def gl_clear(self, bg)`




    
##### Method `gl_enter` {#albow.openGL.GLSurface.GLSurface.gl_enter}



    
> `def gl_enter(self)`




    
##### Method `gl_exit` {#albow.openGL.GLSurface.GLSurface.gl_exit}



    
> `def gl_exit(self)`




    
##### Method `gl_flush` {#albow.openGL.GLSurface.GLSurface.gl_flush}



    
> `def gl_flush(self)`




    
##### Method `gl_set_viewport` {#albow.openGL.GLSurface.GLSurface.gl_set_viewport}



    
> `def gl_set_viewport(self)`




    
##### Method `subsurface` {#albow.openGL.GLSurface.GLSurface.subsurface}



    
> `def subsurface(self, rect)`






    
# Module `albow.openGL.GLViewport` {#albow.openGL.GLViewport}







    
## Classes


    
### Class `GLViewport` {#albow.openGL.GLViewport.GLViewport}



> `class GLViewport(rect=None, **kwds)`


A [`GLViewport`](#albow.openGL.GLViewport.GLViewport) provides basic OpenGL drawing and input handling facilities.

When using 'GLViewport' you are responsible for setting up the projection matrix. For most applications
you will probably find it more convenient to use [`albow.openGL.GLOrtho`](#albow.openGL.GLOrtho) or [`albow.openGL.GLPerspective`](#albow.openGL.GLPerspective).

**Mouse Event Handling**

Mouse events passed to the mouse handling methods of a GLViewport have an additional attribute called
ray. This is a pair of points __((x1, y1, z1), (x2, y2, z2))__ obtained by projecting the mouse coordinates
onto the near and far planes respectively.

The following methods implement the default drawing mechanism.

- `gl_draw_viewport`
- `setup_matrices`

You can optionally override them to gain more control over the process.


    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.openGL.GLOrtho.GLOrtho](#albow.openGL.GLOrtho.GLOrtho)
* [albow.openGL.GLPerspective.GLPerspective](#albow.openGL.GLPerspective.GLPerspective)





    
#### Methods


    
##### Method `augment_mouse_event` {#albow.openGL.GLViewport.GLViewport.augment_mouse_event}



    
> `def augment_mouse_event(self, event)`


This method is used to add the ray attribute to a mouse event before calling the corresponding handler.
Usually it is called automatically, but you may want to call it yourself if you receive a mouse event by
some means other than the usual channels. Note: This method calls the matrix setup methods, and changes
the projection and modelview matrices as a side effect.


###### Args

**`event`**
:    The event to augment


**`Returns`** :&ensp; `a` `modified` `event`
:   &nbsp;



    
##### Method `gl_draw` {#albow.openGL.GLViewport.GLViewport.gl_draw}



    
> `def gl_draw(self)`


This method is called after the projection and model-view matrices have been set up. All OpenGL attributes
are saved before calling this method and restored afterwards, so you can freely change OpenGL state here
without affecting any other [`GLViewport`](#albow.openGL.GLViewport.GLViewport)s.

    
##### Method `gl_draw_self` {#albow.openGL.GLViewport.GLViewport.gl_draw_self}



    
> `def gl_draw_self(self, gl_surface)`



###### Args

gl_surface:
Returns:

    
##### Method `gl_draw_viewport` {#albow.openGL.GLViewport.GLViewport.gl_draw_viewport}



    
> `def gl_draw_viewport(self)`


This method is called after the viewport has been set up. It is responsible for establishing the
projection and modelview matrices and performing the drawing. All OpenGL attributes are saved
and restored around calls to this method. The default implementation calls `setup_matrices()` and `gl_draw()`.

    
##### Method `setup_matrices` {#albow.openGL.GLViewport.GLViewport.setup_matrices}



    
> `def setup_matrices(self)`


This method is called from the default implementation of `gl_draw_viewport()`. It is responsible for setting
up the projection and modelview matrices. The default implementation calls `setup_projection()` and
`setup_modelview()`.

    
##### Method `setup_modelview` {#albow.openGL.GLViewport.GLViewport.setup_modelview}



    
> `def setup_modelview(self)`


This method is called during drawing and mouse event handling to establish the _modelview_ matrix. When
called, the _modelview_ matrix is selected and has been initialized to an identity matrix.

    
##### Method `setup_projection` {#albow.openGL.GLViewport.GLViewport.setup_projection}



    
> `def setup_projection(self)`


This method is called during drawing and mouse event handling to establish the projection matrix. When
called, the projection matrix is selected and has been initialized to an identity matrix.



    
# Module `albow.profiling` {#albow.profiling}






    
## Functions


    
### Function `begin` {#albow.profiling.begin}



    
> `def begin(label)`




    
### Function `begin_frame` {#albow.profiling.begin_frame}



    
> `def begin_frame()`




    
### Function `end` {#albow.profiling.end}



    
> `def end(label)`




    
### Function `start_profiling` {#albow.profiling.start_profiling}



    
> `def start_profiling(frame_time)`




    
### Function `stop_profiling` {#albow.profiling.stop_profiling}



    
> `def stop_profiling()`







    
# Module `albow.table` {#albow.table}

This package contains the classes to support and implement the Table widget


    
## Sub-modules

* [albow.table.TableColumn](#albow.table.TableColumn)
* [albow.table.TableHeaderView](#albow.table.TableHeaderView)
* [albow.table.TableRowBase](#albow.table.TableRowBase)
* [albow.table.TableRowView](#albow.table.TableRowView)
* [albow.table.TableView](#albow.table.TableView)






    
# Module `albow.table.TableColumn` {#albow.table.TableColumn}







    
## Classes


    
### Class `TableColumn` {#albow.table.TableColumn.TableColumn}



> `class TableColumn(title, width, align='l', fmt=None)`



#### Args

title:
width:
align:
fmt:




    
#### Class variables


    
##### Variable `format_string` {#albow.table.TableColumn.TableColumn.format_string}






    
#### Methods


    
##### Method `format` {#albow.table.TableColumn.TableColumn.format}



    
> `def format(self, data)`




    
##### Method `formatter` {#albow.table.TableColumn.TableColumn.formatter}



    
> `def formatter(self, data)`






    
# Module `albow.table.TableHeaderView` {#albow.table.TableHeaderView}







    
## Classes


    
### Class `TableHeaderView` {#albow.table.TableHeaderView.TableHeaderView}



> `class TableHeaderView(width, height)`


The PaletteView class is an abstract base class for implementing tool palettes and similar things. A PaletteView
displays an array of items which can be selected by clicking, with the selected item being highlighted. There
is provision for scrolling, so that the palette can contain more items than are displayed at one time.

The PaletteView does not maintain the items themselves or keep track of which one is selected; these things
are responsibilities of the subclass.

:param cell_size:
:param nrows:
:param scrolling:


    
#### Ancestors (in MRO)

* [albow.table.TableRowBase.TableRowBase](#albow.table.TableRowBase.TableRowBase)
* [albow.containers.PaletteView.PaletteView](#albow.containers.PaletteView.PaletteView)
* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)






    
#### Methods


    
##### Method `draw_table_cell` {#albow.table.TableHeaderView.TableHeaderView.draw_table_cell}



    
> `def draw_table_cell(self, surf, data, cell_rect, column)`




    
##### Method `row_data` {#albow.table.TableHeaderView.TableHeaderView.row_data}



    
> `def row_data(self, row)`






    
# Module `albow.table.TableRowBase` {#albow.table.TableRowBase}







    
## Classes


    
### Class `TableRowBase` {#albow.table.TableRowBase.TableRowBase}



> `class TableRowBase(cell_size, nrows, scrolling, **kwds)`


The PaletteView class is an abstract base class for implementing tool palettes and similar things. A PaletteView
displays an array of items which can be selected by clicking, with the selected item being highlighted. There
is provision for scrolling, so that the palette can contain more items than are displayed at one time.

The PaletteView does not maintain the items themselves or keep track of which one is selected; these things
are responsibilities of the subclass.

:param cell_size:
:param nrows:
:param scrolling:


    
#### Ancestors (in MRO)

* [albow.containers.PaletteView.PaletteView](#albow.containers.PaletteView.PaletteView)
* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.table.TableHeaderView.TableHeaderView](#albow.table.TableHeaderView.TableHeaderView)
* [albow.table.TableRowView.TableRowView](#albow.table.TableRowView.TableRowView)





    
#### Methods


    
##### Method `draw_item` {#albow.table.TableRowBase.TableRowBase.draw_item}



    
> `def draw_item(self, surf, row, row_rect)`




    
##### Method `draw_table_cell` {#albow.table.TableRowBase.TableRowBase.draw_table_cell}



    
> `def draw_table_cell(self, surf, data, cell_rect, column)`




    
##### Method `num_items` {#albow.table.TableRowBase.TableRowBase.num_items}



    
> `def num_items(self)`




    
##### Method `row_data` {#albow.table.TableRowBase.TableRowBase.row_data}



    
> `def row_data(self, row)`






    
# Module `albow.table.TableRowView` {#albow.table.TableRowView}







    
## Classes


    
### Class `TableRowView` {#albow.table.TableRowView.TableRowView}



> `class TableRowView(cellSize, nRows, scrolling)`


The PaletteView class is an abstract base class for implementing tool palettes and similar things. A PaletteView
displays an array of items which can be selected by clicking, with the selected item being highlighted. There
is provision for scrolling, so that the palette can contain more items than are displayed at one time.

The PaletteView does not maintain the items themselves or keep track of which one is selected; these things
are responsibilities of the subclass.

:param cell_size:
:param nrows:
:param scrolling:


    
#### Ancestors (in MRO)

* [albow.table.TableRowBase.TableRowBase](#albow.table.TableRowBase.TableRowBase)
* [albow.containers.PaletteView.PaletteView](#albow.containers.PaletteView.PaletteView)
* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `vstretch` {#albow.table.TableRowView.TableRowView.vstretch}








    
# Module `albow.table.TableView` {#albow.table.TableView}







    
## Classes


    
### Class `TableView` {#albow.table.TableView.TableView}



> `class TableView(nrows=None, theHeight=None, header_height=None, row_height=None, scrolling=True, **kwds)`


A TableView provides a tabular view of data having a fixed number of columns and a variable number of rows. There
may be a header providing titles for the columns. There is provision for scrolling and for allowing the user
to select rows.

An auxiliary class TableColumn is used to configure the formatting of the headers and data.

By default, all headers and data are displayed textually, but this can be changed by overriding methods
of the TableView.

The TableView is initialized with a width and height determined as follows:

- The initial width is calculated from the information in the *columns* attribute.
- The initial height, excluding the header, is determined either directly by the height parameter or by the
  row height and number of rows *nrows*. If no *row_height* is specified, it is calculated from the size of
  the font.
- The height of the header is determined by ''header_height'', or the size of the header font.



#### Args

**`nrows`**
:    The # of rows



theHeight:

**`header_height`**
:   If None use the size of the header font



row_height:

**`scrolling`**
:     If scrolling is true, the table will display scrolling arrows.



**kwds:


    
#### Ancestors (in MRO)

* [albow.layout.Column.Column](#albow.layout.Column.Column)
* [albow.layout.RowOrColumn.RowOrColumn](#albow.layout.RowOrColumn.RowOrColumn)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.demo.views.DemoTableView.DemoTableView](#albow.demo.views.DemoTableView.DemoTableView)


    
#### Class variables


    
##### Variable `column_margin` {#albow.table.TableView.TableView.column_margin}

Space to leave either side of the contents of a column. Default is 2 pixels

    
##### Variable `columns` {#albow.table.TableView.TableView.columns}

A list of TableColumn instances describing the columns of the table.

    
##### Variable `header_bg_color` {#albow.table.TableView.TableView.header_bg_color}

Background colour of the column headers, or None.

    
##### Variable `header_fg_color` {#albow.table.TableView.TableView.header_fg_color}

Foreground colour of the column headers.

    
##### Variable `header_font` {#albow.table.TableView.TableView.header_font}

Font in which to display the column headers.

    
##### Variable `header_spacing` {#albow.table.TableView.TableView.header_spacing}

Space to leave between the header and the rows.  Default is 5 pixels




    
#### Methods


    
##### Method `click_row` {#albow.table.TableView.TableView.click_row}



    
> `def click_row(self, theRowNumber, theEvent)`


Called when theRowNumber is clicked. The default implementation does nothing.


###### Args

**`theRowNumber`**
:   The 'clicked' row number



**`theEvent`**
:    The associated event



    
##### Method `column_info` {#albow.table.TableView.TableView.column_info}



    
> `def column_info(self, row_data)`




    
##### Method `draw_header_cell` {#albow.table.TableView.TableView.draw_header_cell}



    
> `def draw_header_cell(self, theSurface, cell_rect, theTableColumn)`


Draws the header of TableColumn
By default, the column's title is displayed
using the header_font and the alignment specified by coldesc.

###### Args

**`theSurface`**
:         The pygame surface to use



**`cell_rect`**
:   The rect is the rectangle corresponding to the header area,



**`theTableColumn`**
:    The table column header to render



    
##### Method `draw_table_cell` {#albow.table.TableView.TableView.draw_table_cell}



    
> `def draw_table_cell(self, surf, data, cell_rect, tableColumn)`


Draws a cell of the table. data is the data item to be displayed, rect is the rectangle corresponding to the
cell, By default, the data is formatted as
specified by TableColumn's format_string and rendered using the widget's font.


###### Args

**`surf`**
:         The pygame Surface



**`data`**
:     The data to display



**`cell_rect`**
:   The rect is the rectangle corresponding to the header area,



**`theTableColumn`**
:    The table column header to render



    
##### Method `draw_text_cell` {#albow.table.TableView.TableView.draw_text_cell}



    
> `def draw_text_cell(self, theSurface, data, cell_rect, align, theFont)`



###### Args

theSurface:
data:
cell_rect:
align:
theFont:

    
##### Method `num_rows` {#albow.table.TableView.TableView.num_rows}



    
> `def num_rows(self)`


**`Returns`** :&ensp; `The` # of `rows`
:   &nbsp;



    
##### Method `row_data` {#albow.table.TableView.TableView.row_data}



    
> `def row_data(self, theRowNumber)`


Should return a sequence of data items for row number n. The data items may be of any type, provided they
can be formatted as specified by the corresponding TableColumn. Must be implemented.


###### Args

**`theRowNumber`**
:   A row number


**`Returns`** :&ensp; `Row` `data`
:   &nbsp;



    
##### Method `row_is_selected` {#albow.table.TableView.TableView.row_is_selected}



    
> `def row_is_selected(self, theRowNumber, theEvent)`


Should return true if *theRowNumber* is considered selected. The default implementation
always returns *False*.  *StarStar*, 'quotequote'

###### Args

**`theRowNumber`**
:    The selected row number to check



**`theEvent`**
:    The associated pygame event


**`Returns`** :&ensp;*`True`* `if` `selected`, `else` *`False`*
:   &nbsp;





    
# Module `albow.text` {#albow.text}

"
This package supports the display of text


    
## Sub-modules

* [albow.text.Page](#albow.text.Page)
* [albow.text.TextScreen](#albow.text.TextScreen)






    
# Module `albow.text.Page` {#albow.text.Page}







    
## Classes


    
### Class `Page` {#albow.text.Page.Page}



> `class Page(text_screen, heading, lines)`


:param text_screen:
:param heading:
:param lines:







    
#### Methods


    
##### Method `draw` {#albow.text.Page.Page.draw}



    
> `def draw(self, surface, color, pos)`


:param surface:
:param color:
:param pos:
:return:



    
# Module `albow.text.TextScreen` {#albow.text.TextScreen}







    
## Classes


    
### Class `TextScreen` {#albow.text.TextScreen.TextScreen}



> `class TextScreen(shell, filename, **kwds)`


Screen is an abstract base class for widgets to be uses as screens by a Shell.


    
#### Ancestors (in MRO)

* [albow.core.Screen.Screen](#albow.core.Screen.Screen)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `border` {#albow.text.TextScreen.TextScreen.border}




    
#### Instance variables


    
##### Variable `button_font` {#albow.text.TextScreen.TextScreen.button_font}

The FontProperty class is a property descriptor used for defining theme properties whose values are font objects.

Rather than an actual font object, the corresponding attribute of a Theme object should contain a
tuple (size, filename) specifying the font. The first time the font property is accessed for a
given instance, the FontProperty descriptor loads the font using get_font and caches the resulting font object.

###### Example

```python
    class DramaticScene(Widget):

    villain_gloat_font = FontProperty('villain_gloat_font')

    from albow.themes.Theme import themeRoot

    themeRoot.DramaticScene = theme.Theme('DramaticScene')
    themeRoot.DramaticScene.villain_gloat_font = (27, "EvilLaughter.ttf")
```

    
##### Variable `heading_font` {#albow.text.TextScreen.TextScreen.heading_font}

The FontProperty class is a property descriptor used for defining theme properties whose values are font objects.

Rather than an actual font object, the corresponding attribute of a Theme object should contain a
tuple (size, filename) specifying the font. The first time the font property is accessed for a
given instance, the FontProperty descriptor loads the font using get_font and caches the resulting font object.

###### Example

```python
    class DramaticScene(Widget):

    villain_gloat_font = FontProperty('villain_gloat_font')

    from albow.themes.Theme import themeRoot

    themeRoot.DramaticScene = theme.Theme('DramaticScene')
    themeRoot.DramaticScene.villain_gloat_font = (27, "EvilLaughter.ttf")
```



    
#### Methods


    
##### Method `at_first_page` {#albow.text.TextScreen.TextScreen.at_first_page}



    
> `def at_first_page(self)`




    
##### Method `at_last_page` {#albow.text.TextScreen.TextScreen.at_last_page}



    
> `def at_last_page(self)`




    
##### Method `go_back` {#albow.text.TextScreen.TextScreen.go_back}



    
> `def go_back(self)`




    
##### Method `next_page` {#albow.text.TextScreen.TextScreen.next_page}



    
> `def next_page(self)`




    
##### Method `prev_page` {#albow.text.TextScreen.TextScreen.prev_page}



    
> `def prev_page(self)`




    
##### Method `set_current_page` {#albow.text.TextScreen.TextScreen.set_current_page}



    
> `def set_current_page(self, n)`






    
# Module `albow.themes` {#albow.themes}

Themes provide a centralized way of customising the appearance of Albow widgets on a per-class basis. There
are three parts to the theme system:

- Theme properties, which are attributes that get looked up
automatically in the currently active themes
- The Theme class, instances of which hold values for
the theme properties of a particular class;
- The theme module, which holds a default hierarchy of Theme instances that your application can replace.

See the documentation pages on each of these for more details.


​```flow
st=>start: Start
op=>operation: Your Operation
cond=>condition: Yes or No?
e=>end

st->op->cond
cond(yes)->e
cond(no)->op
​```


    
## Sub-modules

* [albow.themes.FontProperty](#albow.themes.FontProperty)
* [albow.themes.Theme](#albow.themes.Theme)
* [albow.themes.ThemeError](#albow.themes.ThemeError)
* [albow.themes.ThemeProperty](#albow.themes.ThemeProperty)






    
# Module `albow.themes.FontProperty` {#albow.themes.FontProperty}







    
## Classes


    
### Class `FontProperty` {#albow.themes.FontProperty.FontProperty}



> `class FontProperty(name)`


The FontProperty class is a property descriptor used for defining theme properties whose values are font objects.

Rather than an actual font object, the corresponding attribute of a Theme object should contain a
tuple (size, filename) specifying the font. The first time the font property is accessed for a
given instance, the FontProperty descriptor loads the font using get_font and caches the resulting font object.

#### Example

```python
    class DramaticScene(Widget):

    villain_gloat_font = FontProperty('villain_gloat_font')

    from albow.themes.Theme import themeRoot

    themeRoot.DramaticScene = theme.Theme('DramaticScene')
    themeRoot.DramaticScene.villain_gloat_font = (27, "EvilLaughter.ttf")
```

Constructs a font property descriptor.

#### Args

**`name`**
:   Normally name should be the same as the name being used for the property.




    
#### Ancestors (in MRO)

* [albow.themes.ThemeProperty.ThemeProperty](#albow.themes.ThemeProperty.ThemeProperty)






    
#### Methods


    
##### Method `get_from_theme` {#albow.themes.FontProperty.FontProperty.get_from_theme}



    
> `def get_from_theme(self, cls, name)`






    
# Module `albow.themes.Theme` {#albow.themes.Theme}





    
## Variables


    
### Variable `themeRoot` {#albow.themes.Theme.themeRoot}

A Theme instance constituting the root of the theme hierarchy. It holds other Theme objects corresponding 
to particular classes, and default values for any theme attributes not specified by the class-specific 
themes. See Theme Lookup for an example of a partial theme hierarchy.

Applications can modify the contents of the theme hierarchy, or replace it altogether by assigning to theme.root.



    
## Classes


    
### Class `Theme` {#albow.themes.Theme.Theme}



> `class Theme(name, base=None)`


Instances of the Theme class are used to construct the theme hierarchy in which the values of theme
properties are looked up. See Theme Lookup for details of how the theme hierarchy is structured and
how the lookup process works.

#### Theme Lookup

Values for theme properties are looked up in a hierarchy of Theme objects, beginning with
themeRoot.
The root Theme object contains two kinds of attributes: default values for theme properties, and other
Theme objects containing values pertaining to specific classes.

A value for a particular class *C* is looked up as follows. First, theme.themeRoot is looked in for a Theme object
for class *C*, and that Theme object is looked in for a value for the attribute in question. If a value is found,
it is returned. Otherwise, the process is repeated for each of *C*'s base classes, in method resolution order. If a
value is still not found for the attribute, theme.root itself is looked in for a default value. (If it's not
there either, an AttributeError results.)

As a further refinement, a Theme object can be based on another Theme object. When looking in a Theme object
for an attribute, if not found it will be looked for in the base theme, if any, and so forth.


#### Args

**`name`**
:    The name of the theme



**`base`**
:   A Theme object can be based on another Theme object. When looking in a Theme object
    for an attribute, if not found it will be looked for in the base theme






    
#### Class variables


    
##### Variable `BLACK` {#albow.themes.Theme.Theme.BLACK}



    
##### Variable `BUILT_IN_FONT` {#albow.themes.Theme.Theme.BUILT_IN_FONT}



    
##### Variable `WHITE` {#albow.themes.Theme.Theme.WHITE}





    
#### Static methods


    
##### `Method initializeDefaultTheme` {#albow.themes.Theme.Theme.initializeDefaultTheme}



    
> `def initializeDefaultTheme()`


You have to get all the theme attributes defined first before anything is imported with
ThemeProperty attributes

Call this method or initialize themeRoot early in the python start up process


    
#### Methods


    
##### Method `add_theme` {#albow.themes.Theme.Theme.add_theme}



    
> `def add_theme(self, name)`




    
##### Method `get` {#albow.themes.Theme.Theme.get}



    
> `def get(self, cls, name)`




    
##### Method `get_font` {#albow.themes.Theme.Theme.get_font}



    
> `def get_font(self, cls, name)`




    
##### Method `lookup` {#albow.themes.Theme.Theme.lookup}



    
> `def lookup(self, cls, name)`






    
# Module `albow.themes.ThemeError` {#albow.themes.ThemeError}







    
## Classes


    
### Class `ThemeError` {#albow.themes.ThemeError.ThemeError}



> `class ThemeError(*args, **kwargs)`


Common base class for all non-exit exceptions.


    
#### Ancestors (in MRO)

* [builtins.Exception](#builtins.Exception)
* [builtins.BaseException](#builtins.BaseException)








    
# Module `albow.themes.ThemeProperty` {#albow.themes.ThemeProperty}







    
## Classes


    
### Class `ThemeProperty` {#albow.themes.ThemeProperty.ThemeProperty}



> `class ThemeProperty(name)`


The ThemeProperty class is a property descriptor used for defining theme properties.

#### Example

```python

    class Battlefield(Widget):

    phaser_color = ThemeProperty('phaser_color')

```

Constructs a theme property. The name given is used to derive the name under which the
property value is cached, by pre-pending an underscore. Normally name should be the same as
the name being used for the property.


#### Args

**`name`**
:     The property name





    
#### Descendants

* [albow.themes.FontProperty.FontProperty](#albow.themes.FontProperty.FontProperty)





    
#### Methods


    
##### Method `get_from_theme` {#albow.themes.ThemeProperty.ThemeProperty.get_from_theme}



    
> `def get_from_theme(self, cls, name)`






    
# Module `albow.utils` {#albow.utils}






    
## Functions


    
### Function `align_rect` {#albow.utils.align_rect}



    
> `def align_rect(r, frame, align='tl', margin=0)`


Modifies the rectangle rect so that it is aligned with the rectangle frame according to align
and margin. See [`blit_in_rect()`](#albow.utils.blit_in_rect).


###### Args

r:
frame:
align:
margin:

    
### Function `blit_in_rect` {#albow.utils.blit_in_rect}



    
> `def blit_in_rect(dst, src, frame, align='tl', margin=0)`


Draws the image onto the surface within the rectangle frame, aligned according to align. The
alignment string may contain any meaningful combination of the letters

- _l_
- _r_
- _t_
- _b_
- _c_

for _left_, _right_, _top_, _bottom_ and _center_.

For example, _bl_ aligns the bottom left corners of the image and frame, and _cr_
aligns their center right points.  If a margin is specified, the frame is considered to be reduced in size by
that amount on all sides.


###### Args

**`dst`**
:    destination



**`src`**
:      source



**`frame`**
:    frame



**`align`**
:    alignment string



**`margin`**
:   margin to provide



    
### Function `brighten` {#albow.utils.brighten}



    
> `def brighten(rgb, factor)`


Returns a new color obtained by multiplying each component of the color rgb by the given factor, which
should be a number in the range 0.0 to 1.0.


###### Args

**`rgb`**
:      The color to brighten



**`factor`**
:   Should be a number in the range 0.0 to 1.0.



###### Returns

A new RGB value

    
### Function `frame_rect` {#albow.utils.frame_rect}



    
> `def frame_rect(surface, color, rect, thick=1)`


Draws a border with thickness thick just inside the specified rectangle.


###### Args

**`surface`**
:   Pygame surface



color:
**`rect`**
:   pygame rectangle



thick:

    
### Function `overridable_property` {#albow.utils.overridable_property}



    
> `def overridable_property(name, doc=None)`


Creates a property which calls methods _get_xxx_ and _set_xxx_ of
the underlying object to get and set the property value, so that
the property's behaviour may be easily overridden by subclasses.


###### Args

**`name`**
:    The property name


**`doc`**
:     The documentation associated with it


**`Returns`** :&ensp; `The` `property`
:   &nbsp;






    
# Module `albow.vectors` {#albow.vectors}






    
## Functions


    
### Function `add` {#albow.vectors.add}



    
> `def add(x, y)`




    
### Function `maximum` {#albow.vectors.maximum}



    
> `def maximum(*args)`




    
### Function `subtract` {#albow.vectors.subtract}



    
> `def subtract(x, y)`







    
# Module `albow.version` {#albow.version}









    
# Module `albow.widgets` {#albow.widgets}

This package contains the basic Albow widgets


    
## Sub-modules

* [albow.widgets.Button](#albow.widgets.Button)
* [albow.widgets.ButtonBase](#albow.widgets.ButtonBase)
* [albow.widgets.CheckBox](#albow.widgets.CheckBox)
* [albow.widgets.CheckControl](#albow.widgets.CheckControl)
* [albow.widgets.CheckWidget](#albow.widgets.CheckWidget)
* [albow.widgets.Control](#albow.widgets.Control)
* [albow.widgets.Image](#albow.widgets.Image)
* [albow.widgets.ImageButton](#albow.widgets.ImageButton)
* [albow.widgets.Label](#albow.widgets.Label)
* [albow.widgets.ListBox](#albow.widgets.ListBox)
* [albow.widgets.RadioButton](#albow.widgets.RadioButton)
* [albow.widgets.RadioControl](#albow.widgets.RadioControl)
* [albow.widgets.ValueDisplay](#albow.widgets.ValueDisplay)






    
# Module `albow.widgets.Button` {#albow.widgets.Button}







    
## Classes


    
### Class `Button` {#albow.widgets.Button.Button}



> `class Button(text, action=None, enable=None, **kwds)`


A Button is a widget with a textual label which can be clicked with the mouse to trigger an action.


#### Args

**`text`**
:     Initializes the button with the given text.



**`action`**
:   The action should be a function with no arguments; it is called
        when the mouse is clicked and released again inside the button.



**`enable`**
:   If supplied, enable should be a function
        that returns a boolean; it will be used to determine whether the button is enabled.


**kwds:


    
#### Ancestors (in MRO)

* [albow.widgets.ButtonBase.ButtonBase](#albow.widgets.ButtonBase.ButtonBase)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.widgets.Label.Label](#albow.widgets.Label.Label)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.demo.openGL.DemoButton.DemoButton](#albow.demo.openGL.DemoButton.DemoButton)







    
# Module `albow.widgets.ButtonBase` {#albow.widgets.ButtonBase}







    
## Classes


    
### Class `ButtonBase` {#albow.widgets.ButtonBase.ButtonBase}



> `class ButtonBase(*args, **kwargs)`


ButtonBase is a mixin class for use by widgets having button-like behaviour. It provides handlers for
mouse events that maintain a "highlighted" state, support for enabling and disabling the button, and s
upport for calling a function when the button is clicked.

It does not provide any functionality for drawing; that is the responsibility of the subclass using it.


    
#### Ancestors (in MRO)

* [albow.widgets.Control.Control](#albow.widgets.Control.Control)


    
#### Descendants

* [albow.widgets.Button.Button](#albow.widgets.Button.Button)
* [albow.widgets.ImageButton.ImageButton](#albow.widgets.ImageButton.ImageButton)


    
#### Class variables


    
##### Variable `action` {#albow.widgets.ButtonBase.ButtonBase.action}

A function of no arguments to be called when the button is clicked. May also be defined as 
a method in the subclass.

    
##### Variable `align` {#albow.widgets.ButtonBase.ButtonBase.align}






    
#### Methods


    
##### Method `get_enabled` {#albow.widgets.ButtonBase.ButtonBase.get_enabled}



    
> `def get_enabled(self)`




    
##### Method `get_highlighted` {#albow.widgets.ButtonBase.ButtonBase.get_highlighted}



    
> `def get_highlighted(self)`




    
##### Method `mouse_down` {#albow.widgets.ButtonBase.ButtonBase.mouse_down}



    
> `def mouse_down(self, event)`




    
##### Method `mouse_drag` {#albow.widgets.ButtonBase.ButtonBase.mouse_drag}



    
> `def mouse_drag(self, theEvent)`




    
##### Method `mouse_up` {#albow.widgets.ButtonBase.ButtonBase.mouse_up}



    
> `def mouse_up(self, event)`




    
##### Method `set_enabled` {#albow.widgets.ButtonBase.ButtonBase.set_enabled}



    
> `def set_enabled(self, theNewValue)`






    
# Module `albow.widgets.CheckBox` {#albow.widgets.CheckBox}







    
## Classes


    
### Class `CheckBox` {#albow.widgets.CheckBox.CheckBox}



> `class CheckBox(**kwds)`


Control is a mixin class for use by widgets that display and/or edit a value of some kind. It provides a value
property that can be linked, via a reference object, to a specific attribute or item of another object.
Reading and writing the value property then accesses the specified attribute or item.

If no such linkage is specified, a value is kept internally to the Control instance, and
the value property accesses this internal value. Thus, a Control-based widget can be used stand-alone if desired.

Creates a new widget, initially without any parent. If a rect is given, it specifies the new widget's initial s
ize and position relative to its parent.


#### Args

**`rect`**
:     A PyGame rectangle defining the portion of the parent widget's coordinate system occupied by the             widget. Modifying this rectangle changes the widget's size and position.



**`**kwds`**
:   Additional attributes specified as key-value pairs




    
#### Ancestors (in MRO)

* [albow.widgets.CheckControl.CheckControl](#albow.widgets.CheckControl.CheckControl)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.widgets.CheckWidget.CheckWidget](#albow.widgets.CheckWidget.CheckWidget)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.media.EnableMusicControl.EnableMusicControl](#albow.media.EnableMusicControl.EnableMusicControl)







    
# Module `albow.widgets.CheckControl` {#albow.widgets.CheckControl}







    
## Classes


    
### Class `CheckControl` {#albow.widgets.CheckControl.CheckControl}



> `class CheckControl(*args, **kwargs)`


Control is a mixin class for use by widgets that display and/or edit a value of some kind. It provides a value
property that can be linked, via a reference object, to a specific attribute or item of another object.
Reading and writing the value property then accesses the specified attribute or item.

If no such linkage is specified, a value is kept internally to the Control instance, and
the value property accesses this internal value. Thus, a Control-based widget can be used stand-alone if desired.


    
#### Ancestors (in MRO)

* [albow.widgets.Control.Control](#albow.widgets.Control.Control)


    
#### Descendants

* [albow.widgets.CheckBox.CheckBox](#albow.widgets.CheckBox.CheckBox)





    
#### Methods


    
##### Method `get_highlighted` {#albow.widgets.CheckControl.CheckControl.get_highlighted}



    
> `def get_highlighted(self)`




    
##### Method `mouse_down` {#albow.widgets.CheckControl.CheckControl.mouse_down}



    
> `def mouse_down(self, e)`






    
# Module `albow.widgets.CheckWidget` {#albow.widgets.CheckWidget}







    
## Classes


    
### Class `CheckWidget` {#albow.widgets.CheckWidget.CheckWidget}



> `class CheckWidget(**kwds)`


The Widget class is the base class for all widgets. A widget occupies a rectangular area of the PyGame screen
to which all drawing in it is clipped, and it may receive mouse and keyboard events. A widget may also
contain subwidgets.

**Note:** 
Due to a limitation of PyGame subsurfaces, a widget's rectangle must be entirely contained within that of
its parent widget. An exception will occur if this is violated.

- Reading the following attributes retrieves the corresponding values from the widget's rect.
- Assigning to them changes the size and position of the widget.
- Additionally, if the size of the widget is changed via these
  attributes, the size and position of its subwidgets is updated according to each subwidget's anchor attribute.

    <pre>
    left, right, top, bottom, width, height, size,
    topleft, topright, bottomleft, bottomright,
    midleft, midright, midtop, midbottom,
    center, centerx, centery
    </pre>

This does not happen if the rect is modified directly.

Creates a new widget, initially without any parent. If a rect is given, it specifies the new widget's initial s
ize and position relative to its parent.


#### Args

**`rect`**
:     A PyGame rectangle defining the portion of the parent widget's coordinate system occupied by the             widget. Modifying this rectangle changes the widget's size and position.



**`**kwds`**
:   Additional attributes specified as key-value pairs




    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.widgets.CheckBox.CheckBox](#albow.widgets.CheckBox.CheckBox)
* [albow.widgets.RadioButton.RadioButton](#albow.widgets.RadioButton.RadioButton)


    
#### Class variables


    
##### Variable `default_size` {#albow.widgets.CheckWidget.CheckWidget.default_size}

The default size of the checkbox;  Default is 16x16

    
##### Variable `smooth` {#albow.widgets.CheckWidget.CheckWidget.smooth}

Set to True if you want the checkmark anti-aliased;  Default is True




    
#### Methods


    
##### Method `draw` {#albow.widgets.CheckWidget.CheckWidget.draw}



    
> `def draw(self, theSurface)`



###### Args

**`theSurface`**
:    The surface to draw on





    
# Module `albow.widgets.Control` {#albow.widgets.Control}







    
## Classes


    
### Class `Control` {#albow.widgets.Control.Control}



> `class Control(*args, **kwargs)`


Control is a mixin class for use by widgets that display and/or edit a value of some kind. It provides a value
property that can be linked, via a reference object, to a specific attribute or item of another object.
Reading and writing the value property then accesses the specified attribute or item.

If no such linkage is specified, a value is kept internally to the Control instance, and
the value property accesses this internal value. Thus, a Control-based widget can be used stand-alone if desired.



    
#### Descendants

* [albow.widgets.ButtonBase.ButtonBase](#albow.widgets.ButtonBase.ButtonBase)
* [albow.input.Field.Field](#albow.input.Field.Field)
* [albow.widgets.CheckControl.CheckControl](#albow.widgets.CheckControl.CheckControl)
* [albow.choices.MultiChoice.MultiChoice](#albow.choices.MultiChoice.MultiChoice)
* [albow.widgets.ValueDisplay.ValueDisplay](#albow.widgets.ValueDisplay.ValueDisplay)
* [albow.widgets.RadioControl.RadioControl](#albow.widgets.RadioControl.RadioControl)


    
#### Class variables


    
##### Variable `enable` {#albow.widgets.Control.Control.enable}

A function with no arguments that returns a boolean indicating whether the button should be enabled. 
May also be defined as a method in the subclass.

    
##### Variable `enabled` {#albow.widgets.Control.Control.enabled}

A boolean indicating whether the control is enabled. Defaults to True. By default, this property is 
read-write and maintains 
its own state internal to the object. When an enable function is provided, this property becomes 
read-only and gets its value via the supplied function.

    
##### Variable `highlighted` {#albow.widgets.Control.Control.highlighted}

True if the button should be displayed in a highlighted state. This attribute is maintained by the 
default mouse handlers.

    
##### Variable `ref` {#albow.widgets.Control.Control.ref}

Reference to an external value. If supplied, it should be a reference object or other object providing 
the following methods:

    get()
        Should return the current value.

    set(x)
        Should set the value to x.

    
##### Variable `value` {#albow.widgets.Control.Control.value}

The current value of the Control. If a ref has been supplied, accesses the value that it specifies. Otherwise, 
accesses a value stored internally in a private attribute of the Control.




    
#### Methods


    
##### Method `get_value` {#albow.widgets.Control.Control.get_value}



    
> `def get_value(self)`




    
##### Method `set_value` {#albow.widgets.Control.Control.set_value}



    
> `def set_value(self, x)`






    
# Module `albow.widgets.Image` {#albow.widgets.Image}







    
## Classes


    
### Class `Image` {#albow.widgets.Image.Image}



> `class Image(theImageName=None, theRect=None, **kwds)`


An Image is a widget that displays an image.

TODO  Do a unit test on this class

Initializes the widget to display the given image. The initial size is determined by the image.


#### Args

**`theImageName`**
:    The name of the image



**`theRect`**
:     The pygame rectangle to draw in



**kwds:


    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.widgets.ImageButton.ImageButton](#albow.widgets.ImageButton.ImageButton)


    
#### Class variables


    
##### Variable `highlight_color` {#albow.widgets.Image.Image.highlight_color}

The image highlight color

    
##### Variable `highlighted` {#albow.widgets.Image.Image.highlighted}

Indicates whether or not to highlight the image;  Default is _False_

    
##### Variable `image` {#albow.widgets.Image.Image.image}

The image to display.  The behaviour of this property can be customised by overriding the `get_image()` method.




    
#### Methods


    
##### Method `draw_image` {#albow.widgets.Image.Image.draw_image}



    
> `def draw_image(self, surf, image)`




    
##### Method `get_image` {#albow.widgets.Image.Image.get_image}



    
> `def get_image(self)`


Called to get the value of the image property. By overriding this method, you can make the widget display
an image from an outside source.

**`Returns`** :&ensp;`The` `pygame` `image`
:   &nbsp;



    
##### Method `set_image` {#albow.widgets.Image.Image.set_image}



    
> `def set_image(self, x)`






    
# Module `albow.widgets.ImageButton` {#albow.widgets.ImageButton}







    
## Classes


    
### Class `ImageButton` {#albow.widgets.ImageButton.ImageButton}



> `class ImageButton(theImageName=None, theRect=None, **kwds)`


**`TODO`** :&ensp; `We` `need` `a` `demo` `screen` `for` `this` `class`
:   &nbsp;


An ImageButton is a button whose appearance is defined by an image.

TODO  Do a unit test on this class

Initializes the widget to display the given image. The initial size is determined by the image.


#### Args

**`theImageName`**
:    The name of the image



**`theRect`**
:     The pygame rectangle to draw in



**kwds:


    
#### Ancestors (in MRO)

* [albow.widgets.ButtonBase.ButtonBase](#albow.widgets.ButtonBase.ButtonBase)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.widgets.Image.Image](#albow.widgets.Image.Image)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `disabled_bg_image` {#albow.widgets.ImageButton.ImageButton.disabled_bg_image}

This disabled background image

    
##### Variable `enabled_bg_image` {#albow.widgets.ImageButton.ImageButton.enabled_bg_image}

The enabled background image

    
##### Variable `highlighted_bg_image` {#albow.widgets.ImageButton.ImageButton.highlighted_bg_image}

The highlighted background image






    
# Module `albow.widgets.Label` {#albow.widgets.Label}







    
## Classes


    
### Class `Label` {#albow.widgets.Label.Label}



> `class Label(text, width=None, **kwds)`


Initializes the label with the given text and font. If a width is specified, it is used, otherwise the
label is initially made just wide enough to contain the text. The text may consist of more than one line,
separated by '\n'. The initial height is determined by the number of lines and the font specified at
construction time or the default font from the theme.


#### Args

**`text`**
:     The label text


**`width`**
:    The width of the label


**`**kwds`**
:   Additional key value pairs that affect the label




    
#### Ancestors (in MRO)

* [albow.core.Widget.Widget](#albow.core.Widget.Widget)


    
#### Descendants

* [albow.widgets.Button.Button](#albow.widgets.Button.Button)


    
#### Class variables


    
##### Variable `align` {#albow.widgets.Label.Label.align}

Specifies the alignment of the text within the widget's rect. One of 'l', 'c' or 'r' for left, center or 
right.

    
##### Variable `disabled_bg_color` {#albow.widgets.Label.Label.disabled_bg_color}

The disabled background color

    
##### Variable `disabled_color` {#albow.widgets.Label.Label.disabled_color}

The color to use when the label is disabled

    
##### Variable `enabled` {#albow.widgets.Label.Label.enabled}

Indicates if label should be enabled.  Defaults to True

    
##### Variable `enabled_bg_color` {#albow.widgets.Label.Label.enabled_bg_color}

The enabled background color

    
##### Variable `highlight_bg_color` {#albow.widgets.Label.Label.highlight_bg_color}

The highlight background color

    
##### Variable `highlight_color` {#albow.widgets.Label.Label.highlight_color}

The color to use for highlighting the label

    
##### Variable `highlighted` {#albow.widgets.Label.Label.highlighted}

Indicates whether the label should be highlighted.  Defaults to False.  If set to true you MUST define
highlight_color

    
##### Variable `text` {#albow.widgets.Label.Label.text}

The text to be displayed. This can be changed dynamically, but the label won't automatically resize to 
accommodate the new text.




    
#### Methods


    
##### Method `draw_with` {#albow.widgets.Label.Label.draw_with}



    
> `def draw_with(self, surface, fg, bg=None)`



###### Args

**`surface`**
:    The surface to drawn on


**`fg`**
:         The foreground color


**`bg`**
:         The background color


Returns:

    
##### Method `get_align` {#albow.widgets.Label.Label.get_align}



    
> `def get_align(self)`




    
##### Method `get_text` {#albow.widgets.Label.Label.get_text}



    
> `def get_text(self)`




    
##### Method `set_align` {#albow.widgets.Label.Label.set_align}



    
> `def set_align(self, x)`




    
##### Method `set_text` {#albow.widgets.Label.Label.set_text}



    
> `def set_text(self, x)`






    
# Module `albow.widgets.ListBox` {#albow.widgets.ListBox}







    
## Classes


    
### Class `ListBox` {#albow.widgets.ListBox.ListBox}



> `class ListBox(theClient, theItems, selectAction=None, **kwargs)`


Initializes the palette view with the specified cell_size, and a rect sized for displaying
nrows rows and ncols columns of items. If scrolling is true, controls will be
displayed for scrolling the view.


#### Args

**`cell_size`**
:    A tuple that specifies the cell size (width, height)


**`nrows`**
:        The # of rows


**`ncols`**
:        The # of columns


**`scrolling`**
:    True to display scroll bars, else false


**kwds:


    
#### Ancestors (in MRO)

* [albow.containers.PaletteView.PaletteView](#albow.containers.PaletteView.PaletteView)
* [albow.containers.GridView.GridView](#albow.containers.GridView.GridView)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `client` {#albow.widgets.ListBox.ListBox.client}



    
##### Variable `items` {#albow.widgets.ListBox.ListBox.items}



    
##### Variable `selectAction` {#albow.widgets.ListBox.ListBox.selectAction}



    
##### Variable `selection` {#albow.widgets.ListBox.ListBox.selection}






    
#### Methods


    
##### Method `draw_item` {#albow.widgets.ListBox.ListBox.draw_item}



    
> `def draw_item(self, theSurface, theItemNumber, theRect)`




    
##### Method `num_items` {#albow.widgets.ListBox.ListBox.num_items}



    
> `def num_items(self)`






    
# Module `albow.widgets.RadioButton` {#albow.widgets.RadioButton}







    
## Classes


    
### Class `RadioButton` {#albow.widgets.RadioButton.RadioButton}



> `class RadioButton(**kwds)`


RadioButton controls are intended to be used in a group to provide a multiple-choice selection. To achieve t
his, all the radio buttons in the group should be linked via their ref attributes to the same value, and each
one given a unique setting. The one whose setting matches the current value displays its check mark, and
clicking on a radio button sets the value to that button's setting.

Note that a RadioButton does not have a title; you will need to place a Label beside it if you want one.

The visual appearance of a RadioButton is currently the same as a CheckBox. This may change in a later version.

Creates a new widget, initially without any parent. If a rect is given, it specifies the new widget's initial s
ize and position relative to its parent.


#### Args

**`rect`**
:     A PyGame rectangle defining the portion of the parent widget's coordinate system occupied by the             widget. Modifying this rectangle changes the widget's size and position.



**`**kwds`**
:   Additional attributes specified as key-value pairs




    
#### Ancestors (in MRO)

* [albow.widgets.RadioControl.RadioControl](#albow.widgets.RadioControl.RadioControl)
* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.widgets.CheckWidget.CheckWidget](#albow.widgets.CheckWidget.CheckWidget)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)








    
# Module `albow.widgets.RadioControl` {#albow.widgets.RadioControl}







    
## Classes


    
### Class `RadioControl` {#albow.widgets.RadioControl.RadioControl}



> `class RadioControl(*args, **kwargs)`


Control is a mixin class for use by widgets that display and/or edit a value of some kind. It provides a value
property that can be linked, via a reference object, to a specific attribute or item of another object.
Reading and writing the value property then accesses the specified attribute or item.

If no such linkage is specified, a value is kept internally to the Control instance, and
the value property accesses this internal value. Thus, a Control-based widget can be used stand-alone if desired.


    
#### Ancestors (in MRO)

* [albow.widgets.Control.Control](#albow.widgets.Control.Control)


    
#### Descendants

* [albow.widgets.RadioButton.RadioButton](#albow.widgets.RadioButton.RadioButton)


    
#### Class variables


    
##### Variable `setting` {#albow.widgets.RadioControl.RadioControl.setting}

The setting of the value that this radio button corresponds to.




    
#### Methods


    
##### Method `get_highlighted` {#albow.widgets.RadioControl.RadioControl.get_highlighted}



    
> `def get_highlighted(self)`




    
##### Method `mouse_down` {#albow.widgets.RadioControl.RadioControl.mouse_down}



    
> `def mouse_down(self, e)`






    
# Module `albow.widgets.ValueDisplay` {#albow.widgets.ValueDisplay}







    
## Classes


    
### Class `ValueDisplay` {#albow.widgets.ValueDisplay.ValueDisplay}



> `class ValueDisplay(width=100, **kwds)`


A ValueDisplay is a Control that provides a read-only textual display of a value.


    
#### Ancestors (in MRO)

* [albow.widgets.Control.Control](#albow.widgets.Control.Control)
* [albow.core.Widget.Widget](#albow.core.Widget.Widget)



    
#### Class variables


    
##### Variable `align` {#albow.widgets.ValueDisplay.ValueDisplay.align}

How to align the value.  Default is 'l'

    
##### Variable `format` {#albow.widgets.ValueDisplay.ValueDisplay.format}

Format string to be used when displaying the value. Also see the format_value() method below.




    
#### Methods


    
##### Method `format_value` {#albow.widgets.ValueDisplay.ValueDisplay.format_value}



    
> `def format_value(self, value)`





-----
Generated by *pdoc* 0.6.0 (<https://pdoc3.github.io>).
