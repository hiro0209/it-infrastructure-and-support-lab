# Sign-in Logs and Investigation

## 1. Overview

This exercise records a practical investigation of Microsoft Entra ID interactive sign-in logs. The goal was to identify why sign-in attempts were marked as **Failure**, **Interrupted**, or **Success**, inspect the available authentication details and sign-in diagnostics, and translate the findings into Help Desk troubleshooting actions.

The investigation focused on five error codes observed in the test user's sign-in history:

- **50055** — Password expired
- **50072** — MFA registration required
- **50126** — Invalid username or password
- **50140** — Keep me signed in (KMSI) prompt
- **50203** — Authenticator registration / snooze requirement reported by diagnostics

The investigation was performed in the Microsoft Entra admin center using the **Interactive user sign-ins** view. The event details and diagnostics below reflect the records reviewed during this lab.

> **Evidence standard:** A sign-in event's overall status, authentication requirement, individual authentication steps, and diagnostic explanation are separate pieces of evidence. They must be read together. Where the available evidence does not establish a cause or resolution, that limitation is stated explicitly.

## 2. Lab Environment

| Component | Details |
|---|---|
| Identity platform | Microsoft Entra ID |
| Tenant license | Microsoft Entra ID Free |
| Test account | Test user |
| Client | Microsoft Edge on Windows |
| Sign-in type | Interactive user sign-ins |
| Lab purpose | Help Desk / IT Support practice |

**Privacy:** User principal names, tenant identifiers, IP addresses, locations, request IDs, correlation IDs, session IDs, and other identifying values are intentionally omitted. Do not publish credentials, recovery codes, Authenticator QR codes, or setup secrets.

## 3. Investigation Procedure

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com/).
2. Navigate to **Identity → Monitoring & health → Sign-in logs**.
3. Select **User sign-ins (interactive)**.
4. Filter or locate the relevant test-user events.
5. Open an event and review:
   - **Basic info:** status, error code, application, resource, authentication requirement, and additional details.
   - **Authentication Details:** individual authentication steps, their result, and the authentication policy applied.
   - **Conditional Access:** whether a Conditional Access policy was applied, where relevant.
6. When the event provides a troubleshooting option, open **Sign-in Diagnostic** and compare its explanation with the event details.

**Why inspect more than the error code?**

The error code is a useful starting point, but it is not a complete incident explanation. For example, an event can have an overall interrupted status while an individual authentication step reports success. The Help Desk analyst must identify which step succeeded, which requirement remained unmet, and what the diagnostic actually reports.

## 4. Sign-in Status: Basic Interpretation

| Status | Meaning for initial triage |
|---|---|
| Success | The sign-in event completed successfully. Check the authentication requirement and details before concluding that a fresh MFA challenge occurred. |
| Failure | The sign-in attempt failed. Use the error code, additional details, and authentication-step results to identify the cause. |
| Interrupted | The sign-in flow did not complete in that event. It may be waiting for a user action, registration, or another step. It should not automatically be treated as an incorrect-password failure. |

The **Authentication requirement** field (for example, Single-factor authentication or Multifactor authentication) describes the requirement recorded for the event. It does not, by itself, prove that a new MFA prompt was displayed and approved during that event.

## 5. Error Code Investigations

### 5.1 Error 50055 — Password expired

**Observed event**

| Field | Observed value |
|---|---|
| Date | 29 November 2026 |
| Application | My Profile |
| Resource | Microsoft Graph |
| Status | Interrupted |
| Error code | 50055 |
| Authentication requirement | Single-factor authentication |
| Client app | Browser |

**Additional Details shown in the event**

> The user's password is expired, and therefore their login or session was ended. They will be offered the opportunity to reset it, or may ask an admin to reset it.

**Interpretation**

The event explicitly reports that the account password was expired and that the login or session was ended. This is different from a user simply entering an incorrect password.

The log does not identify the tenant's password-expiration interval or the exact policy setting that caused the password to be considered expired.

**Help Desk response**

1. Confirm the user's identity using the organization's approved verification process.
2. Direct the user to the approved password-reset process if self-service reset is available.
3. If an administrator reset is required, follow the organization's password-reset procedure and permission requirements.
4. Ask the user to sign in again with the updated password.
5. Check the subsequent sign-in event to confirm whether access succeeded.

**Screenshot**

<img width="608" height="586" alt="image" src="https://github.com/user-attachments/assets/7efe28f9-e50d-433e-86df-62bce25474e2" />



