Welcome to the September patch of Time Entry Automation (TEA). This is a major patch that has updates and bug fixes that hopes to resolve outstanding issues for the product.

## Time Entry Creation
### More validations!

There is an error message going around in the Batch Run reports that caused an issue described here ([Issue #4](https://github.com/errol-yatar/simplus-ff-tcentry-automation/issues/4)) so we implemented a custom validation in the trigger which prevents the users from creating time entries if their project assignment's `Closed for Time Entry` field is checked. CSMs/Leads please make sure when cloning assignments to uncheck this field if you want the resource to create time entries for that specific project.

## Lightning Component
### New face-lift for the component
The save button is now at the bottom of the form for easier UX, and the `Exclude from Time Entry Automation` checkbox is now separated from the other form elements for higher visibility.

### More verbose error message in the Lightning Component
Previous implementation of the custom Lightning Component doesn't include the error message whenever the user encounters an error when creating a case time entry. We've added the much needed information in this iteration so they'll have an idea on what to do for the next step.

![](https://i.imgur.com/mnm4UJW.png)

### Correctly create new case time entry records
Users should now be able to create case time entries correctly using the correct tab that utilizes the custom lightning component, as the older tab is removed

## Batch Job
### Shiny new daisy-chained batch job logic
The batch job now runs on a [daisy-chained](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_batch_interface.htm#batch_apex_bp_section) fashion, and each batch job now runs for each day of the current week. A total of five jobs will be run each day. This implementation should resolve the issues described in [Issue #1](https://github.com/errol-yatar/simplus-ff-tcentry-automation/issues/1) and [Issue #2](https://github.com/errol-yatar/simplus-ff-tcentry-automation/issues/2). The issue was caused by time entries for the same resource on a same assignment/case on the same day being evaluated on a separate batches. Since each batch resets the hours, the data recorded for the previous batch gets deleted and doesn't get evaluated again in the next batches.

### New Batch Job run schedule
Due to popular demand, the batch job is now scheduled to run Monday to Friday, at 11PM Mountain Time.