# OS-BPR-022 - Try Catch In Set Transaction Status

**Rule ID:** OS-BPR-022

**Scope:** Project

## Description
Rule checks if Try Catch was replaced in SetTransactionStatus.xaml.

## Recommendation
In SetTransactionStatus.xaml, for System Exception replace Try Catch at the end (try: CloseAllApplications.xaml, catch: KillAllProcesses.xaml) with one CloseAllApplications.xaml
***
![](https://github.com/Office-Samurai/Wiki/blob/main/Images/BPR022_1.jpg)

![](https://github.com/Office-Samurai/Wiki/blob/main/Images/BPR022_2.jpg)