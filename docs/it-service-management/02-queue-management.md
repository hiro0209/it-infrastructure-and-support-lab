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

<img width="1051" height="576" alt="image" src="https://github.com/user-attachments/assets/6eb9aaf2-5426-4296-acc3-ed7571adbfbf" />

<img width="1054" height="578" alt="image" src="https://github.com/user-attachments/assets/5c4e871e-b0fc-4e21-b287-53489fbfe5ba" />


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

6. Click **Create a request**.

<img width="1052" height="577" alt="image" src="https://github.com/user-attachments/assets/562ff6cc-e56c-4033-bd7f-34f3347d38fe" />

<img width="1001" height="563" alt="image" src="https://github.com/user-attachments/assets/3613fb7e-29e8-44f8-a976-0448074bb53c" />

<img width="565" height="573" alt="image" src="https://github.com/user-attachments/assets/d5dab595-dbaa-45e6-b31e-7bb2a8285726" />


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


<img width="992" height="544" alt="image" src="https://github.com/user-attachments/assets/c6de7e8f-a962-4e0a-997b-5b0fda25ca1d" />


Open **ISDL-1** from the Queue to view the ticket details.

<img width="2544" height="1399" alt="image" src="https://github.com/user-attachments/assets/eec16eae-2654-42c2-bf2b-40345883b690" />


## 5. Assign the Ticket

Click **Assign to me** to assign the request to the current agent.

After assignment, the Assignee was displayed as **Taiki Hironaka**.

- **Assignee** identifies the person responsible for handling the request.
- **Unassigned** means that no agent has been assigned yet.
- Assigning a ticket does not automatically change its status.

<img width="991" height="542" alt="image" src="https://github.com/user-attachments/assets/4e98f997-7cb6-49c5-8355-c50b0f32fff2" />


## 6. Review Priority

The available priority options in this Jira space were:

- Highest
- High
- Medium
- Low
- Lowest

The ticket priority was left as **Medium**.

Priority should be selected based on the impact and urgency of the issue, following the service desk's rules. The practice ticket did not provide evidence that justified changing its priority.

<img width="697" height="421" alt="image" src="https://github.com/user-attachments/assets/9848da3e-7c2f-4a0d-baef-f2ae8cd71f93" />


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

<img width="496" height="483" alt="image" src="https://github.com/user-attachments/assets/692991b5-bff7-43a1-b3c2-6b046c08a48c" />


## 8. Add an Internal Note

In the **Activity** section, select **Add internal note** and enter an internal update.

Practice note:

> Initial investigation pending. The reported Wi-Fi connectivity issue has not yet been investigated. Further information is required to identify the cause.

An internal note is intended for internal collaboration and should not contain information that is meant to be sent as a customer reply.


<img width="992" height="544" alt="image" src="https://github.com/user-attachments/assets/6db5c0e1-b987-4294-b83d-35e1a74d2b0c" />

<img width="1255" height="552" alt="image" src="https://github.com/user-attachments/assets/af842436-2b37-4fbb-b54b-0bda0e7145f1" />

<img width="1239" height="573" alt="image" src="https://github.com/user-attachments/assets/0255108a-e332-47ca-81cd-957a7aa86c6d" />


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

<img width="960" height="566" alt="image" src="https://github.com/user-attachments/assets/d7a8ef55-46b2-4241-b85f-a9bc73bcd691" />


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

<img width="2031" height="573" alt="image" src="https://github.com/user-attachments/assets/d568a030-8754-43df-88a0-87ac9f5285c9" />


## 11. Key Learning Outcomes

- A Queue is a filtered view used to find and manage work items.
- Assignee identifies who is responsible for handling a request.
- Priority indicates how urgently a request should be handled.
- Status indicates the current stage of the request.
- Internal notes and customer replies serve different communication purposes.
- A ticket's status does not automatically change when it is assigned or when a comment is posted.

## 12. Result

Queue Management practice was completed using the practice request **ISDL-1**. The ticket was assigned to the current agent, its priority and status options were reviewed, and an internal note and customer reply were posted. The status was intentionally left as **Waiting for support**.
