# Config Enrichment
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


# Convert Column Index 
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


# Convert To HTML Body 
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


***


# Copy Column
## Overview
**CopyColumn** is a custom activity for UiPath that allows you to copy a specific column from one DataTable (**OldDataTable**) to another DataTable (**NewDataTable**). You can also specify if you want to force a merge of the column even if the row count of the two DataTables is different by setting the **ForceMerge** property.
## Arguments
### Input
* **OldDataTable** (InArgument<DataTable>): The DataTable from which the column will be copied. This is a required argument.
* **NewDataTable** (InArgument<DataTable>): The DataTable to which the column will be added. This is a required argument.
* **ColumnName** (InArgument<string>): The name of the column to be copied. This is a required argument.
* **ForceMerge** (bool): If set to **true**, the activity will add additional rows to the **NewDataTable** to match the row count of the **OldDataTable** before copying the column. Default value is **false**.
### Common
* **ContinueOnError** (InArgument<bool>): If set to **true**, the execution of the remaining activities will continue even if the current activity fails. The default value is **false**.
## Usage
1. Add the **CopyColumn** activity to your UiPath workflow.
2. Bind the **OldDataTable** property to the DataTable containing the column you want to copy.
3. Bind the **NewDataTable** property to the DataTable to which you want to add the copied column.
4. Set the **ColumnName** property to the name of the column you want to copy.
5. Optionally, set the **ForceMerge** property to **true** if you want to force a merge of the column even if the row count of the two DataTables is different.
## Examples & Use Cases
### Example: Copy a Column from One DataTable to Another
1. Add the **CopyColumn** activity to your workflow.
2. Bind the **OldDataTable** property to the DataTable containing the column you want to copy, e.g., **oldData**.
3. Bind the **NewDataTable** property to the DataTable to which you want to add the copied column, e.g., **newData**.
4. Set the **ColumnName** property to the name of the column you want to copy, e.g., "ColumnNameToCopy".

After executing the activity, the specified column will be copied from **oldData** to **newData**.
### Use Case: Combine Data from Multiple DataTables
If you have multiple DataTables with related data and you want to combine specific columns from each DataTable into a single, consolidated DataTable, you can use the **CopyColumn** activity to copy the required columns from each source DataTable to the consolidated DataTable.


***


# Escape Metacharacters 
## Overview
**EscapeMetacharacters** is a custom activity for UiPath that allows you to escape metacharacters in a given input text based on the specified escape mode. The available escape modes are REGEX, HTML, SQL, and POLISH_CHARACTERS. Based on the chosen escape mode, the activity replaces the metacharacters with their escaped versions.
## Arguments
### Input
* **InputText** (InArgument<string>): The input text containing metacharacters to be escaped. This is a required argument.
* **EscapeMode** (EscapeMetacharactersMethods.EscapeMode): The escape mode to be used for escaping metacharacters. Choose from REGEX, HTML, SQL, and POLISH_CHARACTERS. Default is REGEX.
### Common
* **ContinueOnError** (InArgument<bool>): If set to **true**, the execution of the remaining activities will continue even if the current activity fails. The default value is **false**.
### Output
* **OutputText** (OutArgument<string>): The input text with the metacharacters escaped according to the specified escape mode.
## Usage
1. Add the **EscapeMetacharacters** activity to your UiPath workflow.
2. Bind the **InputText** property to the text containing metacharacters to be escaped.
3. Set the **EscapeMode** property to the desired escape mode (REGEX, HTML, SQL, or POLISH_CHARACTERS).
4. Bind the **OutputText** property to a variable that will store the escaped text.
## Examples & Use Cases
### Example: Escape HTML Metacharacters in a Text
1. Add the **EscapeMetacharacters** activity to your workflow.
2. Bind the **InputText** property to the text containing HTML metacharacters to be escaped, e.g., **<html>Some text "with" metacharacters</html>**.
3. Set the **EscapeMode** property to **HTML**.
4. Bind the **OutputText** property to a variable that will store the escaped text, e.g., **escapedHtmlText**.

