# Jira Service Management – Customer Portal

## 1. Objective

The objective of this exercise was to understand how customers use the Jira Service Management Customer Portal to submit, track, and communicate about IT service requests.

This exercise also compared the customer-facing portal with the agent-facing work item view.

## 2. Environment

| Item | Value |
|---|---|
| Platform | Jira Service Management |
| Space | IT Service Desk Lab |
| Space Key | ISDL |
| Portal | IT Service Desk Lab |
| Test Request | ISDL-2 |

## 3. Customer Portal Overview

Opened the Customer Portal through:

`IT Service Desk Lab → Channels → View portal`

The portal provides a customer-facing interface where users can raise and track IT support requests.

The portal displayed the following request categories:

- Common Requests
- Computers
- Logins and Accounts
- Applications
- Servers and Infrastructure

**Screenshot:**

<img width="1006" height="552" alt="image" src="https://github.com/user-attachments/assets/28b4fc6c-b541-49de-96df-66b4f23ac3f1" />


## 4. Request Categories and Request Types

Opened the `Computers` category and identified the following request types:

| Request Type | Purpose |
|---|---|
| Get IT help | General IT support |
| Request new software | Request new software |
| Request new hardware | Request new hardware |
| Report broken hardware | Report faulty hardware |

This demonstrated how request categories organize different types of customer inquiries.

A category groups related requests, while a request type provides a specific entry point for submitting an inquiry.

<img width="1007" height="552" alt="image" src="https://github.com/user-attachments/assets/aae48931-050d-40a2-aa4a-cc826ca96116" />

<img width="1611" height="1102" alt="image" src="https://github.com/user-attachments/assets/910731b4-56a1-45ae-9bc2-4adb90cee530" />


## 5. Customer Request Form

Opened the `Request new hardware` request type.

The portal displayed the following fields:

| Field | Required | Purpose |
|---|---|---|
| Raise this request on behalf of | Yes | Identifies the person submitting or receiving the request |
| Summary | Yes | Provides a short description of the request |
| Why do you need this? | Yes | Explains the reason for the request |
| Attachment | No | Allows the customer to attach supporting files |

The form collects information before the request reaches the IT support team.

**Screenshot:**

<img width="848" height="581" alt="image" src="https://github.com/user-attachments/assets/ea3be6c7-e1a8-42e1-a2cf-348043cf7970" />

<img width="2545" height="1399" alt="image" src="https://github.com/user-attachments/assets/88eb5337-7fba-45c4-bd9c-8a4b90da7e35" />


## 6. Submit a Test Request

Submitted a test request through the Customer Portal.

**Test request details:**

| Field | Value |
|---|---|
| Request Type | Request new hardware |
| Summary | [PRACTICE] Request for a new monitor |
| Why do you need this? | My current monitor is too small for my daily work. I need a larger display to work more efficiently. |
| Attachment | Not provided |

**Result:**

The request was successfully created with the following reference:

`ISDL-2`

This confirmed that a customer can submit a hardware request through the portal.


<img width="1007" height="553" alt="image" src="https://github.com/user-attachments/assets/55cbf274-c4e0-4301-ab83-4dc5b7a753d0" />



## 7. Customer Request Tracking

Opened the `Requests` section in the Customer Portal and confirmed that the newly submitted request appeared in the request list.

The customer-facing request details displayed:

| Field | Value |
|---|---|
| Reference | ISDL-2 |
| Summary | [PRACTICE] Request for a new monitor |
| Request Type | Request new hardware |
| Status | Waiting for support |
| Requester | Taiki Hironaka |
| Shared with | Taiki Hironaka |

The customer could also access the request details and view its current status.

**Screenshot:**

<img width="1008" height="554" alt="image" src="https://github.com/user-attachments/assets/581f4f3f-9127-49f4-9151-30ab5ad41e24" />


## 8. Customer Communication Features

Inspected the request details page and confirmed that the customer interface provides:

- Add a comment
- Attachment support
- Comment submission

These features allow customers to provide additional information after submitting a request.

No additional comment was submitted during this exercise. The available communication controls were inspected only.

<img width="1008" height="552" alt="image" src="https://github.com/user-attachments/assets/d3306787-b530-44e7-9ee0-d1d287c72b78" />

<img width="1006" height="551" alt="image" src="https://github.com/user-attachments/assets/333237bc-ae31-45b0-9f34-e36cec218d1a" />

## 9. Customer View vs Agent View

Opened the `ISDL-2` work item using the `View work item` link.

The agent-facing view displayed additional management information and controls.

| Item | Customer View | Agent View |
|---|---|---|
| Request details | Visible | Visible |
| Request status | Visible | Visible |
| Customer comments | Available | Available |
| Priority | Not displayed in the inspected customer view | Visible |
| Assignee | Not displayed in the inspected customer view | Visible |
| Internal notes | Not available | Available |
| Reply to customer | Customer can add comments | Agent can reply to customer |

**Agent View details:**

| Field | Value |
|---|---|
| Work Item | ISDL-2 |
| Request Type | Request new hardware |
| Status | Waiting for support |
| Priority | Medium |
| Assignee | Unassigned |
| Reporter | Taiki Hironaka |
| Source | Portal |

The agent view provides additional controls for managing and processing requests.

**Screenshot:**

<img width="1005" height="551" alt="image" src="https://github.com/user-attachments/assets/89dc9bdc-228e-4f0e-bb21-89a4f753fac3" />

<img width="2542" height="1396" alt="image" src="https://github.com/user-attachments/assets/7cff20ea-c1f8-4344-8c78-05ac3f10dba6" />


## 10. Key Learnings

Through this exercise, I learned:

1. The Customer Portal provides a customer-facing entry point for IT support requests.
2. Request categories help customers find the appropriate request type.
3. Request forms collect structured information before a request reaches the support team.
4. Customers can track their submitted requests through the portal.
5. Customers can add comments and attachments to provide additional information.
6. Agents have access to additional ticket management information and internal communication features.

## 11. Result

**Status: Completed**

Successfully:

- Accessed the Customer Portal.
- Inspected request categories and request types.
- Reviewed the Request new hardware form.
- Submitted a test request (`ISDL-2`).
- Verified the request through the customer-facing interface.
- Inspected customer communication controls.
- Compared the Customer View with the Agent View.
