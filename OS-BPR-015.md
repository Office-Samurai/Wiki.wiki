# OS-BPR-015 - Display Name Duplication

**Rule ID:** OS-BPR-015

**Scope:** Workflow

## Description

This rule analyzes the display names of activities and determines whether they are repetitive or generic.
In contrast to UiPath official Display Name Duplication rule this one allows to define exceptions (we can indicate which names should not be taken into consideration using regex in parameter - by default: 'Sequence', 'Body', 'Do', 'Log Message').

## Recommendation
Activity display names be unique in the scope of file.
***
![](https://github.com/OfficeSamurai/UiPath-Office-Samurai-Workflow-Analyzer/blob/main/wiki_images/BPR015_1.jpg)

![](https://github.com/OfficeSamurai/UiPath-Office-Samurai-Workflow-Analyzer/blob/main/wiki_images/BPR015_2.jpg)