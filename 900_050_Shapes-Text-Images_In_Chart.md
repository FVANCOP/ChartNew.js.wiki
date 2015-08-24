
[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_040_drillDown.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

DOCUMENTATION NOT YET TERMINATED - PLEASE WAIT SOME DAYS !!!!!

# Shapes/Text/Images in Chart

The add-ins module "shapesInChart.js" is a powerfull module that makes possible to draw shapes (rectangle, circle, ellipse, triangle and lot of other shapes), lines, arrows, text, images or self written element in a chart.

This document describes how to use the ShapesInChart.js Add-In.

Examples of what can be produced thanks this module : 


![shapeinchart](http://fvancop.github.io/ChartNew.js/Canvas/900_050_shapesInChart.png)<BR><BR>
![shapeinchart](http://fvancop.github.io/ChartNew.js/Canvas/900_050_shapesInChart2.png)<BR><BR>
![shapeinchart](http://fvancop.github.io/ChartNew.js/Canvas/900_050_shapesInChart3.png)<BR><BR>


## How to achieve such a result ?

* Include the "Add-ins\shapesInChart.js" module.

     \<SCRIPT src='../Add-ins/shapesInChart.js'\>\</script\><BR>

* For Lines/Bar/StackedBar/HorizontalBar/HorizontalStackedBar charts add a "shapesInChart" array; For Pie/Doughnut/PolarArea, add a "shapesInChart" array in the first data specification.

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

	var mydata2 = [
	{
		value : 30,
		color: "#D97041",
    		title : "data1",
		shapesInChart : [
		{
			position : "INGRAPH",
			shape: "SQUARE",
			fillColor: "blue",
			animate : true,
			x1: 1, 
			y1: 1

		},
		{
			position : "INGRAPH",
			shape: "CIRCLE",
			radius : 30,
			limitToChart : true,
			fillColor: "blue",
			strokeColor : "green",
			strokeSize: 2,
			strokeStyle : "dashed",
			x1:  0, 
			y1 : .5
		}
	]
	},
	{
		value : 90,
		color: "#C7604C",
		title : "data2"
	},
	{
		value : 24,
		color: "#21323D",
		title : "data3"
	}	
	];

* Associate the function "drawShapes" to at least one of the following options : initFunction, endDrawScaleFunction, endDrawDataFunction. See [[Other options|100_900_other_options]]



Three samples can be found in the Samples folder : 
* Samples\shapesInChart_for_LineChart.html 
* Samples\shapesInChart_for_PolarAreaChart.html 
* Samples\shapesInChart_for_PieChart.html 

## Variables to put in each element of the shapesInChart array

Several variables can be specified for each element of shapesInChart; The variables are divided in 3 sets : (1) when should the shape be drawn, (2) which shape to drawn and shape specifications, (3) where should the shape be drawn.   


### Set of variables 2 : when should the shape be drawn ?

* when<BR>
Allowed Value : "initFunction", "enddatafunction", "endscalefunction" or "always"<BR>
Default Value :  "always"<BR>
__Description__ : "when" is initialized with value "initFunction", this shape will be drawn only during the call of the initFunction; If "when" is initialized with value "enddatafunction", this shape will be drawn only during the call of the endDrawDataFunction; if "when" is initialized with value "endscalefunction", the shape will be drawn only during the call of the endDrawScaleFunction; if "when" is initialized with value "always", the shape will always be drawn regardless of the calling function.  


* iter<BR> 
Allowed Value : "first", "last", "all" or a positive integer<BR>
Default Value : "all"<BR>
__Description__ : "iter" has value "first", the shape will only be drawn at first iteration of the animation; if "iter" has value "last", the shape will only be drawn at last iteration of the animation; if "iter" as a positive integer value, the shape will only be drawn at the iteration corresponding to this value; if "iter" has value "all", the shape will always be drawn.


### Set of variables 2 : which shape to drawn and shape specifications

* shape<BR> 
Allowed Value : "Circle", "Ellipse", "Rectangle", "Line", "Arrow", "Text", "Image", "Star", "Plus", "Cross", "Triangle", "Square", "Diamond", "RegularShape", "MyShape" or a user written function.<BR>
Default Value : "Circle"<BR>
__Description__ : specify the shape that you want to be drawn.


* strokeStyle / strokeSize / strokeColor<BR>  
Applies to shapes : "Circle", "Ellipse", "Rectangle", "Line", "Arrow", "Text" (border around the text),  "Star", "Plus", "Cross", "Triangle", "Square", "Diamond", "RegularShape", "MyShape"<BR>
Default Value : strokeStyle: "solid", strokeSize:2, strokeColor : "black"<BR> 
__Description__ : those 3 variables specifies the characteristics of the lines of the shape;

* fillColor<BR>
Applies to shapes : "Circle", "Ellipse", "Rectangle", "Text" (color behind the text),  "Triangle", "Square", "Diamond", "RegularShape", "MyShape"<BR>
Default Value : fillColor: "blue"<BR>
__Description__ : specifies the fill color of the shape;

* radius<BR>
Applies to shapes : "Circle", "Triangle", "Square", "Diamond", "RegularShape" <BR>
Default Value : radius : 10<BR>
__Description__ : radius of the smallest virtual circle surrounding the shape.<BR> 
If radius has a negative value, the radius of the virtual circle will be computed has the distance between (x1,y1) and (x2,y2); 

* ellipseHeight, ellipseWidth<BR> 
Applies to shapes : "Ellipse"<BR>
Default value : ellipseHeight : 20, ellipseWidth : 40<BR>
__Description__ : dimensions of the ellipse

* sideCount<BR> 
Applies to shapes : "RegulatShape"<BR>
Default Value : sideCount : 4<BR>
__Description__ : number of side of the regular shape to drawn (example: sideCount=6 => hexagon).

* lineCount<BR>
Applies to shapes : "Star"
Default Value : lineCount : 3
__Description__ : number of branch for the star (example: lineCount=2 => plus sign);


	rotate : 0,

	startAngle : 0, 
	endAngle : 360, 

	animate : false,

	arrowWidth : 15,
	arrowHeight : 20,
	arrowTop : true,
	arrowBottom : false,

	text : "Your Text",
	textAlign : "center",
	textBaseline : "middle",
	fontColor : "rgba(220,220,220,1)", 
	fontStyle : "normal",
	fontSize : 12,
	fontFamily : "'Arial'",
	textBorders : false,
	textBordersColor : "black",
	textBordersWidth : 1,
	textBordersXSpace : 3,
	textBordersYSpace : 3,
	textBordersStyle : "solid",
	textBackgroundColor : "none"

	imagesrc : "",
	imageAlign : "center",
	imageBaseline : "middle",


### Set of variables 3 : where should the shape be drawn ?

	position : "INGRAPH",
	x1:0,
	x2:0,
	x3:0,
	x4:0,
	y1:0,
	y2:0,
	y3:0,
	y4:0,
	paddingX1: 0,
	paddingY1: 0,
	paddingX2: 0,
	paddingY2: 0,
	paddingX3: 0,
	paddingY3: 0,
	paddingX4: 0,
	paddingY4: 0,
	limitToChart : true,


[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_040_drillDown.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|900_050_Shapes/Text/Images_In_Chart]]<BR>