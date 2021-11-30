# OS-BPR-021 - Init Raise Alert

**Rule ID:** OS-BPR-021

**Scope:** Project

## Description
Rule checks if Raise Alert activity was added after Init Fail.

## Recommendation
In ReFramework, if init fails  2.15.1.	Raise alert “Bot “ + Config(“OrchestratorQueueName”).ToString + “System error at initialization: “ + SystemError.Message + “ at Source: “ + SystemError.SourceMind that Raise Alert activity has a limit for Notification parameter – max length of message is 512, so it is advisable to cut the message (for example by using Left or Substring methods).
***
![](https://github.com/OfficeSamurai/UiPath-Office-Samurai-Workflow-Analyzer/blob/main/wiki_images/BPR021_1.jpg)