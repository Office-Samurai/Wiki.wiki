* [Close and Kill](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Close-and-Kill)
* [Business Day Calculator](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Business-Day-Calculator)
* [Clean Old Files](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Clean-Old-Files)
* [Config Enrichment](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Config-Enrichment)
* [Excel - Show All Data (VBA)](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Excel-Show-All-Data (VBA))
* [Generate Random String](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Generate-Random-String)
* [Get Drive Free Space](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Get-Drive-Free-Space)
* [Get Drive Free Space (PS)](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Get-Drive-Free-Space-(PS))
* [Machine Restart (PS)](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Machine-Restart-(PS))
* [Queue Get Max Retry Number](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Queue-Get-Max-Retry-Number)
* [Restart OneDrive](https://github.com/Office-Samurai/Wiki/wiki/UiPath-Office-Samurai-Activities#Restart-OneDrive)

# Close and Kill
## Overview
Set of activities that try to close specified application and if it is not possible kill it.

## Activities
* CaK Access
* CaK Chrome
* CaK Excel
* CaK Firefox
* CaK Outlook
* CaK SAP

## Use Cases
* **Closing Open Application Windows**: The activity checks if the application window exists and attempts to close it by clicking the "Close" button. It performs this action within a retry scope to ensure successful closure.
* **Killing Active Processes**: If the application window cannot be closed, the activity proceeds to check for its processes running in the background. It kills any processes found to ensure a clean termination.


# Business Day Calculator
## Overview
The **BusinessDayCalculator** activity is a custom activity used to calculate future or previous working days based on the number of business days provided by the user.

## Arguments
| Argument | Type |  Direction | Description |
|---|---|---|---|
| in_TotalDays | Int32 | In | (Optional) The number of business days before or after the current date to calculate. Default value results in the previous business day. |
| in_SecondDayOfWeekend | DayOfWeek | In | (Optional) The second day of the weekend. Default value is Sunday. |
| in_FirstDayOfWeekend | DayOfWeek | In | (Optional) The first day of the weekend. Default value is Saturday. |
| in_HolidayList | List(Of DateTime) | In | (Optional) A list of holidays (non-working days). |
| in_StartingDate | DateTime | In | (Optional) The starting date. Default value is the current day. |
| out_WorkDay | DateTime | Out | The resulting business day calculated by the workflow. |

## Usage
1. Drag and drop the **BusinessDayCalculator** activity from the activities panel into your workflow.
2. Set the input properties as per your requirements:
   * **in_TotalDays**: Specify the number of business days before or after the current date you want to calculate. If not provided, the output will be the previous business day.
   * **in_SecondDayOfWeekend**: (Optional) Set the second day of the weekend. Default value is Sunday.
   * **in_FirstDayOfWeekend**: (Optional) Set the first day of the weekend. Default value is Saturday.
   * **in_HolidayList**: (Optional) Provide a list of holidays (non-working days).
   * **in_StartingDate**: (Optional) Set the starting date. Default value is the current day.
3. The resulting business day will be available in the **out_WorkDay** property.

# Clean Old Files
## Overview
The **Clean Old Files** activity is used to delete files and folders that are older than a specified number of days. It allows you to clean up a specific folder and its subfolders, deleting files with a specified file extension. Additionally, it provides an option to delete empty folders.

## Arguments
| Argument | Type |  Direction | Description |
|---|---|---|---|
| boolDeleteEmptyFolders | Boolean | In | If set to True, empty folders will be deleted. |
| intDaysOldDelete | Integer | In | Specifies the number of days. Files older than this number will be deleted. (Default: 30) |
| strFileExtension | String | In | Specifies the file extension of the files to be cleaned up. Leave blank to clean up all extensions. |
| strFolderPath | String | In | Specifies the folder to be searched for files and folders to be cleaned up. | 

## Usage
1. Drag and drop the **Clean Old Files** activity onto your workflow canvas.
2. Set the desired values for the input arguments of the activity:
   * **boolDeleteEmptyFolders**: Specify whether empty folders should be deleted. Set it to **True** if you want to delete empty folders, or **False** to preserve empty folders.
   * **intDaysOldDelete**: Enter the number of days. Files older than this number will be deleted. The default value is 30, but you can change it to fit your requirements.
   * **strFileExtension**: Provide the file extension of the files you want to delete. If you want to delete files with any extension, leave this argument blank.
   * **strFolderPath**: Enter the folder path where you want to perform the cleanup operation.

**Note**: Ensure that you have the necessary permissions to delete files and folders in the specified directory. Exercise caution when using this activity to avoid unintended data loss. Exercise caution when using this activity to avoid unintended data loss

## Use Cases
* **Temporary File Cleanup**: Use the activity to automatically remove temporary files from a designated folder, keeping your system clean and organized.
* **Log File Management**: Clean up outdated log files in a directory to prevent excessive storage consumption and improve system performance.
* **Backup Cleanup**: Delete old backup files from a folder to optimize storage space and maintain a streamlined backup system.

## Example
1. Drag and drop the **Clean Old Files** activity onto the workflow canvas.
2. Set the following values for the input arguments of the activity:
   * **boolDeleteEmptyFolders**: False (to preserve empty folders)
   * **intDaysOldDelete**: 60 (delete files older than 60 days)
   * **strFileExtension**: ".log" (delete files with the ".log" extension)
   * **strFolderPath**: "C:\Logs" (specify the folder path where the log files are located)

# Config Enrichment
## Overview
The **Config Enrichment** activity is used to replace paths containing **<userprofile>** from a dictionary (usually Config) with an appropriate user path and user name. It iterates over the keys in the dictionary and replaces the **<userprofile>** placeholder with the actual user profile and user name.

## Arguments
| Argument | Type |  Direction | Description |
|---|---|---|---|
| dictConfig | Dictionary(String, Object) | In/Out | The dictionary that contains the configuration to be enriched. The **<userprofile>** placeholders will be replaced with appropriate values. |

## Usage
1. Drag and drop the **Config Enrichment** activity onto your workflow canvas.
2. Connect the **dictConfig** argument to the dictionary variable (usually Config) that you want to enrich.
3. Customize the configuration dictionary with the desired key-value pairs. Include **<userprofile>** placeholders in the values where necessary.

**Note**: Ensure that the dictionary variable (usually Config) is properly initialized with the required key-value pairs before running the **Config Enrichment** activity.

## Use cases
* **Dynamic File Paths**: Use the activity to dynamically replace <userprofile> placeholders in file paths with the actual user profiles. This ensures that the workflow operates with the correct paths based on the user executing it.
* **User-Specific Settings**: Enrich configuration settings that are specific to each user. By replacing <userprofile> placeholders, you can customize the configuration based on individual user profiles and names.
* **Environment-Dependent Configurations**: Replace <userprofile> placeholders in configurations that are dependent on the execution environment. This allows for seamless configuration updates when running the workflow on different machines or user profiles.

## Example
1. Drag and drop the **Config Enrichment** activity onto the workflow canvas.
2. Connect the **dictConfig** argument to the dictionary variable (usually Config) that you want to enrich.
3. Customize the configuration dictionary with the desired key-value pairs, including **<userprofile>** placeholders in the values where necessary.

Please note that the **Config Enrichment** activity is typically used in conjunction with other activities that require enriched configuration data.

# Excel - Show All Data (VBA)
## Overview
The **Excel - Show All Data (VBA)** activity is used to show all data in an Excel worksheet by executing a Visual Basic for Applications (VBA) code. It removes filters, unhides rows, and unhides columns in the specified Excel worksheet. This activity is typically used to ensure that all data is visible and accessible for further processing or analysis.

## Arguments
| Argument | Type | Direction | Description |
|---|---|---|---|
| strSheetName | String | In | (Optional) The name of the sheet the macro will be working on. Leave this field blank for the current sheet. |
| boolRemoveFilters | Boolean | In | A boolean value indicating whether to remove filters in the worksheet. |
| boolUnhideRows | Boolean | In | A boolean value indicating whether to unhide rows in the worksheet. |
| boolUnhideColumns | Boolean | In | A boolean value indicating whether to unhide columns in the worksheet. |
| wkbWorkbook | WorkbookApplication | In | A boolean value indicating whether to unhide columns in the worksheet. |

## Usage
1. Drag and drop the **Excel - Show All Data (VBA)** activity onto your workflow canvas.
2. Configure the activity arguments as needed:
   * Specify the sheet name in the **strSheetName** argument if you want to work on a specific sheet. Leave it blank for the current sheet.
   * Set the **boolRemoveFilters** argument to True if you want to remove filters in the worksheet.
   * Set the **boolUnhideRows** argument to True if you want to unhide rows in the worksheet.
   * Set the **boolUnhideColumns** argument to True if you want to unhide columns in the worksheet.
3. Connect the **wkbWorkbook** argument to the Excel workbook you want to perform the operation on.

**Note**: Make sure you have the necessary permissions and access rights to perform operations on the Excel workbook.

## Use cases
* **Data Analysis**: When performing data analysis in Excel, it is often necessary to remove filters and make all data visible for accurate analysis. The activity simplifies this process by automatically executing the VBA code to show all data.
* **Data Export**: If you need to export data from an Excel workbook to another system or format, it is crucial to ensure that all data is visible and included in the export. The activity helps in unhiding rows and columns to ensure the complete data set is exported.
* **Report Generation**: When generating reports from Excel workbooks, it is important to ensure that all data is visible and displayed in the reports. The activity simplifies this by removing filters and unhiding rows and columns, providing a comprehensive view of the data for report generation.
* **Data Cleanup**: If you receive Excel files with hidden rows or columns, the activity can be used to quickly unhide them and ensure that all data is visible. This is particularly helpful when performing data cleanup or data manipulation tasks.
* **Automated Workflows**: The activity can be incorporated into automated workflows where data manipulation or analysis tasks are performed in Excel. By using the **Excel - Show All Data (VBA)** activity, you can ensure that

## Example
1. Drag and drop the **Excel - Show All Data (VBA)** activity onto the workflow canvas.
2. Configure the activity arguments as follows:
   * Set the **boolRemoveFilters** argument to **True** to remove filters in the worksheet.
   * Set the **boolUnhideRows** argument to **True** to unhide rows in the worksheet.
   * Set the **boolUnhideColumns** argument to **True** to unhide columns in the worksheet.
4. Connect the **wkbWorkbook** argument to the desired Excel workbook.

Please note that the **Excel - Show All Data (VBA)** activity requires an active Excel application and a workbook to perform the operations on.

# Generate Random String
## Overview
The **Generate Random String** activity generates a random string of a given length. You can define the frequency of small letters, capital letters, special characters, and digits in the generated string. This activity is commonly used in scenarios that require generating random passwords, security tokens, or unique identifiers.

## Arguments
| Argument | Type | Direction | Description |
|---|---|---|---|
| strRandomString | String | Out | The output variable that will store the generated random string. |
| intStringLength | Int32 | In | The length of the string to be generated. |
| intSmallLetters | Int32 | In | The frequency of small letters in the generated string. 0 - none, 1 - at least one, 2 or more - include in abundance. |
| intCapitalLetters | Int32 | In | The frequency of capital letters in the generated string. 0 - none, 1 - at least one, 2 or more - include in abundance. |
| intSpecialChars | Int32 | In | The frequency of special characters in the generated string. 0 - none, 1 - at least one, 2 or more - include in abundance. |
| intDigits | Int32 | In | The frequency of digits in the generated string. 0 - none, 1 - at least one, 2 or more - include in abundance. |

## Usage
1. Drag and drop the **Generate Random String** activity onto your workflow canvas.
2. Configure the activity arguments as needed:
   * Set the **intStringLength** argument to the desired length of the generated string.
   * Set the **intSmallLetters**, **intCapitalLetters**, **intSpecialChars**, and **intDigits** arguments to define the frequency of each character type in the generated string.

## Use cases
* **Password Generation**: When creating user accounts or generating temporary passwords, you can use this activity to generate strong and random passwords with specific character requirements.
* **Security Token Generation**: For authentication or authorization purposes, security tokens may need to be generated. This activity allows you to generate random tokens with different character types.
* **Unique Identifier Generation**: When generating unique identifiers or reference codes, this activity can be used to create random strings that are highly unlikely to collide.
* **Test Data Generation**: In testing scenarios, you may need to generate random data for input fields. This activity enables you to generate random strings for testing various scenarios.

## Example
1. Drag and drop the **Generate Random String** activity onto the workflow canvas.
2. Configure the activity arguments as follows:
   * Set the **intStringLength** argument to 10 to generate a password with a length of 10 characters.
   * Set the **intSmallLetters**, **intCapitalLetters**, **intSpecialChars**, and **intDigits** arguments to 2, 2, 1, and 1 respectively to include at least 2 small letters, 2 capital letters, 1 special character, and 1 digit in the generated password.

# Get Drive Free Space
## Overview
The **Get Drive Free Space** activity retrieves the amount of free space on a specified drive. By providing the drive name, you can obtain the amount of free space in gigabytes (GB). This activity is useful when you need to monitor disk space usage or perform actions based on the available storage capacity.

## Arguments
| Argument | Type | Direction | Description |
|---|---|---|---|
| strDriveName | String | In | The drive for which the amount of free space should be checked. The default value is "C". |
| dblDriveFreeSpace | Double | Out | The amount of free space on the drive, represented in gigabytes (GB). |

## Usage
1. Drag and drop the **Get Drive Free Space** activity onto your workflow canvas.
2. Configure the activity arguments as needed:
   * Set the **strDriveName** argument to the desired drive letter or path. The default value is "C".

## Use cases
* **Disk Space Monitoring**: Use the activity to regularly check the free space on critical drives and trigger alerts or actions if the available space falls below a certain threshold.
* **Capacity Planning**: Obtain the free space information to plan storage requirements and make decisions regarding data storage and disk allocation.
* **Automated Cleanup**: Use the free space information to determine if a drive has sufficient space before performing data cleanup or file deletion operations.

# Get Drive Free Space (PS)
## Overview
The **Get Drive Free Space (PS)** activity retrieves the amount of free space on a specified drive using PowerShell commands.

## Arguments
| Argument | Type | Direction | Description |
|---|---|---|---|
| strDriveName  | String | In | Specifies the drive for which you want to check the free space. The default drive is "C". |
| dblDriveFreeSpace  | Double | Out | Stores the free space value in gigabytes (GB). |

## Usage
1. Drag and drop the **Get Drive Free Space (PS)** activity onto your workflow canvas.
2. Connect the **strDriveName** argument to the desired drive name you want to check (optional, defaults to "C").
3. Create a variable to store the output value of **dblDriveFreeSpace**.

**Note**:
* This activity relies on PowerShell commands to obtain the free space information. Ensure that PowerShell is installed and accessible on the system where the workflow is executed.
* The activity requires the necessary permissions to access the drive and retrieve its free space information.

## Use cases
* **Monitoring Disk Space**: Use this activity to periodically check the free space on a specific drive and trigger actions based on the available space.

## Example
1. Drag and drop the **Get Drive Free Space (PS)** activity onto the workflow canvas.
2. Connect the **strDriveName** argument to the desired drive name variable (optional).
3. Create a variable to store the output value of **dblDriveFreeSpace**.

**Note**: Ensure that the necessary PowerShell modules are installed on the machine running the workflow for this activity to function properly.

# Machine Restart (PS)
## Overview
The **Machine Restart (PS)** activity enables you to restart a machine using a PowerShell command. This activity executes the Restart-Computer cmdlet, initiating a system restart. It is particularly useful when you need to automate machine restarts as part of your workflow.

## Use cases
* **Scheduled Restart**: Use this activity in a scheduled workflow to automatically restart machines during specific maintenance windows or off-peak hours.
* **Automated System Updates**: Combine this activity with other activities to automate the process of installing software updates that require a system restart.
* **Troubleshooting and Recovery**: Include this activity as part of a recovery workflow to automatically restart machines in case of critical failures or errors.

## Example
1. Drag and drop the **Machine Restart (PS)** activity onto your workflow canvas.

**Note**: Ensure that you have the necessary permissions and authorization to execute the **Restart-Computer** cmdlet on the target machine.

# Queue Get Max Retry Number
## Overview
The **GetQueueMaxRetryNumber** activity is a custom activity designed to retrieve the maximum number of retries for a specific Orchestrator queue.

## Arguments
| Argument | Type |  Direction | Description |
|---|---|---|---|
| OrchestratorQueueName | String | In | The name of the Orchestrator queue for which you want to retrieve the maximum number of retries. |
| MaxRetryNumber | Int32 | Out | The maximum number of retries for the specified queue. This property is an output parameter. |

## Usage
1. Drag and drop the **GetQueueMaxRetryNumber** activity from the activities panel into your workflow.
2. In the properties panel, provide the name of the Orchestrator queue you want to retrieve the maximum number of retries for, by setting the value of the **OrchestratorQueueName** property.
3. To access the maximum retry number obtained by the activity, use the **MaxRetryNumber** property in subsequent workflow steps or assign it to other variables for further processing.

## Use Cases
* **Retry Logic**: This activity can be used in scenarios where you want to implement custom retry logic based on the maximum number of retries allowed for a specific queue. By retrieving the maximum retry number, you can control the behavior of your automation based on the queue's configuration.
* **Error Handling**: The maximum retry number can be useful for error handling and determining when to escalate or take specific actions when a queue item fails repeatedly.
* **Reporting and Analytics**: You can utilize the maximum retry number to generate reports or perform analytics on the performance of different queues, helping you identify queues with higher retry rates and optimize your processes accordingly.

## Example
Here's an example of how you can use the **GetQueueMaxRetryNumber** activity in a workflow:
1. Drag and drop the **GetQueueMaxRetryNumber** activity into your workflow.
2. Set the **OrchestratorQueueName** property to the name of the queue you want to retrieve the maximum retry number for.
3. Use the **MaxRetryNumber** property in subsequent activities to control the flow of your automation based on the maximum number of retries allowed for the queue.

# Restart OneDrive
## Overview
The **Restart_OneDrive** activity is designed to restart the OneDrive application. It checks if the OneDrive process is running, closes it gracefully if it is, and then restarts the application.

## Usage
1. Drag and drop the **Restart_OneDrive** activity onto your workflow canvas.

**Note**: 
* Make sure you have the necessary permissions and access rights to perform operations on the OneDrive application.
* The activity relies on PowerShell commands to interact with the OneDrive process. Make sure that PowerShell is installed and accessible on the system where the workflow is executed.

## Use cases
* Restarting OneDrive after making changes to the configuration.
* Restarting OneDrive to resolve issues or errors.
* Automating the periodic restart of OneDrive for maintenance purposes.
* Ensuring the OneDrive process is closed before performing actions that require its absence.