After executing the activity, the **escapedHtmlText** variable will contain the escaped text, e.g., **&lt;html&gt;Some text &quot;with&quot; metacharacters&lt;/html&gt;**.
## Use Case: Sanitize User Input for SQL Queries
If you have a user input that will be used in an SQL query, you can use the **EscapeMetacharacters** activity to escape any SQL metacharacters in the input to prevent SQL injection attacks.
1. Add the **EscapeMetacharacters** activity to your workflow.
2. Bind the **InputText** property to the user input text containing SQL metacharacters to be escaped, e.g., **userInput**.
3. Set the EscapeMode property to **SQL**.
4. Bind the **OutputText** property to a variable that will store the escaped text, e.g., **escapedSqlText**.

After executing the activity, the **escapedSqlText** variable will contain the escaped text, which can then be safely used in SQL queries.


***


# Get Drive Free Space 
## Overview
**GetDriveFreeSpace** is a custom activity for UiPath that retrieves the free space available in a specified drive in gigabytes (GB). The activity takes the drive name as input and returns the available free space.
## Arguments
### Input
* **DriveName** (InArgument<string>): The name of the drive for which you want to get the free space. This is a required argument.
### Common
* **ContinueOnError** (InArgument<bool>): If set to **true**, the execution of the remaining activities will continue even if the current activity fails. The default value is **false**.
### Output
* **FreeSpace** (OutArgument<Double>): The free space available in the specified drive in gigabytes (GB).
## Usage
1. Add the **GetDriveFreeSpace** activity to your UiPath workflow.
2. Bind the **DriveName** property to the name of the drive for which you want to get the free space, e.g., **"C:"**.
3. Bind the **FreeSpace** property to a variable that will store the free space value, e.g., **driveFreeSpace**.

After executing the activity, the **driveFreeSpace** variable will contain the available free space in gigabytes (GB) for the specified drive.
## Examples & Use Cases
### Example: Get Free Space of the C: Drive
1. Add the **GetDriveFreeSpace** activity to your workflow.
2. Set the **DriveName** property to **"C:"**.
3. Bind the **FreeSpace** property to a variable that will store the free space value, e.g., **cDriveFreeSpace**
After executing the activity, the **cDriveFreeSpace** variable will contain the available free space in gigabytes (GB) for the C: drive.
### Use Case: Check Available Space Before Downloading a Large File
Suppose you have a workflow that downloads large files to a specific drive. You can use the **GetDriveFreeSpace** activity to check if there is enough space available on the drive before initiating the download.
1. Add the **GetDriveFreeSpace** activity to your workflow.
2. Set the **DriveName** property to the drive you want to check, e.g., **"D:"**.
3. Bind the **FreeSpace** property to a variable that will store the free space value, e.g., **dDriveFreeSpace**.
4. Use an **If** activity to compare **dDriveFreeSpace** with the size of the file you want to download. If there is enough space available, proceed with the download. Otherwise, display a message or perform some other action to notify the user that there is not enough space.



***


# Log Start and Log Stop
## Overview
**LogStart** is a custom activity for UiPath that logs the start of the execution of a workflow. The activity logs a message with the name of the workflow file, followed by " - START", indicating the beginning of the workflow execution.
**LogStop** is a custom activity for UiPath that logs the end of the execution of a workflow. The activity logs a message with the name of the workflow file, followed by " - STOP", indicating the end of the workflow execution.
## Arguments
### Common
* **ContinueOnError** (InArgument<bool>): If set to **true**, the execution of the remaining activities will continue even if the current activity fails. The default value is **false**.
## Examples & Use Cases
### Use Case: Monitor the Execution of Multiple Workflows
Suppose you have several workflows running in parallel, and you want to monitor the start and end times of each workflow execution. You can use the **LogStart** activity along with the **LogStop** activity to log messages indicating the start and end times of each workflow.
1. Add the **LogStart** activity to the beginning of each workflow.
2. Add the **LogStop** activity to the end of each workflow.
3. Run the workflows.

After executing the activities, log messages with the names of the workflow files, followed by " - START" and " - STOP", will be generated, indicating the start and end times of each workflow execution. You can use these log messages to monitor and analyze the execution of the workflows.


***


