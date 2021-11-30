# OS-BPR-005 - Try Catch Exception Message Log Not Exists

**Rule ID:** OS-BPR-005

**Scope:** Workflow

## Description
Rule checks if in each catch block log message exists with exception.message method inside.


## Recommendation
Always remember to log in “catch” the fact the exception has been thrown (log strComponentName + exception.message)
***
![](https://github.com/OfficeSamurai/UiPath-Office-Samurai-Workflow-Analyzer/blob/main/wiki_images/BPR005_1.jpg)

![](https://github.com/OfficeSamurai/UiPath-Office-Samurai-Workflow-Analyzer/blob/main/wiki_images/BPR005_2.jpg)