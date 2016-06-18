[[Previous Page|032_version_2]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|040_prerequisites]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Table of content|Home]]<BR>

# What's New in version 3 ?

This chapter describes the new possibilities introduced with version 3 (June 2016).

**Data structure**

Up to version 2, two completely different data structures were used : lines, bar (all types) and radar charts had one data structure ; pie, doughnut and polarArea charts had another.
Since version 3, the data structure used for Pie, doughtnut and polarArea is now identical to the data structure of the other charts ! 

In order to remain compatible with Nick's version, the old data structure is still valid if passed as parameter to a chart, but it will no more be supported through issues.

This changes implies some migration actions (see further in this wiki page).
    

**New Options**

No real changes to the options in version 3. Option "money", "currency" and "currencyPosition" have been added, but it is not related to the upgrade to version 3.

See description in new wiki document [[Options Array/Function|085_option_array_func]]


**Migration actions**

Because the data structure for Pie/Doughnut/PolarArea changes, it could be that several adaptations have to be brought to your code if you use one of those 3 chart types. For other chart types, no action is required.

Because the old data structure for those 3 chart types is no more supported through issues, it is <B>strongly</B> recommanded to migrate to the new data structure. To help you doing this, you can temporarily set option "generateConvertedData" to true; This will display in the console log how to set the data variable in the new structure to achieve the same result.

However, actions are required in two cases : 

***Case 1 : if you set the value to one of the template options***
To be done

***Case 2 : if you have a function associated to an option***
To be done



[[Previous Page|032_version_2]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Next Page|040_prerequisites]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; [[Top of Page|033_version_3]]<BR>