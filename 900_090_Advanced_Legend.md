
[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_080_hatch.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# UNDER CONSTRUCTION - WILL BE AVAILABLE SOON !!!!!


# Advanced Legend (Add-ins\drawLegend.js)

## Introduction

In the core module of ChartNew.js, a "standard" legend with very limited possibilites to format it can be drawn. With this "Add-ins", you get lot of possibilities to format the legend.

Example : 

ENCORE A FAIRE !!!!!!!!!!!

![example1](http://fvancop.github.io/ChartNew.js/Canvas/900_090_example1.png)<BR><BR>


## General considerations

In the core of ChartNew.js, two functions have been defined and are used to draw the legend : drawLegend and measureLegend. In order to use this "Add-ins", you have to include it AFTER the ChartNew.js. This Add-ins, will replace those two functions by two new ones with more possibilites.

     <SCRIPT src='../ChartNew.js'></script>
     <SCRIPT src='../Add-ins/drawLegend.js'></script>

If no additional specifications are defined in the code of your program, the new drawLegend and measureLegend functions will behave similar to the functions included in the core of ChartNew.js : the same legend will be drawn.

If you want to use the extended possibilities given by the add-ins, you have to specify a legend section in your data.

Example : 

![example2](http://fvancop.github.io/ChartNew.js/Canvas/900_090_example2.png)<BR><BR>


      var mydata = {
      	labels : ["January","February","March","April","May","June","July"],
      	datasets : [
      			{
      			fillColor : "green",
      			data : [0.30,0.44,0.42,0.19,0.90,0.37,1.20],
      			title : "Bar 1"
      			},
      			{
      			fillColor : "red",
      			data : [0.30,0.42,0.35,0.19,0.96,0.27,1.00],
      			title : "Bar 2"
      			}
      	],
      	legend : [
      		{
      			element:"CR",
      			nextLineAlign : "center", 
      		},
      		{
      			element : "shapeText",
      			text : "title of the legend",
      			elementWidth: "titre1",
      			elementHeight : "titre1",
      			fontSize : 20,
      			fontStyle : "bold italic",
      			fontColor: "black"
      		},
      		{
      			element:"CR"
      		},
      		{
      			element : "shapeText",
      			text : "First Element",
      			fontStyle : "bold",
      			fontColor: "black",
      			textVPos : 2,
      			textHPos : 2,
      			elementWidth: "width1",
      			elementHeight : "height1",
      			shapeWidth : "widthShape1",
      			shape : "rectangle",
      			shapeFillColor : "green"
      		},
      		{
      			element : "shapeText",
      			text : "Second Element",
      			fontStyle : "bold",
      			fontColor: "black",
      			textVPos : 2,
      			textHPos : 2,
      			elementWidth: "width1",
      			elementHeight : "height1",
      			shapeWidth : "widthShape1",
      			shape : "rectangle",
      			shapeFillColor : "red"
      		}
      	]
      }

We will now explain what you have to specify in the legend section !

## Legend description

A legend is a collection of elements; An element is composed of a shape and/or a text.

In previous example, there are 3 elements : "Title of the legend" is the first one (this element has no shape associated), "First Element" and the green rectangle around is the second element; "Second element" and the red rectangle around is the third one. For each of those elements, there is a specification in the legend section in the data.

Those 3 elements have to be positionned in the legend. In the example, two additionnal specifications are necessary to set their position : one to specify that the title has to be centered and one after the title to force the display of the 2 other elements on another line. 

So for the example, the legend section is composed of five specifications : one for each of the 3 elements and 2 for the positionning of those elements.

The legend is described through a table composed of two types of elements : "shape and/or text" elements and "positionning" elements.


     var mydata = {
        labels : [...],
        datasets : [...],
        legend : [<element 1>,<element 2>,...,<element n>]
     }
 
Each element in the legend section is a group of variable. One of these variable is "element" which describe the type of the element. The value of element has to be "shapeText" for an element associated to a "shape and/or text" element; "CR" for a positionning element.

     var mydata = {
        labels : [...],
        datasets : [...],
        legend : [
                {
                    element : "CR",
                    ...
                },
                {
                    element : "shapeText",
                    ...
                }
             ]
      }

It the variable element is not specificed, the default value for it is "shapeText".

In the next sections, we will explain the other variables.

## Variables for a positionning element (element : "CR")

Each time you want to force the positionning of an element on the next line, you have to insert a "CR" element. 

By default, (1) "shapeText" element are left aligned; (2) between two lines, there is a space of 5 points; (3) on a same line, each element are centered on the line; (4) the maximum number of element on a line is the value of config.maxLegendCols.

When you want to change one of those default values, you have to add a variable in the "CR" element.

Example :
 
      {
           element : "CR",
           CRSpace : 10,
           maxLegendCols : 2,
           nextLineAlign : "center",
           nextLineBaseline : "bottom"
      }


### CRSpace

To change the space between two lines, you have to specify the space in the variable "CRSpace". The new value will be applied for the subsequent part of the legend.

Allowed value for variable CRSpace : any positive integer. 

If the CRSpace variable is not specified in the "CR" element, the space between two lines remain unchanged.

### maxLegendCols

To change the maximum number of element that may be drawn on the subsequent lines, specify the maximum number of elements through variable maxLegendCols. The new value will be applied for the subsequent part of the legend.

Allowed value for variable maxLegendCols : any positive integer. 

If the maxLegendCols variable is not specified in the "CR" element, the value remain unchanged.

### nextLineAlign

To change the alignment of the "shapeText", you have to specify the alignment in the variable "nextLineAlign". The new alignment will be applied for the "shapeText" elements specified after the change.

Allowed value for variable nextLineAlign : "left", "center", "right". 

If the nextLineAlign variable is not specified in a "CR" element, the alignment remains unchanged.

### nextLineBaseline

To change the vertical alignment of the "shapeText", you have to specify the vertical alignment in the variable "nextLineBaseline". The new vertical alignment will be applied for the "shapeText" elements specified after the change.

Allowed value for variable nextLineBaseline : "top", "center", "bottom". 

If the nextLineBaseline variable is not specified in a "CR" element, the vertical alignment remains unchanged.


## Variables for a shape and/or text element (element : "shapeText")

The "shapeText" elements has 4 kinds of variables : (1) variables that describe the text, (2) variables that describe the shape, (3) variables that describe the relative position of text and the shape and (4) some other variables. 

### variables that describe the text

	text : "",
	textPaddingX : 0,
	textPaddingY : 0,
////	textAlign : "left",             // not implemented - put text at a logic position;
////	textBaseline : "bottom"		// not implemented - put text at a logic position;
//	fontFamily: config.legendFontFamily,
//	fontSize: config.legendFontSize,
//	fontStyle: config.legendFontStyle,
//	fontColor: config.legendFontColor


### variables that describe the shape

	shape : "",         // "line", "rectangle", "ellipse" ou "none"
//	shapeHeight : config.legendFontSize,  // a string or an integer
//	shapeWidth : config.legendBlockSize,  // a string or an integer 
	markerShape : "",
	markerCount : 1,        // number of marker to draw
//	markerRadius : config.pointDotRadius,
//	markerStrokeStyle : config.pointDotStrokeStyle,
//	markerFillColor : config.defaultStrokeColor,
//      markerLineWidth : config.pointDotStrokeWidth,
	shapeBorders :   true,
	shapePaddingX : 0,
	shapePaddingY : 0,
	shapeBordersRadius :  0,
	shapeBordersSelection : 15,
//	shapeBordersWidth : config.datasetStrokeWidth,
//	shapeBordersStyle : config.datasetStrokeStyle,
//	shapeBordersColor :  config.legendBordersColors,
//	shapeFillColor : config.defaultFillColor,



### variables that describe the relative position of the text and the shape

	textHPos : 4,           // 0 : text at the left of the shape, 1 : text in the shape and left aligned, 2 : text in the shape and centered,
	                       // 3 : text in the shape and right aligned, 4 : text at the right of the shape,
	textVPos : 2,          // 0 : text under the shape, 1 : text in the shape and bottom aligned, 2 : text in the shape and centered,
	                       // 3 : text in the shape and top aligned, 4 : text over the shape,
//	HspaceBetweenShapeAndText : config.legendSpaceBetweenBoxAndText,
	VspaceBetweenShapeAndText : 5,

### other variables

	spaceBefore : 5,
	spaceAfter : 5,
	elementWidth : "maxwidth",    //  a string or an integer
	elementHeight : "maxheight",   //  a string or an integer




[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_080_hatch.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|900_090_Advanced_Legend]]<BR>