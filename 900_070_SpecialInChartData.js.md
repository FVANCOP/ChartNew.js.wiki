
[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_060_bootstrap_ChartNew.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

DOCUMENTATION UNDER WRITING... 

# Special In Chart Data 

With option inGraphDataShow, you can display information inside the graph (see https://github.com/FVANCOP/ChartNew.js/wiki/100_080_In_Graph_Data) . With the add-ins "specialInChartData.js", you can display the information in a more sophisticated way compared to the information displayed with option inGraphDataShow.

Example : 

![example](http://fvancop.github.io/ChartNew.js/Canvas/900_070_example.jpg)<BR><BR>

The module "specialInChartData.js" uses the power of another add-ins : the shapesInChart.js module (see https://github.com/FVANCOP/ChartNew.js/wiki/900_050_Shapes-Text-Images_In_Chart ). The add-ins "specialInChartData.js" creates "shapes" entries in your data. The shapes are created according parameters specified in the data part and parameters specified in the call to the new function "pushInGraphData".

In current version, specialInChartData.js can be used for Pie and Doughnut charts only.

## How to specify parameters for specialInGraphData ?

To explain how to specify parameters, we will take the sample of the "link" parameter.

The parameter "link" specifies the type of the link that has to be used. In the sample before, for the data on the right, the link is "line" (there is a line between the piece of Pie and the label); For the data on the left, the link is "triangle" (there is a small triangle coming out of the piece of Pie and "pointing" to the associated label).

Each parameter has a default value ; For the "link" parameter, the default value is "line". If you want to change the default value of a parameter, you can do this using two methods : 

### Method 1 

As you will see later, you have to call the function "pushInGraphData" to create the "shapes" that will produce the described result. In the function pushInGraphData, one of the parameter is a array of values for all parameters for which you don't want to use the default value. For instance, if you want to set that the link is "triangle" (which is not the default value), you can pass {link: "triangle"} as parameter to the function pushInGraphData.

### Method 2 

Instead of specifying the non default value in the call to function pushInGraphData, you can specify the value of the parameter directly in the data part. If the value of the parameter has to be the same for all data, it is preferable to use the method 1. The method 2 is interesting when the value of a parameter has to be different to the value specified through method 1. If a parameter is specified in the data part, this value will be used instead of the value specified throught method 1.

Example : you want to use the link:"triangle" except for the second data that has to be  link:"line".

     var mydata = [
    {
        value : 30,
        color: "#D97041",
        title : "January"
    },
    {
    	link : "line",
        value : 90,
        color: "#C7604C",
        title : "February"
    },
    {
        value : 24,
        color: "#21323D",
        title : "March"
    },
    {
        value : 58,
        color: "#9D9B7F",
        title : "April"
    },
    {
        value : 82,
        color: "#7D4F6D",
        title : "May"
    },
    {
        value : 8,
        color: "#584A5E",
        title : "June"
    }
    ]
    var myopt = {
          inGraphDataShow : false
    }
    pushInGraphData("Doughnut",mydata,myopt,{link : "triangle"});
 
## How to implement ?

### Include add-ins

If you want to use the add-ins "specialInGraphData.js", you have to include it but also to include the add-ins "shapesInChart.js"

     <SCRIPT src='../ChartNew.js'></script>
     <SCRIPT src='../Add-ins/shapesInChart.js'></script>
     <SCRIPT src='../Add-ins/specialInChartData.js'></script>

### Call pushInGraphData function

AFTER the specification of the data and the options for your chart and BEFORE the call of the Chart function, you have to call the pushInGraphData function. This function has 4 parameters : 

* parameter 1 : type of chart that will be displayed. For instance "Pie" if you will display a Pie Chart.
* parameter 2 : your data variable;
* parameter 3 : your options variable;
* parameter 4 : the parameters for the specialInChartData (see method 1 in previous chapter).

          pushInGraphData("Doughnut",mydata,myopt,{text: "<Title> (<Value>)",fontSize : 12,linkStrokeColorLine: "grey",piePaddingY :0.1, avoidOverwrite :true, imagePos: 1, imageLoad: image,link : "triangle"});





[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_060_bootstrap_ChartNew.js]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|900_070_SpecialInChartData.js]]<BR>