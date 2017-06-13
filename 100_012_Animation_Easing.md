[[Previous Chapter|090_change_options]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|100_010_Animation]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|100_015_ResponsiveChart]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Chapter|110_Templates]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# Animation Easing

UNDER CONSTRUCTION !!!!

By default, the size of the chart, is the size defined in the canvas description (Width and Height values); When the "responsive" option is activated, the size of the chart is automatically adapted to fit the width of the window (or the width of the DIV in which it is included).  

REMARK : this option is not working when multiple charts are draw in a single canvas.

## Contents

* [some explanations on animation](#some_explanations_on_animation)
* [some explanations on Easing Functions](#some_explanations_on_easing_functions)
* [Animation_combination](#animation_combination)
* [Animation_on_specific_data](#animation_on_specific_data)

* [animationYAxis](#animationyaxis)
* [animationRadius](#animationradius)
* [animationRotate](#animationrotate)
* [animationEasing](#animationeasing)
* [animationYAxisEasing](#animationyaxiseasing)
* [animationRadiusEasing](#animationradiuseasing)
* [animationRotateEasing](#animationrotateeasing)

## Some_explanations_on_animation

How is the animation of the charts generated ? It is no so difficult : lot of charts are generated and displayed each after the others. The display is so quick between each of those charts and the differences between two successive charts so small that it looks like it is animate.

An animation variable is managed by the application. The value of this variable varies from 0 to 1; When the value is 0, nothing of the chart is displayed; when the value is 0.5, the half of the chart is displayed, when the value is 1, the full chart is displayed. 

By default, the value increase from 0 to 1 so that the chart is not displayed at the beginning and it evoluates to the full display at the end of the animation.


## Some_explanations_on_easing_functions

As explained before, the animation variable evoluates from 0 to 1. According the animation variable, a portion of the chart is displayed. I wrote before that when the value of the animation variable is 0.5, the half of the chart is displayed. In reality, it is not 100 % true.... This is true for a linear evolution of the chart animation. But a linear animation is not the most beautifull animation you could have. You could for instance want that the animation starts slowly and ends quickly (=default animation for the line and bar charts). Another possibility is that the animation ends with a rebounding effects (=default animation for the Pie/Dougnut charts).

To produce such effects, "easing" functions are provided. Easing functions are functions that receives the animation variable as input and returns a new 'animation' value also between 0 and 1. Those easing functions produce a more beautifull animation.  

Lot of easing functions are profided with ChartNew.js (they have all been "picked" up from Chart.js). We will not explain each of them. Just try them !

List of easing functions : 
Linear, easeInQuad, easeOutQuad, easeInOutQuad, easeInCubic, easeOutCubic, easeInOutCubic, easeInQuart, easeOutQuart, easeInOutQuart, easeInQuint, easeOutQuint, easeInOutQuint, easeInSine, easeOutSine, easeInOutSine, easeInExpo, easeOutExpo, easeInOutExpo, easeInCirc, easeOutCirc, easeInOutCirc, easeInElastic, easeOutElastic, easeInOutElastic, easeInBack, easeOutBack, easeInOutBack, easeInBounce, easeOutBounce, easeInOutBounce


## Animation_combination

Easing functions bring a nice effect to the charts, but ... you can do more with ChartNew.js

If you want to have a blinking effect at the end of the animation (charts completely disappears and reappears several times), you would have to write your own easing function. 
Another request could be that the chart is completely displayed at the beginning and slowly disappears (<=> reverse animation).

Perhaps it is not difficult for you to write an new easing function to produce such effects, but it is not necessary with ChartNew.js. ChartNew.js provides a solution for such requests.

In chartNew.js, you can give a table of values through an option. This table will be interpreted as explained here.


[a1,a2,a3,b1,b2,b3,c1,c2,c3, .... , n1, n2, n3]

Restrictions : 
- each value in the table must be a value between 0 and 1.
- a1+b1+c1+...+n1 must be equal to 1;

Example 1 : 
[0.799,0,1,0.04,0,0,0.04,1,1,0.04,0,0,0.04,1,1,0.04,0,0,0.001,1,1]

This example will produce a blinking effect at the end of the animation.

How to interpret this table : 

When the animation value is between 0 and a1, the real animation value will evoluate between a2 and a3. 
When the animation value is between a1 and a1+b1, the real animation value will evoluate between b2 and b3. 
When the animation value is between a1+b1 and a1+b1+c1, the real animation value will evoluate between c2 and c3. 
...
When the animation value is between a1+b1+c1+.... and a1+b1+c1+...+n1, the real animation value will evoluate between n2 and n3. 

In our sample, nothing is displayed when the animation value is 0 (a2=0) and the chart is fully displayed (a3=1) when the animation value is 0.799 (a1=0.799)
When the animation value is between 0.799 (=a1) and 0.839 (=a1+b1), nothing is displayed (b2=b3=0);
When the animation value is between 0.839 (=a1+b1) and 0.879 (=a1+b1+c1), the chart is fully displayed (c2=c3=1).
Then again, the nothing is displayed when the animation value is between 0.879 and 0.919.
Then again, the chart is fully displayed when the animation value is between 0.919 and 0.959.
Then again, the nothing is displayed when the animation value is between 0.959 and 0.999.
At last, the chart is fully displayed when the animation value is between 0.999 and 1.


Example 2 : 
[1,1,0]

This will produce a reverse animation : When the animation value is 0, the chart is fully displayed (a2=1) and when the animation value is 1 (a1=1), nothing is displayed (a3=0).  

Example 3 : 
[0.33,0,1,0.33,1,0,0.34,0,1]

This will produce an animation where the chart evoluates from nothing to a full display, then a reverse animation and again a full animation.

For each triplet, you can associate a specific easing function. In our last sample, you could specify that the first part of the animation is displayed according the "easeOutQuart" function; the reverse animation is "linear", and the last animation uses the "easeOutBounce" easing function.

How to specify ? Simply associates ["easeOutQuart","linear","easeOutBounce"] to the ad-hoc option.


## Animation_on_specific_data



## animationYAxis

__Description__ : make a chart responsive (<=> size is adapted automatically to the width of the window (or to the width of the DIV in which it is included)).

**Chart types** : All

**Values** : true or false

**Default value** : 'false'

**Sample** : responsive : true

**See also** : 


## animationRadius

__Description__ : when a chart is responsive and when responsiveScaleContent option is set to true, by default, the width of the canvas as defined in your program will be considered as the normal scale. 
For instance, you define a canvas with a width of 1200 pixels in your program and a font size of 12 for the title. If your browser window has a width of 1200 pixels, the title will be drawn with a font size of 12. If your browser window has a width of 600 pixel, the title will be drawn with a font size of 6.
If you prefer that the font size defined for the title (12 in previous sample) is 12 if your browser has a width of 600 when the chart is first displayed, set option responsiveWindowInitialWidth to true.

**Chart types** : All

**Values** : true or false

**Default value** : false

**Sample** : responsiveWindowInitialWidth : true

**See also** : responsiveScaleContent


## animationRotate

__Description__ : when a chart is responsive, you can limit the maximum height of the chart with option responsiveMaxHeight.

**Chart types** : All

**Values** : positive integer value

**Default value** : 9999999 (<=> no maximum)

**Sample** : responsiveMaxHeight : 500

**See also** : 


## animationEasing

__Description__ : when a chart is responsive, you can limit the maximum width of the chart with option responsiveMaxWidth.

**Chart types** : All

**Values** : positive integer value

**Default value** : 9999999 (<=> no maximum)

**Sample** : responsiveMaxWidth : 500

**See also** : 


[[Previous Chapter|090_change_options]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Previous Page|100_010_Animation]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|100_015_ResponsiveChart]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Chapter|110_Templates]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|100_012_Animation_Easing]]<BR>