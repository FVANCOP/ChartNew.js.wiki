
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


[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_040_drillDown.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|900_050_Shapes/Text/Images_In_Chart]]<BR>