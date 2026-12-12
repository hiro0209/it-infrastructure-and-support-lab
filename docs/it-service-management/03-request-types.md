# Jira Service Management – Request Types

## 1. Overview

This document records the Request Types practice completed in the `IT Service Desk Lab` space.

The purpose was to understand how request types organise incoming IT requests, how request forms collect information from customers, and how a custom field can be added to a request form and verified in the customer portal.

## 2. Open Request Types

1. Open Jira.
2. In the left sidebar, click **IT Service Desk Lab**.
3. Open the space menu and select **Space settings**.
4. Under **Request management**, select **Request types**.

The Request types page displayed groups including **Service requests**, **Incidents**, and **Unassigned**.

Examples of the existing service request types included:

- Get IT help
- Onboard new employees
- Request a new account
- Request admin access
- Request new hardware
- Request new software
- Emailed request

The existing **Request admin access** request type was used for the custom-field exercise.

<img width="2545" height="1401" alt="image" src="https://github.com/user-attachments/assets/f9e3afcf-09a5-4987-81bd-2dd0c854a020" />


<img width="2548" height="1399" alt="image" src="https://github.com/user-attachments/assets/3449dc53-6a2d-458e-ad46-b44ad1761913" />


## 3. Review the Get IT Help Request Form

Open **Get IT help** from the Request types page.

The request type description was:

> Get assistance for general IT problems and questions.

The Request form contained the following fields in the **Details** section:

| Field | Purpose |
|---|---|
| Summary | Short description of the request |
| Description | Detailed explanation of the issue |
| Attachment | Supporting files or screenshots |

The **View in Portal** option opened the customer-facing version of this request form. The portal form also displayed the requester field, **Raise this request on behalf of**, and the **Send** and **Cancel** actions.

<img width="2547" height="1398" alt="image" src="https://github.com/user-attachments/assets/3175117b-ee85-48ff-a272-4744ea4d4899" />

<img width="2547" height="1396" alt="image" src="https://github.com/user-attachments/assets/ad5dff72-49f2-48b1-a630-da789593ec8d" />


## 4. Verify an Existing Request in the Customer Portal

Open the customer portal and select **Requests**.

The existing practice request was visible in the customer-facing request list.

Observed request:

| Field | Value |
|---|---|
| Request type | Get IT help |
| Reference | ISDL-1 |
| Summary | [PRACTICE] Unable to connect to Wi-Fi |
| Status | Waiting for support |
| Service project | IT Service Desk Lab |
| Requester | Taiki Hironaka |

This confirmed that the request created during Queue Management could also be viewed from the customer portal.

<img width="2544" height="1399" alt="image" src="https://github.com/user-attachments/assets/2bf9d8e5-076b-4326-8340-d6f673f6e8c1" />

## 5. Create a Custom Field

The objective was to add a field to the **Request admin access** form so that a requester could explain why administrator access was needed.

From the **Fields** section of the Request admin access configuration page:

1. Select **Create new custom fields**.
2. On the Fields administration page, select **Create new field**.
3. Create the following field:

| Setting | Value |
|---|---|
| Name | Business justification |
| Field type | Plain text only |
| Description | Explain why you need administrator access and describe the tasks you intend to perform. |

**Plain text only** was selected because the field only needs a written explanation. Rich-text formatting was not necessary for this use case.

<img width="1166" height="527" alt="image" src="https://github.com/user-attachments/assets/dbb9a8bb-8900-41cb-ae4b-80cd0d0df762" />

<img width="1008" height="553" alt="image" src="https://github.com/user-attachments/assets/6c3353aa-d8f7-4e79-b7bf-d7ec54925281" />

<img width="1007" height="553" alt="image" src="https://github.com/user-attachments/assets/0767bca3-6bcf-4590-83a8-9e6900d31894" />

<img width="1009" height="554" alt="image" src="https://github.com/user-attachments/assets/6bc46d19-a217-44fa-83a9-1cffe919636c" />

<img width="216" height="521" alt="image" src="https://github.com/user-attachments/assets/643d5d8c-9934-47ce-b040-d5a22c1db11f" />

## 6. Add the Custom Field to the ISDL Field Configuration Scheme

During field creation, the available field scheme options included:

- Default field scheme
- Jira Service Management field configuration scheme

The **Jira Service Management field configuration scheme** for space **ISDL** was selected.

The field was then added using **Add to 1 field scheme**.

This associated the custom field with the Jira Service Management field configuration scheme used by the IT Service Desk Lab space.

<img width="1006" height="555" alt="image" src="https://github.com/user-attachments/assets/f94d759d-209b-4304-85a3-fcff5330b15f" />

<img width="1007" height="552" alt="image" src="https://github.com/user-attachments/assets/e1d4afdb-66b7-4322-bd53-fb48cfe7107e" />

## 7. Add the Custom Field to the Request Form

After creating the custom field:

1. Return to **IT Service Desk Lab**.
2. Open **Space settings**.
3. Under **Request management**, select **Request types**.
4. Open **Request admin access**.
5. In the Fields panel, locate **Business justification** under **Text fields**.
6. Select the field to add it to the Request form.
7. Confirm that it appears in the form's **Details** section.
8. Select **Save changes**.

Creating a custom field and adding it to a field configuration scheme does not, by itself, place it on a customer request form. The field also needs to be added to the relevant Request form.

<img width="1010" height="554" alt="image" src="https://github.com/user-attachments/assets/f3ce1a33-c182-4aa6-9f06-d685beabd845" />

<img width="1007" height="554" alt="image" src="https://github.com/user-attachments/assets/79d38203-2059-46d6-9cd7-ed584008dc5c" />

## 8. Verify the Form in the Customer Portal

From the **Request admin access** configuration page, select **View in Portal**.

The customer-facing form was checked to verify that the newly added **Business justification** field appeared.

The field description was configured to tell requesters what information to provide:

> Explain why you need administrator access and describe the tasks you intend to perform.

The request was not submitted during this exercise. The purpose was to verify the customer-facing form configuration.

<img width="2545" height="1398" alt="image" src="https://github.com/user-attachments/assets/1c58ed97-a0e6-4ba5-b1b9-2c49ed1f7df2" />


## 9. Key Learning Outcomes

- Request types provide different entry points for different categories of IT requests.
- Request forms define the information customers are asked to provide.
- Custom fields can be created to collect information specific to a business process.
- A custom field may need to be associated with the appropriate field configuration scheme before it can be used in a space.
- Adding a custom field to a space does not automatically add it to every request form; it must also be added to the relevant Request form.
- **View in Portal** can be used to verify the customer-facing form.
- The customer portal provides a customer-facing view of submitted requests and their statuses.

## 10. Result

Request Types practice was completed in the **IT Service Desk Lab** space.

The existing request types and the **Get IT help** form were reviewed. The existing practice request **ISDL-1** was located in the customer portal. A custom field named **Business justification** was created, associated with the ISDL Jira Service Management field configuration scheme, and added to the **Request admin access** Request form.

The updated form was then opened through **View in Portal** to verify the customer-facing field. No new Request admin access request was submitted.
