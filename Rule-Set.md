![GitHub Light](https://github.com/github-light.png#gh-dark-mode-only)
# How to configure set of rules
1. Copy folder 'OS developers - General\OS Rules' to the virtual machine
2. Run RuleSetInstall.exe
3. Type which set of rules you want to configure (currently there are only 'dev' and 'prod' options) and press enter
4. Restart UiPath Studio

![](https://github.com/Office-Samurai/Wiki/blob/main/Images/install_1.jpg)

# Configured rule set
| Code | Name | Level | Dev | Prod |
|---|---|---|---|---|
|[MA-DBP-028](https://docs.uipath.com/activities/lang-en/docs/ma-dbp-028)|Empty Use Outlook Account Activity|Error|x|x|
|[OS-BPR-001](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-001)|Not Allowed Variable Name|Error|x|x|
|[OS-BPR-002](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-002)|Not Allowed Argument Name|Error|x|x|
|[OS-BPR-004](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-004)|Not Allowed Main Sequence Name|Error|x|x|
|[OS-BPR-005](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-005)|Try Catch Exception Message Log Not Exists|Error|x|x|
|[OS-BPR-006](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-006)|No Reference In Add Queue Item|Error|x|x|
|[OS-BPR-007](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-007)|Ugly Selector|Warning|x|x|
|[OS-BPR-008](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-008)|Argument With Default Name|Warning|x|x|
|[OS-BPR-009](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-009)|Enabled AlterIfDisabled Option|Warning|x|x|
|[OS-BPR-010](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-010)|Empty Workflow Argument|Warning|x|x|
|[OS-BPR-011](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-011)|Hardcoded Dates|Warning|x|x|
|[OS-BPR-012](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-012)|Hardcoded Paths|Warning|x|x|
|[OS-BPR-013](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-013)|Hardcoded Emails|Error|x|x|
|[OS-BPR-014](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-014)|Comment Out Activity|Info||x|
|[OS-BPR-015](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-015)|Display Name Duplication|Warning|x||
|[OS-BPR-016](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-016)|List Of Exceptions|Info||x|
|[OS-BPR-017](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-017)|Project Name And Description|Error||x|
|[OS-BPR-018](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-018)|Workflow Annotation|Error|x|x|
|[OS-BPR-019](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-019)|List Of Credentials Usage|Info||x|
|[OS-BPR-020](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-020)|Config Enrichment|Error||x|
|[OS-BPR-021](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-021)|Init Raise Alert|Warning||x|
|[OS-BPR-022](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-022)|Try Catch In Set Transaction Status|Error||x|
|[OS-BPR-023](https://github.com/Office-Samurai/Wiki/wiki/OS-BPR-023)|CloseAllApplication In Init|Warning||x|
|[ST-ANA-003](https://docs.uipath.com/studio/v2021.10/docs/st-ana-003)|Project Workflow Count|Info||x|
|[ST-ANA-005](https://docs.uipath.com/studio/v2021.10/docs/st-ana-005)|Check Project.json Exists|Error|x|x|
|[ST-ANA-006](https://docs.uipath.com/studio/v2021.10/docs/st-ana-006)|Main Workflow Exists|Error||x|
|[ST-ANA-009](https://docs.uipath.com/studio/v2021.10/docs/st-ana-009)|File Activities Stats|Info||x|
|[ST-DBP-002](https://docs.uipath.com/studio/v2021.10/docs/st-dbp-002)|High Argument Count|Warning|x||
|[ST-DBP-007](https://docs.uipath.com/studio/v2021.10/docs/st-dbp-007)|Multiple Flowchart Layer|Warning|x||
|[ST-DBP-021](https://docs.uipath.com/activities/docs/st-dbp-021)|Hardcoded Timeout|Warning|x|x|
|[ST-DBP-023](https://docs.uipath.com/studio/v2021.10/docs/st-dbp-023)|Empty Workflow|Error|x|x|
|[ST-DBP-024](https://docs.uipath.com/studio/v2021.10/docs/st-dbp-024)|Persistence Activities Check|Error|x|x|
|[ST-DBP-025](https://docs.uipath.com/studio/v2021.10/docs/st-dbp-025)|Variables Serialization Prerequisite|Error|x|x|
|[ST-DBP-026](https://docs.uipath.com/studio/v2021.10/docs/st-dbp-026)|Delay Activity Usage|Error|x|x|
|[ST-DBP-027](https://docs.uipath.com/studio/v2021.10/docs/st-dbp-027)|Persistent Best Practice|Warning|x|x|
|[ST-DBP-028](https://docs.uipath.com/studio/v2021.10/docs/st-dbp-028)|Arguments Serialization Prerequisite|Error|x|x|
|[ST-MRD-004](https://docs.uipath.com/studio/v2021.10/docs/st-mrd-004)|Unreachable Activities|Error||x|
|[ST-MRD-005](https://docs.uipath.com/studio/v2021.10/docs/st-mrd-005)|Redundant Sequences|Error|x|x|
|[ST-MRD-007](https://docs.uipath.com/studio/v2021.10/docs/st-mrd-007)|Nested If Clauses|Warning|x||
|[ST-MRD-008](https://docs.uipath.com/studio/v2021.10/docs/st-mrd-008)|Empty Sequence|Error|x|x|
|[ST-MRD-009](https://docs.uipath.com/studio/v2021.10/docs/st-mrd-009)|Deeply Nested Activities|Warning|x||
|[ST-NMG-005](https://docs.uipath.com/studio/v2021.10/docs/st-nmg-005)|Variable Overrides Variable|Warning|x|x|
|[ST-NMG-006](https://docs.uipath.com/studio/v2021.10/docs/st-nmg-006)|Variable Overrides Argument|Error|x|x|
|[ST-NMG-008](https://docs.uipath.com/studio/v2021.10/docs/st-nmg-008)|Variable Length Exceeded|Warning|x||
|[ST-NMG-016](https://docs.uipath.com/studio/v2021.10/docs/st-nmg-016)|Argument Length Exceeded|Warning|x||
|[ST-PRR-004](https://docs.uipath.com/studio/v2021.10/docs/st-prr-004)|Hardcoded Delay Activity|Warning|x|x|
|[ST-REL-006](https://docs.uipath.com/studio/v2021.10/docs/st-rel-006)|Infinite Loop|Warning|x|x|
|[ST-SEC-007](https://docs.uipath.com/studio/v2021.10/docs/st-sec-007)|SecureString Argument Usage|Error||x|
|[ST-SEC-008](https://docs.uipath.com/studio/v2021.10/docs/st-sec-008)|SecureString Variable Usage|Error||x|
|[ST-SEC-009](https://docs.uipath.com/studio/v2021.10/docs/st-sec-009)|SecureString Misusage|Warning||x|
|[ST-USG-005](https://docs.uipath.com/studio/v2021.10/docs/st-usg-005)|Hardcoded Activity Properties|Warning|x|x|
|[ST-USG-009](https://docs.uipath.com/studio/v2021.10/docs/st-usg-009)|Unused Variables|Error|x|x|
|[ST-USG-024](https://docs.uipath.com/studio/v2021.10/docs/st-usg-024)|Unused saved for Later|Error|x|x|
|[ST-USG-025](https://docs.uipath.com/studio/v2021.10/docs/st-usg-025)|Saved Value Misuse|Error|x|x|
|[UI-ANA-017](https://docs.uipath.com/activities/docs/ui-ana-017)|ContinueOnError True|Info||x|
|[UI-ANA-018](https://docs.uipath.com/activities/docs/ui-ana-018)|List OCR/Image Activities|Info||x|
|[UI-DBP-013](https://docs.uipath.com/activities/docs/ui-dbp-013)|Excel Automation Misuse|Error|x|x|
|[UI-PRR-001](https://docs.uipath.com/activities/docs/ui-prr-001)|Simulate Click|Warning|x|x|
|[UI-PRR-002](https://docs.uipath.com/activities/docs/ui-prr-002)|Simulate Type|Warning|x|x|
|[UI-PRR-003](https://docs.uipath.com/activities/docs/ui-prr-003)|Open Application Misuse|Warning|x|x|
|[UI-PRR-004](https://docs.uipath.com/activities/docs/ui-prr-004)|Hardcoded Delays|Warning|x|x|
|[XL-DBP-027](https://docs.uipath.com/activities/docs/xl-dbp-027)|Empty Use Excel File Activity|Error|x|x|