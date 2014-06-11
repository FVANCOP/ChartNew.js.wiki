[[Previous Page|050_available_graphs]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|070_Data_structure]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# How to produce a simple graph

To produce a simple graph, several parts are necessary in your HTML page :

* Include the tool (line 2)
* Define your data (line 3->23)
* Define a canvas (line 29)
* Produce de graph (line 30 -> 34)


1     `<!--[if lte IE 8]><SCRIPT src='excanvas.js'></script><![endif]-->`<BR>
2     `<SCRIPT src='ChartNew.js'></script>`<BR>
3     ` <SCRIPT>`<BR>
4     `var linedata = {`<BR>
5     `labels : ["V1","V2","V3","V4"],`<BR>
6     `datasets : [`<BR>
7     `    {`<BR>
8     `        fillColor : "rgba(220,220,220,0.5)",`<BR>
9     `        strokeColor : "rgba(220,220,220,1)",`<BR>
10    `        pointColor : "rgba(220,220,220,1)",`<BR>
11    `        pointStrokeColor : "rgba(220,220,220,1)",`<BR>
12    `        data : [105,1234,103412,15]`<BR>
13    `    },`<BR>
14    `    {`<BR>
15    `        fillColor : "rgba(151,187,205,0.5)",`<BR>
16    `        strokeColor : "rgba(151,187,205,1)",`<BR>
17    `        pointColor : "rgba(151,187,205,1)",`<BR>
18    `        pointStrokeColor : "rgba(151,187,205,1)",`<BR>
19    `        data : [2341,763,122,4]`<BR>
20    `    }`<BR>
21    `]`<BR>
22    `}`<BR>
23    `</SCRIPT>`<BR>
24    `<html>`<BR>
25    `<head>`<BR>
26    `<title>Sample line graph</title>`<BR>
27    `</head>`<BR>
28    `<body>`<BR>
29    `<canvas id="canvas" height="600" width="1000"></canvas>`<BR>
30    `<script>`<BR>
31    `window.onload = function() {`<BR>
32    `new Chart(document.getElementById("canvas").getContext("2d")).Line(linedata);`<BR>
33    `}`<BR>
34    `</script>`<BR>
35    `</body>`<BR>
36    `</html>`<BR>

[[Previous Page|050_available_graphs]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|070_Data_structure]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|060_produce_simple_graph]]<BR>