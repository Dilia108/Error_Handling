# LAB | Error Handling and Scheduled Workflows Extra

## Part 1: Add Error Handling to a Workflow

### **Step 1:** Create a Simple Workflow to Protect

* HTTP request node setup:
![http](screenshots/image.png)

* Testing workflow => the HTTP Request is fetching the GitHub data and passing it through to the Edit Fields (Set) node:
![simple_workflow](screenshots/image-1.png)

* HTTP request node testing:
![http_testing](screenshots/image-2.png)

* Set node testing:
![Set_testing](screenshots/image-3.png)


### **Step 2:** Add Stop and Error Node

* Added Stop and Error node
![Stop_and_Error](screenshots/image-4.png)

* Manual Trigger → HTTP Request → Edit Fields (success)
                              └→ Stop and Error (failure)

* Error Trigger (separate, fires automatically)


### **Step 3:** Add Error Notification

* Setting up Set node:
![Set_node_error](screenshots/image-5.png)

* Notification method: HTTP Request node (call a notification API). It will send the notification to webhook.site:

* [webhook.site](https://webhook.site/#!/view/251797c1-f574-43a6-aaa1-f2c701e78e27)

* unique URL: https://webhook.site/251797c1-f574-43a6-aaa1-f2c701e78e27

* HTTP request1 node setup
![http_error_notification](screenshots/image-6.png)

* Workflow until now:
![preliminary_workflow](screenshots/image-7.png)


### **Step 4:** Add Retry Logic

* Setting up retry Logic on HTTP request node:

![HTTP_request_retrysetting](screenshots/image-8.png)


### **Step 5:** Test Error Handling

* **Test 1** - Force a failure: https://invalid-url-that-does-not-exist.com

* Result:

![Failed_error](screenshots/image-9.png)


The error did not reach webhook.site:
![webhook](screenshots/image-10.png)

* **Test 2** - Test retry logic: https://httpstat.us/500

* Result:

![retry](screenshots/image-11.png)

✅ HTTP Request failed with ECONNRESET (socket hang up) 
✅ The output shows "This node will automatically retry if it fails" — retry logic is working
✅ It took 14.657s to fail — that's because it retried 3 times with 5 second waits

* **Test 3** - Confirm success still works: https://api.github.com/users/octocat

* Result:

![HTTP_success](screenshots/image-12.png)

* Problem: the stop and error is always triggered.

### **Step 6:** Create a Simple Scheduled Task

* Setup Workflow Daily Summary Generator

**Schedule Trigger:**

![setup](screenshots/image-13.png)

**Timezone:**

![timezone](screenshots/image-14.png)


### **Step 7:** Add Workflow Logic

* Adding http request node:

![setup](screenshots/image-15.png)

* Adding Set node:
![setup](screenshots/image-16.png)

* Storage node (http request node for webhook.site)

![setup](screenshots/image-17.png)

* Daily Summary Generator workflow:

![workflow](screenshots/image-18.png)

* Testing:

![testing](screenshots/image-19.png)

* Stored:

![webhook_site](screenshots/image-20.png)


### **Step 8:** Ensure Idempotency

* IF node setup:

![setup](screenshots/image-21.png)

* Schedule Trigger → HTTP Request → Edit Fields → IF → HTTP Request1

✅ IF node — Success in 3ms, routed to True Branch (date is not empty)
✅ True Branch shows: date: 2026-05-15, login: octocat, followers: 22637
✅ False Branch is empty (correctly skipped)
✅ Full workflow completed in 936ms


### **Step 9:** Test Scheduled Workflow

* workflow tested:

![test](screenshots/image-22.png)

* Tested twice:
![test](screenshots/image-23.png)

* Posts:

![post1](screenshots/image-24.png)

![post2](screenshots/image-25.png)

*Results:

✅ 2 POST requests received (11:40:45 AM and 11:40:56 AM)
✅ Both contain identical data: date: "2026-05-15", login: "octocat", followers: "22637"
✅ user-agent: n8n confirms they came from n8n
✅ content-type: application/json correct format

### **Step 10:** Combine Error Handling with Scheduling

* HTTP request retry setup:
![setup](screenshots/image-26.png)

* Assigning to Workflow
![setup](screenshots/image-27.png)

* Set node, after Error Trigger:
![setup](screenshots/image-28.png)

* http request node, after Error Trigger:

**JSON Body:**

{
  "errorMessage": "{{ $json.errorMessage }}",
  "nodeName": "{{ $json.nodeName }}",
  "timestamp": "{{ $json.timestamp }}"
}


![setup](screenshots/image-29.png)

* Workflow:
![workflow](screenshots/image-30.png)


* Full workflow: ![workflow](screenshots/image-31.png)

* Testing with error: https://httpstat.us/500

I changed the schedule to have it run every minute and let the workflow run by itself.

With triggering the error is working very well:

![full_test](screenshots/image-32.png)

Webhook post:

✅ POST request received at 12:42:44 PM from user-agent: n8n
✅ content-type: application/json
✅ JSON body received:

{
  "errorMessage": "",
  "nodeName": "",
  "timestamp": "2026-05-15T12:42:44.686+02:00"
}


