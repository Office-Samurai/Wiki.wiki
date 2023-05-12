* [Asynchronous Execute Macro](https://github.com/Office-Samurai/Wiki/wiki/OfficeSamurai.Excel/#asynchronous-execute-macro)
* [Auto Filter](https://github.com/Office-Samurai/Wiki/wiki/OfficeSamurai.Excel/#auto-filter)
* [Close Workbook](https://github.com/Office-Samurai/Wiki/wiki/OfficeSamurai.Excel/#close-workbook)
* [Filter Pivot Table](https://github.com/Office-Samurai/Wiki/wiki/OfficeSamurai.Excel/#filter-pivot-table)
* [Find Cell](https://github.com/Office-Samurai/Wiki/wiki/OfficeSamurai.Excel/#find-cell)
* [Get All Opened Workbooks](https://github.com/Office-Samurai/Wiki/wiki/OfficeSamurai.Excel/#get-all-opened-workbooks)
* [Get Workbook](https://github.com/Office-Samurai/Wiki/wiki/OfficeSamurai.Excel/#get-workbook)
* [Save As](https://github.com/Office-Samurai/Wiki/wiki/OfficeSamurai.Excel/#save-as)
* [Show All Data](https://github.com/Office-Samurai/Wiki/wiki/OfficeSamurai.Excel/#show-all-data)

# Asynchronous Execute Macro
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


# Auto Filter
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


# Close Workbook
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


***


# Filter Pivot Table
## Overview:
The FilterPivotTable activity allows you to filter a specific field in a pivot table based on a specified value. It is a subclass of the ContinuableAsyncCodeActivity class, which enables you to continue executing the remaining activities even if the current activity fails.
## Properties:
| Property | Type | Description |
| --- | --- | --- |
| optionList| Enum (OptionList)| The way in which the column will be filtered.|
| ContinueOnError| InArgument<bool>| If set to true, continues executing the remaining activities even if the current activity has failed.|
| FilePath| InArgument<string>| The path to the Excel workbook file.|
| SheetName| InArgument<string>| The name of the worksheet containing the pivot table.|
| PivotTableName| InArgument<string>| The name of the pivot table to be filtered.|
| FilterFieldName| InArgument<string>| The name of the field in the pivot table to be filtered.|
| Value| InArgument<string>| The value to be used for filtering the pivot table.|
## Usage & Example:
The FilterPivotTable activity is used to filter a specific field in a pivot table based on a specified value.

Example:

> FilterPivotTable
> - optionList: Equals
> - ContinueOnError: True
> - FilePath: "C:\Path\to\Workbook.xlsx"
> - SheetName: "Sheet1"
> - PivotTableName: "PivotTable1"
> - FilterFieldName: "Category"
> - Value: "Electronics"
## Exceptions:
| Exception | Description |
| --- | --- |
| System.Runtime.InteropServices.COMException| Thrown when there is an error setting the Visible property of the PivotItem class during filtering.|
## Remarks:
The FilterPivotTable activity filters a specific field in a pivot table based on the selected filtering option (e.g., Equals, Contains, StartsWith, EndsWith) and the specified value. It opens the Excel workbook, retrieves the desired worksheet and pivot table, and filters the specified field based on the selected option and value. If an exception occurs during the filtering process, the activity will catch it and, depending on the ContinueOnError property value, either continue executing the workflow or propagate the exception.


***


# Find Cell
## Overview:
The FindCell activity allows you to find a cell with a specific text value in a specified range of an Excel worksheet. It is a subclass of the ContinuableAsyncCodeActivity class, which enables you to continue executing the remaining activities even if the current activity fails.
## Properties:
| Property | Type | Description |
| --- | --- | --- |
| ContinueOnError| InArgument<bool>| If set to true, continues executing the remaining activities even if the current activity has failed.|
| Workbook| InArgument<excel.Workbook>| The Excel workbook object in which to search for the cell.|
| TextToFind| InArgument<string>| The text value to search for in the Excel worksheet.|
| SheetName| InArgument<string>| The name of the worksheet in which to search for the cell. If not specified, the search will be performed in the active sheet of the workbook.|
| Range| InArgument<excel.Range>| The range of cells in which to search for the cell.|
| CellRange| OutArgument<excel.Range>| The range of the found cell.|
| CellAddress| OutArgument<string>| The address of the found cell.|
| Xposition| OutArgument<int>| The X-position (left position) of the found cell.|
| Yposition| OutArgument<int>| The Y-position (top position) of the found cell.|
| ColumnIndex| OutArgument<int>| The column index of the found cell.|
| RowIndex| OutArgument<int>| The row index of the found cell.|
## Exceptions:
| Exception | Description |
| --- | --- |
| ArgumentNullException| Thrown when the Workbook or TextToFind argument is null.|
| System.ArgumentException| Thrown when the specified sheet name cannot be found in the workbook.|
| Exception| Thrown when there is an error finding the text in the worksheet.|
## Remarks:
The FindCell activity searches for a cell with a specific text value within the specified range of an Excel worksheet. If a cell is found, the activity retrieves information about the cell, such as the cell range, address, position, column index, and row index. The search is case-sensitive. If the cell is not found, the output properties will have default values or be null.


***


# Get All Opened Workbooks
## Overview:
The GetAllOpenedWorkbooks activity allows you to retrieve a list of all opened workbooks in Excel. It is a subclass of the ContinuableAsyncCodeActivity class, which enables you to continue executing the remaining activities even if the current activity fails.
## Properties:
| Property | Type | Description |
| --- | --- | --- |
| ContinueOnError| InArgument<bool>| If set to true, continues executing the remaining activities even if the current activity has failed.|
| ListOfWorkbooks| OutArgument<List<Microsoft.Office.Interop.Excel.Workbook>>| The list of opened workbooks in Excel.|
## Usage & Example:
The GetAllOpenedWorkbooks activity is used to retrieve a list of all opened workbooks in Excel.

Example:

> GetAllOpenedWorkbooks
> - ContinueOnError: True
> - ListOfWorkbooks: openedWorkbooksList
## Remarks:
The GetAllOpenedWorkbooks activity retrieves a list of all opened workbooks in Excel. It iterates over the Excel processes, identifies the main window handle, and retrieves the child window handle associated with the Excel application. Using the child window handle, it obtains the Excel application object and then retrieves the opened workbooks within that application. The list of opened workbooks is returned as an output.


***


# Get Workbook
## Overview:
The GetWorkbook activity is used to open an Excel workbook based on the file path or workbook name. It is a subclass of the ContinuableAsyncCodeActivity class, which allows continuing the execution of remaining activities even if an error occurs in the current activity.
## Properties:
| Property | Type | Description |
| --- | --- | --- |
| ContinueOnError| InArgument<bool>| If set to true, continues executing the remaining activities even if an error occurs in the current activity.|
| WorkbookPath| InArgument<string>| The path to the workbook file to be opened.|
| WorkbookName| InArgument<string>| The name of the workbook to be opened.|
| WorkbookObject| OutArgument<Microsoft.Office.Interop.Excel.Workbook>| The object representing the opened Excel workbook.|
| ActivateSheet| InArgument<string>| The name of the sheet to be activated after opening the workbook.|
| VisibleMode| InArgument<bool>| Specifies whether the workbook will be visible after opening.|
| RegexMatching| InArgument<bool>| Specifies whether the workbook name will be compared using a regular expression.|
| IgnoreCase| InArgument<bool>| Specifies whether the workbook name comparison should be case-insensitive.|
## Usage & Example:
To use the GetWorkbook activity, follow these steps:

1. Drag the activity to the workflow.
2. Provide either the WorkbookPath or WorkbookName argument.
3. Set any additional properties as per your requirements.
4. Optional: Set the ActivateSheet property to specify the sheet to activate after retrieving the workbook.
5. Optional: Set the VisibleMode property to control the visibility of the Excel application window.
6. Optional: Set the RegexMatching and IgnoreCase properties to customize the workbook name matching behavior.
## Exceptions:
| Exception | Description |
| --- | --- |
| ArgumentException| Thrown when there is an issue with the input arguments or finding the workbook.|
| Exception| Thrown when there is an unexpected error opening the workbook.|
## Remarks:
The GetWorkbook activity is used to open an Excel workbook. Based on the file path or workbook name, the activity opens the workbook in the Excel application. If a sheet name is provided in the ActivateSheet property, the activity activates that sheet after opening the workbook. The VisibleMode property determines whether the workbook will be visible after opening. If the RegexMatching property is true, the workbook name will be compared using a regular expression. If the IgnoreCase property is true, the workbook name comparison will be case-insensitive.


***


# Save As 
## Overview:
The **SaveAs** activity is used to save an Excel workbook to a specified output path. This activity is part of the Excel activities package and can be used to interact with Excel files.
## Properties:
| Property | Type | Description |
| --- | --- | --- |
| Workbook| Workbook| Specifies the input Workbook object to be saved.|
| OutputPath| String| Specifies the path where the workbook should be saved.|
| Format| excel.XlFileFormat| Specifies the file format in which the workbook should be saved.|
| SetFormat| Boolean| Specifies whether to set the file format when saving the workbook. If set to true, the Format argument will be used; otherwise, the default file format will be used.|
| ContinueOnError| InArgument<bool>| If set to true, the execution of the remaining activities will continue even if this activity fails.|
## Exceptions:
| Exception | Description |
| --- | --- |
| ArgumentNullException| Thrown when either the Workbook or OutputPath argument is null.|


***


# Show All Data 
## Overview:
The **ShowAllData** activity is used to remove filters, unhide rows, and unhide columns in an Excel worksheet. This activity is part of the Excel activities package and can be used to manipulate data visibility in Excel files.
## Properties:
| Property | Type | Description |
| --- | --- | --- |
| SheetName| String| Specifies the name of the worksheet to perform the actions on. If left blank, the actions will be applied to the active worksheet.|
| Workbook| Workbook| Specifies the input Workbook object that contains the worksheet.|
| ContinueOnError| InArgument<bool>| If set to true, the execution of the remaining activities will continue even if this activity fails.|
| RemoveFilters| Boolean| Specifies whether to remove filters from the worksheet|
| UnhideRows| Boolean| Specifies whether to unhide all rows in the worksheet.|
| UnhideColumns| Boolean| Specifies whether to unhide all columns in the worksheet.|
| DoForEachSheets| Boolean| Specifies whether to apply the actions for each sheet in the workbook. If set to true, the SheetName argument will be ignored, and the actions will be applied to all sheets.|
## Usage & Example:
To use the ShowAllData activity, follow these steps:

1. Drag the activity to the workflow.
2. Provide the Workbook argument with the Workbook object that contains the worksheet.
3. Optional: Set the SheetName property to specify the name of the worksheet to perform the actions on. If left blank, the actions will be applied to the active worksheet.
4. Set the desired properties (RemoveFilters, UnhideRows, UnhideColumns, DoForEachSheets) based on the actions you want to perform.
## Exceptions:
| Exception | Description |
| --- | --- |
| ArgumentNullException| Thrown when the Workbook argument is null.|
| ArgumentException| Thrown when the specified sheet name is not found in the workbook (if SheetName is provided).|