---

### 5.2 Error 50072 — MFA registration required

**Observed events**

Two My Sign-ins events were recorded on 30 November 2026.

| Field | Observed value |
|---|---|
| Application | My Sign-ins |
| Resource | Microsoft Graph |
| Status | Interrupted |
| Error code | 50072 |
| Authentication requirement | Multifactor authentication |
| Authentication policy | Security Defaults |

**Authentication Details**

- Password authentication: **Succeeded**
- Result detail: **Correct password**
- Authentication policy applied: **Security Defaults**
- MFA requirement: required

**Sign-in Diagnostic**

The diagnostic reported that the sign-in was interrupted because the user still needed to register for MFA. It stated that, with Security Defaults, users have 14 days to register for Microsoft Entra multifactor authentication using Microsoft Authenticator. After that registration period, users cannot sign in to applications until registration is completed.

**Interpretation**

The password step succeeded. The sign-in was interrupted because MFA registration was still required. This is not evidence of an incorrect password.

The diagnostic's 14-day statement is recorded as the explanation shown during this investigation. The event itself does not establish the precise date on which the registration period began.

**Help Desk response**

1. Confirm whether the user has registered an approved MFA method.
2. Guide the user through the organization's Microsoft Authenticator registration procedure.
3. If registration cannot be completed, verify the user's device availability and follow the organization's identity-verification and support process.
4. Ask the user to retry the sign-in after registration.
5. Review the new event and confirm the overall sign-in result.

**Evidence**

<img width="527" height="548" alt="image" src="https://github.com/user-attachments/assets/905093c9-9c08-4b9c-9128-8c3a84b8bd79" />
<img width="638" height="214" alt="image" src="https://github.com/user-attachments/assets/5eff7f7f-6c9a-4dcc-8f57-e2a3767d8374" />
<img width="884" height="550" alt="image" src="https://github.com/user-attachments/assets/0a1fa859-4433-401a-9de6-d789637de8cf" />
<img width="1172" height="148" alt="image" src="https://github.com/user-attachments/assets/96aaff22-cc10-4bb8-b959-4b4339e8ac95" />


---

### 5.3 Error 50126 — Invalid username or password

**Observed events**

Two My Sign-ins events were recorded on 30 November 2026.

| Field | Observed value |
|---|---|
| Application | My Sign-ins |
| Resource | Microsoft Graph |
| Status | Failure |
| Error code | 50126 |
| Authentication requirement | Single-factor authentication |
| Client app | Browser |

**Additional Details**

The event stated that the user did not enter the correct credentials and that the username or password was invalid.

**Interpretation**

Microsoft Entra rejected the credentials supplied for the sign-in. The available event information does not identify whether the username or the password was the incorrect field.

A later My Sign-ins event at 16:11:24 was recorded as **Success**. The available evidence does not establish exactly what changed between the failed and successful attempts.

**Help Desk response**

1. Confirm that the user is using the correct sign-in identifier.
2. Check for typing errors, keyboard layout issues, and unintended spaces.
3. If the password may be incorrect, use the approved password-reset procedure rather than repeatedly guessing.
4. Ask the user to retry and inspect the new sign-in event.
5. If the issue persists, continue with the organization's account and authentication troubleshooting process.

**Diagnostic limitation**

The Sign-in Diagnostic option was available, but no diagnostic result was captured for this 50126 investigation. Therefore, no diagnostic conclusion is recorded.

**Evidence**

<img width="553" height="581" alt="image" src="https://github.com/user-attachments/assets/5979c18c-281f-4203-ba95-39f16007be28" />

<img width="886" height="550" alt="image" src="https://github.com/user-attachments/assets/309239a4-85e6-4169-99f9-7568e03ad4f8" />
<img width="864" height="224" alt="image" src="https://github.com/user-attachments/assets/fe877f35-7ed3-49cf-b324-79ad80d2ef1c" />



---

### 5.4 Error 50140 — Keep me signed in (KMSI) prompt

**Observed event**

| Field | Observed value |
|---|---|
| Date | 30 November 2026 |
| Application | My Profile |
| Resource | Microsoft Graph |
| Status | Interrupted |
| Error code | 50140 |
| Authentication requirement | Single-factor authentication |
| Client app | Browser |

**Additional Details**

The event described this as an expected part of the login flow in which the user is asked whether they want to remain signed in to the browser to make future logins easier.

**Interpretation**

