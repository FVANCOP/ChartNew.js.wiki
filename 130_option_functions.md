[[Previous Page|120_Template_variables]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|140_Standard_Values]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# Option Functions

For several options or dataset/data elements instead of specifying a value, you can specify a function. In this chapter, we will explain how to use such a function.

Example : 

In your bar chart, you want to assign the color “RED” to the bars for which the value is below 50 and the color “GREEN” for the bars for which the value is over 50.

    var myoptions = { 
      inGraphDataShow : true,
      roundNumber : -2,
      graphMin : 0,
      graphMax : 100
    }    

    function setColor(area,ctx,data,statData,posi,posj,othervars)
    {
      if(1*data[i] < 50)return("RED");
      else return("GREEN");
    }

    var data = {
	labels : ["January","February","March","April"],
	datasets : [
		{
			fillColor : setColor,
			strokeColor : "BLACK",
			data : [35,59,90,43],
			title : "Year 2014"
		}
	]
    }

 
![Bar](http://fvancop.github.io/ChartNew.js/Canvas/130_Bar.png)


When a function is assigned to an option or datasets/data element, the function will be called each time the value associated has to be evaluated.

The function has 7 parameters : 
    function myfunction(area,ctx,data,statData,posi,posj,othervars) {
    }

## Parameter 1 : Area 

The value of area will be a fixed string with a specific value. The purpose of this parameter is only to make possible to write a single function for several options and to differentiate when the call is done : for instance, the value of "area" will be different if the function is called to initialize the color of a bar in a chart or to initialize the color for the legend. If you have to use this parameter in your function, check in the code of ChartNew.js which value is associated to this variable or perform test/debug operations to display the values received.

For instance, we adapt previous sample like this: 

    var myoptions = { 
      roundNumber : -2,
      graphMin : 0,
      graphMax : 100, 
      barStrokeWidth : 10
    }    
    function setColor(area,data,config,i,j,animPct,value,typegraph,ctx,v0,v1,v2,v3) 
    {
      if(area=="FILLCOLOR")
      {
          if(value < 50)return("RED");
          else return("GREEN");
      }
      if(area=="STROKECOLOR")
      {
          if(value < 50)return("GREEN");
          else return("RED");
      }
    }
    var data = {
	labels : ["January","February","March","April"],
	datasets : [
		{
			fillColor : setColor,
			strokeColor : setColor,
			data : [35,59,90,43],
			title : "Year 2014"
		}
	]
    }


![Bar_2](http://fvancop.github.io/ChartNew.js/Canvas/130_Bar_2.png)

## Parameter 2 : ctx

The second parameter points to the context.


## Parameter 3 : data 


The third parameter is the pointer to the data that is passed to the Chart function as first parameter.

    function setColor(area,ctx,data,statData,posi,posj,othervars)
    { 
	(...)  
    }
    new Chart(document.getElementById("canvas").getContext("2d")).Bar(data,myoptions);


## Parameter 5 & 6 : posi & posj


“posi” and “posj” are associated to the data currently displayed. In following chart, the value of “posi” and “posj” are displayed in the chart.


![Bar_3](http://fvancop.github.io/ChartNew.js/Canvas/130_Bar_3.png)

In Line, Radar, Bar, HorizontalBar, StackedBar and HorizontalStackedBar, data[posi][posj] is the value in the datasets for which the function is called.

For Pie, Doughnut and PolarArea charts, posj is always equal to “-1”; data[posi] is the value in the data for which the function is called.

When there is no sense to pass a value for posi and/or posj, (for instance, when the legend is drawn), the value passed for posi and/or posj can be -1.


## Parameter 7 : othervars

Sometime, other parameters can be required by your function. It was for instance the case for the function that draw the gradient color.  


When animation is activated, the function is called at each step of the animation. The parameter animPct is a value between 0 and 1 : 0 when the animation starts; 1 when the animation is completed.

Example of use : 


In this sample, during the animation the red and green colors will vary from transparent to “not” transparent during the animation.


    function setColor(area,data,config,i,j,animPct,value)
    {
       if(value > 35)return("rgba(220,0,0,"+animPct);
       else return("rgba(0,220,0,"+animPct);
    }

    var mydata2 = [
	{
		value : 30,
		color: setColor,
                title : "January"
	},
	{
		value : 90,
		color: setColor,
                title : "February"
	},
	{
		value : 24,
		color: setColor,
                title : "March"
	},
	{
		value : 58,
		color: setColor,
                title : "April"
	},
	{
		value : 82,
		color: setColor,
                title : "May"
	},
	{
		value : 8,
		color: setColor,
                title : "June"
	}
    ]


![Pie](http://fvancop.github.io/ChartNew.js/Canvas/130_Pie.png)


## Parameter 7 : value


The parameter "value" contains the value corresponding to the colored area.

For lines and radar charts, the parameter “value” has always the value “-1”.

## Parameter 8 : typegraph

With this parameter you know for which chart type the call is made. The value of this parameter is one of the chart type ("Line","Bar","HorizontalBar","StackedBar","HorizontalStackedBar","Pie","Doughnut","PolarArea" or "Radar").

## Parameter 9 : ctx

This is the Context variable of the chart.

## Parameter 10->13 : v0, v1, v2, v3

Depending of the graphtype, v0, v1, v2 and v3 have different meaning : 

### Lines, Bar, HorizontalBar, StackedBar, HorizontalStackedBar (and Legend box)

v0 = left xAxis of rectangle<BR>
v1 = top yAxis of rectangle<BR> 
v2 = right xAxis<BR> 
v3 = bottom yAxis<BR> 

### Pie, Doughnut, PolarArea

v0 = xAxis of center<BR>
v1 = yAxis of center<BR>
v2 = internal radius (=0 for PolarArea, Pie and Radar)<BR>
v3 = external radius<BR>

### Radar

v0 = xAxis of center<BR>
v1 = yAxis of center<BR>
v2 = 0<BR>
v3 = Maximum value of associated dataset<BR>


A good sample of using those parameters can be bound in Add-ins "gradientColor.js". In this Add-ins, you will see how gradient color can be implemented in charts.


[[Previous Page|120_Template_variables]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|140_Standard_Values]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|130_color_functions]]<BR>