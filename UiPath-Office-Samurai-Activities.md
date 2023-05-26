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

# Business Day Calculator
## Overview
The **BusinessDayCalculator** activity is a custom activity used to calculate future or previous working days based on the number of business days provided by the user. This documentation will guide you on how to use this activity effectively.

## Arguments
| Argument | Type | Description |
|---|---|---|
| in_TotalDays | InArgument (of Int32) | (Optional) The number of business days before or after the current date to calculate. Default value results in the previous business day. |
| in_SecondDayOfWeekend | InArgument (of DayOfWeek) | (Optional) The second day of the weekend. Default value is Sunday. |
| in_FirstDayOfWeekend | InArgument (of DayOfWeek) | (Optional) The first day of the weekend. Default value is Saturday. |
| in_HolidayList | InArgument (of List(of DateTime)) | (Optional) A list of holidays (non-working days). |
| in_StartingDate | InArgument (of DateTime)  | (Optional) The starting date. Default value is the current day. |
| out_WorkDay | OutArgument (of DateTime) | The resulting business day calculated by the workflow. |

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
# Config Enrichment
# Excel - Show All Data (VBA)
# Generate Random String
# Get Drive Free Space
# Get Drive Free Space (PS)
# Machine Restart (PS)

# Queue Get Max Retry Number
## Overview
The **GetQueueMaxRetryNumber** activity is a custom activity designed to retrieve the maximum number of retries for a specific Orchestrator queue.

## Arguments
| Argument | Type | Description |
|---|---|---|
| OrchestratorQueueName | InArgument (of String) | The name of the Orchestrator queue for which you want to retrieve the maximum number of retries. |
| MaxRetryNumber | OutArgument (of Int32) | The maximum number of retries for the specified queue. This property is an output parameter. |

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