# ConfigEnrichment
## Overview
**ConfigEnrichment** is a custom activity for UiPath that enhances a configuration dictionary by replacing specific placeholders with their corresponding values, such as the username, user profile path, and machine name.
## Arguments
### Input
* **Config**(InOutArgument<Dictionary<string, object>>): The configuration dictionary to be enriched. It should contain keys and their corresponding values, with placeholders to be replaced.
### Common
* **ContinueOnError**(InArgument<bool>): If set to **true**, the execution of the remaining activities will continue even if the current activity fails. The default value is **false**.
## Usage
1. Add the **ConfigEnrichment** activity to your UiPath workflow.
2. Bind the **Config** property to an existing dictionary or create a new one.
3. Use the enriched **Config** dictionary in subsequent activities in your workflow.

***

# ConvertColumnIndex 
## Overview
**ConvertColumnIndex** is a custom activity for UiPath that converts a column index between its name (e.g., "A", "B", "C") and its number (e.g., 1, 2, 3) in a spreadsheet. You can choose between two options: "ToNumber" and "ToName".
## Arguments
### Input
* **optionList** (OptionList): The way how the column index will be converted. It can be either "ToNumber" or "ToName".
* **ColumnName** (InArgument<string>): The column name to be converted into a number when **optionList** is set to "ToNumber". It should not be provided when **optionList** is set to "ToName".
* **ColumnNumber** (InArgument<int>): The column number to be converted into a name when **optionList** is set to "ToName". It should not be provided when **optionList** is set to "ToNumber".
### Common
* **ContinueOnError** (InArgument<bool>): If set to **true**, the execution of the remaining activities will continue even if the current activity fails. The default value is **false**.
### Output
* **ConvertedColumnIndex** (InArgument<string>): The result of the column index conversion.
## Usage
1. Add the **ConvertColumnIndex** activity to your UiPath workflow.
2. Choose the conversion option in the **optionList** property.
3. Set the input properties (**ColumnName** or **ColumnNumber**) based on the selected conversion option.
4. Bind the **ConvertedColumnIndex** property to a variable to store the conversion result.
## Examples & Use Cases
### Example 1: Convert a Column Name to a Number
1. Add the **ConvertColumnIndex** activity to your workflow.
2. Set the **optionList** property to "ToNumber".
3. Set the **ColumnName** property to the column name you want to convert, e.g., "A".
4. Bind the **ConvertedColumnIndex** property to a variable, e.g., **convertedColumnIndex**.
After executing the activity, the **convertedColumnIndex** variable will have the value "1".
### Example 2: Convert a Column Number to a Name
1. Add the **ConvertColumnIndex** activity to your workflow.
2. Set the **optionList** property to "ToName".
3. Set the **ColumnNumber** property to the column number you want to convert, e.g., 1.
4. Bind the **ConvertedColumnIndex** property to a variable, e.g., **convertedColumnIndex**.
After executing the activity, the **convertedColumnIndex** variable will have the value "A".
### Use Case: Manipulating Spreadsheet Column Indices
This activity can be helpful when working with spreadsheet applications like Microsoft Excel or Google Sheets. You can use it to convert between column indices in various scenarios, such as selecting a range of cells, sorting columns, or manipulating data.

