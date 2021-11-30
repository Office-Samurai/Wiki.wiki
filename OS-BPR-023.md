# OS-BPR-023 - CloseAllApplication In Init

**Rule ID:** OS-BPR-023

**Scope:** Project

## Description
Rule checks if KillAllProcesses.xaml has been removed and CloseAllApplications.xaml exists in Init.


## Recommendation
In Init, instead of all CloseAllApplications.xaml and KillAllProcesses.xaml components, use only one CloseAllApplications.xaml at the very beginning.
***
![](https://github.com/Office-Samurai/Wiki/blob/main/Images/BPR023_1.jpg)