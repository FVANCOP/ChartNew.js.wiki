
[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_080_hatch.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>


# Advanced Legend (Add-ins\drawLegend.js)

In the core module of ChartNew.js, a "standard" legend can be drawn : very limited possibilities to format it. With this "Add-ins", you get lot of possibilities to draw a legend.

Example : 

ENCORE A FAIRE !!!!!!!!!!!


## General considerations

In the core of ChartNew.js, two functions have been defined and are used to draw the legend : drawLegend and measureLegend. In order to use this "Add-ins", you have to include it AFTER the ChartNew.js. This Add-ins, will replace those two functions by two new ones with more possibilites.

If no additional specifications are defined in the code of your program, the new drawLegend and measureLegend functions will behave similar to the functions included in the core of ChartNew.js : the same legend will be drawn.

If you want to use the extended possibilities given by the add-ins, you have to specify a legend sections in your data.

Example : 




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
      			text : "title of the legend",
      			textHPos : 2,
      			textVPos : 1,
      			elementWidth: "titre1",
      			elementHeight : "titre1",
      			element : "shapeText",
      			shape : "rectangle",
      			shapeBordersWidth : 2,
      			shapeBordersSelection : 1,
      			shapeBorders : true,
      			shapeBordersColor :  "black",
      			shapeFillColor : "rgba(0,0,0,0)",
      			fontSize : 20,
      			fontStyle : "bold italic",
      			fontColor: "black"
      		},
      		{
      			element:"CR",
      			nextLineAlign : "center"
      		},
      		{
      			text : "First Element",
      			fontStyle : "bold",
      			fontColor: "black",
      			textVPos : 2,
      			textHPos : 2,
      			elementWidth: "width1",
      			elementHeight : "height1",
      			shapeWidth : "widthShape1",
      			element : "shapeText",
      			shape : "rectangle",
      			shapeFillColor : "green"
      		},
      		{
      			text : "Second Element",
      			fontStyle : "bold",
      			fontColor: "black",
      			textVPos : 2,
      			textHPos : 2,
      			elementWidth: "width1",
      			elementHeight : "height1",
      			element : "shapeText",
      			shapeWidth : "widthShape1",
      			shape : "rectangle",
      			shapeFillColor : "red"
      		}
      	]
      }






[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_080_hatch.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|900_090_Advanced_Legend]]<BR>