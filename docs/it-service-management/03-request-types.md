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

![Customer portal request list](screenshots/03-customer-requests-list.png)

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

## 6. Add the Custom Field to the ISDL Field Configuration Scheme

During field creation, the available field scheme options included:

- Default field scheme
- Jira Service Management field configuration scheme

The **Jira Service Management field configuration scheme** for space **ISDL** was selected.

The field was then added using **Add to 1 field scheme**.

This associated the custom field with the Jira Service Management field configuration scheme used by the IT Service Desk Lab space.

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

## 8. Verify the Form in the Customer Portal

From the **Request admin access** configuration page, select **View in Portal**.

The customer-facing form was checked to verify that the newly added **Business justification** field appeared.

The field description was configured to tell requesters what information to provide:

> Explain why you need administrator access and describe the tasks you intend to perform.

The request was not submitted during this exercise. The purpose was to verify the customer-facing form configuration.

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
