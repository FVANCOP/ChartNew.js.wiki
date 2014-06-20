[[Previous Page|160_Line_Break]]  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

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



 
 

[[Previous Page|160_Line_Break]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  [[Top of Page|170_Math_functions]]<BR>