# Multifactor Authentication (MFA)

## 1. Overview

This document records a practical Microsoft Entra ID exercise covering authentication-method availability, Security Defaults, Microsoft Authenticator registration, sign-in log investigation, and sign-in diagnostics.

The objective was to understand how MFA is made available and required in a Microsoft Entra ID Free tenant, register Microsoft Authenticator for a test user, perform the registration-flow test, and investigate authentication events.

Only actions actually performed and results observed during the lab are marked as completed. A successful fresh MFA challenge in the Entra interactive sign-in log was **not verified**.

## 2. Lab Environment

| Component | Details |
|---|---|
| Identity platform | Microsoft Entra ID |
| Tenant license | Microsoft Entra ID Free |
| Test account | James Smith (test user) |
| Authentication app | Microsoft Authenticator |
| Smartphone | Android |
| Lab purpose | Help Desk / IT Support practice |

> Security and privacy: User principal names, tenant identifiers, IP addresses, request IDs, session IDs, and other identifying values are intentionally omitted. Do not publish an Authenticator QR code, setup secret, or other registration credential.

## 3. Prerequisites

- Access to the Microsoft Entra admin center with permission to view authentication-method and tenant settings.
- A test user account.
- An Android or iOS smartphone.
- **Microsoft Authenticator must be installed on the smartphone** before beginning the app-registration and authentication verification steps.
- Access to the test user's My Sign-ins / Security info page.

## 4. Authentication Methods Policy

### Step 1. Review the authentication methods policy

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com/).
2. Navigate to **Protection → Authentication methods → Policies**.
3. Review the methods and their enabled state and target scope.
4. Open the **Microsoft Authenticator** method to inspect its configuration.

**Purpose:**  
To identify which authentication methods are available to users and whether Microsoft Authenticator is enabled for the intended user scope.

**Observed configuration:**

| Method | Observed policy state / target |
|---|---|
| Passkey (FIDO2) | Enabled / All users |
| Microsoft Authenticator | Enabled / All users |
| SMS | Disabled |
| Temporary Access Pass | Enabled / All users |
| Hardware OATH (Preview) | Disabled |
| Software OATH | Enabled / All users |
| Voice call | Disabled |
| Password | Enabled / All users |
| Email OTP | Enabled / All users |
| Certificate-based authentication | Disabled |
| Verified ID | Disabled |
| QR code | Disabled |

The Microsoft Authenticator policy details showed:

- Status: Enabled
- Target: All users
- Registration: Optional
- Authentication mode: Any

**Interpretation:**

An enabled authentication-method policy makes that method available within its configured scope. It does not prove that an individual user has registered the method, nor does it mean that every sign-in will trigger an MFA challenge.

**Screenshot evidence:**

<img width="1071" height="569" alt="image" src="https://github.com/user-attachments/assets/b636eef9-a909-41cf-a3d1-ee01846eed11" />


<img width="2548" height="1293" alt="image" src="https://github.com/user-attachments/assets/b5d0b60c-1eb5-4d65-88b9-ee40450949c0" />




## 5. Security Defaults

### Step 2. Check Security Defaults

1. In the Microsoft Entra admin center, navigate to **Identity → Overview → Properties** (the exact navigation label may vary with portal updates).
2. Open **Manage security defaults**.
3. Review the displayed status.

**Purpose:**  
To check whether Microsoft's baseline identity-protection settings are enabled for the tenant.

**Observed result:**

The portal displayed the message:

> Your organization is protected by security defaults.

Security Defaults was enabled.

**Technical explanation:**

Security Defaults provides a baseline set of identity-protection controls for tenants. It includes MFA-related protections and blocks legacy authentication. It is not a replacement for granular Conditional Access policies.

Conditional Access requires Microsoft Entra ID Premium licensing (P1 or higher) and was outside the available configuration for this Microsoft Entra ID Free lab.

**Important distinction:**

Security Defaults being enabled does not mean that every user is challenged for MFA at every sign-in. The actual requirement depends on the sign-in context and Microsoft's enforcement behavior.

**Screenshot evidence:**

<img width="1071" height="543" alt="image" src="https://github.com/user-attachments/assets/a1275e9a-d735-4349-b8eb-444ac590bd9e" />



## 6. Microsoft Authenticator Registration

### Step 3. Check the test user's existing authentication methods

1. Navigate to **Identity → Users → All users**.
2. Open the test user, James Smith.
3. Open **Authentication methods**.
4. Review the registered methods.

**Observed result:**

Before registration, Microsoft Authenticator was not listed as a registered method for the test user.

**Screenshot evidence:**
<img width="2547" height="1294" alt="image" src="https://github.com/user-attachments/assets/c15b04a8-538e-45ab-a0a7-fbe77806c6d5" />


### Step 4. Register Microsoft Authenticator

1. On the smartphone, install and open Microsoft Authenticator.
2. On a computer, open the test user's [My Sign-ins / Security info](https://mysignins.microsoft.com/security-info) page.
3. Choose the option to add an authentication method.
4. Select **Authenticator app** and follow the displayed setup instructions.
5. Complete the registration flow using Microsoft Authenticator on the smartphone.
6. Complete the test authentication requested during setup.

**Purpose:**  
To associate Microsoft Authenticator with the test user's account and verify that the app can complete the registration flow.

