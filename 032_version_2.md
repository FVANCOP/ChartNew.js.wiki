[[Previous Page|030_History]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|040_prerequisites]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# Under writing - Please be patient - available soon

# What's New in version 2 ?


This chapter describes the new possibilities introduced with version 2 (December 2014).

**Option value**

The biggest changes refers to the way you can specify a value for an option, a data specification of a dataset specification. With the version 2, several options, data specifications and dataset specifications can now be defined as a array of values or as a function. This could be done for almost all options, but it has been implemented to only the ones where it would make a sense. I you have a need for an option where it is not yet implemented, it should be easy to make the change in the code. Just ask for it (open an issue for it and an explanation why you will use it) and it will be implemented.

See description in new wiki document [[Options Array/Function|085_option_array_func]]

With this new possibility, several open requests could be resolved (Issue 169, issue 187, issue 84, issue 198).

Options for which it has been implemented : 
- all inGraphData options
- markerShape
- pointDotStrokeColor
- pointDotStrokeWidth 
- scaleSteps
- scaleStartValue
- scaleStepWidth
- AnnotateDisplay
- bezierCurve
- bezierCurveTension
- graphMin (a function can be associated, not an array)
- graphMax (a function can be associated, not an array)

Data specification for which it is implemented : 
- color

Datasets specifications for which it is implemented : 
- StrokeColor 
- fillColor
- markerShape
- pointDotStrokeColor
- pointDotStrokeWidth

see [[Options Array/Function|085_option_array_func]]


**New specifications**

New specifications for [[Line datasets|070_010_Line#markershape - pointdotradius - pointstrokewidth]] and for [[Radar datasets|070_040_Radar#markershape - pointdotradius - pointstrokewidth]] :you can now draw several markers on points : circles, diamonds, squares, plus, cross and triangles.

![markers](http://fvancop.github.io/ChartNew.js/Canvas/makers.png)
 
**New variables for templates**

With the first version of ChartNew.js, variables v1->v12/v13 could be used in templates for InGraphData and Annotates. With version 2, lot of others variables can be used. And creating a new variable would be easy. So if you have a request for an additional variable, just ask for it (open an issue for it and explain which variable you want) and it will be added. 

See complete list of variables in [[Template Variables/Function|120_Template_variables]]

**New options**

Several new options have been implemented : 

- [[Animation - animationByData|100_010_Animation#animationbydata]]
- [[Other options - zeroValue|100_900_other_options#zerovalue]]
- [[Chart Layout - bezierCurveTension|100_070_Graph_Layout#beziercurvetension]]
- [[Chart Layout - markerShape|100_070_Graph_Layout#markershape]]
- new responsive options [[responsiveMaxHeight|100_015_ResponsiveChart#responsivemaxheight]]
 ; [[responsiveMaxWidth|100_015_ResponsiveChart#responsivemaxwidth]]
; [[responsiveMinHeight|100_015_ResponsiveChart#responsiveminheight]]
; [[responsiveMinWidth|100_015_ResponsiveChart#responsiveminwidth]]


**Main fixed bugs**

In version 2, lot of bugs were fixed. This is a list of the main fixed bugs. Lot of other not yet reported bugs were discovered during the tests phase and have been fixed.

- bezierCurve not displayed has it should - https://github.com/FVANCOP/ChartNew.js/issues/173
- chart where all values are missing are not drawn - https://github.com/FVANCOP/ChartNew.js/issues/179
- Y axis problem  - https://github.com/FVANCOP/ChartNew.js/issues/200
- legend position problem - https://github.com/FVANCOP/ChartNew.js/issues/205
- logarithmic option with null or negative values - https://github.com/FVANCOP/ChartNew.js/issues/176

**Incompatibility with version 1**

In first version, it was already possible to associate a function to some data/datasets elements (the color elements). In version 2, the parameters passed to the function have been completely reviewed. 
If you have such functions in your charts specifications, you will have to review your code.

See : [[Option Functions|130_option_functions]]


[[Previous Page|030_History]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|040_prerequisites]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|032_version_2]]<BR>