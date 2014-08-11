[[Previous Page|150_Missing_Values]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# Line break

If you want to have line break in your templates, just put a '\n' in a template concatenation.<BR>
&nbsp;&nbsp;&nbsp;Example : `inGraphDataTmpl : "<%=v1%>\n<%=v3%>"`

If you want to have line break in a label, just put a '\n' in the label.<BR>
&nbsp;&nbsp;&nbsp;Example :

    var datamissing = {
	labels : ["January\n2014","February\n2014","March\n2014",
                  "April\n2014","May\n2014","June\n2014","July\n2014"],
	datasets : [
		{
			fillColor : ["rgba(220,220,220,0.5)"],
			strokeColor : "rgba(220,220,220,1)",
			pointColor : "rgba(220,220,220,1)",
			pointstrokeColor : "#fff",
			data : [65,59,,81,56,55,],
      title : "2014"
		},
		{
			fillColor : "rgba(151,187,205,0.5)",
			strokeColor : "rgba(151,187,205,1)",
			pointColor : "rgba(151,187,205,1)",
			pointstrokeColor : "#fff",
			data : [,,40,19,96,27,100],
      title : "2013"
		}
	]
    }

Line Breaks cannot be inserted in the annotates.


[[Previous Page|150_Missing_Values]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|170_Math_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|160_Line_Break]]<BR>