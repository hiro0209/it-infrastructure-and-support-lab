# Jira Service Management – Queue Management

## 1. Overview

This document records the Queue Management practice completed in the `IT Service Desk Lab` space.

The purpose was to understand how to find requests, assign a ticket, review its priority and status, and communicate through internal notes and customer replies.

## 2. Open the Queue

1. Open Jira.
2. In the left sidebar, click **IT Service Desk Lab**.
3. Open **Queues**.
4. Select **All open**.

The Queue page displays work items and provides filters such as **Request type**, **Status**, **Assignee**, and **More filters**.

![Queue page](./screenshots/02-queue-page.png)

## 3. Create a Practice Request

1. From the Queue page, click **Create a request**.
2. Select the space **IT Service Desk Lab (ISDL)**.
3. Keep the work type as **[System] Service request**.
4. Select the request type **Get IT help**.
5. Enter the following practice request:

| Field | Value |
|---|---|
| Summary | [PRACTICE] Unable to connect to Wi-Fi |
| Description | I am unable to connect to the Wi-Fi network. I would like assistance troubleshooting the connection. |

6. Click **Create**.

![Create request form](./screenshots/02-create-request-form.png)

## 4. Review the Created Ticket

The practice request was created with the key **ISDL-1**.

Initial ticket details:

| Field | Value |
|---|---|
| Request type | Get IT help |
| Summary | [PRACTICE] Unable to connect to Wi-Fi |
| Reporter | Taiki Hironaka |
| Assignee | Unassigned |
| Status | Waiting for support |
| Priority | Medium |

![Created request in Queue](./screenshots/02-created-request-in-queue.png)

Open **ISDL-1** from the Queue to view the ticket details.

## 5. Assign the Ticket

Click **Assign to me** to assign the request to the current agent.

After assignment, the Assignee was displayed as **Taiki Hironaka**.

- **Assignee** identifies the person responsible for handling the request.
- **Unassigned** means that no agent has been assigned yet.
- Assigning a ticket does not automatically change its status.

## 6. Review Priority

The available priority options in this Jira space were:

- Highest
- High
- Medium
- Low
- Lowest

The ticket priority was left as **Medium**.

Priority should be selected based on the impact and urgency of the issue, following the service desk's rules. The practice ticket did not provide evidence that justified changing its priority.

## 7. Review Status Transitions

The status menu displayed the following actions:

| Action | Resulting status |
|---|---|
| Respond to customer | Waiting for customer |
| In progress | In progress |
| Escalate | Escalated |
| Pending | Pending |
| Cancel request | Cancelled |
| Resolve this issue | Resolved |

The status was **not changed** during this exercise. It remained **Waiting for support**.

Status represents the current stage of work. It is different from both Assignee and Priority.

![Status options](./screenshots/02-ticket-status-options.png)

## 8. Add an Internal Note

In the **Activity** section, select **Add internal note** and enter an internal update.

Practice note:

> Initial investigation pending. The reported Wi-Fi connectivity issue has not yet been investigated. Further information is required to identify the cause.

An internal note is intended for internal collaboration and should not contain information that is meant to be sent as a customer reply.

![Internal note](./screenshots/02-internal-note.png)

## 9. Reply to the Customer

In the **Activity** section, select **Reply to customer** and enter a customer-facing update.

Practice reply:

> Hi Taiki,  
>
> Thank you for reporting this issue. We have received your request and will investigate the Wi-Fi connectivity problem.  
>
> We will keep you updated on our progress.  
>
> Kind regards,  
> IT Support Team

Before posting, review the comment visibility setting. In this environment, the available options shown were **Visible to all users** and **Administrators**. Check the audience carefully before posting because a customer-facing reply and an internal note have different visibility.

![Customer reply](./screenshots/02-customer-reply.png)

## 10. Verify the Ticket in the Queue

Return to **Queues** and open **All open**. Confirm that **ISDL-1** is listed.

Final observed state:

| Field | Value |
|---|---|
| Ticket | ISDL-1 |
| Assignee | Taiki Hironaka |
| Priority | Medium |
| Status | Waiting for support |
| Internal note | Posted |
| Customer reply | Posted |

The ticket remained in **Waiting for support** because no status transition was selected.

## 11. Key Learning Outcomes

- A Queue is a filtered view used to find and manage work items.
- Assignee identifies who is responsible for handling a request.
- Priority indicates how urgently a request should be handled.
- Status indicates the current stage of the request.
- Internal notes and customer replies serve different communication purposes.
- A ticket's status does not automatically change when it is assigned or when a comment is posted.

## 12. Result

Queue Management practice was completed using the practice request **ISDL-1**. The ticket was assigned to the current agent, its priority and status options were reviewed, and an internal note and customer reply were posted. The status was intentionally left as **Waiting for support**.