This event is associated with the **Keep me signed in (KMSI)** prompt. The interrupted status does not, by itself, indicate a password or MFA failure.

A My Profile event was recorded as **Success** at 16:38:27, shortly after the interrupted event at 16:38:21. The records show the sequence, but do not by themselves prove which button the user selected.

During troubleshooting, the user also noted that navigating away from a page using the browser's back arrow could potentially leave an interrupted event. That is a possible explanation for some interrupted records, not a verified cause for every interrupted event.

**Help Desk response**

1. Ask whether the user saw a prompt asking whether to stay signed in.
2. Explain the prompt and let the user choose according to organizational policy and device context.
3. On a shared or public device, follow organizational policy for avoiding persistent sign-in.
4. Check whether the user can access the intended page after responding to the prompt.

**Evidence**

<img width="527" height="549" alt="image" src="https://github.com/user-attachments/assets/4bee68bb-dcfa-467e-968e-dc252fc3f925" />

---

### 5.5 Error 50203 — Authenticator registration requirement reported by diagnostics

**Observed event**

| Field | Observed value |
|---|---|
| Date | 30 November 2026 |
| Application | Azure Portal |
| Resource | Azure Resource Manager |
| Status | Interrupted |
| Error code | 50203 |
| Authentication requirement | Multifactor authentication |
| Authentication policy | Security Defaults |

**Authentication Details**

- Password authentication: **Succeeded**
- Result detail: **Correct password**
- Mobile app notification: **Succeeded**
- Result detail: **MFA completed in Azure AD**
- Authentication policy applied: **Security Defaults**

**Sign-in Diagnostic**

The diagnostic reported:

- Outcome: Failure
- Error: AADSTS50203
- Explanation: the user had not registered the Authenticator app and needed to register it or snooze the notification.
- Suggested resolution: open Security Info, add Microsoft Authenticator, and sign in again. The diagnostic also noted that **Skip for now** may be available if the prompt permits snoozing.

The diagnostic showed Conditional Access as **not applied** and did not identify a failing Conditional Access policy as the cause.

**Important evidence distinction**

The diagnostic's explanation says that Authenticator registration was required. However, the Authentication Details for this event separately show that the mobile app notification step succeeded and that MFA was completed in Azure AD.

These are two different pieces of information within the same event. The individual mobile-app authentication step is recorded as successful, while the overall sign-in event is recorded as Interrupted with error 50203 and the diagnostic reports a registration requirement.

In addition, the earlier MFA exercise documented that Microsoft Authenticator had been registered for the test user and that the registration-flow test succeeded. Therefore, the 50203 diagnostic's statement that the app was not registered does not align cleanly with the earlier registration evidence. The available records do not establish why the diagnostic reported this.


Two later Azure Portal events at 16:40:14 and 16:40:25 were recorded as **Success** with an MFA authentication requirement. They are separate sign-in records; the available evidence does not prove that they were the same session or that they were directly caused by a particular remediation.

**Help Desk response**

1. Review the event's Basic info, Authentication Details, and Sign-in Diagnostic together.
2. Confirm the user's registered authentication methods in **Identity → Users → All users → Authentication methods** or the relevant Security Info page.
3. If the method is genuinely missing, guide the user through the approved registration process.
4. If the method is already registered but the diagnostic still reports otherwise, avoid repeatedly deleting and re-registering methods without evidence. Escalate with the event's correlation details through the organization's secure support process.
5. Ask the user to retry and verify the result using a new sign-in event.

**Evidence**

<img width="548" height="575" alt="image" src="https://github.com/user-attachments/assets/e5799076-6e69-495e-974d-5a7e9a568376" />

<img width="640" height="212" alt="image" src="https://github.com/user-attachments/assets/ea8a3aea-2793-415e-87c6-c955b63d859e" />

<img width="922" height="575" alt="image" src="https://github.com/user-attachments/assets/9033e974-6ee6-415c-b92a-15a60ec6a511" />

<img width="2041" height="981" alt="image" src="https://github.com/user-attachments/assets/0fa3afd5-481d-4959-91b1-d66c8f7822d3" />

<img width="2038" height="934" alt="image" src="https://github.com/user-attachments/assets/fe2c9edf-24ef-43fc-a500-d08c5faba793" />


## 6. Consolidated Investigation Results

The following table summarizes the five investigated error codes in ascending numerical order.

