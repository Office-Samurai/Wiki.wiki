# OfficeSamuraiREFramework 23.4.0 Release Notes
OfficeSamuraiREFramework 23.4.0 is an enhancement of the standard UiPath REFamework, tailor-made for increased 'windows' compatibility (.net6).
## Project Settings:
* windows (.net6) compability 
* Modern design turned off
* Default log entry and log exit settings applied to the Invoke Workflow (only invocation). This change will save time when setting properties to 'No' for components that should not be logged.
* UI interaction's default values for delay after and delay before changed to 0ms (only for debugging).This is to capture more errors related to element loading during development, allowing a more stable version to go into production that will work with gentler (larger) delays.
* Default browser switched from IE to Chrome
* Simulate property set to true by default
## Framework Specifics:
* All packages adjusted to version 23.4
* OfficeSamurai.Standard's latest package version integrated for windows (.net6) compatibility (OfficeSamurai.Standard 2.1.0)
* Unnecessary test cases removed and a sandbox added
* Improvements made to 'close all applications' and 'kill all processes' instances, with raise alert and screenshot addition for initialization errors, in line with best practices
* 'Log Job Information' activity added at the beginning of the initialization, logging all job details (process version, execution origin, tenant, folder, license type, etc.)
* Config enrichment added, returning dictionary(string,string) and trimming all values. This enhancement is designed to eliminate the need for constantly using .toString and .trim methods each time the config is referenced, thus enhancing code efficiency and readability.
* Some rules removed, such as those related to config enrichment, alerts, 'close all app', 'kill all processes' and any rules related to settings which are now set by default in the project (e.g., simulate property).
* Only a single set of rules exists for the analyzer; the wizard does not attach any company policy or governance file. This is designed to simplify use and improve user experience.
* Please make sure to review the changes and adjust your workflows accordingly. Let's continue to improve our automation processes together!
