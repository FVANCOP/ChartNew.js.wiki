[[Previous Page|110_Templates]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|125_Canvas_dimensions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# Template variables

Depending of the option, the template can use one or more variable in the formula.

Templates are used on 3 places : <BR>
* &nbsp;&nbsp;&nbsp;&nbsp;for presenting the Y Axis value (see option scaleLabel)
* &nbsp;&nbsp;&nbsp;&nbsp;for presenting the inGraphData (see option inGraphDataTmpl)
* &nbsp;&nbsp;&nbsp;&nbsp;for presenting the annotates (see option annotateLabel)


## ScaleLabel


For scaleLabel, only one symbolic variable can be used : “value” which present the value on the Y Axis.

Example : see previous chapter.


## inGraphDataTmpl/annotateLabel


For inGraphDataTmpl and annotateLabel you can use much more variables. Available variables are computed in function initPassVariableData_part1 and initPassVariableData_part2; It should be easy to add a new variable for inGraphDataTmpl and annotateLabels.

The signification of each variable depends of the chart type where they are used. Let’s go through all those variables for each chart type.

Important: there are lot of variables available through templates; A separate book should be necessary to explain all those variables... In this chapter a short description is given; If you do not understand it, try it in a template and you will probably understand what it contains. 


### Pie/Doughnut/PolarArea

* &nbsp;&nbsp;&nbsp;&nbsp;v1 : title associated to the line/area (= title of the data)
* &nbsp;&nbsp;&nbsp;&nbsp;v2 : label associated to the data
* &nbsp;&nbsp;&nbsp;&nbsp;v3 : data value (= v2 in version 2)
* &nbsp;&nbsp;&nbsp;&nbsp;v4 : cumulated Value (=v3 in version 2)
* &nbsp;&nbsp;&nbsp;&nbsp;v5 : total of all data Value (=v4 in version 2)
* &nbsp;&nbsp;&nbsp;&nbsp;v6 : percentage (=100*v2/v4)
* &nbsp;&nbsp;&nbsp;&nbsp;v7 : X coordinate of the mid-point of thecircle;
* &nbsp;&nbsp;&nbsp;&nbsp;v8 : Y coordinate of the mid-point of the circle;
* &nbsp;&nbsp;&nbsp;&nbsp;v9 : inside radius 
* &nbsp;&nbsp;&nbsp;&nbsp;v10 : outside radius of the piece of chart
* &nbsp;&nbsp;&nbsp;&nbsp;v11 : position of the line
* &nbsp;&nbsp;&nbsp;&nbsp;v12 : position of the data in the series
* &nbsp;&nbsp;&nbsp;&nbsp;v13 : Angle amplitude in radiant (=v5 in version 2) (=v15-V14)
* &nbsp;&nbsp;&nbsp;&nbsp;v14 : start angle (in radiant) (=v11 in previous version);
* &nbsp;&nbsp;&nbsp;&nbsp;v15 : stop angle (in radiant) (=v12 in previous version);

Example : 

    var myoptions = { 
      inGraphDataShow : true,
      inGraphDataTmpl : "<%=v1+' '+v2+' '+v3+' '+v4+' '+v5+' '+v6+' '+v7+'\r '+v8+' '+v9+' '+v10+' '+v11+' '+v12+' '+v13+' '+v14+' '+v15%>"
    }

        var mydata2 = { 
             labels : ["2015","2016"], 
             datasets : [ 
           { 
              data : [30,15], 
              fillColor : "rgba(255,255,0,0.5)", 
              title : "January" 
           }, 
           { 
              data : [90,], 
              fillColor : "rgba(200,0,255,0.5)", 
              title : "February"
           }, 
           { 
              data : [24,10], 
              fillColor : "rgba(0,255,200,0.5)", 
              title : "March"
           }
        ] 
       };

![Doughnut](http://fvancop.github.io/ChartNew.js/Canvas/120_Doughnut.png)  
 

Associated to February 2015, the "in data (chart) data" displays following information when option inGraphDataTmpl has value "<%=v1+' '+v2+' '+v3+' '+v4+' '+v5+' '+v6+' '+v7+'\r '+v8+' '+v9+' '+v10+' '+v11+' '+v12+' '+v13+' '+v14+' '+v15%>" : 
“February 2015 90 120 144 62.5 600 300 134 268 1 0 3.93 6.02 9.95"
* &nbsp;&nbsp;&nbsp;&nbsp;v1 = February
* &nbsp;&nbsp;&nbsp;&nbsp;v2 = 2015
* &nbsp;&nbsp;&nbsp;&nbsp;v3 = 90 (= value associated to February 2016)
* &nbsp;&nbsp;&nbsp;&nbsp;v4 = 120 (= total of all value up to February = January (30) + February (90) )
* &nbsp;&nbsp;&nbsp;&nbsp;v5 = 144 (= grand total 2015 = January (30) + February (90) + March (24) )
* &nbsp;&nbsp;&nbsp;&nbsp;v6 = 62.5 (= percent of the chart for February 2016 = 100*v3/v5)
* &nbsp;&nbsp;&nbsp;&nbsp;(v7,v8) = (600,300) = (X,Y) coordinate of the center of the Pie
* &nbsp;&nbsp;&nbsp;&nbsp;v9 = 134 (=radius of the inside part)
* &nbsp;&nbsp;&nbsp;&nbsp;v10 = 268 (=radius of the outside part of the Doughnut)
* &nbsp;&nbsp;&nbsp;&nbsp;v11 = 1 (= February is the second data in the datasets tabel ; The first data (January has 0 for v11 value)).
* &nbsp;&nbsp;&nbsp;&nbsp;v12 = 0 (= 2016 is the first data in the series).
* &nbsp;&nbsp;&nbsp;&nbsp;v13 = 3.93 (= angle amplitude in radiant for the “February 2016 ” piece of chart) = V15-v14
* &nbsp;&nbsp;&nbsp;&nbsp;v14 =  6.02 (=start angle in radiant of February 2016)
* &nbsp;&nbsp;&nbsp;&nbsp;v15 = 9.95 (=stop angle in radiant of February 2016)

New variables available since ChartNew.js V2 (December 2014)

* &nbsp;&nbsp;&nbsp;&nbsp;lgtxt: idem v1 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;lgtxt2: idem v2 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;datavalue: idem v3 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;cumvalue: : idem v4 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;totvalue: : idem v5 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;pctvalue: idem v6 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;midPosX : idem v7 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;midPosY : idem v8 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;startRadius : idem v9 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;stopRadius : idem v10 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;i: idem v11 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;j: idem v12 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;segmentAngle: : idem v13 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;startAngle: idem v14 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;endAngle: idem v15 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;realStartAngle : real cumulative angle
* &nbsp;&nbsp;&nbsp;&nbsp;maxvalue : maximum value in the data
* &nbsp;&nbsp;&nbsp;&nbsp;minvalue : minimum value in the data
* &nbsp;&nbsp;&nbsp;&nbsp;lmaxvalue : maximum value in the datasets for the data
* &nbsp;&nbsp;&nbsp;&nbsp;lminvalue : minimum value in the datasets for the data
* &nbsp;&nbsp;&nbsp;&nbsp;grandtotal : total of all datas
* &nbsp;&nbsp;&nbsp;&nbsp;firstNotMissing : first not missing value position in the data
* &nbsp;&nbsp;&nbsp;&nbsp;lastNotMissing : last not missing value position in the data
* &nbsp;&nbsp;&nbsp;&nbsp;prevNotMissing : position in the data of previous not missing value 
* &nbsp;&nbsp;&nbsp;&nbsp;prevMissing : position in the data of previous missing value
* &nbsp;&nbsp;&nbsp;&nbsp;nextNotMissing : position in the data of next not missing value;
* &nbsp;&nbsp;&nbsp;&nbsp;firstAngle : starting Angle
* &nbsp;&nbsp;&nbsp;&nbsp;data: all the data 
* &nbsp;&nbsp;&nbsp;&nbsp;v6T: = datavalue/ grandtotal

 

### Line/Radar

* &nbsp;&nbsp;&nbsp;&nbsp;v1 : title associated to the line/area (= title of the data)
* &nbsp;&nbsp;&nbsp;&nbsp;v2 : label associated to the data
* &nbsp;&nbsp;&nbsp;&nbsp;v3 : data value
* &nbsp;&nbsp;&nbsp;&nbsp;v4 : difference between the data of previous line and the data (v3) 
* &nbsp;&nbsp;&nbsp;&nbsp;v5 : difference between the data (v3) and the data on next line 
* &nbsp;&nbsp;&nbsp;&nbsp;v6 : max value for the data
* &nbsp;&nbsp;&nbsp;&nbsp;v7 : total of the values of the data
* &nbsp;&nbsp;&nbsp;&nbsp;v8 : percentage ( = 100*v3/v7)
* &nbsp;&nbsp;&nbsp;&nbsp;(v9,v10) :  (X,Y) coordinate of the point
* &nbsp;&nbsp;&nbsp;&nbsp;v11 : position of the line
* &nbsp;&nbsp;&nbsp;&nbsp;v12: position of the data in the series

Example : 

    var dataline = {
	labels : ["Eating","Drinking","Sleeping","Designing"],
	datasets : [
		{
			fillColor : "rgba(220,0,0,0.5)",
			strokeColor : "rgba(220,0,0,0.5)",
			pointColor : "rgba(220,0,0,0.5)",
			pointStrokeColor : "rgba(220,0,0,0.5)",
			data : [90,81,98,98] ,
			title : "Year 2014"
		},
		{
			fillColor : "rgba(0,220,0,0.5)",
			strokeColor : "rgba(0,220,0,0.5)",
			pointColor : "rgba(0,220,0,0.5)",
			pointStrokeColor : "rgba(0,220,0,0.5)",
			data : [65,59,90,81] ,
  		title : "Year 2013"
		},
		{
			fillColor : "rgba(0,0,220,0.5)",
			strokeColor : "rgba(0,0,220,0.5)",
			pointColor : "rgba(0,0,220,0.5)",
			pointStrokeColor : "rgba(0,0,220,0.5)",
			data : [30,35,60,20] ,
			title : "Year 2012"
		}
	]
    }  

![Line](http://fvancop.github.io/ChartNew.js/Canvas/120_Line.png)  

Associated to Sleeping for year 2013, the "in data (chart) data" displays following information when option inGraphDataTmpl has value "<%=v1+' '+v2+' '+v3+' '+v4+' '+v5+' '+v6+' '+v7+' '+v8+' '+v9+' '+v10+' '+v11+' '+v12%>" : 
“year 2013 Sleeping 90 -8 30 98 248 36.3 1006 61.2 1 2”

* &nbsp;&nbsp;&nbsp;&nbsp;v1 = Year 2013 (= title of the data)
* &nbsp;&nbsp;&nbsp;&nbsp;v2 = Sleeping (=label of  the data)
* &nbsp;&nbsp;&nbsp;&nbsp;v3= 90 (= value associated to “sleeping” in the data)
* &nbsp;&nbsp;&nbsp;&nbsp;v4 = -8 (= difference between the data of previous line (98) and the data (90)) 
* &nbsp;&nbsp;&nbsp;&nbsp;v5 = 30 (= difference between the data (90) and the data on next line (60)) 
* &nbsp;&nbsp;&nbsp;&nbsp;v6 = 98 (= max value for “sleeping”)
* &nbsp;&nbsp;&nbsp;&nbsp;v7 = 248 (= total for “sleeping” = 98+90+60)
* &nbsp;&nbsp;&nbsp;&nbsp;v8 = 36.3 (=percentage = 100*v3/v7)
* &nbsp;&nbsp;&nbsp;&nbsp;v8T = 36.3 (=percentage of all the data = 100*v3/grandtotal)
* &nbsp;&nbsp;&nbsp;&nbsp;(v9,v10) = (1006,61.2) = (X,Y) coordinate of the point
* &nbsp;&nbsp;&nbsp;&nbsp;v11 = 1 (=” year 2013” is the second line of data  ; The first line (year 2012) has 0 for v11 value).
* &nbsp;&nbsp;&nbsp;&nbsp;v12= 2 (=”sleeping” is the third data in the series)

#### New variables available since ChartNew.js V2 (December 2014)

* &nbsp;&nbsp;&nbsp;&nbsp;lgtxt: idem v1 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;lgtxt2: idem v2 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;datavalue: idem v3 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;diffprev : idem v4 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;diffnext : idem v5 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;maxvalue : idem v6 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;totvalue : idem v7 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;pctvalue: idem v8 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;pctvalueT: idem v8T but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;posX  : idem v9 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;xPos : idem v9 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;posY : idem v10 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;i: idem v11 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;j: idem v12 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;grandtotal : sum of all the data
* &nbsp;&nbsp;&nbsp;&nbsp;cumvalue: total on axis
* &nbsp;&nbsp;&nbsp;&nbsp;minvalue : minimum on axis
* &nbsp;&nbsp;&nbsp;&nbsp;lmaxvalue : max value on line
* &nbsp;&nbsp;&nbsp;&nbsp;lminvalue : min value on line
* &nbsp;&nbsp;&nbsp;&nbsp;firstNotMissing : first not missing value in line
* &nbsp;&nbsp;&nbsp;&nbsp;lastNotMissing : last not missing value in line
* &nbsp;&nbsp;&nbsp;&nbsp;prevNotMissing : previous not missing value in axis
* &nbsp;&nbsp;&nbsp;&nbsp;prevMissing : previous missing value in axis
* &nbsp;&nbsp;&nbsp;&nbsp;nextNotMissing : next not missing value in axis
* &nbsp;&nbsp;&nbsp;&nbsp;data: all the data
* &nbsp;&nbsp;&nbsp;&nbsp;annotateStartPosX & annotateStartPosY : start position of the annotate axis (used when option detectAnnotateOnFullLine = true).
* &nbsp;&nbsp;&nbsp;&nbsp;annotateEndPosX & annotateEndPosY : end postition of the annotate axis (used when option detectAnnotateOnFullLine=true).
* &nbsp;&nbsp;&nbsp;&nbsp;D1A & D1B : D1A*x+D1B = equation of the line passing on annotateStart/End


##### variables for Line chart only

* &nbsp;&nbsp;&nbsp;&nbsp;graphMin : bottom value of Y axis 
* &nbsp;&nbsp;&nbsp;&nbsp;graphMax : top value of Y axis 
* &nbsp;&nbsp;&nbsp;&nbsp;xAxisPosY : position of the zero value on Y axis 
* &nbsp;&nbsp;&nbsp;&nbsp;yAxisPosX : position of the left axis
* &nbsp;&nbsp;&nbsp;&nbsp;yAxisPos : position of the bottom axis
* &nbsp;&nbsp;&nbsp;&nbsp;zeroY : difference between xAxisPosY and yAxisPos
* &nbsp;&nbsp;&nbsp;&nbsp;valueHop : space in pixels beween two labels on Y axis
* &nbsp;&nbsp;&nbsp;&nbsp;nbValueHop : number of values on X axis (the first one is not counted)
* &nbsp;&nbsp;&nbsp;&nbsp;scaleHop : space (in pixels) between two labels on Y axis
* &nbsp;&nbsp;&nbsp;&nbsp;calculatedScale : pointer to the calculatedScale variable 
* &nbsp;&nbsp;&nbsp;&nbsp;logarithmic : true if the associated axis is in logarithm
* &nbsp;&nbsp;&nbsp;&nbsp;lmaxvalue_offset :  difference between the posY of the maxiumum value on the line and yAxisPosX
* &nbsp;&nbsp;&nbsp;&nbsp;lminvalue_offset : difference between the posY of the minimum value on the line and yAxisPosX
* &nbsp;&nbsp;&nbsp;&nbsp;yPosOffset : difference between posY and yAxisPosX

##### variables for Radar chart only

* &nbsp;&nbsp;&nbsp;&nbsp;midPosX & midPosY : coordinate of the center
* &nbsp;&nbsp;&nbsp;&nbsp;int_radius : internal Radius
* &nbsp;&nbsp;&nbsp;&nbsp;ext_radius : external Radius
* &nbsp;&nbsp;&nbsp;&nbsp;radiusOffset : idem ext_radius
* &nbsp;&nbsp;&nbsp;&nbsp;calculated_offset: distance between the point and the center
* &nbsp;&nbsp;&nbsp;&nbsp;offsetX, offsetY : offset from the center to the point 

##### variables for Bubbles chart only

* &nbsp;&nbsp;&nbsp;&nbsp;vbubble : bubble value
	

### Bar/StackedBar/HorizontalBar/HorizontalStackeBar


* &nbsp;&nbsp;&nbsp;&nbsp;v1 : title associated to the bar (= title of the data)
* &nbsp;&nbsp;&nbsp;&nbsp;v2 : label associated to the data
* &nbsp;&nbsp;&nbsp;&nbsp;v3 : data value
* &nbsp;&nbsp;&nbsp;&nbsp;v4 : cumulated value  for the group of bar
* &nbsp;&nbsp;&nbsp;&nbsp;v5 : total value for the group of bar
* &nbsp;&nbsp;&nbsp;&nbsp;v6 : percentage (=100*v3/v5) 
* &nbsp;&nbsp;&nbsp;&nbsp;v6T : percentage of all the data (=100*v3/grandtotal) 
* &nbsp;&nbsp;&nbsp;&nbsp;(v7,v8) :  (X,Y) coordinate of the bottom left corner of the bar
* &nbsp;&nbsp;&nbsp;&nbsp;(v9,v10) :  (X,Y) coordinate of the top right corner of the bar
* &nbsp;&nbsp;&nbsp;&nbsp;v11 : position of the line
* &nbsp;&nbsp;&nbsp;&nbsp;v12: position of the data in the series

Example : 

    var databar = {
	labels : ["January","February","March"],
	datasets : [
		{
			fillColor : ["rgba(255,0,0,0.8)","rgba(0,255,0,0.8)","rgba(0,0,255,0.8)","rgba(255,0,255,0.8)"],
			strokeColor : ["rgba(255,0,0,1)","rgba(0,255,0,1)","rgba(0,0,255,1)","rgba(255,0,255,1)"],
			pointColor : "rgba(220,220,220,1)",
			pointStrokeColor : "#fff",
			data : [65,37,80],
			title : "Year 2014"
		} ,
		{
			fillColor : ["rgba(255,0,0,0.2)","rgba(0,255,0,0.2)","rgba(0,0,255,0.2)","rgba(255,0,255,0.2)"],
			strokeColor : ["rgba(255,0,0,1)","rgba(0,255,0,1)","rgba(0,0,255,1)","rgba(255,0,255,1)"],
			pointColor : "rgba(151,187,205,1)",
			pointStrokeColor : "#fff",
			data : [60,50,40],
			title : "Year 2013"
		},
		{
			fillColor : ["rgba(255,0,0,0.2)","rgba(0,255,0,0.2)","rgba(0,0,255,0.2)","rgba(255,0,255,0.2)"],
			strokeColor : ["rgba(255,0,0,1)","rgba(0,255,0,1)","rgba(0,0,255,1)","rgba(255,0,255,1)"],
			pointColor : "rgba(151,187,205,1)",
			pointStrokeColor : "#fff",
			data : [90,27,61],
			title : "Year 2012"
		}
	] 
    } 


![Bar](http://fvancop.github.io/ChartNew.js/Canvas/120_Bar.png)  


Associated toFebruary for year 2013, the "in graph (chart) data" displays following information when option inGraphDataTmpl has value "<%=v1+' '+v2+' '+v3+' '+v4+' '+v5+' '+v6+' '+v7+' '+v8+' '+v9+' '+v10+' '+v11+' '+v12%>" :  
“year 2013 February 50 87 114 43.9 326 618 390 315 1 1”

* &nbsp;&nbsp;&nbsp;&nbsp;v1 = Year 2013 (= title of the data)
* &nbsp;&nbsp;&nbsp;&nbsp;v2 = February (=label of  the data)
* &nbsp;&nbsp;&nbsp;&nbsp;v3= 50 (= value associated to “February” in the data)
* &nbsp;&nbsp;&nbsp;&nbsp;v4 = 87 (= cumulated value = 50 (year 2014) + 37 (year 2013) 
* &nbsp;&nbsp;&nbsp;&nbsp;v5 = 114 (= total value =  50 (year 2014) + 37 (year 2013) + 27 (year 2012)) 
* &nbsp;&nbsp;&nbsp;&nbsp;v6 = 43.9 (= percentage = 100*v3/v5)
* &nbsp;&nbsp;&nbsp;&nbsp;(v7,v8) = (326,618) = coordinate of top left corner of the rectangle
* &nbsp;&nbsp;&nbsp;&nbsp;(v9,v10) = (390,315) = coordinate of bottom right corner of the rectangle
* &nbsp;&nbsp;&nbsp;&nbsp;v11 = 1 (=” year 2013” is the second group of data  ; The first group (year 2014) has 0 for v11 value).
* &nbsp;&nbsp;&nbsp;&nbsp;v12= 1 (=”February” is the second data in the series)

#### New variables available since ChartNew.js V2 (December 2014)

* &nbsp;&nbsp;&nbsp;&nbsp;lgtxt: idem v1 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;lgtxt2: idem v2 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;datavalue: idem v3 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;cumvalue : idem v4 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;maxvalue : idem v5 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;pctvalue: idem v6 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;pctvalueT: idem v6T but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;xPosLeft : idem v7 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;yPosBottom : idem v8 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;xPosRight : idem v9 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;yPosTop : idem v10 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;i: idem v11 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;j: idem v12 but not formatted
* &nbsp;&nbsp;&nbsp;&nbsp;graphMin : bottom value of Y axis 
* &nbsp;&nbsp;&nbsp;&nbsp;graphMax : top value of Y axis 
* &nbsp;&nbsp;&nbsp;&nbsp;grandtotal : sum of all the data
* &nbsp;&nbsp;&nbsp;&nbsp;minvalue : minimum on axis
* &nbsp;&nbsp;&nbsp;&nbsp;lmaxvalue : max value on line
* &nbsp;&nbsp;&nbsp;&nbsp;lminvalue : min value on line
* &nbsp;&nbsp;&nbsp;&nbsp;firstNotMissing : first not missing value in line
* &nbsp;&nbsp;&nbsp;&nbsp;lastNotMissing : last not missing value in line
* &nbsp;&nbsp;&nbsp;&nbsp;prevNotMissing : previous not missing value in axis
* &nbsp;&nbsp;&nbsp;&nbsp;prevMissing : previous missing value in axis
* &nbsp;&nbsp;&nbsp;&nbsp;nextNotMissing : next not missing value in axis
* &nbsp;&nbsp;&nbsp;&nbsp;data: all the data


[[Previous Page|110_Templates]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|125_Canvas_dimensions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|120_Template_variables]]<BR>