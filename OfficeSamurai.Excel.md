# AsynchronousExecuteMacro
## Overview:
The AsynchronousExecuteMacro activity allows you to execute an Excel macro asynchronously. It is a subclass of the ContinuableAsyncCodeActivity class, which enables you to continue executing the remaining activities even if the current activity fails.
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
