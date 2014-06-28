[[Previous Page|160_Line_Break]]  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[Next Page|900_Add ins]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  [[Table of content|Home]]<BR>

# Math functions
It's possible to compute math values like standard deviation using the chart data and itegrate the value into the chart with  `annotateLabel` or `inGraphDataTmpl`. <BR>
<BR>
**Integrated math functions**

* mean
* varianz
* stddev (Standard deviation)
* cv (Coefficient of variation)

If you want to add the difference between the current value and a math function you can add a `Dif` after the name of the math function. For example: <BR>
`inGraphDataTmpl: '<%=meanDif()%>'` `inGraphDataTmpl: '<%=v3-mean()%>'` <BR>
If you want to have the varianz over each data point: <BR>
`inGraphDataTmpl: '<%=varianz()%>'` <BR>
And it's possible to round the data using
`inGraphDataTmpl: '<%=varianz(3)%>'` <BR>
The default number of decimal places is `2`<BR>
`inGraphDataTmpl: '<%=varianz(2)%>'` = `inGraphDataTmpl: '<%=varianz()%>'` <BR>


## Line and Bar charts
## Standard deviation
![deviation](https://cloud.githubusercontent.com/assets/4931746/3306595/9639ded6-f662-11e3-92fb-02ae2909763f.png)<BR>
It's possible to add deviation lines into line and bar charts.([math.html](../../blob/master/Samples/math.html)) <BR>
You can specify which datasets should use a math function using `drawMathDeviation`.
Every `deviation` has a 
* `deviationStrokeColor` (default: `rgba(220,220,220,1)`)
* `deviationWidth` which is the length of the horizontal lines at the top and bottopm of the vertical line
   (default: 0px)

```
var LineData = {
	labels : ["January","February","March","April","May","June","July"],
	datasets : [
		{
			fillColor : "rgba(129, 172, 123, 0.5)",
			strokeColor : "rgba(129, 172, 123, 1)",
			pointColor : "rgba(129, 172, 123, 1)",
			pointStrokeColor : "#fff",
			drawMathDeviation: "stddev",
			deviationStrokeColor: "#000",
			deviationWidth: 5,
			data : [60,70,75,65,75,80,65],
      title : "line 1"
		}
	]
}
```
<BR>
![image](https://cloud.githubusercontent.com/assets/4931746/3337884/2f77b360-f853-11e3-82a8-365c10a4a74b.png)
```
var BarData = {
	labels : ["January","February","March","April","May","June","July"],
	datasets : [
		{
			fillColor : "rgba(129, 172, 123, 0.5)",
			strokeColor : "rgba(129, 172, 123, 1)",
			pointColor : "rgba(129, 172, 123, 1)",
			pointStrokeColor : "#fff",
			drawMathDeviation: "stddev",
			deviationStrokeColor: "#000",
			deviationWidth: 5,
			data :  ["60","70","75","65",,"80","0"],
      title : "bar 1"
		},
		{
			fillColor : "rgba(29, 72, 223, 0.5)",
			strokeColor : "rgba(29, 72, 223, 1)",
			pointColor : "rgba(29, 72, 223, 1)",
			pointStrokeColor : "#fff",
			drawMathLine: "mean",
			mathLineStrokeColor: "#f00",
			data :  [10,20,30,40,50,60,70],
      title : "bar 2"
		}
	]
} 
``` 
It's also possible to draw horizontal lines for the mean or some other math function.<BR>
**Important**: It's not possible to draw a math function line which isn't horizontal for example `meanDif`.

[[Previous Page|160_Line_Break]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[Next Page|900_Add ins]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    [[Top of Page|170_Math_functions]]<BR>