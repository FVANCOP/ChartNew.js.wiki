[[Previous Page|120_Template_variables]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|130_option_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# Canvas dimensions

The dimension of the canvas is specified through the height and the width property of the canvas. In this chapter, we will give some guidelines on how to define smartly the dimensions of the canvas.

## Simple method

With the simplest method, you specify the dimensions in pixels.

Exemple : <canvas id="mycanvas" height=250 width=600/>

If the option "responsive" is set to true for the chart drawn in such canvas, the width of the chart will automatically fit the width of the container it belong (the width of the window if no container).

By default, the height of the chart will be increased at the same scale than the width : if the width of the responsive chart is doubled, the height will also be doubled. This behavior is ensured by option "maintainAspectRatio" which has a default value of true. If you want to keep the height of the chart unchanged, set the value of option "maintainAspectRatio" to false.


 
ithout additional option, the height of a responsibe chart remains unchanged. This is not the most 


[[Previous Page|120_Template_variables]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|130_option_functions]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|125_Canvas_dimensions]]<BR>