# Manage Machine 
## Overview
**ManageMachine** is a custom UiPath activity that allows you to manage the machine by performing different actions, such as restarting or shutting down. The activity provides an option to shut down the machine with custom parameters.
## Arguments
### Input
* **ChooseAnOption** (Options): An enumeration of options for machine management. It includes the following values:
1. **restart**: Restart the machine.
2. **shutdown**: Shut down the machine.
3. **shutdownWithParameters**: Shut down the machine with custom parameters.
* **ShutdownParameters** (String): If **ChooseAnOption** is set to **shutdownWithParameters**, this argument should contain the parameters for the shutdown command.
### Common
* **ContinueOnError** (InArgument<bool>): If set to **true**, the execution of the remaining activities will continue even if the current activity fails. The default value is **false**.
## Usage
1. Add the **ManageMachine** activity to your UiPath workflow.
2. Set the **ChooseAnOption** property to the desired action (e.g., **restart**, **shutdown**, or **shutdownWithParameters**).
3. If **ChooseAnOption** is set to **shutdownWithParameters**, set the **ShutdownParameters** property with the desired parameters.
4. Set the **ContinueOnError** property if needed.

After executing the activity, the selected action will be performed on the machine.
## Examples & Use Cases
### Example: Restart the Machine
1. Add the **ManageMachine** activity to your workflow.
2. Set the **ChooseAnOption** property to restart.
3. Run the workflow.

After executing the activity, the machine will restart.
### Example: Shut Down the Machine with Custom Parameters
1. Add the **ManageMachine** activity to your workflow.
2. Set the **ChooseAnOption** property to **shutdownWithParameters**.
3. Set the **ShutdownParameters** property to the desired parameters, such as **-s -t 60**.
4. Run the workflow.

After executing the activity, the machine will shut down with the specified parameters.
### Use Case: Perform Scheduled Machine Maintenance
Suppose you want to perform scheduled maintenance on your machine. You can use the **ManageMachine** activity to restart or shut down the machine at a specific time.
1. Add a **Delay** activity to your workflow, and set the **Duration** property to the desired time before the maintenance should start.
2. Add the **ManageMachine** activity after the **Delay** activity.
3. Set the **ChooseAnOption** property to the desired action, such as **restart** or **shutdown**.
4. Run the workflow.

The machine will perform the selected action after the specified delay, allowing you to perform scheduled maintenance.


***


# Manage One Drive 
## Overview
**ManageOneDrive** is a custom UiPath activity that allows you to manage the OneDrive application by performing different actions, such as restarting the application. Currently, it only supports restarting the OneDrive application, but other options can be added as needed.
## Arguments
### Input
* **ChooseAnOption** (OD_Options): An enumeration of options for OneDrive management. It includes the following values:
1. **restart**: Restart the OneDrive application.
2. **other**: Reserved for future use.
**Retries** (InArgument<int>): The number of retries to check if the OneDrive process has closed after attempting to shut it down.
### Common
* **ContinueOnError** (InArgument<bool>): If set to **true**, the execution of the remaining activities will continue even if the current activity fails. The default value is **false**.
* **TimeoutMS** (InArgument<int>): The timeout in milliseconds for the activity to complete. The default value is 60000 (1 minute).
## Usage
1. Add the **ManageOneDrive** activity to your UiPath workflow.
2. Set the **ChooseAnOption** property to the desired action (e.g., **restart**).
3. Set the **Retries** property to the desired number of retries for checking the OneDrive process closure.
4. Set the **TimeoutMS** property if needed.
5. Set the **ContinueOnError** property if needed.

After executing the activity, the selected action will be performed on the OneDrive application.
## Examples & Use Cases
### Example: Restart OneDrive
1. Add the **ManageOneDrive** activity to your workflow.
2. Set the **ChooseAnOption** property to **restart**.
3. Set the **Retries** property to a suitable value, such as **5**.
4. Run the workflow.

After executing the activity, the OneDrive application will restart.
### Use Case: Perform OneDrive Troubleshooting
Suppose you want to troubleshoot issues with the OneDrive application, such as synchronization problems. You can use the **ManageOneDrive** activity to restart the OneDrive application and potentially resolve these issues.
1. Add the **ManageOneDrive** activity to your workflow.
2. Set the **ChooseAnOption** property to restart.
3. Set the **Retries** property to a suitable value, such as **5**.
4. Add any other necessary activities for troubleshooting, such as logging or notifications.
5. Run the workflow.

The OneDrive application will restart, potentially resolving synchronization issues or other problems.