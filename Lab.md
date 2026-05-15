# LAB | Error Handling and Scheduled Workflows Extra


**Scenario** You've built a workflow that fetches daily data from an API and processes it. It works perfectly when you test it manually, but when you're not watching, it fails silently. You need to make it production-ready by adding error handling and scheduling it to run automatically. This lab teaches you how to build resilient, automated workflows.

**Learning Objectives**

* Implement error handling using Error Trigger nodes
* Add retry logic to handle transient failures
* Create scheduled workflows that run automatically
* Ensure idempotency in scheduled workflows
* Send notifications when workflows fail

**Success criteria:**

* Successfully added error handling to a workflow
* Implemented retry logic for transient failures
* Created a scheduled workflow that runs automatically
* Ensured workflow is idempotent
* Set up error notifications

## Step-by-Step Instructions

## Part 1: Add Error Handling to a Workflow

**Step 1:** Create a Simple Workflow to Protect

**Objective:** Set up a basic workflow that might fail.

**What to do:**

* Create a new workflow: "Daily Data Fetcher"

**Add nodes:**
    * Manual Trigger (for testing)
    * HTTP Request (fetch data from a public API)
    * Set (process the data)

Configure the HTTP Request node:
    * Method:GET
    * URL: https://api.github.com/users/octocat (or any public API)
    * Response Format: JSON

=> This workflow will be our test subject for error handling.

**Step 2:** Add Error Trigger Node

**Objective:** Catch errors when they occur.

**What to do:**

* Add an **Error Trigger** node to your workflow
* Connect it to the HTTP Request node (or any node that might fail)
* Configure the Error Trigger:
    * It will automatically receive error information when a node fails
    * No additional configuration needed

**Workflow structure:**
Manual Trigger
  ↓
HTTP Request (might fail)
  ├─→ Set (on success)
  └─→ Error Trigger (on failure)

**How it works:**

* When the HTTP Request node fails, the Error Trigger receives error details
* You can then handle the error (log it, notify, retry, etc.)

**Step 3:** Add Error Notification

**Objective:** Get notified when errors occur.

**What to do:**

* After the Error Trigger, add a **Set** node to format the error message

* Configure it to extract error information:
    * Error Message:{{ $json.error.message }}
    * Node Name:{{ $json.error.node.name }}
    * Timestamp:{{ $now }}

* Add a notification method (choose one):
    * Webhook node (send to a notification service)
    * Email node (send email alert)
    * Discord node (send to Discord channel)
    * HTTP Request node (call a notification API)

**Example error notification format:**
🚨 Workflow Failed: Daily Data Fetcher
Node: HTTP Request
Error: Connection timeout
Time: 2024-01-15 14:32:10

**For this lab:** Use a **Set** node to format the error, then add a **Note** or log it. In production, you'd send this to a real notification system.

**Step 4:** Add Retry Logic

**Objective:** Automatically retry failed operations.

**What to do:**

* Select the HTTP Request node
* Open node settings (gear icon)
* Enable Retry on Failure

* Configure retry settings:
    * Max Retries:3
    * Retry Delay: 5000 (5 seconds)

**How it works:**

* If the HTTP Request fails, n8n will automatically retry up to 3 times
* It waits 5 seconds between retries
* Only transient errors (timeouts, temporary failures) should be retried
* Permanent errors (invalid API key, 404 not found) won't benefit from retries

**When to retry:**

✅ Network timeouts
✅ Rate limit errors (429)
✅ Server errors (500, 503)
❌ Authentication errors (401, 403)
❌ Not found errors (404)
❌ Invalid data errors (400)

**Step 5:** Test Error Handling

**Objective:** Verify error handling works.

**What to do:**

1.- Test with a failing URL:
    * Change HTTP Request URL to https://invalid-url-that-does-not-exist.com
    * Execute the workflow
    * Verify the Error Trigger catches the error
    * Check that error notification is formatted correctly

2.- Test retry logic:
    * Use a URL that sometimes fails:https://httpstat.us/500 (returns 500 error)
    * Execute the workflow
    * Check execution history to see retry attempts
    * Verify it retries up to 3 times before failing

3.- Test with success:
    * Use a working URL: https://api.github.com/users/octocat
    * Execute the workflow
    * Verify it completes successfully without triggering error handling

## Part 2: Create a Scheduled Workflow

**Step 6:** Create a Simple Scheduled Task

**Objective:** Build a workflow that runs automatically on a schedule.

**What to do:**

Create a new workflow: "Daily Summary Generator"

Add a Schedule Trigger node

Configure the schedule:
    * Trigger Times:
    * Select "Every Day"
    * Hour:9 (9 AM)
    * Minute:0
    * Timezone:Your timezone

This workflow will run every day at 9 AM automatically.

**Step 7:** Add Workflow Logic

**Objective:** Add the actual work the scheduled workflow should do.

**What to do:**

After the Schedule Trigger, add nodes to:
    * Fetch data (HTTP Request)
    * Process data (Set, Function)
    * Store results (Google Sheets, Database, etc.)

Example: Daily Summary Workflow:

Schedule Trigger (Daily 9 AM)
  ↓
HTTP Request (Fetch daily data)
  ↓
Set (Format summary)
  ↓
Google Sheets (Append summary)

**For this lab:** Keep it simple - fetch data from a public API and log it.

**Step 8:** Ensure Idempotency

**Objective:** Make sure the workflow can run multiple times without creating duplicates.

**What to do:**

Check before writing:
    * Before appending to Google Sheets, check if today's data already exists
    * Use an IF node to check for existing records
    * Only append if the record doesn't exist

Use unique identifiers:
    * Include a date/timestamp in your data
     * Use this as a unique key to prevent duplicates

Example idempotency check:

Schedule Trigger
  ↓
HTTP Request (Fetch data)
  ↓
Google Sheets (Read existing records)
  ↓
IF (Check if today's record exists)
  ├─ Exists → Skip (do nothing)
  └─ Doesn't exist → Append new record

**Simple approach for this lab:**

* Include {{ $now.toISO().split('T')[0] }} (today's date) in your data
* Check if a record with today's date already exists before appending

**Step 9:** Test Scheduled Workflow

**Objective:** Verify the scheduled workflow works.

**What to do:**

Test immediately:

Click "Execute Workflow" to test without waiting for the schedule
Verify it runs correctly
Check that idempotency works (run it twice, should not create duplicates)
Verify schedule:

Check the Schedule Trigger configuration
Verify the timezone is correct
Note when the next execution will occur
Monitor execution:

Check n8n's execution history after the scheduled time
Verify the workflow ran automatically
Check that data was processed correctly
Note: For testing, you can set the schedule to run every minute or every hour instead of daily.

**Step 10:** Combine Error Handling with Scheduling

**Objective:** Add error handling to your scheduled workflow.

**What to do:**

Add Error Trigger node to your scheduled workflow
Add retry logic to nodes that might fail
Add error notifications (so you know when scheduled runs fail)
Test error scenarios

Complete scheduled workflow with error handling:

Schedule Trigger
  ↓
HTTP Request (with retry logic)
  ├─→ Success → Process Data → Store Results
  └─→ Error Trigger → Format Error → Send Notification