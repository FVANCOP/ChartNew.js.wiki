[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_020_statistics]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# gradient Color

Gradient Color is a small module but .... you will that with ChartNew.js you can realize great things with some few lines. 

What is gradient color ? Gradient colored area is a area colored with an non-uniform color.

Example : 

![gradiantcolor](http://fvancop.github.io/ChartNew.js/Canvas/900_030_gradiantcolor.png)<BR>


How to achieve such a result ?

1. Include the "Add-ins\gradientColor.js" module;<BR>
<BR>
     <SCRIPT src='../Add-ins/gradientcolor.js'></script><BR>
<BR>

2. In the data part of your graph, specifies "gradientColor" for the fillColor/color 


     var myData = {<BR>
	labels : (...),<BR>
	datasets : [<BR>
		{<BR>
			fillColor : gradientColor,<BR>
			gradientColors : ["#00FFFF 50%","green","yellow"],<BR>
			(...)<BR>




The purpose of a graphics is to display data in a visual way. People who visualize the graph will have a better comprehension of the data. The theory that is behind this method is called "Descriptive statistics". This is a small part of a wider theory. Another part of statistics computes values; the most kown of them is the mean; but values like the standard deviation, the median, the quartiles are other values that helps to "summarize" lot of data. Through the "stats.js" add-ins module, some of well known statistical values are computed.   

## statistical values




[[Previous Chapter|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|900_020_statistics]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|900_030_gradientColor.js]]<BR>