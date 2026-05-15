# LAB | Error Handling and Scheduled Workflows Extra


* Lab steps and evidence can be found in: `Lab_steps.md`
* Daily Data Fetcher workflow to be found in: `Daily Data Fetcher.json`
* Daily Summary Generator workflow to be found in: `Daily Summary Generator.json`

* In addition there is `Error Handler.json` Did it a separate workflow to trigger it.

## Workflows Built

### 1. Daily Data Fetcher
A workflow that fetches data from a public API with full error handling.

**Nodes used:**
- Manual Trigger
- HTTP Request (with retry logic)
- Edit Fields (Set)
- Stop and Error
- Error Trigger
- Edit Fields (error formatter)
- HTTP Request (webhook notification)

**Key concepts:**
- Retry on Fail (3 retries, 5s delay)
- Error Trigger for workflow-level error catching
- Webhook notifications on failure

### 2. Daily Summary Generator
A scheduled workflow that runs automatically every day at 9 AM.

**Nodes used:**
- Schedule Trigger
- HTTP Request (with retry logic)
- Edit Fields (data formatter)
- IF (idempotency check)
- HTTP Request (data storage)
- Error Trigger
- Edit Fields (error formatter)
- HTTP Request (error notification)

**Key concepts:**
- Schedule Trigger for automated execution
- Idempotency using date-based deduplication
- Combined error handling and scheduling

## Setup Instructions

1. Clone or import the workflows into your n8n instance
2. Configure a webhook.site URL for notifications (unique URL: https://webhook.site/251797c1-f574-43a6-aaa1-f2c701e78e27) 
3. Set the Error Workflow in each workflow's Settings
4. Publish the workflows to enable scheduled execution


## Testing

| Test | URL | Expected Result |
|------|-----|----------------|
| Force failure | `https://httpstat.us/500` | Retries 3x, error notification sent |
| Invalid URL | `https://invalid-url-that-does-not-exist.com` | Connection error caught |
| Success | `https://api.github.com/users/octocat` | Data fetched and stored |


## Notes

- The Error Trigger only fires on **production (published) executions**, not manual test runs
- Retry logic is confirmed working when execution time is ~15-25 seconds (3 retries × 5s)
- For idempotency testing with real deduplication, might be better to test with Google Sheets, but takes time to set it up.
