# AsynchronousExecuteMacro
## Overview:
The AsynchronousExecuteMacro activity allows you to execute an Excel macro asynchronously. It is a subclass of the ContinuableAsyncCodeActivity class, which enables you to continue executing the remaining activities even if the current activity fails.
## Properties:
| Property | Type | Description |
| --- | --- | --- |
| ContinueOnError| InArgument<bool>| If set to true, continues executing the remaining activities even if the current activity has failed.|
| Workbook| InArgument<excel.Workbook>| The Excel workbook object on which the macro should be executed.|
| MacroName| InArgument<string>| The name of the macro to be executed.|
## Usage & Example:
The AsynchronousExecuteMacro activity is used to execute an Excel macro asynchronously. It requires a Workbook object and the name of the macro to be executed.
Example:
> AsynchronousExecuteMacro
> - ContinueOnError: True
> - Workbook: workbookObject
> - MacroName: "MyMacro"
## Exceptions:
| Exception | Description |
| --- | --- |
| ArgumentException| Thrown when the MacroName argument is null or contains only whitespace.|
| Exception| Thrown when the Excel application cannot be obtained from the workbook's parent.|
## Remarks:
The AsynchronousExecuteMacro activity executes the specified macro using the Excel application obtained from the workbook's parent. It runs the macro asynchronously in a separate task to prevent blocking the workflow execution. If an exception occurs during the macro execution, it can be handled based on the value of the ContinueOnError property. If ContinueOnError is set to false, the exception is propagated and the workflow stops. If ContinueOnError is set to true, the exception is caught, and the workflow continues executing the remaining activities.


***


# Autofilter
## Overview:
The Autofilter activity allows you to apply or remove an autofilter to a specified worksheet in an Excel workbook. It is a subclass of the ContinuableAsyncCodeActivity class, which enables you to continue executing the remaining activities even if the current activity fails.
## Properties:
| Property | Type | Description |
| --- | --- | --- |
| ContinueOnError| InArgument<bool>| If set to true, continues executing the remaining activities even if the current activity has failed.|
| SheetName| InArgument<string>| The name of the worksheet to which the autofilter should be applied or removed.|
| Workbook| InArgument<excel.Workbook>| The Excel workbook object that contains the worksheet.|
| RemoveAutofilter| bool| If true, removes the existing autofilter from the worksheet. If false, applies the autofilter.|
## Usage & Example:
The Autofilter activity is used to apply or remove an autofilter to a specified worksheet in an Excel workbook.

Example:

> Autofilter
> - ContinueOnError: True
> - SheetName: "Sheet1"
> - Workbook: workbookObject
> - RemoveAutofilter: False
## Exceptions:
| Exception | Description |
| --- | --- |
| ArgumentNullException| Thrown when the **Workbook** argument is null.|
| ArgumentException| Thrown when the **SheetName** argument is null or contains only whitespace.|
| ArgumentException| Thrown when the specified sheet name cannot be found in the workbook.|
| Exception| Thrown when the specified sheet cannot be obtained from the workbook or an error occurs during the autofilter operation.|


***


# CloseWorkbook
## Overview:
The CloseWorkbook activity allows you to close an Excel workbook. It is a subclass of the ContinuableAsyncCodeActivity class, which enables you to continue executing the remaining activities even if the current activity fails.
## Properties:
| Property | Type | Description |
| --- | --- | --- |
| ContinueOnError| InArgument<bool>| If set to true, continues executing the remaining activities even if the current activity has failed.|
| Workbook| InArgument<Microsoft.Office.Interop.Excel.Workbook>| The Excel workbook object to be closed.|
## Exceptions:
| Exception | Description |
| --- | --- |
| ArgumentNullException| Thrown when the Workbook argument is null.|
| Exception| Thrown when the Excel application cannot be obtained from the workbook's parent or an error occurs during the workbook closing operation.|
## Remarks:
The CloseWorkbook activity closes the specified workbook. If there are no more workbooks open in the Excel application, the activity also quits the application. If only one workbook is open, the activity closes the workbook and quits the application. If multiple workbooks are open, the activity simply closes the specified workbook.