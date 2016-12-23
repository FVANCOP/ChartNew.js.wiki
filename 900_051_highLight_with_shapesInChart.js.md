
[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_050_Shapes/Text/Images_In_Chart]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|900_060_bootstrap_ChartNew.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>


# special highLighting 

Some very special highlighting have been written. Those special highlightings have been written with the usage of the shapesInChart.js add-ins.

If you want to use them, you have to include the Add-ins/shapesInChart.js add-ins and to specify those three options : <BR>
    1.    highLight : true<BR>
    2.    highLightRerunEndFunction : true<BR>
    3.    onAnimationComplete : addIns_highLight<BR> 
       or <BR>
          endDrawScaleFunction : addIns_HighLight_endDraw<BR>
<BR>
Three samples are available :<BR> 
      http://fvancop.github.io/ChartNew.js/Samples/highLight3.html<BR>
      http://fvancop.github.io/ChartNew.js/Samples/highLight4.html<BR>
      http://fvancop.github.io/ChartNew.js/Samples/highLight5.html<BR>

If you specify those options without additional options, you will get a simple black arrow that points to the highlighted element in the chart. This is the default.<BR>
<BR>
Playing with the highLightSet option, you can specify additional characteristics to the highLighting.<BR>
<BR>
First of all, you have to define the "general" highligthing options. For instance, you can set the default value that you have for the highLighting (see https://github.com/FVANCOP/ChartNew.js/wiki/100_25_highLight#highlightset ). If you do this, the highlighting will be as defined by default with the additional black arrow.<BR>
<BR>
Three different highlighting layouts have been defined through the shapesInChartjs add-ins : <BR>
The first one is the "arrow". This is the default and can be used for all chart type. With this layout, an arrow will point to the highLighted element. <BR>
The seconde one is the "ellipse". This can be used for Line, Radar, Bar, StackedBar, HorizontalBar and HorizontalStackeBar charts. With this second layout, the highlighted element will be sourrounded by an ellipse.<BR>
The Third one is the "rectangle". This can be used for Line, Bar, StackedBar, HorizontalBar and HorizontalStackeBar charts. With this third layout, the highlighted element will be sourrounded by a rectangle (for this third one, you should preferably use option endDrawScaleFunction : addIns_HighLight_endDraw so that the rectangle is displayed in the background).<BR>
<BR>
You can select the layout by setting the option "addIns_shape" in the highLightSet option. Specify "arrow" or "ellipse".<BR>

Example 1 : <BR>

	highLight : true,
	highLightSet : { markerShape : "cross", pointStrokeColor : "red", pointDotRadius : 8, fillColor : "red", color : "red", expandOutRadius : 0.1, expandInRadius : -0.10,
       		         addIns_shape : "ARROW", addIns_strokeColor : "red" 
	               },
	highLightRerunEndFunction : true,
	onAnimationComplete : addIns_highLight,

Example 2 : <BR>

	highLight : true,
	highLightSet : { addIns_shape : "ELLIPSE", addIns_strokeColor : "red", addIns_fillColor : "rgba(0,0,0,0)" 
	               },
	highLightRerunEndFunction : true,
	onAnimationComplete : addIns_highLight,

Example 3 : <BR>

	highLight : true,
	highLightSet : { addIns_shape : "RECTANGLE", addIns_strokeColor : "black", addIns_fillColor : "rgba(200,220,230,0.5)" 
	               },
	highLightRerunEndFunction : true,
	endDrawScaleFunction : addIns_HighLight_endDraw,



Without any additional option, the arrow or the ellipse will be displayed with the default options associated to this shape in the shapesInChart.js add-ins. If you want to change any of the default option associated to a shape, you have to specify the option "addIns_<name of the option to change>".<BR>
<BR>
Example : if you want to change the strokeColor of the ellipse, you have to specify the option addIns_strokeColor into the highLightSet option.<BR>
<BR>

[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_050_Shapes/Text/Images_In_Chart]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|900_060_bootstrap_ChartNew.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|900_051_highLight_with_shapesInChart.js]]<BR>