**Observed result:**

- Microsoft Authenticator was added to the test user's authentication methods.
- The test authentication in the registration flow was completed successfully.
- The Authentication methods page subsequently showed Microsoft Authenticator as registered.

**Screenshot evidence:**
<img width="2547" height="1294" alt="image" src="https://github.com/user-attachments/assets/8ac5a0b3-7823-4c5e-9b98-5e0c587a5607" />
<img width="975" height="578" alt="image" src="https://github.com/user-attachments/assets/9b63c229-216a-4b82-b982-9af6bb93ef45" />

<img width="974" height="580" alt="image" src="https://github.com/user-attachments/assets/9e5164a4-2b2e-4c6e-b3c9-ee6e1983593f" />
<img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/a5dc16b0-8a03-4b3b-9384-ea5684ba0ec7" />

<img width="971" height="578" alt="image" src="https://github.com/user-attachments/assets/8caac4a7-aee8-4166-93ea-70bcf0694875" />
<img width="974" height="578" alt="image" src="https://github.com/user-attachments/assets/c21d6074-aa83-4d99-97b4-c366ea9b683a" />

<img width="973" height="580" alt="image" src="https://github.com/user-attachments/assets/7a71f403-9217-46bc-bf41-f2ae25525e26" />
<img width="974" height="535" alt="image" src="https://github.com/user-attachments/assets/79a19a37-0419-4ffe-bedc-bc69dd06daa5" />
<img width="973" height="533" alt="image" src="https://github.com/user-attachments/assets/0cad99cc-be32-4e5b-a0b3-93efa466ee5b" />


## 7. Notification Permission Check

### Step 5. Check Android notification permission

The Android notification settings for Microsoft Authenticator were reviewed.

**Observed result:**

Notifications were enabled for Microsoft Authenticator.

**Interpretation:**

This confirms the Android notification permission setting. It does not independently prove that a push notification was delivered, displayed, or approved during a later sign-in.

**Screenshot evidence:**
<img width="1220" height="2712" alt="image" src="https://github.com/user-attachments/assets/baa57da1-9100-423c-992e-6ee4c6f3eba3" />


## 8. Sign-in Logs Investigation

### Step 6. Review interactive sign-in events

1. Open the Microsoft Entra admin center.
2. Navigate to **Identity → Monitoring & health → Sign-in logs**.
3. Select the **Interactive user sign-ins** view.
4. Review the relevant events for the test account.
5. Open an event and inspect its basic information, authentication requirement, status, and available authentication details.

**Purpose:**  
To distinguish successful sign-ins, failed sign-ins, and events for which MFA was required or satisfied by an existing token claim.

### Observed events

The following events were reviewed during the lab on 30 November 2026. Exact user and tenant identifiers have been omitted.

| Event | Application | Status | Authentication requirement | Relevant detail |
|---|---|---|---|---|
| 16:11:29 | My Account Controls V2 | Success | Single-factor authentication | MFA requirement satisfied by claim in the token |


**Screenshot evidence:**

<img width="975" height="536" alt="image" src="https://github.com/user-attachments/assets/9dabdc2a-b5e3-4342-981c-80edec6a6daf" />


**Interpretation:**

- The My Account Controls V2 event reported that the MFA requirement was satisfied by a claim in the token. This indicates that Entra accepted an MFA claim already present in the token; it does **not** prove that a new Authenticator notification was approved during that specific sign-in.
- The My Profile success event was marked as single-factor authentication and therefore is not evidence of a fresh MFA challenge.


## 9. Verification Summary

| Verification item | Result |
|---|---|
| Reviewed authentication methods policy | Completed |
| Confirmed Microsoft Authenticator policy enabled | Completed |
| Confirmed Security Defaults enabled | Completed |
| Checked test user's methods before registration | Completed |
| Installed and used Microsoft Authenticator on Android | Completed |
| Registered Microsoft Authenticator for the test user | Completed |
| Completed test authentication in the registration flow | Successful |
| Confirmed Authenticator appeared in the user's registered methods | Completed |
| Checked Android notification permission | Notifications enabled |
| Reviewed interactive sign-in logs | Completed |
| Identified a sign-in event where MFA was required | Completed |
| Identified a successful fresh Authenticator MFA step in Authentication Details | Not verified |


## 10. Troubleshooting Notes and Key Concepts

### Authentication method availability vs. registration

An authentication-method policy controls whether a method is available to users in its scope. User registration is a separate step. An enabled policy alone does not confirm that a user has registered the method.

### MFA requirement vs. MFA completion

A sign-in log showing **Multifactor authentication** as the authentication requirement indicates that MFA was required for that event. It does not, by itself, prove that the user completed the MFA challenge successfully.

### MFA claim in the token

A token may contain an authentication claim indicating that an MFA requirement was previously satisfied. Entra may accept that claim without prompting the user for a new Authenticator approval during the current event.

### Incorrect credential

An incorrect-credential diagnostic concerns the credentials submitted during sign-in. It should not be classified as an MFA failure unless the sign-in event's authentication details show that the failure occurred during an MFA step.

## 12. Conclusion

In this lab, I reviewed Microsoft Entra authentication-method policies, confirmed that Security Defaults was enabled, registered Microsoft Authenticator for a test user, and successfully completed the test authentication in the registration flow.