| Error code | Observed status | Main finding | Initial Help Desk action |
|---|---|---|---|
| 50055 | Interrupted | Password expired; reset opportunity offered | Guide password reset |
| 50072 | Interrupted | Password succeeded; MFA registration required by Security Defaults | Complete MFA registration |
| 50126 | Failure | Submitted username or password was invalid | Verify sign-in identifier and credentials |
| 50140 | Interrupted | KMSI / stay-signed-in prompt | Explain prompt and follow device policy |
| 50203 | Interrupted | Diagnostic reported Authenticator registration requirement; authentication details also recorded mobile notification success | Compare registration state with event details; investigate discrepancy |

## 7. Key Technical Concepts

### 7.1 Authentication requirement vs. authentication result

The **Authentication requirement** field describes whether the event required single-factor or multifactor authentication. It should not be treated as proof that a fresh MFA challenge was completed.

Use the **Authentication Details** tab to inspect the individual authentication steps and their results.

### 7.2 Individual step success vs. overall sign-in status

An individual authentication step can show **Succeeded** while the overall sign-in event is **Interrupted** or **Failure**. Read the overall status, error code, additional details, authentication steps, and diagnostic together.

The 50203 event in this lab is an example: the mobile app notification step showed success, while the overall event was interrupted and the diagnostic reported an Authenticator registration requirement.

### 7.3 Security Defaults & Conditional Access

Security Defaults is a tenant-level baseline security configuration. Conditional Access is a separate policy capability with more granular conditions and controls. In this lab, the 50072 and 50203 diagnostics referenced Security Defaults; the 50203 diagnostic showed Conditional Access as not applied.

### 7.4 Password expired & invalid credentials

- **50055:** the event explicitly says the password is expired.
- **50126:** the submitted username or password did not validate.

These errors require different initial troubleshooting paths. An expired password should lead to the approved reset process; an invalid-credential error should lead to checking the sign-in identifier and submitted credentials.

### 7.5 Interrupted does not always mean a technical fault

An Interrupted event may represent a flow waiting for user interaction or registration. Check the additional details and diagnostic before treating it as an application outage or authentication-system failure.

## 8. Help Desk Troubleshooting Workflow

A repeatable first-line workflow for sign-in issues:

1. **Identify the affected account and application.** Confirm the user and target service using the approved identity-verification process.
2. **Locate the correct sign-in event.** Check the timestamp, application, client app, and interactive/non-interactive sign-in category.
3. **Read the overall status and error code.** Do not diagnose from the status alone.
4. **Inspect Additional Details.** This may provide a direct explanation, such as expired password or a KMSI prompt.
5. **Inspect Authentication Details.** Identify which authentication step succeeded or failed.
6. **Review Sign-in Diagnostic when available.** Compare its conclusion with the event fields.
7. **Apply the least disruptive supported remediation.** Examples include password reset, correcting the sign-in identifier, or completing MFA registration.
8. **Verify with a new sign-in event.** Confirm whether the new attempt succeeded.
9. **Escalate unresolved discrepancies.** Preserve relevant event details securely and follow the organization's escalation process.

## 9. Verification Summary

| Investigation item | Result |
|---|---|
| Opened interactive user sign-in logs | Completed |
| Reviewed 50055 password-expired event | Completed |
| Reviewed 50072 MFA-registration events and diagnostic | Completed |
| Reviewed 50126 invalid-credential events | Completed |
| Reviewed 50140 KMSI event | Completed |
| Reviewed 50203 event and diagnostic | Completed |
| Compared overall event status with Authentication Details | Completed |
| Verified a fresh Authenticator challenge from a successful sign-in event | Not established by this investigation |
| Confirmed the cause of the 50203 diagnostic / registration discrepancy | Not established |
| Verified that a particular remediation resolved 50203 | Not established |

## 10. Conclusion

This exercise provided practical experience reviewing Microsoft Entra interactive sign-in logs and interpreting authentication events beyond their error codes.

The investigation distinguished password expiration (50055), MFA registration requirements (50072), invalid credentials (50126), the KMSI prompt (50140), and the Authenticator registration requirement reported by the 50203 diagnostic.

A key lesson was to compare the overall sign-in status with the individual authentication steps and diagnostic results. In particular, the 50203 event contained evidence that did not fully align: the diagnostic reported an Authenticator registration requirement, while the mobile app notification step was recorded as successful and the earlier MFA exercise documented registration. The discrepancy was preserved rather than assuming an unverified cause or resolution.
