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


***

# ConvertToHTMLBody 
## Overview
**ConvertToHTMLBody** is a custom activity for UiPath that converts a DataTable into an HTML table. The generated HTML table can be used as a body in email messages or for other purposes that require an HTML representation of tabular data. You can also customize the font size of the table's content.
## Arguments
### Input
* **Table** (InArgument<DataTable>): The DataTable to be converted into an HTML table. This is a required argument.
* **FontSize** (InArgument<int>): The font size to be used in the HTML table. Default value is 10.
### Common
* **ContinueOnError** (InArgument<bool>): If set to **true**, the execution of the remaining activities will continue even if the current activity fails. The default value is **false**.
### Output
* **HTMLBody** (OutArgument<string>): The generated HTML table as a string.
## Usage
1. Add the **ConvertToHTMLBody** activity to your UiPath workflow.
2. Bind the **Table** property to the DataTable you want to convert into an HTML table.
3. Optionally, set the **FontSize** property to a desired value.
4. Bind the **HTMLBody** property to a variable to store the generated HTML table.
## Examples & Use Cases
### Example 1: Convert a DataTable to an HTML Table
1. Add the **ConvertToHTMLBody** activity to your workflow.
2. Bind the **Table** property to the DataTable you want to convert, e.g., **data**.
3. Bind the **HTMLBody** property to a variable, e.g., **htmlBody**.
After executing the activity, the **htmlBody** variable will contain the generated HTML table.
### Example 2: Convert a DataTable to an HTML Table with Custom Font Size
1. Add the **ConvertToHTMLBody** activity to your workflow.
2. Bind the **Table** property to the DataTable you want to convert, e.g., data.
3. Set the **FontSize** property to a desired value, e.g., 14.
4. Bind the **HTMLBody** property to a variable, e.g., **htmlBody**.
After executing the activity, the **htmlBody** variable will contain the generated HTML table with the specified font size.
### Use Case: Sending an Email with an HTML Table
This activity can be helpful when you need to send an email that includes tabular data in the body. You can use the **ConvertToHTMLBody** activity to generate an HTML table from a DataTable and then use the resulting HTML table as the body of an email message using UiPath's **Send Outlook Mail Message** or **Send SMTP Mail Message** activities.
