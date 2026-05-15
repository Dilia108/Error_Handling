# Lab Summary: Error Handling and Scheduled Workflows

## Learning Objectives — Completion Status

| Objective | Status |
|-----------|--------|
| Implement error handling using Error Trigger nodes | ✅ Complete |
| Add retry logic to handle transient failures | ✅ Complete |
| Create scheduled workflows that run automatically | ✅ Complete |
| Ensure idempotency in scheduled workflows | ✅ Complete |
| Set up error notifications | ✅ Complete |

---

## Part 1: Error Handling — Daily Data Fetcher

### Step 1: Create a Simple Workflow
- Created workflow "Daily Data Fetcher"
- Nodes: Manual Trigger → HTTP Request (GET https://api.github.com/users/octocat) → Edit Fields
- Successfully fetched and passed through GitHub user data

### Step 2: Add Error Trigger Node
- Added Error Trigger node to the canvas (workflow-level, no direct connection needed)
- Added Stop and Error node connected to HTTP Request (failure path)
- Learned: Error Trigger fires automatically on any workflow failure in production

### Step 3: Add Error Notification
- Added Edit Fields node after Error Trigger with 3 fields:
  - `errorMessage` → `{{ $json.error.message }}`
  - `nodeName` → `{{ $json.error.node.name }}`
  - `timestamp` → `{{ $now }}`
- Added HTTP Request node (POST to webhook.site) as notification method
- Configured JSON body to send formatted error details

### Step 4: Add Retry Logic
- Opened HTTP Request node Settings tab
- Enabled **Retry on Fail**
- Set Max Tries: **3**, Wait Between Tries: **5000ms**
- Key insight: retry only helps transient errors (timeouts, 500s), not permanent ones (401, 404)

### Step 5: Test Error Handling
- **Test 1** (invalid URL): HTTP Request failed, Stop and Error triggered
- **Test 2** (httpstat.us/500): Execution took ~20s confirming 3 retries × 5s delay ✅
- **Test 3** (GitHub URL): Workflow completed successfully, error handling not triggered ✅
- **Limitation discovered**: Error Trigger only fires on production runs, not manual executions

---

## Part 2: Scheduled Workflows — Daily Summary Generator

### Step 6: Create a Scheduled Workflow
- Created new workflow "Daily Summary Generator"
- Added Schedule Trigger node configured for:
  - Every Day
  - Hour: 9 AM
  - Minute: 0
  - Timezone: Europe/Berlin (set in Workflow Settings)

### Step 7: Add Workflow Logic
- Added HTTP Request → Edit Fields → HTTP Request (webhook.site) chain
- Edit Fields configured with:
  - `date` → `{{ $now.toISO().split('T')[0] }}`
  - `login` → `{{ $json.login }}`
  - `followers` → `{{ $json.followers }}`
- Successfully tested: data posted to webhook.site with correct JSON body

### Step 8: Ensure Idempotency
- Added IF node between Edit Fields and HTTP Request1
- IF condition: `{{ $json.date }}` is not empty (String)
- TRUE path → store data; FALSE path → skip
- Concept: in production with Google Sheets, the check would read existing records and skip if today's date already exists
- Tested: ran workflow twice, both posted to webhook.site with identical `date: "2026-05-15"`

### Step 9: Test Scheduled Workflow
- Ran workflow manually to verify all nodes execute correctly ✅
- Confirmed idempotency pattern works (IF node routes to True Branch) ✅
- Verified webhook.site received 2 POST requests with correct data ✅

### Step 10: Combine Error Handling with Scheduling
- Added Error Trigger → Edit Fields1 → HTTP Request2 chain to Daily Summary Generator
- Added retry logic to HTTP Request node (3 tries, 5000ms)
- Set Error Workflow in Settings to "Daily Summary Generator"
- Tested with httpstat.us/500: retries confirmed (execution ~20s) ✅
- Production error test: changed schedule to every minute to trigger real production failure

---

## Key Concepts Learned

### Error Trigger vs Stop and Error
| Node | Purpose |
|------|---------|
| **Stop and Error** | Manually force a workflow to fail with a custom message |
| **Error Trigger** | Catch any workflow failure and start an error-handling branch |

### When to Retry
| Error Type | Retry? |
|-----------|--------|
| Network timeouts | ✅ Yes |
| Rate limits (429) | ✅ Yes |
| Server errors (500, 503) | ✅ Yes |
| Auth errors (401, 403) | ❌ No |
| Not found (404) | ❌ No |
| Invalid data (400) | ❌ No |

### Idempotency Pattern
```
Fetch data
  ↓
Add unique date field
  ↓
IF (record exists for today?)
  ├─ YES → skip
  └─ NO → store data
```

### Production vs Manual Execution
- **Manual execution**: Error Trigger does NOT fire
- **Production execution** (scheduled/webhook): Error Trigger DOES fire
- Always test error notifications using published scheduled runs

---

## Tools Used
- **n8n** v2.21.0 (Self Hosted)
- **webhook.site** — for receiving HTTP notifications
- **GitHub API** (`https://api.github.com/users/octocat`) — public test API
- **httpstat.us** (`https://httpstat.us/500`) — for simulating HTTP errors
