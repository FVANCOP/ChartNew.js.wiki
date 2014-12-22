[[Previous Page|030_History]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|040_prerequisites]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# Under writing - Please wait ! #

# What's New in version 2 ?


This chapter describes the new things introduced with version 2 (December 2014).

**Option value**

The biggest changes refers to the way you can specify a value for an option. With the version 2, several options can now be defined has a array of values or has a function. This could be done for almost all options, but it has been implemented to only the ones where it would make a sense. I you have a need for an option where it is not yet implemented, it should be easy to make the change in the code. Just ask for it (open an issue for it and an explanation why you will use it) and it will be implemented.

With this new possibility, several open requests could be resolved (Issue 169, issue 187, issue 84, issue 198).

see : TO BE WRITTEN

**New variables for templates**

With the first version of ChartNew.js, variables v1->v12/v13 could be used in templates for InGraphData and Annotates. With version 2, lot of others variables can be used. And adding a new variable would be easy. So if you have a request for an additional variable, just ask for it (open an issue for it and explain which variable you want) and it will be added. 

see : TO BE WRITTEN

**New options**

Several new options have been implemented : 

- AnimationByData for Pie/Doughnut/PolarArea charts - authorized values : true, false or "ByArc" see Samples/animation_pie.html, Samples/animation_doughnut.html, Samples/animation_poloararea.html
<BR>&nbsp;&nbsp;&nbsp;&nbsp;see : [[Animation - animationByData|100_010_Animation#animationbydata]]
- valueZero (0.000000...1)
- bezierCurveTension (default value 0.4)
<BR>&nbsp;&nbsp;&nbsp;&nbsp;see : [[Chart Layout - bezierCurveTension|100_070_Graph_Layout#beziercurvetension]]
- markerShape (you can now draw other shapes on points)
- responsiveMinWidth, responsiveMaxWidth, responsiveMinHeight, responsiveMaxHeight

see : TO BE WRITTEN

**Main bug fixed**

In version 2, lot of bug were fixed. This is a list of the main fixed bugs. Lot of other not yet reported bugs were discovered during the tests phase and have been fixed.

- bezierCurve not displayed has it should - https://github.com/FVANCOP/ChartNew.js/issues/173
- chart where all values are missing are not drawn - https://github.com/FVANCOP/ChartNew.js/issues/179
- Y axis problem  - https://github.com/FVANCOP/ChartNew.js/issues/200
- legend position problem - https://github.com/FVANCOP/ChartNew.js/issues/205
- logarithmic option with null or negative values - https://github.com/FVANCOP/ChartNew.js/issues/176


[[Previous Page|030_History]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|040_prerequisites]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|032_version_2]]<BR>