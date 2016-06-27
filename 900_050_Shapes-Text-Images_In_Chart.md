
[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_040_drillDown.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|900_051_highLight_with_shapesInChart.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>


# Shapes/Text/Images in Chart

The add-ins module "shapesInChart.js" is a powerful module that makes possible to draw shapes (rectangle, circle, ellipse, triangle and lot of other shapes), lines, arrows, text, images or self written element in a chart.

This document describes how to use the shapesInChart.js Add-In.

Examples of what can be produced thanks this module : 


![shapeinchart](http://fvancop.github.io/ChartNew.js/Canvas/900_050_shapesInChart.png)<BR><BR>
![shapeinchart1](http://fvancop.github.io/ChartNew.js/Canvas/900_050_shapesInChart2.png)<BR><BR>
![shapeinchart2](http://fvancop.github.io/ChartNew.js/Canvas/900_050_shapesInChart3.png)<BR><BR>
![shapeinchart3](http://fvancop.github.io/ChartNew.js/Canvas/100_040_Pie.png)


## How to achieve such a result ?

* In your sources, include the "Add-ins\shapesInChart.js" module.

     \<SCRIPT src='../Add-ins/shapesInChart.js'\>\</script\><BR>

* For adding shapes/text/images/lines/arrows in a Line/Bar/StackedBar/HorizontalBar/HorizontalStackedBar charts, add a "shapesInChart" array in the data; For Pie/Doughnut/PolarArea charts, add a "shapesInChart" array in the specifications of the first data.

Example for Lines/Bar/StackedBar/HorizontalBar/HorizontalStackedBar : 

	var mydata1 = {
	labels : ["January","February","March","April","May","June","July"],
	datasets : [
		{
			fillColor : "rgba(220,220,220,0.5)",
			strokeColor : "rgba(220,220,220,1)",
			pointColor : "rgba(220,220,220,1)",
			pointstrokeColor : "yellow",
			data : [10,14,16,17,13,10,12],
			title : "2014"
		},
		{
			fillColor : "rgba(151,187,205,0.5)",
			strokeColor : "rgba(151,187,205,1)",
			pointColor : "green",
			pointstrokeColor : "yellow",
			data : [6,10,9,10,7,6,10],
			title : "2013"
		}
	],
	shapesInChart : [
		{
			position : "INGRAPH",
			shape: "RECTANGLE",
			fillColor: "rgba(220,0,200,0.2)",
			strokeColor : "rgba(0,0,0,0)",
			animate : false,
			x1: -999,
			y1: 8,
			x2: +999	,
			y2: 12,
		},
		{
			position : "INGRAPH",
			shape: "LINE",
			strokeStyle : "dashSpace",
			x1: -999,
			y1: 10,
			x2: +999	,
			y2: 10,
		}
	]
	}    

Example for Pie/Doughnut/PolarArea : 

	var mydata1 = { 
            labels : [""], 
            datasets : [ 
           { 
             data : [30], 
             fillColor : "rgba(220,0,220,0.2)", 
             title : "data1" 
           }, 
           { 
             data : [90], 
             fillColor : "rgba(0,0,220,0.2)", 
             title : "data2"
           }, 
           { 
             data : [24], 
             fillColor : "rgba(220,0,0,0.2)", 
             title : "data3"
           }, 
           { 
             data : [58], 
             fillColor : "rgba(0,220,220,0.2)", 
             title : "data4"
           }, 
           { 
             data : [82], 
             fillColor : "rgba(0,220,0,0.2)", 
             title : "data5"
           }, 
           { 
             data : [8], 
             fillColor : "rgba(50,100,150,0.2)", 
             title : "data6"
           } 
       ],
       shapesInChart : [
		{
			position : "INCHART",
			shape: "CIRCLE",
			fillColor: "rgba(0,0,0,0)",
			strokeColor : "grey",
			strokeStyle: "dashed",
			animate : false,
			x1: 0,
			y1: 0,
			radius : -1,
			x2 : 0,
			y2 : "<%=#mean#+#standard_deviation#%>"
		} ,
		{
			position : "INCHART",
			shape: "CIRCLE",
			fillColor: "rgba(0,0,0,0)",
			strokeColor : "grey",
			strokeStyle: "dashed",
			animate : false,
			x1: 0,
			y1: 0,
			radius : -1,
			x2 : 0,
			y2 : "<%=#mean#%>"
		},
		{
			position : "INCHART",
			shape: "CIRCLE",
			fillColor: "rgba(0,0,0,0)",
			strokeColor : "grey",
			strokeStyle: "dashed",
			animate : false,
			x1: 0,
			y1: 0,
			radius : -1,
			x2 : 0,
			y2 : "<%=#mean#-#standard_deviation#%>"
		},
		{
			position : "INCHART",
			shape: "ARROW",
			x1:  0.6,
			y1 : "<%=#mean#+#standard_deviation#%>",
			x2:  0.6,
			y2 : "<%=#MAXIMUM#+30%>",
			strokeColor : "grey",
			strokeStyle: "dashed",
			limitToChart : false,
			iter : "last"
		},
		{
			position : "INCHART",
			shape: "ARROW",
			x1:  0.7,
			y1 : "<%=#mean#%>",
			x2:  0.7,
			y2 : "<%=#MAXIMUM#+30%>",
			strokeColor : "grey",
			strokeStyle: "dashed",
			limitToChart : false,
			iter : "last"
		},
		{
			position : "INCHART",
			shape: "ARROW",
			x1:  0.8,
			y1 : "<%=#mean#-#standard_deviation#%>",
			x2:  0.8,
			y2 : "<%=#MAXIMUM#+30%>",
			strokeColor : "grey",
			strokeStyle: "dashed",
			limitToChart : false,
			iter : "last"
		},
		{
			position : "INCHART",
			shape: "TEXT",
			textAlign : "left",
			textBaseLine : "middle",
			fontColor : "black", 
			fontStyle : "italic",
			fontSize : 16,
			text : "<%='Mean+St.Dev:\n'+roundToNumber(#mean#+#standard_deviation#,-2)%>",
			x1:  0.6,
			y1 : "<%=#MAXIMUM#+30%>",
			paddingX1 : 15,
			limitToChart : false,
			iter : "last"
		},
		{
			position : "INCHART",
			shape: "TEXT",
			textAlign : "left",
			textBaseLine : "middle",
			fontColor : "black", 
			fontStyle : "italic",
			fontSize : 16,
			text : "<%='Mean:\n'+roundToNumber(#mean#,-2)%>",
			x1:  0.7,
			y1 : "<%=#MAXIMUM#+30%>",
			paddingX1 : 15,
			limitToChart : false,
			iter : "last"
		},
		{
			position : "INCHART",
			shape: "TEXT",
			textAlign : "left",
			textBaseLine : "middle",
			fontColor : "black", 
			fontStyle : "italic",
			fontSize : 16,
			text : "<%='Mean-St.Dev:\n'+roundToNumber(#mean#-#standard_deviation#,-2)%>",
			x1:  0.8,
			y1 : "<%=#MAXIMUM#+30%>",
			paddingX1 : 15,
			limitToChart : false,
			iter : "last"
		},
       ]
 
       };


* Associate the function "drawShapes" to at least one of the following options : initFunction, beforeDrawFunction, endDrawScaleFunction and/or endDrawDataFunction. See [[Other options|100_900_other_options]]



Several samples can be found in the Samples folder : 
* Samples\shapesInChart_for_LineChart.html 
* Samples\shapesInChart_for_PolarAreaChart.html 
* Samples\shapesInChart_for_PieChart.html 
* Samples\crossImages.html (*)
* Samples\multigraphonsinglecanvas.html (*)
* Samples\stats_doughnut.html (*)
* Samples\issue_62.html (*)
* Samples\clicktextwithmouse.html (*)

(*) in those samples, the deprecated "crossText" and "crossImage" options have been replaced with codes associates to the Add-ins "shapesInChart.js".

## Variables to put in each element of the shapesInChart array

Several variables can be specified for each element of shapesInChart; The variables are divided in 3 categories : (1) when should the shape be drawn, (2) which shape to draw and shape specifications, (3) where should the shape be drawn.   


### Set of variables 1 : when should the shape be drawn ?

#### when<BR>
Allowed Value : "initFunction", "enddatafunction", "endscalefunction" or "always"<BR>
Default Value :  "always"<BR>
__Description__ : "when" is initialized with value "initFunction", this shape will be drawn only during the call of the initFunction; If "when" is initialized with value "enddatafunction", this shape will be drawn only during the call of the endDrawDataFunction; if "when" is initialized with value "endscalefunction", the shape will be drawn only during the call of the endDrawScaleFunction; if "when" is initialized with value "always", the shape will always be drawn regardless of the calling function.  


#### iter<BR> 
Allowed Value : "first", "last", "all" or a positive integer<BR>
Default Value : "all"<BR>
__Description__ : "iter" has value "first", the shape will only be drawn at first iteration of the animation; if "iter" has value "last", the shape will only be drawn at last iteration of the animation; if "iter" as a positive integer value, the shape will only be drawn at the iteration corresponding to this value; if "iter" has value "all", the shape will always be drawn.

#### config.dispShapesInChart<BR>

There is one another variable that can be used to specify if a shape has to be displayed in the chart, but this variable has to be defined in the options of the chart. The dispShapesInChart option variable can be true (default value), false or an array of integers.<BR>
If the value is true, the shapes will be displayed according the values in the "iter" and the "when" variables;<BR>
If the value is false, shapes will not be displayed in the chart;<BR>
If the value is an array of integer, only the shapes specified in the array will be displayed according the "iter" and the "when" variable. For instance, config.dispShapesInChart=[0,2] only the first and the thrid shapes will be drawn in the chart.<BR>
Why is this useful ? Suppose that you have a single set of data in which you have specified several shapes and that 2 charts use the same data. In one of the chart, you want to see some of the shapes and in the other chart, the other shapes. The only solution to implement this is to use the dispShapesInChart option.<BR> 
See : Samples\crossImage.html.


### Set of variables 2 : which shape to draw and shape specifications

#### shape<BR> 
Allowed Value : "Circle", "Ellipse", "Rectangle", "Line", "Arrow", "Text", "Image", "Star", "Plus", "Cross", "Triangle", "Square", "Diamond", "RegularShape", "MyShape" or a user written function (see other chapter in this document).<BR>
Default Value : "Circle"<BR>
__Description__ : specify the shape that you want to draw.


#### strokeStyle / strokeSize / strokeColor<BR>  
Applies to shapes : "Circle", "Ellipse", "Rectangle", "Line", "Arrow", "Text" (border around the text),  "Star", "Plus", "Cross", "Triangle", "Square", "Diamond", "RegularShape", "MyShape"<BR>
Default Value : strokeStyle: "solid", strokeSize:2, strokeColor : "black"<BR> 
__Description__ : those 3 variables specifies the characteristics of the lines of the shape;


#### fillColor<BR>
Applies to shapes : "Circle", "Ellipse", "Rectangle", "Text" (color behind the text),  "Triangle", "Square", "Diamond", "RegularShape", "MyShape"<BR>
Default Value : fillColor: "blue"<BR>
__Description__ : specifies the fill color of the shape;


#### radius<BR>
Applies to shapes : "Circle", "Triangle", "Square", "Diamond", "RegularShape" <BR>
Default Value : radius : 10<BR>
__Description__ : radius of the smallest virtual circle surrounding the shape.<BR> 
If radius has a negative value, the radius of the virtual circle will be computed has the distance between (x1,y1) and (x2,y2); 


#### ellipseHeight, ellipseWidth<BR> 
Applies to shapes : "Ellipse"<BR>
Default value : ellipseHeight : 20, ellipseWidth : 40<BR>
__Description__ : dimensions of the ellipse


#### sideCount<BR> 
Applies to shapes : "RegularShape"<BR>
Default Value : sideCount : 4<BR>
__Description__ : number of side of the regular shape to draw (example: sideCount=6 => hexagon).


#### lineCount<BR>
Applies to shapes : "Star"<BR>
Default Value : lineCount : 3<BR>
__Description__ : number of branch for the star (example: lineCount=2 => plus sign);


#### rotate<BR>
Applies to shapes : "Text", "Image", "Star", "Plus", "Cross", "Triangle", "Square", "Diamond", "RegularShape"<BR>
Default Value : rotate : 0<BR>
__Description__ : shape rotation


#### startAngle, endAngle<BR>	
Applies to shapes : "Circle"<BR>
Default Value : startAngle : 0, endAngle : 360<BR>
__Description__ : if you want to draw only a piece of the circle, specify the start and end angles; 


#### arrowTop, arrowBottom<BR>
Applies to shape : "Arrow"<BR>
Default value : arrowTop : true, arrowBottom : false<BR>
__Description__ : for the "arrow" shape, use arrowTop and arrowBottom to specify on which edge you want an tip;


#### arrowWidth, arrowHeight<BR>
Applies to shape : "Arrow"<BR>
Default Value : arrowWidth : 15, arrowHeight : 20<BR>
__Description__ : for the "Arrow" shape, use arrowWidth and arrowHeight to specify the width and the height of the tip of the arrow.


#### text<BR>
Applies to shape : "Text"<BR>
Default Value :	text : "Your Text"<BR>
__Description__ : text to be displayed.

The "text" can also be associated to a function. This is useful when the text that has to be displayed during the animation evoluates. See Samples\evolutiveText_in_chart.html.<BR>

Parameter passed to the function : (shapeNumber, null, ctx, config, xpos,ypos, borderX,borderY, true, data, animationValue, othervars).

- shapeNumber : shape number in processed;
- ctx : context; 
- config : options for the chart;
- (xpos,ypos) : position in the chart where the text will be drawn;
- data : data used for the chart;
- animationValue : current animation value (value between 0 and 1; 1 <=> last step of the animation);
- othervars : see description in [[Other options|100_900_other_options]]


#### textAlign, textBaseline, fontColor, fontStyle, fontSize, fontFamily
Applies to shape : "Text"<BR>
Default Value : textAlign : "center", textBaseline : "middle", fontColor : "rgba(220,220,220,1)", fontStyle : "normal", fontSize : 12, fontFamily : "'Arial'"<BR>
__Description__ : text specifications


#### textBorders<BR>
Applies to shape : "Text"<BR>
Default Value : textBorders : false<BR>
__Description__ : should a border be drawn around the text .
	

#### textBordersColor, textBordersWidth, textBordersXSpace, textBordersYSpace, textBordersStyle, textBackgroundColor<BR>
Applies to shape : "Text"<BR>
Default Value : textBordersColor : "black", textBordersWidth : 1, textBordersXSpace : 3, textBordersYSpace : 3, textBordersStyle : "solid", textBackgroundColor : "none"<BR>
__Description__ : specification of the border around the text; See Also : fillColor.


#### imagesrc<BR>
Applies to shape : "Image"<BR>
Default value : imagesrc : ""<BR>
__Description__ : source of the image (most of the time, location of the "*.JPG" file)

ATTENTION : the image defined through the imagesrc option is loaded during the execution of the code of ChartNew.js but ... it could be the the load is not terminated when the image should be displayed. To avoid this you can used the loadImage variable instead.

#### loadImage<BR>
Applies to shape: "Image"<BR>
Default value : no default value.
__Description__ : The simplest way to specify the image that has to be drawn is to use the imagesrc variable described here before. But the imagesrc variable has a default : you are not sure that the image is loaded when it has to be displayed. To avoid this, you can use the loadImage instead. The loadImage is an 'image variable'(=new Image() ). See on the web how to use Image variables.

#### imageAlign, imageBaseline<BR>
Applies to shape : "Image"<BR>
Default value : imageAlign : "center", imageBaseline : "middle"<BR>
__Description__ : image alignment to (x1,y1).


#### imageWidth, imageHeight<BR>
Applies to shape : "Image"<BR>
Default value : (real image size)<BR>
__Description__ : make it possible to resize the image.


#### animate<BR>
Applies to shape :  "Circle", "Ellipse", "Rectangle", "Line", "Arrow", "Text", "Star", "Plus", "Cross", "Triangle", "Square", "Diamond", "RegularShape"<BR>
Default value : animate : false<BR>
__Description__ : if set to true, the shape will appear evolutively during the animation;

#### shapePoint, shapePadding<BR>
Applies to shape : "myShape"
Default value : none
__Description __ : if your shape is defined has "myShape", you have to define a shapePoint and shapePadding arrays. The shapePoint array must contains all tops of your shapes.<BR>
* shapePoint : [[x1,y1],[x2,y2],[x3,y3],[x4,y4],....]<BR>
* shapePadding : [[paddingX1,paddingY1],[paddingX2,paddingY2],[paddingX3,paddingY3],[paddingX4,paddingY4],....]<BR>

Description of (x1,y1) and (paddingX1,paddingY1) can be found here after).


### Set of variables 3 : where should the shape be drawn ?

The position where the shape is drawn is of course important. Through variables, you can specify up to 4 points in the chart : (x1,y1), (x2,y2), (x3,y3) and (x4,y4). For some shapes, only (x1,y1) is used; for other shapes, (x1,y1) and (x2,y2) are used; (x3,y3) and (x4,y4) are for user defined shapes (through a self written function).<BR>

For "Circle", "Star", "Plus", "Cross", "Triangle", "Square", "Diamond" and "RegularShape", the center of the shape is set through the (x1,y1) position. If the radius is a negative value, the distance between (x1,y1) and (x2,y2) is used as radius.<BR>

For "Ellipse", the center of the shape is set through the (x1,y1) position.<BR>
 
For "Text" and "Image", (x1,y1) is the reference point associated to the alignment (see textAlign, textBaseline, imageAlign and imageBaseline).<BR>

For "Rectangle", (x1,y1) and (x2,y2) are the reference of the opposite corners;<BR>

For "Line" and "Arrow", (x1,y1) and (x2,y2) are the reference of the edges;<BR>

But how to set the reference to a specific point in the context ?<BR>

The variable "position" is the most important variable for the position. This variable can have 3 different values : "ABSOLUTE", "RELATIVE" and "INGRAPH" ("INGRAPH" is the default value).<BR>

Descriptions here after always takes (x1,y1) has reference; But it is of course the same for (x2,y2), (x3,y3) and (x4,y4).<BR>

#### Case 1 : "position" has the value "ABSOLUTE"<BR>

(x1,y1) is the real position in the context associated to :<BR> 
    x1 = sum of variable x1 and variable paddingX1; y1 = sum of variable y1 and variable paddingY1;<BR>

Examples:<BR>
x1:0, y1:0, paddingX1:0, paddingY1:0 => top left corner of the context;<BR>
x1: context.width, y1:context.height, paddingX:0, paddingY: 0 : bottom right corner of the context.

#### Case 2 : "position" has the value "RELATIVE"<BR>

if variable x1 has the value 0, the shape will be drawn at the left of the context with a displacement of paddingX1 points;<BR>
if variable x1 has the value 1, the shape will be drawn at the left of the chart with a displacement of paddingX1 points;<BR>
if variable x1 has the value 2, the shape will be drawn at the center of the chart with a displacement of paddingX1 points;<BR>
if variable x1 has the value 3, the shape will be drawn at the right of the chart with a displacement of paddingX1 points;<BR>
if variable x1 has the value 4, the shape will be drawn at the right of the context with a displacement of paddingX1 points;<BR>
if variable x1 has the value -2, the shape will be drawn at the middle of the context with a displacement of paddingX1 points;<BR>

if variable y1 has the value 0, the shape will be drawn at the top of the context with a displacement of paddingY1 points;<BR>
if variable y1 has the value 1, the shape will be drawn at the top of the chart with a displacement of paddingY1 points;<BR>
if variable y1 has the value 2, the shape will be drawn at the middle of the chart with a displacement of paddingY1 points;<BR>
if variable y1 has the value 3, the shape will be drawn at the bottom of the chart with a displacement of paddingY1 points;<BR>
if variable y1 has the value 4, the shape will be drawn at the bottom of the context with a displacement of paddingY1 points;<BR>
if variable y1 has the value -2, the shape will be drawn at the middle of the context with a displacement of paddingY1 points;<BR>

Examples:<BR>
x1:0, y1:0 => top left corner of the context;<BR>
x1:2, y1:2 => middle of the chart;<BR>
x1:-2, y1:-2 => middle of the context;<BR>
x1:4, y1:4 => bottom right corner of the context.<BR>

#### Case 3 : "position" has the value "INCHART"<BR>

To be concise, if position has the value "INCHART", the variables x1 and y1 refer to the position (x1,y1) in the chart. The variables paddingX1 and paddingY1 specify a displacement in points on the X axis and on the Y axis.

For Line:<BR>
- x1=0 for the position of the first label (left of the chart); x1=1 for the position of the second label; etc... 
- y1 is associated to the real position in the chart on the Y-Axis;

For Bar, StackedBar, HorizontalBar, HorizontalStackedBar:<BR>
- x1=0 for the middle position of the first bar group ; x1=1 for the middle position of the second group of bar; x1=-0.5, for the left edge of the chart; x1=0.5, for the position between the first and the second group of bars; etc... 
- y1 is associated to the real position in the chart on the Y-Axis;

For Pie and Doughnut: <BR>
- x1=-0.5 for the "top" edge of the first slice; x1=0 for the midle of the first slice; x1=0.5 for the edge between the first and the second slices; x1=1 for the middle of the second slice; etc... 
- y1=0 is associated to the position of the internal circle of the doughnut (the center of the Pie for Pie) and y1=1 is associated to the position of the external circle of the doughnut. => y1=0.5 is associated to the middle of the slices;

For PolarArea: <BR>
- x1=-0.5 for the "top" edge of the first slice; x1=0 for the midle of the first slice; x1=0.5 for the edge between the first and the second slices; x1=1 for the middle of the second slice; etc... 
- y1 is associated to the real position in the chart;


For Radar: <BR>
- x1=0 for the first label; x1=1 for the second label; etc... (x1 can only be initialized with an integer value); 
- y1 is associated to the real position in the chart on the Y-Axis;

In some case, you may want to be limited to the chart area even if your reference exceed the chart; If you set variable limitToChart to true, you will never refers to a point outside the chart.


## Self written shapes

If you want to insert another shape in the chart, you can write a function to drawn you own shape.
To do that, you have to write a function to draw your shape and associate the name of the function to the variable "shape".

See following sample : Samples\shapesInChart_for_PieChart.html. 


## Stats.js add-ins (see [[statistics|900_020_statistics]])

For all values in shapesInChart array, you can specify a value computed and replaced by the stat.js add-ins.

See following samples : <BR> 
* Samples\shapesInChart_for_LineChart.html 
* Samples\shapesInChart_for_PolarAreaChart.html 

[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_040_drillDown.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|900_051_highLight_with_shapesInChart.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|900_050_Shapes/Text/Images_In_Chart]]<BR>