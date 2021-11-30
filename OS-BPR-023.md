# OS-BPR-023 - CloseAllApplication In Init

**Rule ID:** OS-BPR-023

**Scope:** Project

## Description
Rule checks if KillAllProcesses.xaml has been removed and CloseAllApplications.xaml exists in Init.


## Recommendation
In Init, instead of all CloseAllApplications.xaml and KillAllProcesses.xaml components, use only one CloseAllApplications.xaml at the very beginning.
***
![](https://github.com/OfficeSamurai/UiPath-Office-Samurai-Workflow-Analyzer/blob/main/wiki_images/BPR023_1.jpg)