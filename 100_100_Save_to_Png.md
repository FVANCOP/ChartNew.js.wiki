[[Previous Chapter|090_change_options]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|100_095_Mouse_Actions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|100_110_Scale]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Chapter|110_Templates]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# Save to Png file

In order to help the user to save the graph into a PNG file, several options have been setup.

## Contents
* [savePng](#savepng)
* [savePngBackgroundColor](#savepngbackgroundcolor)
* [savePngFunction](#savepngfunction)
* [savePngOutput](#savepngoutput)
* [savePngName](#savepngname)

## savePng


__Description__: if you set the option savePng to true, the functions that help to save the graph into a png file are activated. When this option is set to true and if none of the associated options are changed, when you click with the right mouse button on the graph, the graph is displayed in a new window and can easely be saved there.

**Graph type**: all

**Value**: true or false

**Default value**: false

**Sample**: savePng : true

**See also**: 


## savePngBackgroundColor


__Description__: Unless the user has defined a background color for the canvas, there is no background color for the graph. With option savePngBackgroundColor you can define a background color for the saved graph.

**Graph type**: all

**Value**: any valid color

**Default value**: “white”

**Sample**: savePngBackgroundColor : “yellow”

**See also**: 


## savePngFunction


__Description__: the graph will be saved when the user perform a specific action on the graph. Specify the action with option savePngFunction

**Graph type**: all

**Value**: any valid mouse movement (see chapter about mouse movement)

**Default value**: "mousedown right"

**Sample**: 

**See also**: 


## savePngOutput

__Description__: When the user perform the action for saving the graph, different effect are possible : <BR>
* &nbsp;&nbsp;&nbsp;&nbsp;The graph can be displayed in a new window and from there, you can save it.
* &nbsp;&nbsp;&nbsp;&nbsp;The graph can be displayed in the current window and from there, you can save it;
* &nbsp;&nbsp;&nbsp;&nbsp;The graph can be immediately saved to a png file.

**Remark** : None of those three effect is running correctly on all browsers; The “NewWindow” is the less bad solution… 

**Graph type**: all

**Value**: "NewWindow", "CurrentWindow", "Save"

**Default value**: “NewWindow”

**See also**: 

## savePngName

__Description__: If you use `savePngOutput: "Save"` you can also specify a file name.

**Graph type**: all

**Value**: any string (without ".png")

**Default value**: "canvas"

**See also**:

[[Previous Chapter|090_change_options]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|100_095_Mouse_Actions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|100_110_Scale]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Chapter|110_Templates]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|100_100_Save_to_Png]]<BR>